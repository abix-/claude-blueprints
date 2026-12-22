---
name: "endless"
description: "Install and run the version of Endless (pure Bevy) that CI built"
---
```bash
rig -p endless run
```

rig downloads the version CI built for the checked-out commit, stops a running
copy, installs it and starts it. It compiles nothing here.

If there is no build for the commit, CI is not green yet, or Endless has not
been moved to git.internal (see the `plombir-git` todo in onelog): say which,
and stop. Never compile on this PC to get around it.

Confirm the game window opened.
