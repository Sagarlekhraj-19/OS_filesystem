# xv6 FS Visualizer

Animated, step-by-step walkthroughs of the **xv6-riscv file system**, with the real kernel code, buffer cache, inode table, file table, log, and disk.

| # | Walkthrough | System call |
|---|---|---|
| 01 | open() | `open("/a/foo.txt", O_CREATE \| O_RDWR)` |
| 02 | write() | `write(fd, "hello", 5)` |
| 03 | open + read() | `read(fd2, buf, 3)` |
| 04 | close() | `close(fd2); close(fd)` |
| 05 | unlink() | `unlink("/a/foo.txt")` |
| 06 | mkdir() | `mkdir("/a/b")` |
| 07 | Crash & reboot | `recover_from_log()` |

The walkthroughs form one continuous story: each starts from the disk state the previous one left behind.

Also included:
- a buffer-cache lab for `bio.c`
- a flags calculator
- disk layout and struct reference
- a clickable outline of every step
- exam-style Q&A

The whole site is **one static `index.html`**. There's no build step and nothing to install.

## Files

```
index.html     the entire site (HTML + CSS + JS inline)
favicon.svg    tab icon
vercel.json    clean URLs + basic security headers (optional)
README.md      this file
```

## Deploy to Vercel

### Option A: Vercel CLI (fastest)

```bash
npm i -g vercel          # once
cd xv6-fs-visualizer
vercel                   # first time: log in, accept defaults → preview URL
vercel --prod            # publish to your production URL
```

When Vercel asks about the framework, choose **Other**. Leave the build command empty and the output directory as `.`.

### Option B: GitHub → Vercel dashboard

```bash
cd xv6-fs-visualizer
git init && git add . && git commit -m "xv6 FS visualizer"
git branch -M main
git remote add origin https://github.com/<you>/xv6-fs-visualizer.git
git push -u origin main
```

Then on vercel.com: **Add New → Project → Import** your repo.
- Framework preset: **Other**
- Build command: *(empty)*
- Output directory: `.`
- Click **Deploy**.

Every later `git push` redeploys automatically.

## Run locally

Open `index.html` in a browser. To serve it the way Vercel does:

```bash
npx serve .        # or: python3 -m http.server 8000
```

## Deep links

Each step has its own URL fragment, so you can share a link to an exact step, e.g.

- `/#open-33`: the commit point of open()
- `/#unlink-5`: iput freeing the inode
- `/#crash-5`: log replay at boot

## Notes

- The code excerpts are from [mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv) (MIT License), lightly trimmed.
- The block and inode numbers (root data 47, `/a` = inode 24 with data in block 60, new inode 32, data block 61) come from an example disk image.
- The cache shows 10 buffers (real NBUF = 30). ialloc's per-inode `bread` loop is shown once per block.
- Fonts load from Google Fonts. Offline, the page falls back to system fonts.
