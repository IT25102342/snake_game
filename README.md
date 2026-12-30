# Snake Game

A browser-based Snake game built with HTML, CSS, and JavaScript. The web version is responsive and can be played on desktop or mobile. It is deployed on Vercel as a static site.

## Features

- **Three starting difficulty levels:** Easy, Normal, and Hard.
- **Increasing challenge:** The snake speeds up after every five apples.
- **Desktop controls:** Move with the arrow keys.
- **Mobile controls:** Use the on-screen directional buttons.
- **Start, pause, resume, and restart:** Choose a difficulty before starting; restart after a game over with the Play Again button or the R key.
- **Score tracking:** See the current score and a highest score saved in the browser.
- **Sound effects:** Separate sounds for eating an apple, game over, and button clicks. The sound button mutes or enables the game sounds.
- **Custom visuals:** Grass playfield background, blue snake, and illustrated apple.
- **Collision detection:** The game ends when the snake hits a wall or itself.

## Difficulty and speed

Difficulty sets the starting movement interval:

| Difficulty | Starting interval |
| --- | ---: |
| Easy | 320 ms |
| Normal | 240 ms |
| Hard | 160 ms |

Every five apples, the interval decreases by 15 ms, making the snake move faster. The interval stops decreasing at 30 ms. Lower intervals mean faster movement.

## Controls

| Action | Control |
| --- | --- |
| Move | Arrow keys on desktop, or the on-screen direction buttons on mobile |
| Start | Select a difficulty and press **Start Game** |
| Pause or resume | Press the **Pause** or **Resume** button |
| Restart after game over | Press **R** or **Play Again** |
| Mute or enable sounds | Press the speaker button |

## Run the browser game locally

The browser version does not need a build step.

1. Open a terminal in the project folder.
2. Start a local web server:

       python -m http.server 8000

3. Open http://localhost:8000 in your browser.
4. Stop the server with Ctrl+C when you are finished.

## Run the original Pygame prototype

The repository also includes main.py, an earlier desktop version of the game. It requires Python and Pygame:

       python -m pip install pygame-ce
       python main.py

Vercel serves the browser version from index.html; it does not run main.py.

## Main JavaScript functions

- randomFood() chooses an empty grid cell for the next apple.
- drawGrassTexture() paints the grass image, with a procedural fallback.
- draw() renders the playfield, snake, apple, scores, and game-state overlays.
- moveSnake() advances the snake, checks collisions, handles apples and scores, and increases speed.
- resetGame() starts or restarts a round using the selected difficulty.
- togglePause() pauses or resumes the round.
- toggleSound() and updateSoundToggle() control sound playback and the speaker icon.
- playButtonSound() plays the button-click effect.

## Project files

- index.html — browser game, styles, and JavaScript
- grass-background.png — grass texture used by the game canvas
- eat_apple.mp3 — apple sound effect
- game_over.mp3 — game-over sound effect
- click-button.mp3 — button-click sound effect
- main.py — earlier desktop Pygame prototype

## Deployment

The browser game is a static site. Connect this GitHub repository to Vercel and deploy from the repository root; no build command is required.