# mbcount

A big terminal counter for downloads and copies that **never skips a number**: 421, 422, 423 MB … one megabyte at a time, rushing along at the real speed. The GB figure sits small in the bottom-right corner.

```
 Size of ~/Music                                                     0:42

                ██████      ██████  ██████  ██████
                ██  ██          ██  ██  ██  ██  ██
                ██████          ██  ██████  ██████
                ██  ██  ██      ██      ██      ██
                ██████  █       ██  ██████  ██████  MB

                              11.2 MB/s

       ████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░   41.6 %   18:18 left
                             of 21,150 MB

 Ctrl-C to quit                                                    8.799 GB
```

One Python 3 file, standard library only, Linux.

## Install

```bash
git clone https://github.com/strider-ape/mbcount.git ~/Projects/mbcount
ln -sfn ~/Projects/mbcount/mbcount ~/.local/bin/mbcount
```

`~/.local/bin` must be in your `PATH`. A `git pull` in the repo updates it.

## Use

| To watch | Type |
|---|---|
| Everything the PC downloads (browser, rclone, anything) | `mbcount` |
| One network interface | `mbcount net wlan0` |
| Copy files or folders, with a bar, % and time left | `mbcount cp ~/Music /media/usb/` |
| A file or folder growing, e.g. a copy to a USB drive | `mbcount watch /media/usb/Music` |
| The same, with a bar: the total is the source's size | `mbcount watch /media/usb/Music --like ~/Music` |
| The same, with a total you give | `mbcount watch ~/Music --total 21G` |
| A torrent or other download that reserves the whole file first | `mbcount watch ~/Downloads/X --disk` |
| Start a command and watch what it downloads | `mbcount run rclone copy remote:Music ~/Music` |
| Start a copy and watch its target | `mbcount run --watch /media/usb/X cp -r ~/X /media/usb/` |
| Bytes through a pipe (like `pv`) | `tar c dir \| mbcount \| ssh host 'tar x'` |
| A file through a pipe, with a bar | `mbcount < disk.img \| ssh host 'cat > disk.img'` |

Options (anywhere; with `run`, before the word `run`):

- `--total SIZE`: `20.4G`, `750M`, … adds the bar, % and time left.
- `--like PATH`: the same, taking the size of `PATH` as the total. Watch a copy's target `--like` its source.
- `--disk`: with `watch`, count the space really used on disk, not the size the files claim. Some downloads (qBittorrent, aria2, some browsers) reserve the whole file at the start, so without `--disk` the counter jumps straight to the end.
- `--mib`: count MiB (1,048,576 bytes; what rclone and Dolphin show) instead of MB (1,000,000).
- `--fps N`: frames per second, default 60.
- `--quiet`: no bell or desktop notification at the end.

Ctrl-C quits. In `run` mode, Ctrl-C also stops the command. The command's own output goes to a log in `~/.cache/mbcount/` (`run.log` always points at the newest one; the newest 20 are kept), and its last line is shown at the bottom. Commands that ask for input (a sudo password) can't be started with `run`: start them normally and use `watch` in a second terminal tab.

When it finishes on its own after more than 10 seconds, it rings the terminal bell and shows a desktop notification (`notify-send`). The summary it prints gives the total, the time, and the average and top speed. If nothing new arrives for 30 seconds, the screen says so.

## `mbcount cp`

- Works like `cp -r`: each source goes into `DEST` if `DEST` is a folder, else it becomes `DEST`. File times and permissions are kept; symlinks are copied as symlinks.
- Files already there with the same size and time are skipped, so a copy that was stopped carries on where it left off: run the same command again.
- It counts what has **reached the disk**, not what is waiting in memory to be written. When it ends, the copy really is finished, and a USB stick is safe to remove.
- Ctrl-C stops it and removes the unfinished file. Files it could not read or write are listed at the end, and the exit code is 1.

## How "never skip" works

- The real amount is sampled in the background: 20 times a second for the network and `cp`, twice a second for a folder (less often for a folder so big that adding it up takes a while).
- The shown number follows just behind the real one, sliding smoothly between two samples. It never guesses ahead, so it never shows more than has really arrived.
- Each frame, the shown number goes up by **at most 1**. Every number from start to finish appears on screen.
- The cost: a screen draws about 60 frames a second. Above about 60 MB/s (fast disk copies), the counter falls behind instead of skipping. It says by how much ("N MB behind"), and at the end it counts on until it reaches the final number.
- `watch` starts at the folder's current size and doesn't count up from 0. Hard-linked files count once.
- If the network connection drops, the screen says so and the count carries on when it comes back.
