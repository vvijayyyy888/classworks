COIN JUMPER - GDevelop Assignment 2 (3 difficulty levels)
=========================================================
Open game.json in GDevelop (File > Open), then press Preview. The game starts on the Menu scene.

Controls
  Menu:   press 1 / 2 / 3 (or click a level) to choose Easy, Medium or Hard
  Level:  Left / Right arrows to run, SPACE (or Shift) to jump
          GAME OVER -> RETRY and HOME buttons appear (click or tap them;
                       ENTER = retry, ESC = home also work)
          LEVEL COMPLETE -> goes back to the home page (Menu) after 2 seconds,
                       or click HOME straight away
          ESC   = back to the menu at any time
Goal: collect every coin to unlock the door, then touch the door. Avoid spikes and gaps.

Scenes
  Menu    Title, level choice (keyboard or mouse click).
  Easy    5 lives, 6 coins, 1 spike, no gaps in the ground, door on the ground.
  Medium  3 lives, 8 coins, 2 spikes, 1 gap (this is the original Level1 layout).
  Hard    2 lives, 10 coins, 2 spikes + 2 MOVING spikes, 2 gaps, 60-second timer,
          door on the highest platform.

How the levels differ (in variables and events)
  Lives and TotalCoins are scene variables set per scene (5/6, 3/8, 2/10).
  Hard adds a TimeLeft scene variable: it drops by TimeDelta() every frame and is shown
  in TimeText; when it reaches 0, Lives is set to 0, which triggers GAME OVER.
  Hard adds a MovingSpikes object with object variables StartX and Range:
  X = StartX + Range * sin(TimeFromStart() * 2), so each spike slides back and forth.
  Touching it costs a life, the same as normal Spikes.

Rubric coverage (unchanged from the original, now in every level scene)
1. Organization & naming - Scenes Menu, Easy, Medium, Hard. Objects: Player, Ground,
   FloatingPlatform, Coin, Spikes, MovingSpikes, ExitDoor, Background, CoinsText,
   LivesText, LevelText, TimeText, MessageText, RetryButton, HomeButton. Every event group has a comment.
2. Player input & control - Platformer character behavior; sprite flips to face direction.
3. Interactions - Coin (collect), Spikes / MovingSpikes / falling (lose a life, respawn),
   ExitDoor (only opens when all coins are collected -> level complete).
4. Variables & state logic - Coins, TotalCoins, Lives, GameState, HurtTimer, SpawnX/Y, TimeLeft, WinTimer (2-second countdown back to the menu after a win).
5. Animation - Player Idle / Run / Jump / Hurt, Coin Spin, ExitDoor Locked -> Open.
6. Sound - background music once per scene (looped), jump, coin, hurt, win, game over.
