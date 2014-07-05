Because I always forget something...

1. Update `NEWS.md`
2. `git flow release start N.N`
3. Update `VERSION` in the release branch
3. Update `VERSION` in the develop branch
4. Fix, fix...
5. `git flow release finish N.N`
6. `git push` from `master` and `develop`
7. `git push --tags`

Note: we shouldn't maintain different versions of different files in different branches (except for `VERSION` itself).  So, in particular, `NEWS.md` should just mention what version each feature/fix is targeted for, not what branch it was committed to.
