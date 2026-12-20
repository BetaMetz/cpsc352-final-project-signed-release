# CPSC 352 Final Project: Signed Software Releases

A secure GitHub release workflow. A developer signs a release tag with GPG, and GitHub Actions verifies the tag, builds the program, creates a signed SHA-256 checksum file, and publishes the release. Users can then verify that a download is authentic and has not been modified.

**Course:** CPSC 352 Cryptography, Fall 2026, California State University, Fullerton
**Instructor:** Kenytt Avery

## Team Members and Contributions

| Member | Contributions |
|---|---|
| **Adam Do** | Set up the repository and signing key, pushed the signed v1.0.0 tag, wrote a report section 1-4 |
| **Rene Acosta** | TODO |
| **Nyan Lin Htet** | Created the slides and video presentation explaining the GitHub Actions release workflow. Reran the GPG and SHA-256 checks for `v1.0.0` and demonstrated that adding one byte to `hello` caused checksum verification to fail. |
| **Kosoknarith Mey** | Wrote the release workflow, ran all workflow and verification tests, wrote report sections 3–6 |

## Repository Contents

| File | Purpose |
|---|---|
| `hello.cpp` | Simple C++ program that is built and released |
| `release-public-key.asc` | Public key used to verify release tags and release signatures |
| `.github/workflows/release.yml` | GitHub Actions workflow that verifies, builds, signs, and publishes releases |
| `.gitignore` | Keeps build outputs and temporary files out of the repository |

## Trusted Signing Key

```
Adam Do <tomappleseed1@gmail.com>
Fingerprint: A052 849A 4EAE DDE5 E026  000D 2B9A 34F0 D55C 9B2A
```

Always confirm this fingerprint before trusting a release.

## How the Workflow Works

The workflow runs when a tag starting with `v` (for example `v1.0.0`) is pushed:

1. **Verify tag signature:** checks the tag with `git verify-tag`, then confirms the signer's fingerprint matches the trusted fingerprint above. If either check fails, the workflow stops.
2. **Build:** compiles `hello.cpp` with `g++` on Ubuntu.
3. **Create SHA256SUMS:** computes the SHA-256 checksum of the executable.
4. **Sign SHA256SUMS:** creates an ASCII-armored detached signature, `SHA256SUMS.asc`.
5. **Publish:** creates a GitHub Release with `hello`, `SHA256SUMS`, and `SHA256SUMS.asc`.

The private signing key and its passphrase are stored as GitHub Secrets (`GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`). They are never committed to the repository.

## How to Verify a Release (Users)

Requires `gpg` and `sha256sum` (Linux, macOS, or Git Bash on Windows).

1. Download `hello`, `SHA256SUMS`, and `SHA256SUMS.asc` from the [Releases page](../../releases), plus `release-public-key.asc` from this repository, into an empty folder.

2. Import the public key and check its fingerprint:
   ```bash
   gpg --import release-public-key.asc
   gpg --fingerprint A052849A4EAEDDE5E026000D2B9A34F0D55C9B2A
   ```
   The fingerprint must match the one listed above.

3. Verify the signature on the checksum file:
   ```bash
   gpg --verify SHA256SUMS.asc SHA256SUMS
   ```
   Expected: `Good signature from "Adam Do"`. A warning that the key is "not certified with a trusted signature" is normal; the fingerprint check in step 2 is what confirms the key.

4. Verify the executable:
   ```bash
   sha256sum -c SHA256SUMS
   ```
   Expected: `hello: OK`

5. Run the program (Linux):
   ```bash
   chmod +x hello
   ./hello
   ```

If step 3 shows `BAD signature` or step 4 shows `FAILED`, do not use the file. It has been modified.

## How to Create a New Release (Developers)

Only the holder of the trusted signing key can create a release.

1. Make sure your Git uses GPG for signing. On Windows with Gpg4win, if signing fails:
   ```bash
   git config --global gpg.program "C:/Program Files (x86)/GnuPG/bin/gpg.exe"
   ```

2. Commit and push your changes to `main`:
   ```bash
   git pull
   git add .
   git commit -m "Describe your change"
   git push
   ```

3. Create a signed tag with a new version number, check it, and push it:
   ```bash
   git tag -s v1.0.1 -m "Release version 1.0.1"
   git tag -v v1.0.1
   git push origin v1.0.1
   ```
   `git tag -v` must show `Good signature` before you push.

4. Open the **Actions** tab and confirm the **Signed Release** run passes, then check the **Releases** page for the three files.

**If the workflow fails:** read the failed step's log, fix the problem, then delete the tag before trying again:
```bash
git push --delete origin v1.0.1
git tag -d v1.0.1
```

## Test Results

| Test | Tag / Action | Result |
|---|---|---|
| Valid signed release | `v1.0.0` | Built, signed, and published |
| Unsigned tag | `v1.0.1-unsigned` | Rejected: no signature |
| Tag signed by unknown key | `v1.0.2-wrongkey` | Rejected: key not trusted |
| Attacker adds own key to repo | `v1.0.3-keyswap` | Rejected: fingerprint mismatch |
| User verifies download | `gpg --verify`, `sha256sum -c` | Good signature, `hello: OK` |
| Modified executable | `sha256sum -c` | `hello: FAILED` |
| Modified SHA256SUMS | `gpg --verify` | `BAD signature` |

The test tags are kept in the repository as evidence. They did not produce releases.