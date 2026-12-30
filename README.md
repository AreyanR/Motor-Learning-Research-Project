# Motor Learning Research Project

A hardware-driven research experiment for studying how people learn fine motor skills, built for the Action Control Lab at the University of Oregon.

Participants press a force-sensing pad to steer a flying dinosaur along curved paths. The harder they press, the more it moves, so doing well takes precise control of finger force. The task gets harder over 15 levels, which lets researchers follow how a person's control improves with practice.

| ![A dinosaur leaving a dotted trail as it flies toward a blue arc](imgs/preview1.png) | ![A later level with a snowy mountain background](imgs/preview2.png) |
| --- | --- |

## The device

<p align="center">
  <a href="https://www.blackboxtoolkit.com/psurp.html"><img src="imgs/psurp.png" alt="The PSURP response pad, a black box with five force-sensing buttons" width="340"></a>
  <br>
  <em>The PSURP response pad from Black Box Toolkit. Each button measures how hard it is pressed.</em>
</p>

The experiment uses two of the five buttons. One lifts the dinosaur, and the other moves it forward.

## What I built

- **Hardware link:** Python code that talks to the pad over a serial connection, zeroes all five sensors before play, and decodes the pad's compact base-71 messages into newtons.
- **Calibration screen:** researchers set the minimum and maximum force for each participant, so the task is fair for people with different hand strength.
- **Force-based movement:** each reading is scaled to the participant's own range and drives the movement, with gravity pulling the dinosaur back down.
- **Real-time scoring:** the game tracks how much of each arc the participant traces and turns it into an accuracy percentage.
- **A game engine inside PsychoPy:** PsychoPy is made for lab experiments, not games, so I built the physics, collision detection, side-scrolling camera and animation from scratch.
- **15 levels:** each has its own arc layout, with mostly custom assets.
- **Session records:** participant ID, session, date, score and accuracy are saved automatically.

## How a session works

1. **Reset and zero:** the pad is reset and its sensors are zeroed.
2. **Calibrate:** the researcher sets the participant's force range.
3. **Choose a mode:** Mode 1 controls height only. Mode 2 controls height and forward speed.
4. **Play:** the participant traces the arcs and reaches the goal within two minutes.
5. **Advance:** reaching the goal with enough accuracy unlocks the next level. Researchers can adjust the pass mark, which was designed around 80%.

The task was designed so it can also be used while participants receive transcranial brain stimulation.

## Built with

Python, PsychoPy, pySerial and the PSURP force pad.

## Run it

You need [PsychoPy](https://www.psychopy.org/) 2024.2.4 and a connected PSURP pad.

1. Open `Game/game.psyexp` in PsychoPy.
2. In the calibrator code, change `COM4` to the port your pad uses.
3. Set `win_threshold` to the accuracy you want participants to reach, such as `80`.
4. Run the experiment, then open the calibrator from the main menu before playing.

`PSURP/PSURP.psyexp` is a smaller program that shows live force readings, which is useful for checking the pad.

## Project structure

```
Game/
  game.psyexp     The experiment
  Assets/         Backgrounds, animation frames and sounds
PSURP/
  PSURP.psyexp    Pad connection test
```

## Author

Built by Areyan Rastawan for the Action Control Lab, University of Oregon. See more at my [portfolio](https://areyanr.github.io/Portfolio).
