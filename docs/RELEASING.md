# Releasing TrueHRV

Maintainer checklist for a public binary release. Binaries are attached to a tagged
GitHub Release — never committed to the repository.

## 1. Prepare

- [ ] Version chosen (`MAJOR.MINOR.PATCH`, pre-releases use `-beta.N` / `-rc.N`).
- [ ] `CHANGELOG.md` updated; the release notes are copied from it.
- [ ] Fresh build from the tagged source commit, not from a working tree.
- [ ] Build on a clean Windows 10/11 x64 machine or VM.

## 2. Artifacts

Use these exact names so the README and issue templates stay valid:

| File | Contents |
|---|---|
| `TrueHRV_<version>_x64-setup.exe` | NSIS installer |
| `TrueHRV_<version>_portable.zip` | Portable build, no installation |
| `SHA256SUMS.txt` | One `sha256  filename` line per artifact |

Generate checksums on the build machine:

```powershell
Get-FileHash -Algorithm SHA256 TrueHRV_*_x64-setup.exe, TrueHRV_*_portable.zip |
  ForEach-Object { "{0}  {1}" -f $_.Hash.ToLower(), (Split-Path $_.Path -Leaf) } |
  Set-Content -Encoding ascii SHA256SUMS.txt
```

## 3. Smoke test

- [ ] Installer runs on a clean VM; portable build starts without installation.
- [ ] App opens a real recording of each domain without errors.
- [ ] Analysis runs, results render, Excel export opens in Excel.
- [ ] The app runs with the network disabled.
- [ ] Uninstall removes the application (portable build leaves no registry entries).

## 4. Publish

```bash
gh release create v<version> \
  --repo BuTrue/TrueHRV-Releases \
  --title "TrueHRV <version>" \
  --notes-file release-notes.md \
  --draft \
  TrueHRV_<version>_x64-setup.exe \
  TrueHRV_<version>_portable.zip \
  SHA256SUMS.txt
```

Review the draft, then publish. Mark pre-releases with `--prerelease`.

## 5. After publishing

- [ ] Verify the release page renders: badges, download links, checksums.
- [ ] Announce in Discussions with a link to the release.
- [ ] Update the roadmap table in `README.md` / `README.zh-CN.md` if the release
      changes its status.

## Rules

- Do not upload research data, test recordings, model weights, or source archives.
- Do not attach debug symbols or symbol servers to the public release.
- Never delete or re-upload a published artifact; publish a new patch version
  instead. If an artifact is compromised, use GitHub's release deletion flow and
  notify users through a security advisory.
