# **2048 Game — Vanilla JavaScript Implementation**

[**Demo Link**](https://rkoltunov.github.io/game-2048/)

---

## **Project Description**

This project is a browser-based implementation of the classic **2048** puzzle game using pure JavaScript (ES6+). The game challenges players to combine numbered tiles on a 4×4 grid to reach the value of 2048. It demonstrates skills in DOM manipulation, event handling, game logic, and dynamic UI updates.

---

## **Key Features**

- Responsive 4×4 game board
- Keyboard arrow control for all four directions
- Automatic merging of identical adjacent tiles
- Random placement of new tiles (2 or 4, with 10% probability for 4)
- Win detection when tile reaches 2048
- Game over detection when no valid moves remain
- Real-time score tracking
- Start and Restart functionality with dynamic UI updates

---

## **Game Class API**

The core logic is implemented in the `Game` class located in `src/modules/Game.class.js`.

Required methods:
```js
constructor(initialState?)
getState()
getScore()
getStatus()
moveLeft()
moveRight()
moveUp()
moveDown()
start()
restart()
```
These methods are used for state management, movement logic, and game control.

---

##  **Technologies Used**

- JavaScript (ES6+)

- HTML / CSS

- SCSS (optional)

- DOM Manipulation

- Keyboard Event Handling

---

##  **Installation**

```bash
# 1. Clone the repository
git clone https://github.com/your-username/game-2048.git

# 2. Navigate to the project folder
cd 2048-game

# 3. Install dependencies
npm install

# 4. Start the development server
npm start