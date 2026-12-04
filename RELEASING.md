# Releasing

The integration is developed on GitLab and installed from its GitHub mirror, where HACS looks. A
release is a plain `x.y.z` tag that matches `custom_components/pecklist/manifest.json`.

## Once, before the first release

- [ ] The GitLab project is public and mirrors one way to `KillSwitchIO/pecklist-home-assistant`.
- [ ] On GitHub: a description, topics (`home-assistant`, `hacs`, `integration`, `pecklist`,
      `todo`), and issues turned on. HACS checks all three, and the README sends people to the
      GitHub issues.
- [ ] GitHub recognises the license as MIT (the repository page shows it).
- [ ] The **Validate** workflow on GitHub is green: hassfest and the HACS check, with nothing
      ignored.
- [ ] The integration has run on a real Home Assistant for a while, installed as a HACS custom
      repository.

## Every release

1. Decide the version: a new feature is a minor release, a fix a patch.
2. Check the PeckList server versions the README names still hold. The reminder event, assignee
   names and list order need a server with the people, order and notification additions to the
   task API.
3. If the card changed, check `custom_components/pecklist/www/pecklist-card.js` is what `card/`
   builds (`cd card && npm ci && npm run build`, then `git status` shows nothing new), and look at
   `npm run demo` in light and dark.
4. On a branch:
   - set `version` in `custom_components/pecklist/manifest.json`;
   - in `CHANGELOG.md`, move the notes under **Unreleased** to a heading for the version and date.
5. Run everything:

   ```bash
   ruff check . && ruff format --check . && python -m pytest
   docker run --rm -v "$PWD:/github/workspace" ghcr.io/home-assistant/hassfest
   (cd card && npm run lint && npm test)
   ```

   and the contract tests against a throwaway PeckList container (see the README).

6. Merge to `main`, wait for the GitLab pipeline, then tag the merge commit `x.y.z` (no `v`) and
   push the tag.
7. The tag mirrors to GitHub, where the **Release** workflow checks it against the manifest and
   publishes the GitHub release. HACS offers it within a few hours.
8. Install the release on a Home Assistant through HACS and check that the integration loads and
   the lists show.

## A patch while `main` holds unreleased features

When `main` has features that aren't ready to ship, release the fix from a branch instead:

1. Branch `release/x.y.x` from the last `x.y.z` tag (or reuse it), and put the fix there with the
   version and a `CHANGELOG.md` heading for it. Rebuild the card bundle on that branch if the card
   changed.
2. Push the branch and wait for its GitLab pipeline, then tag its tip `x.y.z` and push the tag.
   Only protected branches mirror to GitHub, but `*.*.*` tags are protected, so the tag does, and
   the Release workflow runs on it.
3. The **Validate** workflow runs on `main` only: start it by hand on the tag (**Run workflow**,
   or `gh workflow run validate.yml --ref x.y.z`) for the HACS and hassfest run on the release.
4. Land the same fix on `main` too, with the same `CHANGELOG.md` section as the release (between
   **Unreleased** and the release before it), so the next release from `main` doesn't list it
   again.

## If a release is bad

Publish a fixed patch release. Do not delete or move a tag: HACS users may already have it.
