# Math Demo Game

![Language: Java 19](https://img.shields.io/badge/Java-19-orange)
![Build: Maven](https://img.shields.io/badge/build-Maven-C71A36)

A console game for practising mental arithmetic. The player solves randomly generated problems, earns points for correct answers and moves up through levels of increasing difficulty.

This is an early Java project (2023), written to practise object-oriented structure, user input handling and game-loop logic.

---

## Features
- **Random problem generation:** operands between 20 and 70.
- **Two levels:**
  - **Level 1 — Addition:** 5 correct answers unlock the next level.
  - **Level 2 — Subtraction:** the two operands are always different.
- **Score tracking:** the current score is shown before every question.
- **Feedback** after every answer, with unlimited retries.
- **Exit at any time** by entering `0`.

## How to Play

```
Welcome To The Math-Game!
Give 1 to Start the Game or  0 to Stop the Game:
1
Score:0
34+51
Give the number:
85
You gave a correct result !
...
-----------Good job the next Game is Subtract-----------
```

Enter `1` to start, type the result of each problem and press **Enter**. Enter `0` to quit.

## Project Structure

```
src/main/java/org/example/
├── Main.java          # game loop, levels, scoring
├── SumRanNam.java     # addition problem generator
├── SubRanNam.java     # subtraction problem generator
└── ProlRanNam.java    # multiplication problem generator (prepared for a future level)
```

Each generator prints the problem and returns the correct result, so `Main` only has to compare it with the player's answer.

## Getting Started

**Requirements:** JDK 19 or newer, Maven 3.x

```bash
git clone https://github.com/MichalisPapa19/Math-Demo-Game.git
cd Math-Demo-Game
mvn compile
mvn exec:java -Dexec.mainClass=org.example.Main
```

Without Maven:

```bash
javac -d out src/main/java/org/example/*.java
java -cp out org.example.Main
```

## Roadmap
- [ ] Add a **multiplication level** using the existing `ProlRanNam` generator.
- [ ] Show a proper **end-of-game screen** after the last level.
- [ ] Handle invalid (non-numeric) input without crashing.
- [ ] Add a difficulty setting and a timer.
- [ ] Add unit tests for the problem generators.

## Author
**Michail Papaioannou**
GitHub: [@MichalisPapa19](https://github.com/MichalisPapa19)
