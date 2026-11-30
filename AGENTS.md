# Project deployment constraints

## Cloudflare production scope

- The production domain is `theoceventsmarket.com`.
- Production Cloudflare resources for this project belong to
  `Ivoneatelegantlashes@gmail.com's Account` (`23f44eec8348248aa186c7511ed36e07`).
- The production DNS zone is `theoceventsmarket.com`
  (`f28b9d284b4012231a96bf4a2b8f20c7`).
- Do not create or deploy this project's Worker, routes, custom domains, or DNS records in the
  `Dylan` Cloudflare account.
- Before every Cloudflare mutation, verify that the active credential can access the account and
  zone IDs above and explicitly set `CLOUDFLARE_ACCOUNT_ID=23f44eec8348248aa186c7511ed36e07`.
- Scope deployment credentials to this account and zone. Never commit Cloudflare tokens or place
  them in tracked environment files.

## Production deployment method

- The required production deployment path is Cloudflare Workers Builds connected directly to
  `Skarath13/the-oc-events-market` on GitHub.
- The production branch is `main`. A push or merge to `main` must run
  `pnpm run build:cloudflare` and deploy the existing `the-oc-events-market` Worker with
  `npx wrangler deploy`.
- Non-production branches should build preview versions with
  `npx wrangler versions upload`; they must not replace the active production deployment.
- Do not use GitHub Pages or a separate GitHub Actions deployment workflow as the production
  release path.
- Treat local `wrangler deploy` as an explicitly authorized emergency or recovery fallback, not the
  normal release method.

## Cleanup when a task ends

Every task cleans up after itself before its final report. No branch, worktree or background job it started may outlive it.

1. Stop the dev servers, tmux sessions and background jobs the task started.
2. When you can, land the branch's own commits on `origin/main` (rebase and push, or merge) so `git branch -d` can see the merge. A squash, cherry-pick or combined release commit makes the branch look unmerged.
3. Remove the task's worktree, including T3 worktrees under `~/.t3/worktrees/<repo>/`: delete copied `.env*` files, then run `git worktree remove <path>` and `git worktree prune`.
4. Delete the branch with `git branch -d <branch>`, and its remote copy with `git push origin --delete <branch>` if one exists. This includes `t3/*` and `wip/*` branches. Never use `-D`. If the work landed by squash or cherry-pick, confirm its changes are on `origin/main`, then list the branch and its SHA in the final report so the owner can delete it.
5. Confirm that `git worktree list`, `git branch --list <branch>` and `git ls-remote --heads origin <branch>` no longer show it, and say so in the report.

Leave another session's dirty or unmerged work alone and ask the owner about it.
