BlockLaunch

An independent, third-party launcher for Minecraft Java Edition, written in Python.

Not an official Minecraft product. Not approved by or associated with Mojang Studios or Microsoft.

What it does

BlockLaunch lets a player who owns Minecraft Java Edition:

Sign in with their Microsoft account.
Have their Minecraft Java Edition ownership verified.
Install an official Minecraft version (the latest release is pre-filled; the player can type another version number).
Launch that version with their own authenticated profile.

It uses the standard Minecraft game directory and downloads game files from Mojang's official servers through minecraft-launcher-lib. BlockLaunch does not bundle, host, or redistribute any Minecraft code or assets.

How sign-in works
The player clicks Login with Microsoft.
BlockLaunch opens Microsoft's official sign-in page in the player's default browser. Sign-in always happens on Microsoft's own page.
BlockLaunch briefly starts a local listener bound to 127.0.0.1 (loopback only, on a free port). After sign-in, Microsoft redirects the browser to http://localhost:<port> and the launcher receives the one-time authorization code from that redirect. Nothing needs to be copied or pasted.
The login uses PKCE and a random state value, which is checked before the code is accepted.
BlockLaunch exchanges the code for Microsoft, Xbox, and Minecraft tokens, then verifies that the account owns Minecraft Java Edition.
The PLAY button stays disabled until ownership verification succeeds. There is no offline mode, no username-only profile, and no alternative authentication service.

BlockLaunch never sees or stores Microsoft passwords, and it does not use authlib-injector or any third-party authentication server.

What happens to account data
Tokens and profile details are kept in memory only while the launcher is open. Nothing is written to disk or sent anywhere except Microsoft/Mojang services and the Minecraft game process being launched.
The player signs in again each time the launcher is started.
BlockLaunch has no analytics, telemetry, or server of its own.
Capes and cosmetics

BlockLaunch does not sell, distribute, or enable capes or other cosmetics. Whatever cosmetics the signed-in player owns are shown by the game itself through the official Minecraft profile.

Development status

BlockLaunch is under development. It is still waiting for Mojang's approval to use the Minecraft API with its Microsoft application ID, so sign-in will not complete for other users until that approval is granted. Features not listed under "What it does" (such as a version dropdown or detection of existing installations) are not implemented yet.

Requirements
Python 3.13
minecraft-launcher-lib
customtkinter
A Microsoft account that owns Minecraft Java Edition

Disclaimer

BlockLaunch is an independent third-party project and is not an official Minecraft product. It is not approved by or associated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB. All Minecraft-related intellectual property belongs to its respective owners.
