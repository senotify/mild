---
title: "How to Test Postgres Backups with a Restore Drill"
subtitle: "A backup you've never restored is a rumor. Here's a small script that restores last night's dump into a scratch database and checks it actually has your data."
tags: [postgres, devops, databases, backups, bash]
---
Every team I've worked on has a backup job. Cron, a pg_dump line, a bucket somewhere. Green checkmark in the dashboard. And almost nobody has ever restored from it, which means what they actually have is a file that *might* be a backup, like Schrödinger's dump.

So here's how to test Postgres backups properly: you restore them, on a schedule, into a throwaway database, and you check that real data came back. It's maybe 40 lines of bash. It's also the most boring thing you'll ever do that saves your weekend.

## Why a successful backup job proves almost nothing

"Job exited 0" tells you pg_dump ran. It doesn't tell you the dump is complete, readable, restorable on the version you'd actually use, or that anyone remembers where the password for the bucket lives.

Things I've seen (or seen friends cry about) that a green job hides:

- The dump is 0 bytes or a few KB because the role lost access to a schema.
- The upload step silently failed and the "latest" file is from three weeks ago.
- The dump only has the schema you pointed it at, and the new service's tables live in another one.
- Restore needs an extension that isn't installed on the box you'd restore to.
- The restore works but takes 9 hours, and your "we'd be back in an hour" plan was fan fiction.

That last one is lowkey the most common. You don't know your recovery time until you've measured it.

## Take a dump you can actually inspect

I'd use the custom format for logical backups. It's compressed, and pg_restore can restore selectively and in parallel, which plain SQL files can't do nearly as nicely.

```bash
pg_dump --format=custom --file="/backups/app-$(date +%F).dump" "$DATABASE_URL"
```

Plain `.sql` is fine for small stuff you want to grep, but for anything you'd have to restore under pressure, custom format wins. And you can sanity check a file without restoring it:

```bash
pg_restore --list /backups/app-2026-12-20.dump | head
```

If that prints a table of contents, the file isn't garbage. If it errors, congrats, you just found out for free instead of during an outage.

One caveat: pg_dump is a logical backup. It's a snapshot of one database, and it doesn't give you point-in-time recovery. If you need "restore to 14:32 yesterday", that's base backups plus WAL archiving (tools like pgBackRest or WAL-G exist for that), and it's a bigger topic. The drill I'm describing works for both approaches, but I'll stick to dumps here because that's what most small teams actually run.

## The restore drill script

The idea: spin up a scratch database, restore the newest dump into it, run a few checks, report, drop it. Run it weekly from cron or CI, somewhere that isn't production.

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR=/backups
SCRATCH_DB="restore_drill_$(date +%s)"
ADMIN_URL="postgres://postgres@localhost:5432/postgres"

latest=$(ls -1t "$BACKUP_DIR"/app-*.dump | head -n 1)
echo "Restoring $latest into $SCRATCH_DB"

# fail loudly if the backup is older than 26 hours
if [ -z "$(find "$latest" -mmin -1560)" ]; then
  echo "Latest backup is too old" >&2
  exit 1
fi

createdb -h localhost -U postgres "$SCRATCH_DB"
trap 'dropdb -h localhost -U postgres --if-exists "$SCRATCH_DB"' EXIT

start=$(date +%s)
pg_restore \
  --host localhost --username postgres \
  --dbname "$SCRATCH_DB" \
  --no-owner \
  --exit-on-error \
  --jobs 4 \
  "$latest"
end=$(date +%s)
echo "Restore took $((end - start))s"
```

A few details worth explaining, because each one bit somebody once:

`--exit-on-error` matters. By default pg_restore keeps going after errors and exits non-zero at the end with a pile of messages you'll skim past. For a drill, you want the first failure to stop everything.

`--no-owner` stops it from trying to assign objects to roles that don't exist in your scratch instance. If your real restore plan keeps owners, test that too, but for "is the data there" this removes noise.

The `trap` drops the scratch database even when something fails, so a broken drill doesn't leave 40 GB of junk behind. (Ask me how I know. Actually don't.)

And the timing line is the whole point of half of this. Write that number down. When someone asks "how long until we're back up?", you'll have an answer that isn't a vibe.

## Check the data, not just the exit code

Restoring without error still isn't proof. Add a handful of queries that would be obviously wrong if the data were missing or stale.

```bash
psql -h localhost -U postgres -d "$SCRATCH_DB" -v ON_ERROR_STOP=1 -At <<'SQL'
SELECT 'orders', count(*) FROM orders;
SELECT 'latest_order', max(created_at) FROM orders;
SELECT 'users', count(*) FROM users;
SQL
```

Then compare. I'd keep it dumb: assert the row count is above some floor, and the newest `created_at` is within a day or so of now. A table with a million rows suddenly showing zero is not subtle. And a max timestamp from last month tells you the dump is old even though the file looks fresh.

You can get fancier and compare against production counts, but production keeps moving, so exact matches will flake. Thresholds are less satisfying and much more reliable.

For billing-type data (which is what I spend most of my days around), I also like one check that touches money: sum of something that should never be negative, or a foreign key spot check. Corruption often shows up as relationships that don't line up before it shows up as missing rows.

## Run it where it'd really run

The drill should look like your real recovery as much as possible. Same Postgres major version you'd restore onto, same extensions, same backup storage you'd pull from. If your plan is "download from the bucket onto a fresh VM", the drill should download from the bucket. A drill that reads the file straight off the prod server's disk is testing a different disaster than the one you're scared of.

Make the result somebody's problem, too. Send the outcome (pass or fail, restore time, row counts) to a channel, or fail a CI job so it turns red. A drill that fails silently is just another backup job with extra steps.

And put a calendar reminder to do a full human version once or twice a year: someone who didn't write the script follows the runbook and restores to a new box. That's where you find out the runbook references a server that was decommissioned in 2023.

## What I still don't have a clean answer for

Large databases. Once a dump takes many hours to restore, a weekly full drill gets expensive, and you start sampling or restoring only the tables that matter. That's a reasonable compromise, I think, but it's a compromise, and I haven't found one I love. If you have, I'd like to hear it.

The takeaway: put the script above on a schedule this week, write down the restore time it reports, and treat a red result as a real incident. Future you will be at least 20% less sweaty.
