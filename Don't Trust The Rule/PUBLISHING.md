# Publishing the game privacy policy

The finalized file `dont-trust-the-rule.html` is intended for:

`/home/abishek/Privacy-Policies/Dont-Trust-The-Rule/privacy-policy.html`

The target repository is already cloned at `/home/abishek/Privacy-Policies`. Its existing Moon Camera privacy policy is a separate app policy. The game policy uses the public contact email from that existing policy: `abishekchaulagain888@gmail.com`.

The game policy describes current local records/settings, Facebook SDK integration, optional score sharing, the absence of active in-game ads, GitHub Pages hosting logs, and data-deletion instructions. All contact placeholders and the draft notice have been removed, and the HTML/internal links have been validated.

This agent session mounts the target repository read-only, so the attempted directory creation/copy failed before changing it. GitHub is also unreachable from the shell, and no GitHub plugin connection has been confirmed. No policy was added to that repository, committed, pushed, or deployed by the agent.

Run these commands in your own terminal to place and upload just the game policy:

```sh
cd /home/abishek/Privacy-Policies
mkdir -p Dont-Trust-The-Rule
cp /home/abishek/Dont-Trust-The-Rule/privacy-policy/dont-trust-the-rule.html Dont-Trust-The-Rule/privacy-policy.html
git add Dont-Trust-The-Rule/privacy-policy.html
git commit -m "Add Don't Trust The Rule privacy policy"
git push origin main
```

If GitHub Pages serves the repository root at the default project URL, the resulting addresses would be:

- Privacy policy: `https://abishek5225.github.io/Privacy-Policies/Dont-Trust-The-Rule/privacy-policy.html`
- Data deletion instructions: `https://abishek5225.github.io/Privacy-Policies/Dont-Trust-The-Rule/privacy-policy.html#data-deletion`

These addresses are not confirmed live. Verify the repository's Pages settings and deployed public URL before entering them in Meta's dashboard. Update the policy before enabling ads or other new data processing.
