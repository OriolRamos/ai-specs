## 1. Baseline
- [x] 1.1 Run the repo's gate on `develop` and note the result in the job LOG — risk: low — test first: n/a — proof: `python3 -m unittest discover -s tests` exits 0

## 2. Icon
- [x] 2.1 Copy hai-web `assets/module-icons/specs.svg` at `cc3f0be` to `assets/icon.svg`, byte for byte (`git -C <hai-web> show cc3f0be:assets/module-icons/specs.svg > assets/icon.svg`) — risk: low — test first: the proof command fails before the copy (`assets/icon.svg` missing) — proof: `git -C <hai-web> show cc3f0be:assets/module-icons/specs.svg | cmp - assets/icon.svg` exits 0 and `git ls-files assets/icon.svg` prints the path

## 3. Close
- [ ] 3.1 Run the repo's gate again, then `openspec archive module-icon --yes` on this branch before the PR into `develop` — risk: low — test first: n/a — proof: `python3 -m unittest discover -s tests` exits 0 and `npx -y @fission-ai/openspec@1.13.1 validate --all --strict` exits 0
