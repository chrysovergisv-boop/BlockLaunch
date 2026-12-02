# BlockLaunch

An independent Minecraft Java Edition launcher built with Python.

BlockLaunch is a third-party launcher project designed to let users install, manage, and launch Minecraft Java Edition using their own legitimate Minecraft accounts.

## Project Purpose

The purpose of BlockLaunch is to provide a simple alternative launcher for Minecraft Java Edition.

The launcher is being developed using Python and `minecraft-launcher-lib`.

## Planned Features

- Microsoft account authentication
- Minecraft Java Edition ownership verification
- Minecraft version installation
- Launching installed Minecraft versions
- Selecting different Minecraft versions
- Detecting existing Minecraft installations
- Using the standard Minecraft game directory

## Technologies

- Python 3.13
- minecraft-launcher-lib
- CustomTkinter
- Requests

## Authentication

BlockLaunch intends to use Microsoft's official authentication process.

Users will sign in with their own Microsoft accounts. The launcher will not request or store users' Microsoft passwords.

Minecraft ownership will be verified before allowing users to launch the game.

## Minecraft Files

BlockLaunch uses official Minecraft game files obtained through the appropriate Minecraft installation process.

The project does not intend to redistribute Minecraft game files or claim ownership of Minecraft assets.

## Development Status

BlockLaunch is currently under development.

Authentication, Minecraft API authorization, and launcher functionality are being developed and tested.

## Privacy and Security

- Users authenticate through Microsoft's sign-in process.
- Microsoft passwords are not collected by BlockLaunch.
- Account information is used only for the launcher functionality.
- Authentication tokens will be handled securely.

## Disclaimer

BlockLaunch is an independent third-party project.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

Minecraft is a trademark of Mojang AB. All Minecraft-related intellectual property belongs to its respective owners.
