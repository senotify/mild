---
title: "How to Prevent SSRF in Node.js When Fetching User URLs"
subtitle: "Webhooks, link previews and image imports all fetch URLs you don't control. Here's how to block internal addresses without breaking them."
tags: [security, nodejs, backend, webhooks]
---

Every platform I've worked on eventually grows a feature that says "give us a URL and we'll fetch it." Webhook delivery, link previews, importing an avatar from a URL, a PDF renderer that pulls remote images. It's a five-line feature, and it quietly turns your server into a very helpful proxy for whoever is typing the URL. That's server-side request forgery (SSRF), and preventing SSRF in Node.js takes a bit more than a regex.

The classic target is the cloud metadata endpoint at `169.254.169.254`, which on many setups will happily hand out instance credentials to anything on the box that asks. But your internal admin panel on `localhost:8080`, the Redis with no password, the service that "is only reachable inside the VPC" so nobody bothered with auth: all of it is fair game once the request comes from inside.

## The naive fix, and why it's lowkey useless

The first thing everyone writes:

```ts
const url = new URL(input);
if (url.hostname === "localhost" || url.hostname.startsWith("192.168.")) {
  throw new Error("blocked");
}
```

This falls over fast. `127.0.0.1`, `127.1`, `0.0.0.0`, `[::1]`, `[::ffff:127.0.0.1]`, and a hostname like `internal.attacker.com` whose DNS record points at `10.0.0.5`. A string check on the hostname can't see any of that, because the thing that matters isn't the name. It's the IP address the socket actually connects to.

So the rule is: resolve the name, check the resulting IP, and connect to that exact IP.

## Check the IP, not the hostname

Node ships with `net.BlockList`, which is made for this. Build one with the ranges you never want to reach:

```ts
import net from "node:net";

const blocked = new net.BlockList();

// IPv4
blocked.addSubnet("0.0.0.0", 8, "ipv4");
blocked.addSubnet("10.0.0.0", 8, "ipv4");
blocked.addSubnet("100.64.0.0", 10, "ipv4"); // carrier-grade NAT
blocked.addSubnet("127.0.0.0", 8, "ipv4");
blocked.addSubnet("169.254.0.0", 16, "ipv4"); // link-local, cloud metadata
blocked.addSubnet("172.16.0.0", 12, "ipv4");
blocked.addSubnet("192.168.0.0", 16, "ipv4");

// IPv6
blocked.addAddress("::", "ipv6");
blocked.addAddress("::1", "ipv6");
blocked.addSubnet("fc00::", 7, "ipv6"); // unique local
blocked.addSubnet("fe80::", 10, "ipv6"); // link-local

export function isBlockedIp(address: string): boolean {
  // ::ffff:127.0.0.1 is just IPv4 wearing a costume
  const mapped = address.match(/^::ffff:(\d+\.\d+\.\d+\.\d+)$/i);
  if (mapped) return blocked.check(mapped[1], "ipv4");

  const family = net.isIPv6(address) ? "ipv6" : "ipv4";
  return blocked.check(address, family);
}
```

That IPv4-mapped IPv6 line is the one people forget. I'd rather handle it explicitly than trust that every Node version does the right thing for me. Also, add your own internal ranges if you run something unusual. Your VPC might not be 10.x.

## The DNS rebinding problem

Here's where it gets fun. Say you do the "proper" thing: resolve the hostname, check the IP, then call `fetch(url)`. You've now resolved the name twice. Once in your check, once when `fetch` connects. An attacker who controls the DNS server can answer the first lookup with a public IP and the second with `127.0.0.1`, with a TTL of zero. That's DNS rebinding, and it's a classic time-of-check to time-of-use bug.

The fix is to not resolve twice. Do the check inside the lookup that the connection itself uses. With undici (what `fetch` uses under the hood in Node), you can hand the agent a custom `lookup`:

