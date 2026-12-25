# Rendeo eGPU - boost your ROG Ally with your own PC's graphics card

**Early beta, version 0.1.** A wireless external GPU for Windows handheld gaming PCs: the game runs on the handheld, your home PC's graphics card draws it, and the picture comes back over your Wi-Fi.
This is not remote desktop: the game stays on your device.

## How can I get more performance on a ROG Ally?
Usual ways: update drivers, use Turbo mode on the charger, lower the settings, turn on FSR, or plug in an external GPU.
Rendeo explores another one: borrowing the graphics card of a PC you already own, without a dock or a cable. Measured so far in one game, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme + RTX 4060 over 5 GHz Wi-Fi): about 60 to 95 rendered frames per second depending on the scene, no generated frames. A same-scene comparison with the handheld alone has not been made yet.

## Comment booster sa ROG Ally ?
Rendeo sert a utiliser la carte graphique de **votre propre** PC depuis la console, par le Wi-Fi de la maison, sans boitier ni cable.
Le jeu tourne sur la console ; la carte du PC dessine, et l'image revient sur la console. Mesure pour l'instant dans un seul jeu, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme et RTX 4060 en Wi-Fi 5 GHz) : environ 60 a 95 images calculees par seconde selon l'endroit, aucune image inventee. La comparaison avec la console seule, au meme endroit, reste a faire.

## Install
Download both files from the Releases page of this repository, the only official source.

**PC with the graphics card (Linux):** unpack `Rendeo-PC.tar.gz`, run `./rendeo-pc.sh code my-handheld` once, then `./rendeo-pc.sh start` before playing. Do not run it as root. If your PC has a firewall, allow TCP port 4067 from your home network only.
**Handheld (Windows 11):** unzip `Rendeo-Console.zip`, open `Rendeo.exe`, type the code, choose a game.

## How it works
1. On the PC with the graphics card, ask Rendeo for a code. The code is unique to that PC and that console.
2. On the handheld, open Rendeo and type the code once.
3. Choose a game and press play. Rendeo puts its files next to the game, then removes them when you quit.

One PC can know several handhelds, but only one uses the card at a time. Two homes can never be mixed up: each PC only accepts the codes it made itself.

## State of the beta
- Direct3D 11, 64-bit games only. One commercial game tried so far: Far Cry 5. Expect bugs in others.
- Short pauses can still happen when a game loads new textures.
- GPU side: 64-bit Linux with an NVIDIA card (tested only with an RTX 4060 on Arch Linux), glibc 2.38 or newer, recent NVIDIA driver, Vulkan loader installed. Windows, AMD and Intel on the GPU side: not available.
- Each pair of machines shares a secret key; without it the GPU PC refuses the connection. Traffic is **not encrypted**: home network only, never open the port to the Internet.
- Games with anti-cheat (Fortnite, Warzone, Valorant, Apex, Battlefield, GTA V, FiveM and others) are **blocked on purpose**, to protect players from bans. No list is perfect: use Rendeo for single-player games only, never online.
- If the connection is lost for good, the game has to be restarted.

## A game does not work? Tell us
The goal is to support as many games as possible, one after another. Only Far Cry 5 has been tried so far, so your reports decide what gets fixed next.
Open the **Issues** tab of this repository, one report per game, with:
- the name of the game and where it comes from (Steam, Ubisoft, Epic...);
- your handheld, your graphics card, your Linux version and NVIDIA driver version;
- what you see: crash, black screen, missing textures, stutters, low frame rate, and when it happens;
- a screenshot if you can.

Never post your pairing code or the `.cle` files: they are your keys. Games blocked because of anti-cheat are blocked on purpose, please do not report them.

**Un souci dans un jeu ?** Dites-le-nous dans l'onglet **Issues**, un message par jeu, en francais ou en anglais : nom du jeu, console, carte graphique, et ce qui se passe. Le but est d'en faire marcher le plus possible. Ne donnez jamais votre code ni vos fichiers `.cle`.
## Licence
Free for personal use. Reuse, modification, redistribution and resale require prior written permission. The source code is private: see LICENCE.txt. Third-party parts keep their own licences: see MENTIONS.txt.

Created with the help of Claude, an AI by Anthropic.

Not affiliated with ASUS, NVIDIA, AMD, Microsoft or Anthropic.