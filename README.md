# NextAura

NextAura Hydrogen Edition OS
An experimental Linux-based gaming operating system for x86_64 PCs.
About NextAura
NextAura Hydrogen Edition is an experimental gaming-focused operating system built on an Alpine Linux foundation. Its goal is to provide a lightweight system with a custom, controller-friendly dashboard and a console-inspired experience on PC hardware.

The project combines:
- An Alpine Linux-based operating system
- A custom fullscreen dashboard built with SDL2 and C++17
- A focus on controller-friendly navigation
- Hardware and graphics support work
- A planned unified game library
- A planned network-based update system
NextAura is actively being developed. Hydrogen Edition 1.00 Beta is an early release, and not every planned feature is complete or supported on every computer.
Project goals
The long-term goals include:
1. Console-inspired dashboard — a simple fullscreen interface designed around controller and keyboard navigation.
2. Game Library — detect supported installed games and launch them from one place.
3. Artwork support — allow users to add local game cover images, with placeholders when artwork is unavailable.
4. Hardware information — show relevant CPU, GPU, memory, and system information.
5. Controller support — detect connected controllers and show appropriate button hints.
6. Update Center — check for official updates over the network and display release information.
7. Recovery options — provide ways to diagnose and recover from failed updates or startup problems.
These are project goals, not a claim that every feature is already implemented.
Current release
Item	Details
Product	NextAura Hydrogen Edition OS
Release	Version 1.00 Beta
Architecture	x86_64
Base system	Alpine Linux
Dashboard technology	SDL2 / C++17
Project status	Beta / active development


Hardware compatibility
NextAura is being tested on real PC hardware and virtual machines. Hardware support can vary depending on the processor, graphics device, firmware, and available Linux drivers.

AMD graphics rendering has been reported working on one ASUS laptop used during development. This does not mean that every AMD GPU, or every computer, is already supported.

The Driver Manager and broader hardware compatibility still require testing.

Before installing NextAura on a computer, check the latest release notes and known issues. If you are testing on a physical computer, back up important files first.
Getting NextAura
Official release downloads should be published through the project's GitHub Releases page.

Replace the example URL with the actual repository address before publishing this README.
Installation and testing
For early testing, use a virtual machine or a separate, empty test drive whenever possible.
Warning: Installing an operating system can erase data. Carefully verify the target disk and its partitions before confirming an installation. Never select a disk containing files you want to keep.

A live ISO session and an installed system are different:
- A live session runs from the installation media and may load parts of the system into memory.
- An installed system writes the operating system to the selected destination drive.
Do not assume that selecting an external drive is automatically safe. Confirm the exact device and destination before proceeding.
Updates
The project intends to move away from rebuilding and reinstalling the ISO for every ordinary software change.

The planned update design is:
1. NextAura checks an official update manifest over HTTPS.
2. The Update Center displays the available version and release notes.
3. The system downloads an update bundle.
4. The bundle's digital signature is verified.
5. The update is installed with a recovery strategy.
6. A reboot is requested when required.
The planned .FMW format
.FMW is the proposed file extension for a NextAura system update bundle. It is a project-specific format name; its package structure, signing, installation process, and rollback behavior must be implemented and tested before it is used for public updates.

The intended design includes signed updates and a way to return to a known-working system if an update fails. Until those safeguards are ready, users should use only officially published installation images and update instructions.
Game Library and artwork
The planned Game Library will identify supported installed games using local launcher data and installed-game information.

For missing artwork, NextAura is intended to show a placeholder. Users should be able to import a cover image and store it locally so it remains available offline.

Automatic artwork retrieval is not required for the initial design. Any future online artwork feature should be optional and should clearly identify its image source.

NextAura does not provide copyrighted game files or ROMs. Users are responsible for obtaining and using games and other content legally.
Open-source components and licensing
NextAura is built using and alongside third-party software. Each component retains its own license and copyright notices.

Before distributing a release, the project must include the required license texts, notices, and corresponding source code for components where their licenses require it. Keeping the NextAura development repository private does not remove obligations that apply to distributed third-party software.

A complete third-party component and license inventory should be maintained for every public release.

Project license: Add the chosen license and any required third-party notices here before public distribution. Do not assume that one license automatically covers every component in the ISO.
Security and authenticity
Official releases should be distributed from the project's official release page.

The planned update system should:
- Use HTTPS for downloads
- Verify signed update bundles
- Keep signing private keys out of the repository and distributed ISO
- Reject invalid or untrusted updates
- Avoid running arbitrary downloaded scripts
- Provide recovery instructions
A checksum can help detect an incomplete or corrupted download, but a checksum hosted beside the file does not by itself prove who published it. Digital signatures provide an additional way to verify release authenticity.
Reporting bugs
When reporting a problem, include:
- NextAura version
- Computer or virtual-machine model
- CPU and GPU model, if known
- Whether the system was booted live or installed
- What you expected to happen
- What actually happened
- Relevant error messages or logs
Do not post passwords, private keys, account tokens, BitLocker recovery keys, or other sensitive information in issue reports.
Development status
NextAura Hydrogen Edition is a beta project. Features, installation behavior, hardware support, and update mechanisms may change.

A successful boot on one machine does not guarantee compatibility with another. Test carefully and keep backups.
Acknowledgements
NextAura builds on the work of the Alpine Linux project and the developers and maintainers of the open-source components it uses. Their licenses and attribution requirements 

## Licensing Notice

NextAura Hydrogen Edition includes third-party open-source software. Each component remains subject to its respective license and copyright terms.

NextAura's original branding, artwork, and independently developed components may have separate licensing terms.

The project does not claim ownership of third-party software included in the operating system. Required copyright notices, license texts, and corresponding source code will be provided where applicable.

The licensing status of individual components must be reviewed before each public release.

**Unless otherwise stated, original NextAura materials are proprietary and all rights are reserved.** This does not override or restrict the rights granted by the licenses of third-party components.
