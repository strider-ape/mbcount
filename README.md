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
| A file or folder growing, e.g. a copy to a USB drive | `mbcount watch /media/usb/Music` |
| The same, with a bar, % and time left | `mbcount watch ~/Music --total 21G` |
| Start a command and watch what it downloads | `mbcount run rclone copy remote:Music ~/Music` |
| Start a copy and watch its target | `mbcount run --watch /media/usb/X cp -r ~/X /media/usb/` |
| Bytes through a pipe (like `pv`) | `tar c dir \| mbcount \| ssh host 'tar x'` |

Options (anywhere; with `run`, before the word `run`):

- `--total SIZE`: `20.4G`, `750M`, … adds the bar, % and time left.
- `--mib`: count MiB (1,048,576 bytes; what rclone and Dolphin show) instead of MB (1,000,000).
- `--fps N`: frames per second, default 60.

Ctrl-C quits. In `run` mode, Ctrl-C also stops the command. The command's own output goes to `~/.cache/mbcount/run.log`, and its last line is shown at the bottom. Commands that ask for input (a sudo password) can't be started with `run`: start them normally and use `watch` in a second terminal tab.

## How "never skip" works

- The real amount is sampled in the background: 20 times a second for the network, twice a second for a folder.
- The shown number follows just behind the real one, sliding smoothly between two samples. It never guesses ahead, so it never shows more than has really arrived.
- Each frame, the shown number goes up by **at most 1**. Every number from start to finish appears on screen.
- The cost: a screen draws about 60 frames a second. Above about 60 MB/s (fast disk copies), the counter falls behind instead of skipping. It says by how much ("N MB behind"), and at the end it counts on until it reaches the final number.
- `watch` starts at the folder's current size and doesn't count up from 0.
