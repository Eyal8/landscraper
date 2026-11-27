# Landscraper — handoff notes for an AI coding agent

## Current owner decision — November 28, 2026: wait for Apple; manifest fix due next update

**OPEN — carry the prepared iOS privacy manifest fix into the next authorized update. Do not close this task solely because Apple approves the current build.**

The owner chose to leave the current Landscraper iOS 1.0 (201) submission in review, without withdrawal or replacement solely for this finding. Last verified on November 27: Waiting for Review, manual release selected. Store status was not rechecked for this documentation update.

- **If Apple approves:** the owner's stated plan is to proceed with the approved version and include the prepared manifest correction in the next iOS update. The known omission remains open until a corrected package is distributed. This records a deliberate deferral; it does not establish an Apple exception or certify the submitted package compliant. Review approval does not add a manifest to build 201, and faster review of a later update is not guaranteed.
- **If Apple rejects because of the missing declaration:** use the prepared correction for a replacement build and resubmission after the required owner authorization. Read any actual rejection before deciding its scope; do not assume an unrelated rejection requires rebuilding.
- **Current execution scope:** documentation/source backup only. Do not build, upload, submit, distribute, withdraw/replace the review, change store settings or automatically release the app under this note. Those actions retain their existing owner approval gates. Preserve Analytics capability, consent choices, country availability and unrelated work.

### Prepared correction and next-update checklist

The retained, hash-verified submitted IPA 1.0 (201) lacks an app-owned `PrivacyInfo.xcprivacy`, despite `GamesPlugin.swift` reading the app's `UMP_consentModeValues` through `UserDefaults.standard`. Existing SDK manifests do not replace this app-owned declaration.

