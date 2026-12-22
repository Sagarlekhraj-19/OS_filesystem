# FS Visualized: the xv6 file system, step by step

An interactive course on the **xv6-riscv file system**. It is built on the lecture's own example: the tree `/ (1) → home (3) → user1 (4) → file1.txt (6)`, with `file1.txt` being 2046 bytes stored in blocks 45 and 46.

Every step shows:

- **numbered bullets** synced to the **annotated kernel code**. `//▸` comments explain the important lines, and each bullet's badge marks the exact line it describes.
- **registers and variables**: mode, pc, sp, satp, a0–a7, kernel locals. Values changed in the step are highlighted.
- the **call chain**, the active **layer**, and an animated log of **buffer-cache and disk traffic**.
- the full state: `p->ofile[]`, `ftable`, `itable`, the log, the buffer cache (LRU order) and the disk.
- a **⚡ Crash here** button that shows what the disk would contain after a reboot at that exact moment.

## Lessons

| # | Lesson | Covers |
|---|---|---|
| 1.1 | Why a file system? The 7 layers | purpose, the 4 challenges, each layer |
| 1.2 | Disk layout & data structures | superblock, log, dinodes, bitmap, data, example tree |
| 1.3 | **User mode → kernel mode** | ecall, uservec, trapframe (`sd a1,120(a0)`), usertrap, syscall, argstr/copyinstr, usertrapret, userret, sret |
| 2.1 | open() an existing file | namei/namex walk, iget vs ilock, filealloc/fdalloc |
| 2.2 | read() 500 bytes at a time | the lecture's readi trace: boundary crossing and EOF clamp |
| 3.1 | write(): growing a file | filewrite chunks, bmap → balloc → bzero, log commit |
| 3.2 | open(O_CREATE) | nameiparent, ialloc, dirlink append, absorption |
| 3.3 | close() | ref counts in ofile, ftable and itable |
| 4.1 | unlink() | erasing the entry, nlink 0, itrunc/bfree, freeing the inode |
| 4.2 | mkdir() | create(T_DIR), `.` and `..`, reuse of the freed inode and block |
| 5.1 | Crash & recovery | recover_from_log replays the log at boot |
| 5.2 | Buffer cache lab | drive bget/brelse/bpin yourself |

Plus a **Reference** page (flags calculator, constants, every function, step outline) and an **Exam Q&A** page.

Keys: `←` `→` to step · `Space` to play · `Ctrl K` to search · ◐ toggles light/dark. Your progress is saved in the browser. Deep links look like `/#read/6`.

## Files

```
index.html    the whole site (HTML + CSS + JS inline, no build step)
favicon.svg
vercel.json   clean URLs + basic headers
README.md
```

## Deploy on Vercel

**CLI**
```bash
npm i -g vercel
cd xv6-fs-visualizer
vercel          # preview URL (framework: "Other", no build command, output dir ".")
vercel --prod   # production URL
```

**GitHub → Vercel**
```bash
cd xv6-fs-visualizer
git init && git add . && git commit -m "FS Visualized"
git branch -M main
git remote add origin https://github.com/<you>/xv6-fs-visualizer.git
git push -u origin main
```
Then on vercel.com choose **Add New → Project → Import**, with Framework **Other**, an empty build command and output directory `.`. After that, every push redeploys.

**Local:** open `index.html`, or run `npx serve .`

## Notes

- Code is from [mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv) (MIT License), lightly trimmed. Lines marked `//▸` are study annotations.
- The disk layout follows the lecture example (1000 blocks, inodes in 33–38, bitmap 39, data from 40). The real `mkfs` default is 2000 blocks with 13 inode blocks.
- The slides write the root as `/root/...`. Here it is `/`.
- The buffer cache panel shows 10 buffers (real NBUF = 30) so LRU recycling is visible.
