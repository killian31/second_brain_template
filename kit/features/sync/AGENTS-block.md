### Git sync

This vault is a private git repository, synced automatically by **one owner per machine** (`00_Meta/scripts/sync.sh` on a timer, or the Obsidian Git plugin): commit, pull with rebase, push, every few minutes.

- Agents must not run git commands that change the repository. Write notes and let the sync owner commit them. Run git by hand only when the user asks for an immediate sync or a recovery.
- `INDEX.md` and `CATALOG.md` are generated and git-ignored: each machine rebuilds them. If they are missing (fresh clone), run `python3 00_Meta/scripts/build_index.py`.
- `build_index.py` prints a WARNING when local changes have not reached the remote for more than two days. The sync has probably stopped: tell the user.
- If the sync log reports an unresolved conflict, resolve it in the affected note keeping both sides, `git add` it, `git rebase --continue`. Never force-push, never discard the other machine's version.
