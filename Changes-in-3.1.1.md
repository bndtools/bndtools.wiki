# Bndtools 3.1.1

A minor release to fix 2 annoying issues in Bndtools. Bnd is unchanged and still at the 3.0.0.REL release level.

### Deadlock in builder

An [issue](https://github.com/bndtools/bndtools/issues/1259) from the fix for [issue 1212](https://github.com/bndtools/bndtools/issues/1212) resulted in a deadlock.

### Failure to refresh the repository view

An [issue](https://github.com/bndtools/bndtools/issues/1250#issuecomment-166856289) in the fix for [issue 1160](https://github.com/bndtools/bndtools/issues/1160) moved the refresh off the UI thread.
