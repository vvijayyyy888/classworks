COIN JUMPER - GDevelop Assignment 2 (3 difficulty levels)
=========================================================
Open game.json in GDevelop (File > Open), then press Preview. The game starts on the Menu scene.

Controls
  Home:   PLAY (or Enter) opens the level select
  Level select: press 1 / 2 / 3 (or click a level) to choose Easy, Medium or Hard; BACK / Esc = home
          FULL SCREEN button (or F anywhere) = switch full screen on / off
          HOW TO PLAY button = instructions screen
          SETTINGS button   = Sound effects ON/OFF, Music ON/OFF and the game description
          (Settings also opens during a level: SETTINGS at the top of the screen pauses the level;
           BACK or Esc returns to it.)   M = mute / unmute everything
  Level:  Left / Right arrows or A / D to run, UP arrow, W, SPACE or Shift to jump
          GAME OVER -> RETRY and HOME buttons appear (click or tap them;
                       ENTER = retry, ESC = home also work)
          DOOR     -> with all coins collected, touch the open door: the player steps
                       into the doorway and fades out, then the NEXT LEVEL starts
                       (Easy -> Medium -> Hard)
          AFTER HARD -> "ALL LEVELS COMPLETED!" with a HOME button
          ESC   = back to the menu at any time
Goal: collect every coin to unlock the door, then touch the door. Avoid spikes and gaps.

Screen
  The game fills the whole window (the fill runs every frame, so it also adapts when the
  window is resized or switched to full screen): at scene start the camera is centred on the 800x600 play
  area, the Background (and the dark Overlay used behind messages) is stretched to
  SceneWindowWidth(), extra Ground continues past the edges, and invisible Wall objects
  keep the player inside the play area.

Scenes
  Menu    Home page: PLAY, How to play, Settings, Full screen.
  LevelSelect  Easy / Medium / Hard (opened from PLAY).
  Settings   Sound effects / Music toggles, description and copyright (Aashish).
  HowToPlay  Goal, controls and hazards.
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

Sound, music and settings
  Global variables SoundOn and MusicOn (1 = on, 0 = off), switched in the Settings scene.
  Every PlaySound uses volume "N * GlobalVariable(SoundOn)". Music plays on channel 1 and its
  volume is set to 40 * MusicOn every frame. M flips both.
  Settings and HowToPlay scenes are opened with "Pause and start a new scene" (PushScene) and
  closed with "Stop and go back to previous scene" (PopScene), so a paused level resumes.

Rubric coverage (unchanged from the original, now in every level scene)
1. Organization & naming - Scenes Menu, LevelSelect, Easy, Medium, Hard, Settings, HowToPlay. Objects: Player, Ground,
   FloatingPlatform, Coin, Spikes, MovingSpikes, ExitDoor, Background, CoinsText,
   LivesText, LevelText, TimeText, RetryButton, HomeButton, CompleteText, NextText,
   GameOverText, AllDoneText, Overlay, Wall. Every event group has a comment.
2. Player input & control - Platformer character behavior; sprite flips to face direction.
3. Interactions - Coin (collect), Spikes / MovingSpikes / falling (lose a life, respawn),
   ExitDoor (only opens when all coins are collected -> level complete).
4. Variables & state logic - Coins, TotalCoins, Lives, GameState, HurtTimer, SpawnX/Y, TimeLeft, WinTimer (1.5-second door-entering animation before the next level).
   GameState: 0 playing, 1 entering the door, 2 game over, 3 all levels completed.
5. Animation - Player Idle / Run / Jump / Hurt, Coin Spin, ExitDoor Locked -> Open.
6. Sound - background music once per scene (looped), jump, coin, hurt, win, game over.
