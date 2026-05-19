# Sub Ledger — public privacy policy (GitHub Pages)

This folder is published to a **separate public** GitHub repo so Play Console gets a free HTTPS privacy URL while the app repo stays private.

**Do not put app code or secrets here.**

## Publish / update

From the main repo root:

```powershell
.\scripts\publish-privacy-repo.ps1
```

Default public repo: `sub-ledger-privacy`

## Play Console URL

After Pages is enabled (script tries automatically):

```
https://conradshad.github.io/sub-ledger-privacy/
```

or

```
https://conradshad.github.io/sub-ledger-privacy/privacy-policy.html
```

## Edit the policy

Change `docs/privacy-policy.html` in the main repo, then run the publish script (it copies into this folder and pushes).
