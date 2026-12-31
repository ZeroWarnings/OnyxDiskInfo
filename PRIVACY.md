<div align="center">
  <a href="README.md"><b>OnyxDiskInfo</b></a>
</div>

# Privacy Policy

This policy is for OnyxDiskInfo: the desktop app `OnyxDiskInfo` and the
command line `onyx`, on Windows, on macOS, and on Linux.
It applies to version 1.1.0 and to later versions.
Last change: 2026-12-31.

## Short version

OnyxDiskInfo keeps its data on your computer.
It sends nothing to the developer or to any other person.
It has no account, no advertisement, no telemetry, and no crash reports.

## What it reads

OnyxDiskInfo reads data from the drives of your computer:

- the model, the serial number, the firmware version, the size, and the
  connection of a drive
- the health data of a drive, such as SMART values, the NVMe health log, the
  temperature, the hours of use, and the count of errors

A scan, a benchmark, or a test also reads or writes blocks of the drive that
you choose. OnyxDiskInfo does not keep the contents of these blocks in its
history.

## What it stores

The history is one SQLite file. It holds, for each drive:

- the model and the serial number, or the system name of a drive that gives
  no serial number
- each reading: its time, the verdict, the source of the data, and the health
  values
- each alert that a reading gave

The app writes a reading when it starts, when you ask it to read the drives,
and each hour while it runs. `onyx watch` writes a reading too. The commands
`onyx list` and `onyx health` do not write to the history.

## Where it stores it

| System | File |
|---|---|
| Windows | `%LOCALAPPDATA%\OnyxDiskInfo\history.sqlite` |
| macOS | `~/Library/Application Support/OnyxDiskInfo/history.sqlite` |
| Linux | `$XDG_DATA_HOME/onyxdiskinfo/history.sqlite`, or `~/.local/share/onyxdiskinfo/history.sqlite` |

SQLite can put files that end in `-wal` and `-shm` next to it.
The option `--db` of the command line puts the history in a file that you
choose. With `sudo`, the history can be in the home directory of root.
OnyxDiskInfo does not encrypt the file. The rights of your user account
protect it.

## How long it keeps it, and how to delete it

OnyxDiskInfo keeps the history until you delete it. No reading expires.
There is no command to delete the history or one drive in it.

To delete all of it, quit the app and stop `onyx watch`. Then delete
`history.sqlite` and the `-wal` and `-shm` files next to it.
A removal of OnyxDiskInfo does not promise to delete the history, so delete
the file yourself.

## Background work

When you close the window, the app stays in the tray, if the system has one.
It then reads the drives each hour and adds each reading to the history.
Choose "Quit" in the menu of the tray to stop this.
If you set the environment variable `ONYX_NO_TRAY`, the app has no tray icon
and stops when you close the window.

`onyx watch` reads the drives each hour, or at the interval that you give,
until you stop it. `onyx watch --once` reads them one time.

OnyxDiskInfo does not install a service, and it does not add itself to the
programs that start with your computer.

## What it sends or shares

Nothing. OnyxDiskInfo makes no network connection to send your data, and it
does not share your data with other people.

It can start programs on your computer, such as `smartctl` or the format
tools of the system. They run on your computer.

A download from GitHub, winget, Homebrew, or Scoop follows the privacy policy
of that service. If you report a problem on GitHub, your report is public.
Remove serial numbers from it first.

## Changes and questions

A change to this policy is a commit to this file, so its full history is
public. For a question, open an
[issue](https://github.com/Stiven-Gjekaj/OnyxDiskInfo/issues).
For a private question, use the address in [SECURITY.md](SECURITY.md).
