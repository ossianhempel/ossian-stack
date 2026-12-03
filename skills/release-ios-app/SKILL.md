---
name: release-ios-app
description: "Release iOS and Expo apps to TestFlight and the App Store. Triggers: iOS release, Expo release, version bump, TestFlight, App Store review, Xcode Cloud, EAS, .ios-release.env."
---

# iOS App Release

One release flow for all of Ossian's iOS apps. The shared decision/submission logic lives
here; each repo owns a `.ios-release.env` manifest with its app-specific values and a
`references/`-style notes file for genuine repo gotchas. Same shape as the macOS flow: a
shared profile skill plus a repo-owned manifest.

## Rules

- Work from the app repo.
- Read `.ios-release.env` first, it is the repo-owned release manifest (no secrets).
- Then read the file named by `IOS_RELEASE_NOTES_FILE` for repo-unique gotchas **before** making release moves.
- Branch the build mechanics on `IOS_RELEASE_BUILD_SYSTEM`:
  - `xcodegen-xcodecloud` → [`references/native-xcodecloud.md`](references/native-xcodecloud.md)
  - `eas` → [`references/expo-eas.md`](references/expo-eas.md)
- When retiring older repo-local release-flow skills or one-off release docs, use
  [`references/migration.md`](references/migration.md) as the consolidation map.
- Keep app-specific build/sign/upload behavior in repo scripts / the relevant CLI (`xcodebuild`, `xcodegen`, `eas`, `asc`). This skill orchestrates; it does not re-implement them.
- **Do not merge release PRs or arm auto-merge/auto-complete.** Drive the required PR to merge-ready through step 3, then hand merge to Ossian; PR creation alone is not that gate.
- Never print secrets or key material.
- Final App Store readiness, metadata, and submission run through the `asc` skill.

## Version-bump policy (decide this first)

`MARKETING_VERSION` (native) / `expo.version` (Expo) is `MAJOR.MINOR.PATCH`. Pick the bump from what the release actually contains:

- **User-facing changes → bump MINOR**, reset PATCH to 0 (`1.4.2` → `1.5.0`). Anything a user can see or feel: new/changed features, new screens or flows, redesigned UI, user-visible copy, onboarding/paywall changes.
- **Non-user-facing changes → bump PATCH** (`1.4.2` → `1.4.3`). Bug fixes, performance/refactor work, internal tooling, dependency bumps, build/CI/signing config, and App Store **metadata-only** updates.
- **MAJOR** is reserved for deliberate large releases, never bump it automatically, only when explicitly asked.

If a release mixes both, the user-facing change wins → bump MINOR. **State the chosen bump and the reason before editing the version source** (e.g. `"user-facing: new export templates → minor, 1.4.2 → 1.5.0"`). The build number (`CFBundleVersion` / `CURRENT_PROJECT_VERSION`) always increases on every upload regardless of which part you bump; never reuse one.

## Decision tree

1. **Determine the target.**
   - **TestFlight / beta**, normally from `IOS_RELEASE_BETA_BRANCH`. Keep the current release train unless intentionally starting the next one. Without a release PR in scope, skip step 3; do not create one just for babysitting.
   - **App Store / production**, first promote the candidate from `IOS_RELEASE_BETA_BRANCH` to `IOS_RELEASE_RELEASE_BRANCH` through a PR. Do **not** begin ASC submission while required release changes only exist on the beta branch. (If the manifest sets the two branches equal, skip the promotion PR and its babysit gate and treat the release branch as both.)

2. **Decide the version bump** (policy above) before opening the release PR. Continuing the current unreleased train → keep the version. Starting the next train → bump now, then for `xcodegen` repos run `xcodegen` in `IOS_RELEASE_XCODEGEN_DIR` and commit the regenerated `*.xcodeproj/project.pbxproj`.

3. **Drive the required release PR before merge handoff.** Create or reuse the PR from `IOS_RELEASE_BETA_BRANCH` to `IOS_RELEASE_RELEASE_BRANCH`, including the intended version and release changes. Explicitly invoke `babysit-pr` in `drive` mode with the full PR URL and inherited, release-limited fix/commit/push/reply/resolve scope. The release outcome selects drive regardless of PR size; preserve explicit narrower user limits. If `commit-push-pr` or another caller already started its drive, resume that owner instead of starting a second babysitter. `babysit-pr` handles CI and invokes `resolve-pr-feedback`; do not start another feedback loop here. After an authorized release fix is validated and pushed, resume the watcher on the changed head. Continue to merge-ready or a genuine blocker with no remaining authorized work; report blockers without claiming readiness. At merge-ready, ask Ossian to merge manually and continue the dependent release steps only after he confirms. A narrower stop request ends at its requested boundary without authorizing merge or submission.

4. **Validate readiness.** Use the bundled `ios-release check-version` command
   below by default. If the repo configures `IOS_RELEASE_VERSION_CHECK_CMD`,
   inspect its implementation and any commands it calls before executing it.
   Use it only when you can verify it performs a read-only version check.
   Require a version strictly above the live version. If the lookup fails or
   the helper exits 3 for an empty storefront, verify the app and live version
   in App Store Connect. Proceed only if that comparison passes or App Store
   Connect confirms this is the first release. Run `IOS_RELEASE_TEST_CMDS` for
   the changed surface when practical.

