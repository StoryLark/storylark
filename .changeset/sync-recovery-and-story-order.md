---
'storylark-worker': patch
---

Repo sync: a run killed part way is now finished by the next scheduled tick once its claim goes stale, a chapter whose source was saved but never published is written again, and standalone stories are listed in their declared order. Add a minute-step cron (such as `*/5 * * * *`) to recover within minutes; that tick runs only the sync.