The reviewed source correction is already available in commit [`8344f86807cf7334776dc1f7fe3e18a1e979789e`](https://github.com/Eyal8/landscraper/commit/8344f86807cf7334776dc1f7fe3e18a1e979789e), retained on [`codex/privacy-audit-backup-20261127`](https://github.com/Eyal8/landscraper/tree/codex/privacy-audit-backup-20261127):

- `ios/App/App/PrivacyInfo.xcprivacy`: `NSPrivacyAccessedAPICategoryUserDefaults` / approved reason `CA92.1`, for this app's own preferences.
- `ios/App/App.xcodeproj/project.pbxproj`: the manifest file reference, App group entry, build-file reference and App target Resources membership (four insertions). Preserve unrelated Xcode edits; the backup commit deliberately excludes them.

Source plist/resource wiring checks passed previously; build 201 was not rebuilt or changed.

- [ ] Include this exact reviewed correction in the next owner-authorized iOS update/replacement source checkpoint; do not lose it when reconciling the working tree.
- [ ] Before that submission, verify the app-owned declaration and App target Resources membership, then verify `PrivacyInfo.xcprivacy` is actually present at the app-bundle root in the exact signed archive/exported IPA, with the expected UserDefaults/CA92.1 entry. Record actual version/build, source provenance and package hash in the existing release record. A source-only check is not a package pass.
- [ ] Keep this finding OPEN through approval/release of the existing 201; close it only after the corrected package is verified and distributed. Record the corrected version/build here.

This decision supersedes earlier recommendations to replace 201 immediately solely for this manifest omission. Other historical notes and unrelated release gates below remain as previously recorded.

Landscraper: Draw & Conquer, by BENO74 Studios. Repo Eyal8/landscraper, bundle id `com.beno74.landscraper`. A 3D Xonix-style game for iOS and Android built with Capacitor 8, Three.js r128 and AdMob. The owner is Eyal. Keep replies short. Use no emoji in the app.

## Where the code lives
- **The whole game** is in one file: `src/game.html` (HTML, CSS and JS, Three.js r128). Edit only this file for gameplay and UI.
- **Build:** `npm run build` (scripts/build-web.js) turns it into `www/index.html`. Never edit `www/` by hand.
- **Native code:**
  - iOS: `ios/App/App/GamesPlugin.swift` (Game Center, screenshot hook, edge gestures).
  - Android: `android/app/src/main/java/.../MainActivity.java` (gesture exclusion, screenshot callback).
- **Store assets:** design scripts are in `design/*.py`, outputs in `store/`.
- **Privacy pages:** in the separate repo Eyal8/beno-studio-site. Ask Eyal before merging to its `main`, because that deploys the live site.

## Main concepts in game.html
- **Data tables:**
  - `WORLDS`: Meadow, Dunes, Glacier, Reef, Volcano, 20 levels each. Level 20 of each world is the boss.
  - `lineups`: one letter per monster, `B` = boss.
  - `BOARDS`, `BOSS_BOARD`, `BOOSTERS` (pool and intro level per world), `POWERS` (booster label, colour, duration), `MONSTER_INFO`.
- **Modes:** campaign, daily (`DAILY_START`, streaks), rush.
- **Lives:** carry over in the campaign (3 to 5). A 3-star clear gives +1 life. Running out of lives resets to 3.
- **Ads:** `window.Ads.showRewarded(tag)`. The `adTag()` label is the "▶ AD" badge.
- **Dev mode:** must never ship in production builds. The build strips it when `ADS_TEST=false`.
- **Test hooks:** `window.__game`, including `startLevel(i)` (0-based), `skipIntro`, `freeze`, `clearMonsters`, `addMonster(kind,x,y,vx,vy)`, `power(kind,x,y)`, `trail(cells, close)`, `sim(sec)`, `steer`, `hold`, `setLives`, `setClock`, `snap()`, `powers`, `rings`, `monsters`, `fuse`, `state`, `lives`.

## How to test
Use headless Playwright with Chromium (`--use-gl=swiftshader`) at a 390×844 viewport:
1. Load `file://…/www/index.html` and wait for `window.__game`.
2. Call `startLevel(n)`, then `skipIntro()`, then wait until `!__game.snap().entering`.
3. Script the scenario you need.
4. Screenshot and look at the image, and check that there are no `pageerror` events.

Before building, check the JS syntax:

```
node -e "const s=require('fs').readFileSync('src/game.html','utf8');for(const x of s.matchAll(/<script>([\s\S]*?)<\/script>/g)){try{new Function(x[1])}catch(e){console.log(e.message)}}"
```

## Ship a change (end to end)
1. Edit `src/game.html`, run `npm run build`, run the syntax check, then test headless.
2. Commit to `main`, ending the message with the attribution lines, then run `git push origin HEAD:main`.
3. Start the test builds. These are the tester builds, which use test ads:
   ```
   gh api -X POST repos/Eyal8/landscraper/actions/workflows/android-release.yml/dispatches -f ref=main -F 'inputs[real_ads]=false'
   gh api -X POST repos/Eyal8/landscraper/actions/workflows/ios-testflight.yml/dispatches -f ref=main -F 'inputs[real_ads]=false'
   ```
   - Android `versionCode` = the run number. The AAB is attached to the Actions run as an artifact.
   - iOS uploads to TestFlight.
4. **The store submission build** uses `inputs[real_ads]=true`. Only run it when Eyal says to.

## State as of 2026-11-07
Recent work:
- Boss rounds: eaten obstacles grow back each round.
- Giant Starfish drops 3 babies per trap.
- Boss levels have no small copies of the boss, more boosters (every 9 s), and one shark at most. Glacier's boss board has 5 islands.
- Life boosters: rarer, none at 4+ lives, and about 1 in 3 when nearly out.
- Iron Line replaced Lure.
- The booster HUD shows icon chips with a draining ring.
- The trap hint is a gold glow.
- Whirlpool: visible pull zone and a stronger pull.
- Boosters: vivid colours, they rise from the water, and they fade after 25 s.
- When the Continue offer expires, the card shrinks from the bottom and its top stays fixed.

Still to do:
- Run a bot on all boss levels to check they can be passed.
- Regenerate the store screenshots and IAP review shots, because the UI changed. The review notes should say "cart icon".
- Store listing texts, App Privacy and Data safety.
- App Store Connect submission. The build must use `real_ads=true`.
- Open idea: free 360° movement instead of 4 directions. Not recommended (see the chat).


## Privacy source backup — November 27, 2026

Branch `codex/privacy-audit-backup-20261127` preserves only the reviewed iOS app-owned PrivacyInfo.xcprivacy (UserDefaults / CA92.1), its App target resource wiring, and this handoff. Unrelated local native/signing/documentation edits are excluded. Static plist/target checks passed; exact-package verification awaits a separately approved future build. The submitted build201 is unchanged. Owner direction: retain the current Apple review; no build, upload, withdrawal, resubmission, release, consent change or country change is authorized by this backup. The commit carries [skip ci] to prevent push-triggered builds.