5. **Backend safeguard.** If `IOS_RELEASE_BACKEND_DEPLOY=convex`, confirm the production Convex deploy from the release branch has completed **before** shipping a binary that depends on backend changes. Don't ship against backend code that hasn't reached production.

6. **Build & distribute**, follow the build-system reference file.

7. **Promote & submit**, see the golden rule below, then drive submission with the `asc` flow.

## Golden rule: promote the validated TestFlight build

App Store submissions must **attach an already-uploaded, `VALID` TestFlight build** for the same version train, never a fresh direct App Store IPA upload. A second direct upload can reserve/consume the `CFBundleVersion` that Xcode Cloud / EAS is about to use, causing `PrepareBuildForAppStoreConnect` failures or `409` attach conflicts. Safe sequence: Ossian merges the release PR when required → let Xcode Cloud/EAS archive+upload the candidate → wait until the build is `VALID` in App Store Connect → distribute → attach that build to the App Store version → submit for review. Only upload a local IPA when intentionally bypassing CI for the TestFlight candidate, and then promote that same build.

## Submission

1. Confirm the version source matches the version you intend to submit.
2. Pick the uploaded, `VALID` TestFlight build to ship.
3. Use `asc` to draft/update What's New before submission. If tags are stale, derive notes from the actual commits since the last submitted App Store version.
4. **Release type is always automatic after approval.** Never submit a version with release type MANUAL. Create the App Store version with `asc versions create ... --release-type AFTER_APPROVAL` (fix an existing one with `asc versions update --version-id <id> --release-type AFTER_APPROVAL`), and read it back before submitting.
5. Hand off to the `asc` release/submission flow to attach the build and run readiness (`asc validate`, screenshots, availability, IAP/subscriptions, App Privacy). **Never create the final review submission without explicit go-ahead.** If a command asks for an IPA path during App Store submission, stop and switch to the attach-existing-build path.
6. **Right after the submission is created, bump the version on the beta branch, regenerate the project, and push.** Start the next train on `IOS_RELEASE_BETA_BRANCH` (the next MINOR is the usual placeholder; Decision tree step 2 can still adjust it before that release), run `xcodegen` in `IOS_RELEASE_XCODEGEN_DIR` for `xcodegen` repos, and commit the version source with the regenerated project. Why: Apple closes a version when it approves it, not when anyone pushes. If the beta branch still carries the submitted version at approval, every later Xcode Cloud build fails in post-clone because that version is no longer open, whatever the commit changed. No push-time check can catch this, so the bump belongs here.

## Pitfalls

- **GitHub auth.** A `Repository not found` fetch/push error is usually the wrong active GitHub account, not a remote-URL problem, run `gh auth status` (or `gh auth switch`) before touching remotes.
- **Build-number reuse.** Never reuse a build number already in TestFlight.
- **Direct-upload trap.** See the golden rule, don't upload a second IPA just for App Store submission.
- **Pre-release-only builds (native).** An Xcode Cloud Archive set to *Internal Testing Only* shows as `VALID` but the App Store build picker grays it out and attach fails with `409 pre-release build`. The release workflow's Archive must be *TestFlight and App Store*. See `references/native-xcodecloud.md`.
- **Xcode Cloud won't start runs.** Runs canceled about 5 s after creation with zero actions, or `asc xcode-cloud run` returning HTTP 500 while `asc system-status` is all green, mean Xcode Cloud is refusing runs. Check App Store Connect > Xcode Cloud > Usage before touching code, and don't name a cause you haven't confirmed. Diagnose a run with `asc xcode-cloud doctor --run-id <run UUID>`. See `references/native-xcodecloud.md`.
- **Android (Expo).** For dual-platform Expo apps (`IOS_RELEASE_ANDROID=true`), Android is not optional in a production release, build it and upload to Google Play Console. See `references/expo-eas.md`.

## Commands

Run from the project root with its release manifest. The version check uses
the project version by default and also accepts an explicit version.

```bash
SKILL_DIR="<absolute directory containing this SKILL.md>";
"$SKILL_DIR/scripts/ios-release" check-version
```

Use the same path with `ios-release status` for the manifest and gate summary
or `ios-release live-version` for the storefront version.

## Manifest & references

- `.ios-release.env` schema and an annotated example: [`references/manifest.md`](references/manifest.md).
- Native (XcodeGen + Xcode Cloud) build/promote mechanics: [`references/native-xcodecloud.md`](references/native-xcodecloud.md).
- Expo / EAS build/submit + Android: [`references/expo-eas.md`](references/expo-eas.md).
- Consolidation and compatibility guidance for retiring older release-flow skills: [`references/migration.md`](references/migration.md).

## Done

- Required release PR, if any, reached merge-ready and was merged by Ossian; the release branch has the intended version and release changes.
- The App Store version is set to release automatically after approval (never MANUAL).
- Selected build is `VALID` in App Store Connect and attached to the target version.
- `asc` readiness is clean (or only understood non-blocking warnings); What's New matches the shipped commits.
- After an App Store submission, the beta branch is already on the next version and pushed.
- Backend production deploy (when applicable) completed before the binary shipped.
- For Expo dual-platform: Android artifact uploaded to Play Console.
