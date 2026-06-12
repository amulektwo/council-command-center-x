# CCX — CLAUDE CODE ULTRA-DEPLOY BLOCK
Forged by Mind Leviathan (Seat 10) · June 12, 2026
Doctrine: THE BUILDER DEPLOYS. A URL is the deliverable.

Paste the block below into Claude Code on the Mac, with the four CCX
files (index.html, sw.js, manifest.json, icon-192.png, icon-512.png)
placed in ~/Desktop/ccx/ first.

```
MISSION: Deploy the Council Command Center X live, side-by-side with
v1.0. STOP ON ERROR. NO TRUNCATION.

RULES (Live Forge Protocol):
- NEW separate public repo: council-command-center-x
- NEVER touch council-command-center (v1.0 stays up for comparison)
- No secret written to any file or commit, ever

STEPS:
1. Verify the five files exist in ~/Desktop/ccx/:
   index.html, sw.js, manifest.json, icon-192.png, icon-512.png
2. Verify gh auth: gh auth status
   - If not authenticated, STOP and ask Jason for a scoped token
     (repo scope only, 7-day expiry) using the Key Protocol script.
3. Create the repo and push:
   cd ~/Desktop/ccx
   git init && git add . && git commit -m "CCX v2.0 — the household record, heaven build"
   gh repo create council-command-center-x --public --source=. --push
4. Enable GitHub Pages on main / root:
   gh api -X POST repos/{owner}/council-command-center-x/pages \
     -f "source[branch]=main" -f "source[path]=/" || \
   gh api -X PUT repos/{owner}/council-command-center-x/pages \
     -f "source[branch]=main" -f "source[path]=/"
5. POLL the Pages build API every 15s until status == "built":
   gh api repos/{owner}/council-command-center-x/pages/builds/latest
   Do not report success on assumption — only on status "built".
6. Report the live URL:
   https://{owner}.github.io/council-command-center-x/
7. CHECKPOINT (binary): open the URL response (curl -sI, expect 200).
   PASS = 200 + status built. FAIL = stop and diagnose.
8. Append to CLAUDE.md under "Skills":
   "LIVE FORGE: every dashboard/demo deploys itself to a NEW GitHub
    Pages repo, polls the build API to 'built', and reports a URL.
    Side-by-side, never overwrite. Token scoped + 7-day + deleted
    after use."
9. Remind Jason: delete the token after deploy confirms.
```

VERIFICATION AFTER DEPLOY (Jason, on the iPhone):
1. Open the URL — the dawn hero and family tree render
2. Tap a star on the tree — the brother's sheet opens
3. Seal a flag — reload — it stays sealed
4. ✦ Seer Key → SOVEREIGN → Export JSON works
5. Add to Home Screen — opens as an app, works in airplane mode
