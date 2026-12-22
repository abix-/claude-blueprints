---
name: "dist"
description: "Package Endless for distribution from the version CI built"
---
Package the version of Endless that CI built for the checked-out commit.

```bash
rig -p endless dist
```

rig downloads that commit's build and packages it. It compiles nothing here.
If there is no build for the commit, CI is not green yet, or Endless has not
been moved to git.internal (see the `plombir-git` todo in onelog): say which,
and stop. Never compile on this PC to get around it.

Report the zip's size and location.
