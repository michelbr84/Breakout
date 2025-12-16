# Breakout

A comprehensive Java implementation of the classic arcade game **Breakout**, built using the ACM Java Task Force library. This version includes enhanced gameplay mechanics, power-ups, audio effects, and a unique "Funk" mode.

## Quick Setup

If you’ve done this kind of thing before:

```bash
git clone https://github.com/michelbr84/Breakout.git
```
or
[https://github.com/michelbr84/Breakout.git](https://github.com/michelbr84/Breakout.git)

Get started by creating a new file or uploading an existing file. We recommend every repository include a README, LICENSE, and .gitignore.


## Features

### Gameplay Enhancements
*   **Physics-based Deflection:** Hitting the ball with the edges of the paddle changes its angle, giving the player more control.
*   **Progressive Difficulty:** The ball gradually speeds up as gameplay continues.
*   **Combo System:** Score higher points by breaking multiple bricks in a single turn without touching the paddle.
*   **3D Visuals:** Bricks and buttons utilize `G3DRect` for a textured, 3D appearance.

### Power-Ups
Randomly dropped from bricks, catch these with your paddle to activate:
1.  **Paddle Size Increase:** Doubles the paddle width.
2.  **Paddle Size Decrease:** Halves the paddle width (Watch out!).
3.  **Extra Life:** Grants an additional life.
4.  **Ball Speed Up:** Increases game speed.
5.  **Ball Slow Down:** Slows down the ball for easier control.
6.  **Fireball Mode:** The ball turns red and burns straight through bricks without bouncing back!

### Game Controls & UI
*   **Interactive Buttons:**
    *   **Pause:** Pause and resume the game at any time.
    *   **Mute:** Toggle all game sounds on/off.
    *   **Funk Mode:** A visual treat that makes the paddle and ball flash random colors for a "disco" effect.
*   **Status Displays:** Real-time tracking of Score, Lives Left, and Bricks Remaining.

## Audio
The game features a complete soundscape including:
*   Paddle bounce effects
*   Distinct brick breaking sounds (randomized)
*   Power-up collection chimes
*   Life lost sound effects
*   Special "Fireball" audio loop

## How to Run

### Prerequisites
*   Java Development Kit (JDK) installed on your system.

### Compiling
Open your terminal or command prompt in the project directory and run:

```bash
javac Breakout.java
```

*Note: You may see warnings regarding deprecated API calls (AudioClip), but these can be safely ignored for running the game.*

### Running
Start the game with:

```bash
java Breakout
```

## Credits
Based on the classic Breakout assignment from the CS106A course, enhanced with custom features and mechanics. Uses the `acm.graphics` library.