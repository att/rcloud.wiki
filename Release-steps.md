We use [git flow](https://nvie.com/posts/a-successful-git-branching-model/) in order to handle development branches and stable releases at the same time. You don't need to install [git-flow (AVH Edition)](https://github.com/petervanderdoes/gitflow-avh) to follow this model, but the extension is useful.

1. Update `NEWS.md`
1. Check if `scripts/bootstrapR.sh` works, also with `--mk-dist`
2. `git flow release start N.N`  (or `git flow hotfix start N.N`). We typically use `N.N` for major releases and `N.N.N` for patches
3. Update `VERSION` in the release branch to the current release version
3. Update `Version` in `rcloud.support/DESCRIPTION` - this takes the form `N.N-N`
3. Update `VERSION` in the develop branch to the next release version +'-devel'
4. Fix, fix...
4. **Check in artifacts!**
5. `git flow release finish N.N`  (or `git flow hotfix finish N.N`)
6. `git push` from `master` and `develop`
7. `git push --tags`

Notes: 

- We shouldn't maintain different versions of different files in different branches (except for `VERSION` itself).  So, in particular, `NEWS.md` should just mention what version each feature/fix is targeted for, not what branch it was committed to.
- Everything that gets committed to the release branch will get merged both to `master` and `develop`. In principle, `master` should always cleanly merge to `develop` (except for `VERSION`).