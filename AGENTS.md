# AGENTS.md: the carbon-runtime repository

## What this repository is

1. This is the older Carbon runtime, in TypeScript: the process a systemd unit starts on a server, the store library, the channel adapters and the reply tool that run a client agent. `README.md` describes it in full.
2. It belongs to the older Carbon. Its private half is the top level of the private `carbon` repository, which installs it and holds the authority for the files copied here.
3. The new Carbon is the Rust runner in `runner/` of the private `carbon` repository, which starts the Pi harness. A client build that needs an agent stands on the new Carbon and not on this runtime. That is the stack owner's decision, recorded in `strategy/stack-direction.md` in the private `stack` repository, section "Order across the layers". No new client build starts here.
4. No file in this repository says it is retired. Its last release is 0.9.11. Two current uses were found when this file was written: an internal WhatsApp tool runs `bin/carbon-whatsapp` from a checkout pinned to a commit of this repository, and the check in the private `carbon` repository checks out a pinned commit of this repository. Whether any client server still runs this runtime was not checked.
5. This repository is public. Its check refuses any client, company, internal, machine or person name in the tree (`tools/scan-identifiers.ts`). Write "a client", never a name, and run that scan before you push.

## Where Carbon stops

Where Carbon stops and the other layers of the stack start is set in `strategy/stack-direction.md` in the private `stack` repository: the layer "Carbon" under "The five layers", and "Gluon and Carbon" under "Where one layer stops and the next starts". Read it there; do not copy it here.

## Who owns it

1. The lead is the Carbon lead, cell `edna-pa-lead-pa-671-carbon`.
2. The issue is PA-671, "Carbon rewritten in Rust".

## Building and checking

1. `npm ci --ignore-scripts` installs the pinned dependencies.
2. `npm run typecheck` typechecks. Run when this file was written: it passed.
3. `node tools/shape-check.ts .` checks the shape rules, and `node tools/scan-identifiers.ts .` checks for names. Both run when this file was written: both passed.
4. `npm run check` runs the fixture adapter's conformance check; `README.md`, "Running the check", lists the check for each adapter. The fixture check was run when this file was written: it passed.
5. `npm test` runs the tests. Some need PostgreSQL 17.11. Not run when this file was written.
6. `npm run release` builds the release tarball and its checksum. It publishes nothing. Not run when this file was written.

## What a change waits on

1. One check, `check`, which main requires. It is `.github/workflows/check.yml`. It runs on a GitHub-hosted machine, and it was switched off in GitHub when this line was written (26 December 2026), so no pull request could merge into main. The repository's Actions page shows whether it is still off. Do not remove the requirement or merge around it.
2. The check in the private `carbon` repository runs this repository's whole test suite at one pinned commit. A fix that check needs reaches it without main: branch from the pinned commit, commit only the fix, and move the pin there. Never delete a branch whose commit is pinned. The pin is the `ref` in that repository's `.github/workflows/check.yml`, and since 23 December 2026 its commit is held only by the branch `pa-671/carbon-pin`.
3. Files copied from the private `carbon` repository are compared byte for byte only in that repository's check. Change them there first.
4. Merge through the merge command your own instructions name, not raw `gh pr merge`.
