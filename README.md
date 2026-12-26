# LaseVerify

[Download 1.1.0](https://github.com/Tokinnsss/LaseVerify/releases/tag/v1.1.0) · [Issues](https://github.com/Tokinnsss/LaseVerify/issues)

Applications in Discord, access in Minecraft. Players apply through a Discord bot, staff approve with a button, and a personal code opens the main server on your Velocity network.

## Features

- Applications in Discord. A button opens a form with the player's Minecraft name and up to 4 questions of your own.
- Review with buttons. Every application comes to a private staff channel with Approve and Decline buttons.
- Personal code. After approval the bot gives a role and sends a one-time code in private messages. The code works only for the name from the application.
- Free hub, closed main server. Anyone can enter the hub. The main server opens after /verify <code>.
- One Discord, one Minecraft account. A name is bound to a single Discord account, and a second application cannot be sent.
- Bot anywhere. The bot can run on a separate host. The connection to the proxy is encrypted, no domain or certificate needed.
- Works during outages. If the bot is offline, players who already have access join as usual.
- Protection from guessing. The number of wrong codes is limited.

## Commands

- `/verify <code>` — open access to the main server (in the hub)
- `/laseverify status` — connection to the bot (Velocity)
- `/laseverify reload` — reload settings (Velocity)
- `/panel` — post the message with the application button (Discord)
- `/access info` — whose application it is and which account is linked (Discord)
- `/access grant` — give access without an application: role and personal code (Discord)
- `/access remove` — take access away and unlink the account (Discord)
Permissions: laseverify.admin (/laseverify on the proxy). /verify is available to everyone. In Discord /access is visible to members with the Manage Server permission.

## Setup

- Create an application at discord.com/developers, start the bot from LaseVerifyBot-1.1.0.zip and fill in its config.yml.
- Put the jar into the plugins folder of Velocity, not of the game server.
- Copy the bot address and the contents of plugin-key.txt into plugins/laseverify/config.yml, then run laseverify reload.
- Close direct access to the main server and turn off its built-in whitelist.

## Notes

- Nothing needs to be installed on the hub or the main server. On offline-mode networks use a login plugin in the hub, otherwise anyone can join under another player's name.
- Texts are in Russian and can be changed in the config files.

## Requirements

- Velocity 4.4.1, Java 25+
- Java 21+ and one open TCP port for the bot, about 256 MB of memory
- Your own Discord bot (free)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseVerify-1.1.0.jar`
- `LaseVerifyBot-1.1.0.zip`

## Gallery

![LaseVerify 1](gallery/1.jpg)

![LaseVerify 2](gallery/2.jpg)

## License

All Rights Reserved.
