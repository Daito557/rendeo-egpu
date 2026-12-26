# Rendeo eGPU - boost your ROG Ally with your own PC's graphics card

### [Download the beta / Télécharger la bêta (0.1)](https://github.com/Daito557/rendeo-egpu/releases/tag/v0.1-beta)

**GPU over IP for DirectX 11 games: the game runs on the ROG Ally, a remote NVIDIA GPU in your own PC renders it over Wi-Fi.**

**Early beta, version 0.1.** A wireless external GPU for Windows handheld gaming PCs: the game runs on the handheld, your home PC's graphics card draws it, and the picture comes back over your Wi-Fi.
This is not remote desktop: the game stays on your device.

## How can I get more performance on a ROG Ally?
Usual ways: update drivers, use Turbo mode on the charger, lower the settings, turn on FSR, or plug in an external GPU.
Rendeo explores another one: borrowing the graphics card of a PC you already own, without a dock or a cable. Measured so far in one game, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme + RTX 4060 over 5 GHz Wi-Fi): about 60 to 95 rendered frames per second depending on the scene, no generated frames. A same-scene comparison with the handheld alone has not been made yet.

## Comment booster sa ROG Ally ?
Rendéo sert à utiliser la carte graphique de **votre propre** PC depuis la console, par le Wi-Fi de la maison, sans boîtier ni câble.
Le jeu tourne sur la console ; la carte du PC dessine, et l'image revient sur la console. Mesuré pour l'instant dans un seul jeu, Far Cry 5 (ultra, 1280x1024, ROG Ally Z1 Extreme et RTX 4060 en Wi-Fi 5 GHz) : environ 60 à 95 images calculées par seconde selon l'endroit, aucune image inventée. La comparaison avec la console seule, au même endroit, reste à faire.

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

## Why should you trust us?
- **In the game folder:** Rendeo adds three files when the game starts and removes them when you quit. If a file with the same name is already there (a mod, for example), it stops and replaces nothing. If the handheld shuts down in the middle of a game, they are removed the next time you start a game with Rendeo.
- **In Windows:** no driver installed, nothing written to the registry, no administrator rights requested. The application is not code-signed, so Windows may show a warning.
- **On the network:** it connects only to your PC. No account, no ads, no statistics sent.
- **The code:** your PC creates it, and it holds the PC's address and a secret. At each connection, both sides prove that they know the secret without sending it. The game data itself is not encrypted.
- **The source code is private by choice**, to keep control of the project. You cannot read the program yourself; if that bothers you, it is better not to install it.
- **Check your files:** download them only from this repository and compare their SHA-256 (`Get-FileHash` on Windows, `sha256sum` on Linux).

| File (0.1 beta) | SHA-256 |
|---|---|
| Rendeo-Console.zip | `cab0981492744bfa7f60e0b43def7ac262ee433bdbf3aa754520d7a15b17335b` |
| Rendeo-PC.tar.gz | `33191e56d36436befc02ec09b990d7ade8cba34fefdb78464de6fd50589a0aaf` |

**En français :** Rendéo pose trois fichiers à côté du jeu et les retire quand vous quittez. L'application n'installe aucun pilote, n'écrit pas dans le registre et se connecte seulement à votre PC. Le code source est privé par choix. [Explications complètes en français](https://daito557.github.io/rendeo-egpu/fr/#confiance).

## A game does not work? Tell us
The goal is to support as many games as possible, one after another. Only Far Cry 5 has been tried so far, so your reports decide what gets fixed next.
Open the **Issues** tab of this repository, one report per game, with:
- the name of the game and where it comes from (Steam, Ubisoft, Epic...);
- your handheld, your graphics card, your Linux version and NVIDIA driver version;
- what you see: crash, black screen, missing textures, stutters, low frame rate, and when it happens;
- a screenshot if you can.

Never post your pairing code or the `.cle` files: they are your keys. Games blocked because of anti-cheat are blocked on purpose, please do not report them.

**Un souci dans un jeu ?** Dites-le-nous dans l'onglet **Issues**, un message par jeu, en français ou en anglais : nom du jeu, console, carte graphique, et ce qui se passe. Le but est d'en faire marcher le plus possible. Ne donnez jamais votre code ni vos fichiers `.cle`.
## Licence
Free for personal use. Reuse, modification, redistribution and resale require prior written permission. The source code is private: see LICENCE.txt. Third-party parts keep their own licences: see MENTIONS.txt.

Created with the help of Claude, an AI by Anthropic.

Not affiliated with ASUS, NVIDIA, AMD, Microsoft or Anthropic.