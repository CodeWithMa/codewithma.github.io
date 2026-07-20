---
date: 2026-07-16
title: "Clone external disk folder and file structure"
tags: ["linux", "rust"]
---

I have a lot of data that is only on my external drives.
Music, photos, old projects, backups.
I wanted a way to see what I have saved on these drives without constantly connecting the disks or copying everything to my main disk.

I thought what about cloning the folder and file structure but only create empty files.
The result would be folders representing my external drives with all the files searchable and navigable with a normal file browser.

Searching the internet I did not find a simple command right away so I wrote a small rust program.

## Rust program

The git repo is [here](https://codeberg.org/CodeWithMa/clone-structure).

You call it this way:

``` shell
clone-structure /mnt/external-drive1 ~/external-drives/external-drive1
```

### How it works

The program walks the source directory tree using `std::fs::read_dir`.
For every file it encounters it creates an empty file at the corresponding path in the destination.
For directories it creates the directory and continues.
It preserves the full path structure so the cloned tree looks exactly like the original, just without any file contents.

This means you can browse your drives with any file manager and use tools like `find` or `fzf` to search across all your drives at once.

## cp alternative

Later I found that `cp` can do exactly what I needed with `--attributes-only`.

``` shell
cp -a --attributes-only /mnt/external-drive1 ~/external-drives/external-drive1
```

The `-a` flag preserves permissions, timestamps and ownership.
The `--attributes-only` flag tells cp to create the file structure without copying any content.

## Performance cp vs rust

In my testing `cp` was slower than my rust program.

My test with 1645 directories and 37880 files using `cp` took around 10 seconds and the same with rust took 6 seconds.

## Conclusion

For a quick one-off clone of a single drive use `cp -a --attributes-only`.
It does the job and is already installed on every linux system.

If you need to clone multiple drives regularly or want it to be fast the rust program is the better choice.

I keep all my cloned structures in `~/external-drives/` and use find etc at that directory.
This way I can find any file I have ever saved without plugging in the drives.

## See also

- [GNU coreutils cp documentation](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html)
