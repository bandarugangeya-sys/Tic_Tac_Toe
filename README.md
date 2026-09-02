🎮 Tic Tac Toe Game in Java

📌 Project Overview

This project is a console-based Tic Tac Toe game developed using Java. The application allows two players to play the classic 3×3 Tic Tac Toe game through a command-line interface. Players take turns placing their symbols (X and O) on the board by entering slot numbers. The system validates inputs, updates the board, detects winners, and handles draw situations automatically.

The project demonstrates the implementation of game logic, user input handling, arrays, loops, exception handling, and conditional statements using Core Java.

---

 🚀 Features

* Two-player gameplay (X and O)
* Interactive console-based interface
* Dynamic 3×3 game board display
* Input validation for invalid entries
* Prevention of duplicate slot selection
* Automatic winner detection
* Draw game detection
* Exception handling using InputMismatchException
* Turn-based gameplay management

---

🛠️ Technologies Used

* Java
* Arrays
* Scanner Class
* Exception Handling
* Loops and Conditional Statements
* Methods and Functions
* Core Java Collections Utility (Arrays Class)

---

 📂 Project Modules

1. Board Management

* Creates and maintains a 3×3 game board using a String array.
* Displays the current board after every move.

2. Player Turn Management

* Alternates turns between Player X and Player O.
* Ensures fair gameplay throughout the session.

3. Input Validation

* Validates user input range (1–9).
* Handles non-numeric inputs using exception handling.
* Prevents players from selecting already occupied positions.

4. Winner Detection

Checks all possible winning combinations:

* 3 Rows
* 3 Columns
* 2 Diagonals

Declares the winner when three matching symbols are found.

5. Draw Detection

* Determines when all board positions are occupied.
* Declares the game as a draw if no winner exists.

---

🎯 Game Workflow

1. The game starts with an empty 3×3 board.
2. Player X begins the game.
3. Players enter a slot number (1–9).
4. The board is updated with the player's symbol.
5. The system checks for a winner after every move.
6. If no winner exists, the next player takes a turn.
7. The game ends when:

   * A player wins, or
   * All slots are filled resulting in a draw.

---

 🧠 Concepts Implemented

* Arrays
* Methods
* Loops
* Conditional Statements
* Exception Handling
* User Input Processing
* Game Logic Design
* Problem Solving

---

📈 Learning Outcomes

Through this project, I gained hands-on experience in:

* Designing game logic using Java
* Handling user interactions through the console
* Validating and processing user inputs
* Implementing winner-checking algorithms
* Applying exception handling techniques
* Building complete Java applications using Core Java concepts

---

🔮 Future Enhancements

* Graphical User Interface (GUI) using Java Swing
* Single-player mode with AI opponent
* Score tracking system
* Multiplayer network support
* Game restart option
* Enhanced board visualization

---
 ▶️ Sample Output

text
Welcome to 3x3 Tic Tac Toe.

| 1 | 2 | 3 |
| 4 | 5 | 6 |
| 7 | 8 | 9 |

X will play first.

Enter slot number: 5
Enter slot number: 1
...

Congratulations! X has won!
```

 ✅ Conclusion

The Tic Tac Toe Game is a beginner-friendly Java project that demonstrates the practical application of Core Java concepts, logical thinking, input validation, exception handling, and game development techniques through an interactive command-line application.
