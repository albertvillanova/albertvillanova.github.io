---
title: "uv: Keep the cache on the same filesystem as your virtual environment"
description: "How to make uv installs of large packages like PyTorch faster and stop storing them twice"
category: til
tags: uv python pytorch ci
---

Installing PyTorch with `uv` took 5 seconds even though every package was already in the cache. It should take 0.3.

The hint was in a warning that is easy to ignore:

```
warning: Failed to hardlink files; falling back to full copy.
```

`uv` unpacks each package once, in its cache. It then tries to link those files into your virtual environment instead of copying them. A hardlink is a second name for the same file, so it is instant and takes no extra space, but it only works within one filesystem. If the cache is in your home directory and the project is on another disk or a mounted volume, `uv` has to copy everything.

To check on Linux, compare the two device numbers:

```shell
stat -c '%d %n' "$(uv cache dir)" .venv
```

If they differ, move the cache next to your environments:

```shell
export UV_CACHE_DIR=/path/on/the/same/disk/.uv-cache
```

| CPU-only PyTorch, packages already cached | Install time | Extra disk space |
|---|---|---|
| Cache on another filesystem | 4.6-5.1 s | 851 MB |
| Cache on the same filesystem | 0.3 s | 7 MB |

The gain grows with the package. With the much larger PyTorch build for AMD GPUs, the same change took the install from 2m37s to 31s, and the disk space from 30 GB to 15 GB. We now use it in TRL's CI.

## The catch

Hardlinked files are shared. I added a line to a package inside one environment, and it appeared in my other environments, and even in new ones. `uv cache clean <package>` did not remove it; a full `uv cache clean` followed by a reinstall did. If you like to debug by editing `site-packages`, install that environment's packages with `uv pip install --link-mode copy`.

Tested with uv 0.14.0 and PyTorch 2.16.0 on Linux, on 2026-12-30: environments on ext4, cache on the same disk or on a RAM disk, three runs each.

## References
- uv docs: [Caching](https://docs.astral.sh/uv/concepts/cache/) and [link-mode](https://docs.astral.sh/uv/reference/settings/#link-mode)
- The CI change: [huggingface/trl#8618](https://github.com/huggingface/trl/pull/8618)
