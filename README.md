# istoreos-ax3000t — GitHub Auto-build (for Xiaomi Mi Router AX3000T, MT7981 AN8855)

This repository provides a GitHub Actions workflow to automatically build
iStoreOS / OpenWrt images for **Xiaomi Mi Router AX3000T (MT7981, AN8855)**.

## How to use

1. Push these files to your `main` branch (already done).
2. On GitHub, go to **Actions → Build iStoreOS for AX3000T (MT7981)**.
3. Click **Run workflow** (or just push to main) to start a build.
4. Wait for the workflow to finish (typically 40–120 minutes).
5. After success, download artifacts from the workflow run (artifact name: `istoreos-ax3000t-artifacts`).

## Notes & tips

- Build servers may time out; if a run fails due to timeouts, re-run the workflow.
- If you want to customize packages deeply, replace the placeholder file
  `config/ax3000t.config` with a real OpenWrt `.config` file (generated from
  menuconfig) before running.
- The workflow attempts to build using `make image PROFILE="xiaomi,mi-router-ax3000t-an8855"`.
  If that fails, it attempts a fallback `make`.

## Debugging

- Check the full logs in the Actions run (click the failed step → expand logs).
- Common fixes: increase timeout, reduce `-j` parallelism, provide a full `.config`.

## Local screenshot (for your reference)
The uploaded screenshot from your session is at:
`/mnt/data/760e8ef2-a2f7-47a0-8271-f6938495069d.png`
(If you need me to embed this screenshot into the repo, tell me and I will give you the exact file to upload.)
