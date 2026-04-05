# Zephyr Odyssey

An atmospheric side-scrolling adventure built with Python and Pygame.

Guide the rider through a frozen descent, survive the avalanche, activate gravity nodes, and push through a second act filled with cavern hazards, cutscenes, and a final escape sequence.

## Highlights

- Two playable levels with distinct pacing and visual themes
- Double jump movement and limited-ammo rock shooting
- Avalanche pressure, checkpoint progression, and story cutscenes
- Level 2 hazards including boulders, bugs, crystals, lasers, and portals
- Animated menus, pause/settings screens, credits, and HUD systems
- Particle effects, procedural backgrounds, and dynamic audio playback

## Controls

- `Space`: jump and double jump
- `F`: shoot rocks
- `Up` / `Down`: move through menus
- `Left` / `Right`: adjust volume in settings
- `Enter`: select or confirm
- `Esc`: go back or pause

## Run Locally

1. Install Python 3.11 or newer.
2. Install Git LFS and fetch the media assets:

   ```bash
   git lfs install
   git lfs pull
   ```

3. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch the game:

   ```bash
   python Main.py
   ```

## Dependencies

- `pygame`
- `opencv-python`
- `numpy`
- `Pillow`

## Project Layout

- `Main.py`: game bootstrap and main loop
- `player.py`, `terrain.py`, `obstacle.py`: core gameplay systems
- `ui.py`, `hud.py`: menus and on-screen UI
- `video_player.py`: cutscene playback with OpenCV
- `assets/`: sprites, audio, backgrounds, and video cutscenes

## Credits

Built by Group 32:

- Ayaan Minhas
- Muhammad Noorullah Baig
- Ajneya Lal
- Amal Djasreel bin Amril

The in-game credits also acknowledge the supporting tools, libraries, and asset pipeline used to build the project.
