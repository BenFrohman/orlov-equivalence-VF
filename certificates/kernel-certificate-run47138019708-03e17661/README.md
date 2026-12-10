# Official CI kernel certificate: run 47138019708 on commit 03e17661

`kernel-certificate-run47138019708.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15738234339) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/orlov-equivalence-VF/actions/runs/47138019708 (conclusion: success)
- Commit: 03e17661c70b91e92a904ac821525b62996fce0b (main, "Merge pull request #5 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 09:23 CT (15:23 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 2484e80a1c5f3c08c8eafb51455fa7baa2ec4ca12ee392a9d2cf7458a17c849c

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 03e17661 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.34.0`
- build.log: `Build completed successfully (3 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 12 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43954489489) are unchanged and kept as history.
