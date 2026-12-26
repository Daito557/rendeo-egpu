# Rendeo eGPU - boost your ROG Ally with your own PC's graphics card

### [Download the beta / Télécharger la bêta (0.2)](https://github.com/Daito557/rendeo-egpu/releases/tag/v0.2-beta)

**GPU over IP for DirectX 11 games: the game runs on the ROG Ally, a remote NVIDIA GPU in your own PC renders it over Wi-Fi.**

**Early beta, version 0.2.** A wireless external GPU for Windows handheld gaming PCs: the game runs on the handheld, your home PC's graphics card draws it, and the picture comes back over your Wi-Fi.
This is not remote desktop: the game stays on your device.

## What it looks like
| The console: server, graphics card, errors | Choosing a game on the handheld |
|---|---|
| ![Rendeo console with the card found](docs/photos/console.png) | ![Rendeo page to choose a game](docs/photos/jouer.png) |

Real captures of the author's application (ROG Ally + Linux PC with an RTX 4060); the PC's address was hidden. The application is in French for now, the installers and the Linux server speak French and English.

## New in 0.2
- **Fewer pauses.** The handheld remembers the textures of each game and sends them to the PC before you need them. The PC keeps them in a temporary folder and deletes them when the game stops. In Far Cry 5, the same first 139 seconds had 11.6 s of pauses on the first run and 4.2 s on the second (two free runs, not an identical route). The first run of a game is the slow one: it learns.
- **Installers** that ask before doing anything, for the handheld, a Linux PC and a Windows PC.
- **A console** that shows the card, the frame rate, the pauses and what is limiting them.
- Both sides must be updated together: 0.2 does not talk to 0.1.

## How can I get more performance on a ROG Ally?
Usual ways: update drivers, use Turbo mode on the charger, lower the settings, turn on FSR, or plug in an external GPU.
Rendeo explores another one: borrowing the graphics card of a PC you already own, without a dock or a cable. Measured so far in one game, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme + RTX 4060 over 5 GHz Wi-Fi): mostly 65 to 110 rendered frames per second depending on the scene, with dips near 50, no generated frames. In busy scenes the limit is the processor of the handheld. A same-scene comparison with the handheld alone has not been made yet.

## Comment booster sa ROG Ally ?
Rendéo sert à utiliser la carte graphique de **votre propre** PC depuis la console, par le Wi-Fi de la maison, sans boîtier ni câble.
Le jeu tourne sur la console ; la carte du PC dessine, et l'image revient sur la console. Mesuré pour l'instant dans un seul jeu, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme et RTX 4060 en Wi-Fi 5 GHz) : le plus souvent 65 à 110 images calculées par seconde selon l'endroit, avec des creux vers 50, aucune image inventée. Dans les scènes chargées, c'est le processeur de la console qui limite. La comparaison avec la console seule, au même endroit, reste à faire.

## Rendeo or Moonlight: what is the difference?
| | Game streaming (Moonlight, Sunshine, Steam Link, Parsec) | Rendeo (remote GPU rendering) |
|---|---|---|
| Where the game is installed and runs | on the PC | **on the handheld** |
| What the PC does | runs the whole game | only draws, with its graphics card |
| What travels to the PC | your controls | the game's Direct3D 11 drawing commands |
| What comes back | compressed video and sound | compressed pictures |
| Maturity | mature, works with most games | early beta, one commercial game tried |

If your games are already installed on the PC, streaming is the simpler choice. Rendeo is for games that live on the handheld: a network GPU, or "wireless eGPU". It only works inside the games you start with it; it does not add a graphics card to Windows itself.

**En français :** en streaming, le jeu tourne sur le PC et la console affiche la vidéo. Avec Rendéo, le jeu est installé et tourne sur la console ; la carte graphique du PC, à distance, fait seulement le dessin, et l'image revient compressée par le Wi-Fi.

## Install
Download the files from the Releases page of this repository, the only official source.

**1. Your PC, the one with the NVIDIA card**
- **Linux:** download `Rendeo-PC-Linux.sh` (one file) and run `bash Rendeo-PC-Linux.sh`. It checks your card, asks `[Y/n]`, and installs in your home folder. Never run it as root.
- **Windows 10/11 (not tested yet on a PC with an NVIDIA card, tell us!):** unzip `Rendeo-PC-Windows.zip` and double-click `INSTALLER.cmd`.

Open Rendeo on that PC: it shows a code. If a firewall asks, allow TCP port 4067 from your home network only.

**2. The handheld (Windows 11):** unzip `Rendeo-Console.zip`, double-click `INSTALLER.cmd`, open Rendeo, type the code once, choose a game.

No administrator rights needed. To remove everything: `DESINSTALLER.cmd` on Windows, `installer.sh --remove` on Linux.

