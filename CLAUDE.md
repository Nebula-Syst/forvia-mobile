# Working on forvia-mobile

## How every change ships

Every feature or fix, however small, goes issue → branch → PR → milestone → release. Only
Dependabot's own PRs skip it. Issues and PRs are written in Spanish (the team's language); code,
comments and commit messages in English.

1. **Issue first.** Search before creating (`gh issue list -R Nebula-Syst/forvia-mobile -s all --search "<words>"`).
   If there is none:
   ```bash
   gh issue create -R Nebula-Syst/forvia-mobile --title "Añadir …" --assignee @me \
     --label <enhancement|bug|documentation> --milestone vX.Y.Z \
     --body "<problem · proposed approach · done when …>"
   ```
   A change that spans repos (Forvia / forvia-core / forvia-landing / forvia-mobile) gets one issue per repo,
   each linking the others.
2. **Milestone = the next version.** Each repo keeps one open milestone, named after the release
   it becomes (`vX.Y.Z`, like the closed ones). List it with
   `gh api repos/Nebula-Syst/forvia-mobile/milestones -q '.[].title'`; if there is none, create it from
   the last release (`gh release list -R Nebula-Syst/forvia-mobile -L 1`): patch or
   minor by the rule in "Versions" below —
   `gh api repos/Nebula-Syst/forvia-mobile/milestones -f title=vX.Y.Z`. A feature landing in a patch
   milestone renames it: `gh api -X PATCH repos/Nebula-Syst/forvia-mobile/milestones/<n> -f title=vX.Y+1.0`.
3. **Branch from the issue**, never commit to `main`:
   `gh issue develop <n> -R Nebula-Syst/forvia-mobile --name "<n>-<short-slug>" --base main`, then fetch
   and check it out. The `<n>-<slug>` name matches the existing branches and links the branch to
   the issue.
4. **Commits**: small, with a Conventional Commits prefix — `feat:`, `fix:`, `docs:`, `test:`,
   `ci:`, `chore:`.
5. **Test before opening the PR:** build it and open it on a device or emulator:
   ```bash
   npm install && npx cap sync android && npx cap open android
   ```
6. **Pull request** into `main`, with the issue's milestone and label:
   ```bash
   gh pr create -R Nebula-Syst/forvia-mobile --base main --title "feat: …" --assignee @me \
     --milestone vX.Y.Z --label <same as the issue> \
     --body "Closes #<n> · what changed and why · how it was tested"
   ```
   `Closes #<n>` is required so merging closes the issue. There is no CI on PRs here: the
   APK is only built once merged. Don't merge it
   yourself unless asked — a teammate reviews and merges.
7. **Release = raise the version.** Only when asked, and only once every other issue in the milestone
   is closed. In a PR of its own:
   ```bash
   npm version X.Y.Z --no-git-tag-version
   ```
   Merging it publishes the release; then close the milestone.

## Versions

- **Patch**: fixes, dependencies, Docker, CI, tests, docs and internal changes.
- **Minor**: something new that a user can see or use.
- **Major**: incompatible changes. One exception: the complete product will be **v2.0.0** in all four
  repos (Forvia, forvia-core, forvia-landing, forvia-mobile); after that each goes at its own pace.
- Published releases and tags are never renumbered or deleted.

## How it is published

Every push to `main` runs `.github/workflows/build-apk.yml`. It builds the APK with `versionName` from
`package.json`, and publishes a GitHub release only if that version has none yet. Forvia's "Mobile
app" screen offers the latest release to everyone, so a published one reaches users at once.
`versionCode` is the workflow's run number: it must keep growing, so don't rename that file.
