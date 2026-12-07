---
"cf": minor
---

Improve CI ergonomics for Worker Previews and structured deploy output:

- Generated `cf previews` commands (including `cf previews delete`) now resolve `--worker` from `worker.name` in `cloudflare.config.ts` when omitted, accept `--script-name` and `--worker-id` aliases, and name the resolved Worker in destructive confirmations (matching `cf workers` commands).
- `cf previews deploy` now includes `worker_name` in its JSON stdout output so stdout matches the structured output file entry.
- `cf deploy`, `cf previews deploy`, and `cf workers versions create` now honor `CF_OUTPUT_FILE_PATH` and `CF_OUTPUT_FILE_DIRECTORY` as aliases for `WRANGLER_OUTPUT_FILE_PATH` and `WRANGLER_OUTPUT_FILE_DIRECTORY`.