**En français :** les installateurs demandent « Voulez-vous installer ? » avant de faire quoi que ce soit. Sur le PC Linux : `bash Rendeo-PC-Linux.sh`. Sous Windows et sur la console : décompressez le .zip, puis double-cliquez sur `INSTALLER.cmd`. La partie PC pour Windows n'a pas encore été essayée avec une vraie carte NVIDIA.

## How it works
1. On the PC with the graphics card, ask Rendeo for a code. The code is unique to that PC and that console.
2. On the handheld, open Rendeo and type the code once.
3. Choose a game and press play. Rendeo puts its files next to the game, then removes them when you quit.

One PC can know several handhelds, but only one uses the card at a time. Two homes can never be mixed up: each PC only accepts the codes it made itself.

## State of the beta
- Direct3D 11, 64-bit games only. One commercial game tried so far: Far Cry 5. Expect bugs in others.
- Pauses can still happen, mostly the first time you play a game and while it loads.
- GPU side: 64-bit Linux with an NVIDIA card (tested only with an RTX 4060 on Arch Linux), glibc 2.38 or newer, recent NVIDIA driver, Vulkan loader installed. Windows on the GPU side: experimental, never tried with a real NVIDIA card. AMD and Intel cards, and Mac: not supported.
- Each pair of machines shares a secret key; without it the GPU PC refuses the connection. Traffic is **not encrypted**: home network only, never open the port to the Internet.
- Games with anti-cheat (Fortnite, Warzone, Valorant, Apex, Battlefield, GTA V, FiveM and others) are **blocked on purpose**, to protect players from bans. No list is perfect: use Rendeo for single-player games only, never online.
- If the connection is lost for good, the game has to be restarted.

## Why should you trust us?
- **In the game folder:** Rendeo adds three files when the game starts and removes them when you quit. If a file with the same name is already there (a mod, for example), it stops and replaces nothing. If the handheld shuts down in the middle of a game, they are removed the next time you start a game with Rendeo.
- **On your disks:** the handheld keeps up to 2 GB of textures per game and always leaves 20 GB free. The PC uses up to 20 GB in a temporary folder while you play, and also leaves 20 GB free.
- **In Windows:** no driver installed, nothing written to the registry, no administrator rights requested. The application is not code-signed, so Windows may show a warning.
- **On the network:** it connects only to your PC. No account, no ads, no statistics sent.
- **The code:** your PC creates it, and it holds the PC's address and a secret. At each connection, both sides prove that they know the secret without sending it. The game data itself is not encrypted.
- **The source code is private by choice**, to keep control of the project. You cannot read the program yourself; if that bothers you, it is better not to install it.
- **Check your files:** download them only from this repository and compare their SHA-256 (`Get-FileHash` on Windows, `sha256sum` on Linux).

| File (0.2 beta) | SHA-256 |
|---|---|
| Rendeo-Console.zip | `fe89827701e5157ec033ce017c14ec743213b1a394ac2c964f872028c4a5707d` |
| Rendeo-PC-Linux.sh | `0c47d74e8c1c58a5b9b15347099cb14bac272b89aff88bacca98e86509616972` |
| Rendeo-PC-Windows.zip | `9ba5e1b4ffffcf5f52fb9c2e0b31d6fb0195dda14aa69a50c7493ec7b9f7ad4f` |

**En français :** Rendéo pose trois fichiers à côté du jeu et les retire quand vous quittez. L'application n'installe aucun pilote, n'écrit pas dans le registre et se connecte seulement à votre PC. Le code source est privé par choix. [Explications complètes en français](https://daito557.github.io/rendeo-egpu/fr/#confiance).

## A game does not work? Tell us
The goal is to support as many games as possible, one after another. Only Far Cry 5 has been tried so far, so your reports decide what gets fixed next.
Open the **Issues** tab of this repository, one report per game, with:
- the name of the game and where it comes from (Steam, Ubisoft, Epic...);
- your handheld, your graphics card, the system of your PC (Linux or Windows) and the NVIDIA driver version;
- what you see: crash, black screen, missing textures, stutters, low frame rate, and when it happens;
- a screenshot if you can.

Never post your pairing code or the `.cle` files: they are your keys. Games blocked because of anti-cheat are blocked on purpose, please do not report them.

**Un souci dans un jeu ?** Dites-le-nous dans l'onglet **Issues**, un message par jeu, en français ou en anglais : nom du jeu, console, carte graphique, et ce qui se passe. Le but est d'en faire marcher le plus possible. Ne donnez jamais votre code ni vos fichiers `.cle`.
## Licence
Free for personal use. Reuse, modification, redistribution and resale require prior written permission. The source code is private: see LICENCE.txt. Third-party parts keep their own licences: see MENTIONS.txt.

Created with the help of Claude, an AI by Anthropic.

Not affiliated with ASUS, NVIDIA, AMD, Microsoft or Anthropic.