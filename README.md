# 🎮 Tic Tac Toe Web Application

A simple and interactive **Tic Tac Toe Game** built using **HTML, CSS, and JavaScript**. The application supports both **Player vs Player** and **Player vs Computer** game modes with automatic winner and draw detection.

---

## 🚀 Features

✅ Player vs Player Mode

✅ Player vs Computer Mode

✅ Interactive Game Board

✅ Real-Time Winner Detection

✅ Draw Detection

✅ Restart Game Functionality

✅ Responsive Design

✅ Smooth Hover Effects

---

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)

---

## 📂 Project Structure

```text
Tic-Tac-Toe/
│
├── index.html
└── README.md
```

---

## 🎯 How to Play

1. Open the application in your browser.
2. Choose a game mode:

   * Player vs Player
   * Player vs Computer
3. Click on any empty cell to make your move.
4. The game automatically checks for:

   * Winner
   * Draw
5. Click the **Restart Game** button to start a new match.

---

## 🧠 Game Logic

### Winning Combinations

The game checks the following winning patterns:

```javascript
[
 [0,1,2],
 [3,4,5],
 [6,7,8],
 [0,3,6],
 [1,4,7],
 [2,5,8],
 [0,4,8],
 [2,4,6]
]
```

### Game State Management

* Stores moves in an array.
* Prevents overwriting occupied cells.
* Alternates turns between players.
* Stops the game after a win or draw.

### Computer Opponent

* Randomly selects an available empty cell.
* Automatically plays as **O**.
* Makes a move after the player's turn.

---

## 📸 Preview

### Home Screen

Add your screenshot here:

```text
images/tic-tac-toe-preview.png
```

---

## 💡 Key Concepts Implemented

* DOM Manipulation
* Event Handling
* Arrays and Loops
* Conditional Statements
* Game State Tracking
* Responsive Web Design

---

## 🔮 Future Enhancements

* Difficulty Levels (Easy / Medium / Hard)
* AI using Minimax Algorithm
* Scoreboard Tracking
* Sound Effects
* Dark Mode
* Online Multiplayer Support

---

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/tic-tac-toe.git
```

2. Open the project folder

```bash
cd tic-tac-toe
```

3. Run the project

```bash
Open index.html in your browser
```

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a Pull Request

---

## ⭐ Show Your Support

If you like this project, please give it a ⭐ on GitHub.

---

## 👨‍💻 Author

**Bimlesh Kumar**

Aspiring Full Stack Developer

GitHub: https://github.com/your-github-username

LinkedIn: https://linkedin.com/in/your-linkedin-profile
