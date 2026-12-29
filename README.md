# ghost-bot

A script builder for Old School RuneScape. It runs as a plugin on [Microbot](https://github.com/chsami/microbot), a RuneLite client: put
tasks in a list, say how often, add triggers ("when my inventory is full, go to the bank"), and press Play.

## Download

- **Windows:** [ghost-bot-setup.exe](https://github.com/BrewBarred/ghost-bot-releases/releases/latest/download/ghost-bot-setup.exe). It brings
  everything it needs, also its own Java. Windows warns that it does not know who made it: choose "More info", then "Run anyway".
- **Mac and Linux, or if you have Java 11 or newer:**
  [ghost-bot-launcher.jar](https://github.com/BrewBarred/ghost-bot-releases/releases/latest/download/ghost-bot-launcher.jar), then
  `java -jar ghost-bot-launcher.jar`.

The first start downloads the Microbot client. How to log in with your Jagex account is explained inside ghost-bot when you press Play.

## Updates

They come by themselves: every time you start ghost-bot it looks here for a newer version. What is new stands beside each
[release](https://github.com/BrewBarred/ghost-bot-releases/releases).

## Good to know

- Automating the game breaks Jagex's rules, and accounts can be banned for it. Use an account that you can afford to lose.
- ghost-bot never asks for your RuneScape password. Never type it into anything but Jagex's own launcher or website.
- The setup file contains [Eclipse Temurin](https://adoptium.net) 17, unchanged, with its licences.

The source code is not public.
