# D.Will Marine demo: approval gate
- Edits go to the PREVIEW first: `./publish_preview.sh "what changed"` -> https://rgwebd.github.io/dwillmarinedemo1-preview/ (noindex, robots Disallow; canonicals point at live).
- Only after Reese approves: `./promote_to_live.sh --approved-by-reese "msg"` (tags `pre-YYYYMMDD-HHMM` rollback point on the live repo, then rebuilds live).
- `publish.sh` refuses to run without approval.
- Rollback: `git -C deploy checkout <tag> -- docs && commit && push` (or reset main to the tag after Reese confirms).
