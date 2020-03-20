Once the time has come to cut a new release, follow these steps:

1. Make sure there are no regressions (easy for me to say, what with there not being any proper tests)
    * Whatever tests exist __*must*__ be passing
    * Pylint warnings __*may*__ be ignored if they only pertain to code style
    * Distribution package builds __*must not*__ be failing
2. Write release notes in `CHANGELOG.md`
3. Run `tito tag --use-version=x.y.z`, where
    * `x = x + 1; y = 0; z = 0` for __major__ releases (significant changes/new features, backwards compatibility is essentially broken)
    * `y = y + 1; z = 0` for __minor__ releases (backwards-compatible changes/features)
    * `z = z + 1` for __bug-fix__ releases (no changes besides bug fixes)
4. Run `git push <remote>` and `git push <remote> <new-version>`
5. Publish a new release for the tag at https://github.com/abrt/faf/releases/new - this will trigger some automated jobs to:
    1. generate an SRPM and build it into the @abrt/faf-el8 Copr project;
    2. build a container image and push it to Quay
6. Write a short overview in https://github.com/abrt/abrt.github.io/