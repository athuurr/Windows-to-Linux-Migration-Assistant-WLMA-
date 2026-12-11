# AWTL — Assistant Windows To Linux

> A Windows-to-Linux migration assistant: it scans your PC, recommends distros, and helps you prepare the installation USB drive.

**Status: early development. There is no usable version yet.** This README describes what the project aims to do, and it will be updated as the code progresses.

## What is it

Many people want to try Linux but don't know which distro to pick or where to start. AWTL runs on Windows, reads information about your computer and the programs you use, and shows which distros fit (or don't fit) your case, always explaining why. Then it guides you through creating the installation USB drive.

## Planned features

- [ ] Hardware scanner (RAM, CPU, GPU, UEFI and Secure Boot)
- [ ] List of installed programs (via winget and the Windows registry) and games (Steam, Epic, GOG)
- [ ] Distro recommendations with a **Recommended**, **With caveats** or **Not recommended** label, and the reason for each
- [ ] Linux equivalents for your Windows programs
- [ ] Checksum (SHA256) verification of the ISO downloaded from the distro's official website
- [ ] USB drive preparation (with Rufus), with confirmation before erasing anything
- [ ] Guides: how to open the boot menu, Secure Boot, dual boot and FAQ
- [ ] Command-line version (CLI) and, later, a graphical interface

## How it will work

1. The program scans your PC.
2. It asks a few quick questions (experience level, main use, preferences).
3. It shows the list of distros with a label and the reason for each one.
4. You download the ISO from the distro's official link.
5. The program checks the ISO checksum.
6. It helps you prepare the installation USB drive.
7. It shows the next steps (boot, installation, common questions).

## Project principles

- Nothing is installed or erased without the user's confirmation.
- ISOs always come from the official websites. AWTL does not host distros.
- Data (distros, program equivalents) lives in files separate from the code, so the community can contribute without programming.
- Recommendations explain the reason and let the user see all the options.

## Requirements (planned)

- Windows 10 or 11
- winget (Microsoft's App Installer)
- A USB drive of 8 GB or more (everything on it will be erased)

## Building

To be defined. This section will be updated once the project has a first version.

## Important notice

Before installing any operating system, **back up your files**. Writing an ISO to a USB drive erases everything on it. This software is provided "as is", without warranty of any kind, and you use it at your own risk.

This is an independent project, not affiliated with Microsoft, the Linux distributions mentioned, or the projects it references.

## Contributing

The project is just getting started, so the most helpful thing right now is feedback and ideas: open an *issue* with suggestions, questions, or distros and programs that should be on the list. Once the database is in its own files (`data/`), pull requests to add distros and equivalents will be welcome.

## License

Code licensed under the **MIT** (see the `LICENSE` file). The license for the data files is yet to be decided.

## Author

Athuur
