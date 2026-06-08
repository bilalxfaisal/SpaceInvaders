# 🚀 Space Invaders – Classic Remake (SFML C++)

![C++](https://img.shields.io/badge/C%2B%2B-17-blue)
![SFML](https://img.shields.io/badge/SFML-2.6-green)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/license-MIT-yellow)

A modern recreation of the **classic Space Invaders arcade game** built with **C++** and **SFML**.  
Includes smooth animations, destructible shields, UFO bonus enemy, highscore tracking, and retro visuals.

---

## 🎮 Features
- **Player Shooter** with multiple lives.
- **Invader Formation** that speeds up and fires more often as enemies are destroyed.
- **Destructible Shields** that protect you but degrade with hits.
- **Bonus UFO Enemy** with random score rewards.
- **Pause Menu** with controls & rules.
- **Local Highscore System** saved to `highscore.txt`.
- **Retro Sound & Music** effects.
- **Dynamic Difficulty** for replay value.

---

## 📽️ Video Gameplay
Click the link below to check the gameplay!

https://youtu.be/50sy6Zrmryc

---

## 📂 Project Structure
```
Space-Invaders-Classic/
│── External/SFML               # External SFML files
│── Space Invaders/
|   │── Bullet.h                # Bullet logic & collisions
|   │── InvaderFormation.h      # Invader grid movement & drawing
|   │── Invaders.h              # Invader sprite & explosion logic
|   │── Shield.h                # Shield design & damage system
|   │── Shooter.h               # Player movement & life system
|   │── UFO.h                   # Bonus UFO logic
|   │── Source.cpp              # Main game loop
|   │── SpaceInvadersText.ttf   # Game font
|   │── highscore.txt           # Highscore storage
|   │── Sprites/                # Game sprites
|   │── Audio/                  # Sound effects & music
│── Invaders.sln                # Visual Studio Solution
│── README.md                   # This file
│── .gitignore                  # VS build exclusions
│── LICENSE                     # MIT license
```

---


## 🎯 Controls
| Action          | Key |
|-----------------|-----|
| Move Left       | ⬅️ Left Arrow |
| Move Right      | ➡️ Right Arrow |
| Shoot           | Spacebar |
| Pause / Resume  | Enter |
| Mute / Unmute   | M |
| Quit            | ESC |

---

## 🏆 Scoring
| Enemy   | Points |
|---------|--------|
| Octopus | 10     |
| Crab    | 20     |
| Squid   | 30     |
| UFO     | ???    |

### UFO Scoring & Extra Lives

#### UFO Scoring System
- The UFO appears at random intervals flying across the top of the screen.
- The points you get for shooting the UFO depend on your total number of shots fired.
- **300 points rule:**  
  You will get **300 points** if you hit the UFO exactly:
  - On your **23rd shot** after the game starts, and  
  - Then again **every 15 shots after that** (e.g., 38th, 53rd, 68th shot, etc.).
- For all other shots, the UFO will give a lower, random score (usually 50 or 100 points).
- Pro tip: Count your shots and time your hit when you're on a 300-point shot.

#### Extra Life Rule
- You gain **1 extra life** when your score reaches **1500 points**.
- This bonus is only awarded once per game, so use it wisely.

💡 *The fewer invaders remain, the faster they move and shoot!*\

---

## 🛠️ How to Build & Run

### ✅ Prerequisites
- C++17 compiler
- [SFML 2.5.1](https://www.sfml-dev.org/)
- Visual Studio 2019 or newer (recommended)

### 🏗️ Build Steps

1. Clone this repo:
   ```bash
   git clone https://github.com/bilalxfna/Space-Invaders-Classic.git
   cd Space-Invaders-Classic
   ```

2. Open `Invaders.sln` in Visual Studio

3. Make sure SFML is properly linked:
   - **Include directories** for `SFML/include`
   - **Library directories** for `SFML/lib`
   - Link against:
     ```
     sfml-graphics.lib
     sfml-window.lib
     sfml-system.lib
     sfml-audio.lib
     ```

4. Build the project (Debug or Release)

5. Play and enjoy!

---

## 📜 License

This project is licensed under the **MIT License**.

```
MIT License © 2025 Bilal  
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files...
```

See [LICENSE](./LICENSE) for full terms.

---

## 🙌 Credits

- 🎨 Game Design & Code: **Bilal**
- 🎵 Soundtrack: Public domain + personal edits
- 💻 Framework: [SFML](https://www.sfml-dev.org/)
- 🎮 Inspired by: Classic Space Invaders (© Tomohiro Nishikado, Taito, 1978)