```ts
import dns from "node:dns";
import { Agent, fetch } from "undici";
import { isBlockedIp } from "./blocklist";

function safeLookup(
  hostname: string,
  options: dns.LookupOptions,
  callback: (err: Error | null, address?: any, family?: number) => void,
) {
  dns.lookup(hostname, { ...options, all: true }, (err, addresses) => {
    if (err) return callback(err);

    for (const { address } of addresses) {
      if (isBlockedIp(address)) {
        return callback(new Error(`blocked address for ${hostname}`));
      }
    }

    if (options.all) return callback(null, addresses);
    callback(null, addresses[0].address, addresses[0].family);
  });
}

const safeAgent = new Agent({ connect: { lookup: safeLookup } });
```

Now the address that gets validated is the address the socket connects to. There's no second lookup for an attacker to swap out. (I'm checking every returned address, not just the first, because a name with one public and one private record shouldn't get a pass.)

One gotcha: if the hostname in the URL is already an IP literal, like `http://127.0.0.1/`, Node skips DNS entirely and the lookup function never runs. So you still need a check up front:

```ts
export function assertSafeUrl(input: string): URL {
  const url = new URL(input);

  if (url.protocol !== "https:" && url.protocol !== "http:") {
    throw new Error("only http(s) allowed");
  }

  const host = url.hostname.replace(/^\[|\]$/g, "");
  if (net.isIP(host) && isBlockedIp(host)) {
    throw new Error("blocked address");
  }

  return url;
}
```

`new URL` normalizes a lot of the weird stuff for you, by the way. It turns `http://2130706433/` and `http://127.1/` into `127.0.0.1`, which is nice. I wouldn't lean on that alone, but it helps.

## Redirects will betray you

You validated `https://cool-site.com/image.png`. It responds with `302 Location: http://169.254.169.254/latest/meta-data/`. If your HTTP client follows redirects automatically, congratulations, you just fetched it.

With the custom agent, the redirected request would still go through `safeLookup`, so you'd actually be covered for hostnames. But IP literals in a `Location` header skip the lookup again. The simplest approach is to follow redirects yourself and re-run the check on each hop:

```ts
export async function safeFetch(input: string, maxHops = 3) {
  let current = assertSafeUrl(input);

  for (let hop = 0; hop <= maxHops; hop++) {
    const res = await fetch(current, {
      dispatcher: safeAgent,
      redirect: "manual",
      signal: AbortSignal.timeout(5_000),
    });

    if (res.status >= 300 && res.status < 400) {
      const location = res.headers.get("location");
      if (!location) throw new Error("redirect without location");
      current = assertSafeUrl(new URL(location, current).toString());
      await res.body?.cancel();
      continue;
    }

    return res;
  }

  throw new Error("too many redirects");
}
```

Note the timeout. An SSRF-adjacent problem is a URL that just never answers, or streams forever. You'll also want a cap on response size, which I've left out here to keep the snippet short. Read the body through a stream and bail after N bytes.

## What this doesn't cover

Honestly, a blocklist is the weaker design. An allowlist is better when you can get away with it: if you only ever deliver webhooks to customer-registered HTTPS endpoints, you can require HTTPS, require a public IP, and still keep a per-tenant domain list. A blocklist means you have to remember every range that matters, and the internet keeps inventing new ones.

A few other things I'd think about, with varying levels of certainty:

- Network-level egress rules. If the fetching service lives in its own subnet that can't reach your internal services or the metadata endpoint at all, then even a bug in your code can't hurt you. This is the real defense, and the code above is the seatbelt.
- On AWS, requiring IMDSv2 makes the metadata endpoint much harder to abuse via simple GET-style SSRF. Worth checking if you're on EC2.
- Response content. If you show fetched content back to the user (link preview titles, say), an attacker can use your error messages and timing to map your internal network. Return a generic failure.
- Proxies. If you route egress through a proxy, the DNS and connection happen on the proxy, and the lookup trick above no longer sees the real address. Your mileage may vary there, and I don't have a clean answer.

If you only do one thing this week: find every place your code calls `fetch` or `axios.get` on a string a user gave you, and put them behind one function like `safeFetch`. Having a single door makes the rest of this a code review problem instead of a scavenger hunt.
