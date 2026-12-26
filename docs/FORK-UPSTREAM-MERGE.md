# Fork merge from upstream

This fork tracks `upstream` (`AKolenda/openxplorer`) and keeps a small set of
fork-only changes on `origin` (`Apollo1298/openxplorer`). When upstream moves,
the job is: take the new upstream base, reapply the fork changes, and stop.
Do not turn that into a CI project.

Read this before any merge, rebase, or "update to latest upstream" request.

## Fork changes to keep

Keep these unless upstream now provides the same behaviour:

- Google Drive writes, behind the existing opt-in setting. Upstream Drive stays
  read-only.
- Mint-Y folder art and launcher icon.
- Fork CI: no website deploy.

List the current fork-only commits with:

```sh
git fetch upstream
git merge-base HEAD upstream/main
git log --oneline "$(git merge-base HEAD upstream/main)"..HEAD
```

Drop a fork change only after checking the new upstream tree and saying why it
is redundant.

## Procedure

1. Confirm the request. Default scope is merge plus the owner's usual live
   check. Do not add extra work.
2. Start from the fork's current `main` (or the branch the owner names). Create
   `merge-upstream-<version>`. Leave `main` alone until asked.
3. `git merge upstream/main`. Resolve conflicts by keeping both sides: upstream
   behaviour and the fork features. After resolving, `git add` every unmerged
   path. A merge with leftover `Unmerged paths` is not finished.
4. Read auto-merged fork files, especially Google Drive, Mint-Y icons, and
   `.github/workflows/checks.yml`. Auto-merge can drop a fork field or keep an
   upstream website job.
5. If user-visible strings changed, run `python3 native/tools/i18n.py extract`.
6. Stop and report. The owner checks the app live:

   ```sh
   cargo build --locked --manifest-path native/Cargo.toml
   ./native/target/debug/openxplorer-native
   ```

   That debug binary is the preview ID. It does not replace an installed
   `openxplorer` package. Compile only if there is no current binary for this
   merge.
7. Build the stable Debian package only when asked:

   ```sh
   python3 native/tools/build_deb.py --app-id io.winspace.Development
   ```

   The file is `dist/native/openxplorer_<version>_all.deb`. Do not install it
   unless asked.
8. Commit, push, or merge into `main` only when asked.

## Do not do these unless asked

- Do not run `python3 native/tools/check.py`. That is the full isolated GTK
  suite. It is not how the owner checks a merge.
- Do not run `cargo test --workspace --all-targets --no-run` as a health check.
- Do not recompile after a successful compile of the same tree.
- Do not run `python3 native/parity/check.py` unless asked.
- Do not install `-dev` packages, build a private sysroot, rewrite
  `pkg-config` files, or switch Rust toolchains unless a compile the owner
  asked for has actually failed and they want that failure fixed.
- Do not merge into `main`, push, or `apt install` the new deb on your own.
- Do not launch GTK tests on the live desktop. The owner may run the app live.
  That is their check, not a test run.

## If a compile the owner asked for fails

Say the exact error. Ask before changing the machine. Prefer installing the
packages in `CONTRIBUTING.md` over a homemade sysroot.

Use the `rust-version` in `native/Cargo.toml`. A newer default `rustc` is not
by itself a reason to rebuild the toolchain.
