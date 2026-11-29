# mhju0
GitHub profile repo: `README.md` is the public profile page (https://github.com/mhju0). No app code, no build.

Execution: CLOUD-OK
UI checks in the cloud: headless Playwright against a dev server inside the VM, or the PR preview URL; never the owner's Chrome.

## Layout
- `README.md` the profile (sections: Projects, Contact)
- `scripts/check.sh` the gate

## Commands
No run, build or test commands. Edit `README.md`, then verify.

## Verify
`scripts/check.sh` (full: structure, private-detail and banned-wording scan, every link answers below 400) and `scripts/check.sh --fast` (everything except the network link check); ends with `GATE: PASS`.

## Gotchas
- This repo is public: keep private details (sign-up email, phone numbers, resident-number shapes) and owner-banned wording out of `README.md`; check.sh enforces it.
- README must keep `# ` title and `## Projects` / `## Contact` sections.
- Project links must stay live; the full check hits the network.

## Docs
None. The profile README is the only content.
