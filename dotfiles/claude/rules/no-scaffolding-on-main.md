# No scaffolding on main

Nothing that exists only to help the work in progress lands in a merge: GAP or TODO markers, questions files, notes or resume files, scratch files, or text meant only for reviewers.

Markers and notes are fine while drafting. Before marking a PR ready or merging it, check `git diff origin/main --stat` and grep the diff for GAP, TODO and question lists. Resolve each one, or turn it into plain wording that says what's uncertain. Open questions for specific people go in the issue tracker, not the repo.

Published docs (wiki pages and the like) follow the same rule: they read as the current best version. Keep to-dos in local notes.
