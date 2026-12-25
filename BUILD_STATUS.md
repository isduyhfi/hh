# Build Status (honest status)

| Item | Status |
|---|---|
| XcodeGen project specification | Added; YAML syntax and source-directory paths statically checked (`project.yml`) |
| Main iOS app target | Defined |
| ReplayKit Broadcast Upload Extension target | Defined and embedded |
| Shared App Group entitlements | Added with example identifiers |
| Codemagic simulator workflow | Added |
| Codemagic signed development IPA workflow | Added; requires Apple signing credentials |
| Manual tile entry and laizi selection | Added |
| Standard wildcard hand checker | Present |
| Basic 13-tile wait / 14-tile discard-then-wait analysis | Added |
| Core logic typecheck / smoke test in this environment | Passed |
| Repository preflight script | Passed (`scripts/validate_project.py`) |
| YAML syntax check for project.yml and codemagic.yaml | Passed |
| Full XcodeGen generation on macOS | Not run here; requires Codemagic/macOS XcodeGen |
| Xcode / iOS Simulator build | Not run here |
| Real iPhone ReplayKit integration test | Not run here |
| Trained target-game tile recognition model | Not included |
| Full local Youjin rule/scoring engine | Not included |
| Signed IPA | Not produced |

The build package must not be described as an already installable application until the signed Codemagic workflow succeeds and produces an `.ipa` artifact.
