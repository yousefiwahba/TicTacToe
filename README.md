# Tic Tac Toe Game - Complete Documentation

## Table of Contents
1. [Minimax Algorithm Explanation](#minimax-algorithm)
2. [Project Overview](#project-overview)
3. [Dependencies and Setup](#dependencies-and-setup)
4. [Code Structure](#code-structure)
5. [Detailed Class Documentation](#detailed-class-documentation)
6. [Main Game Loop](#main-game-loop)
7. [Controls and Gameplay](#controls-and-gameplay)

---

## Minimax Algorithm

### Theoretical Foundation

The **Minimax algorithm** is a decision-making algorithm used in two-player, zero-sum games where one player's gain is another player's loss. It's designed to find the optimal move by assuming both players play perfectly.

#### Core Concepts

**Game Tree Structure:**
- The algorithm explores all possible future game states by creating a tree of moves
- Each node represents a game state
- Each branch represents a possible move
- Leaf nodes represent terminal states (win, loss, or draw)

**Players:**
- **Maximizing Player (Player 1 - Cross):** Tries to maximize the evaluation score
- **Minimizing Player (Player 2 - Circle/AI):** Tries to minimize the evaluation score

**Evaluation Scores:**
- `+1`: Player 1 (Cross) wins - favorable for maximizing player
- `-1`: Player 2 (Circle) wins - favorable for minimizing player  
- `0`: Draw - neutral outcome

### Algorithm Workflow

1. **Base Cases (Terminal States):**
   - If Player 1 wins → return +1
   - If Player 2 wins → return -1
   - If board is full (draw) → return 0

2. **Recursive Exploration:**
   - **Maximizing Player's Turn:**
     - Initialize `max_eval = -100` (worst possible score)
     - For each empty square:
       - Simulate placing Player 1's mark
       - Recursively call minimax as minimizing player
       - Keep track of the move that gives the highest evaluation
     - Return the maximum evaluation and corresponding best move
   
   - **Minimizing Player's Turn:**
     - Initialize `min_eval = 100` (worst possible score for minimizer)
     - For each empty square:
       - Simulate placing Player 2's mark
       - Recursively call minimax as maximizing player
       - Keep track of the move that gives the lowest evaluation
     - Return the minimum evaluation and corresponding best move

3. **Backpropagation:**
   - Evaluation scores bubble up from leaf nodes to root
   - Each level alternates between choosing maximum and minimum values

### Implementation in This Code

```python
def minimax(self, board, maximizing):
    # Terminal case checks
    case = board.final_state()
    
    if case == 1:
        return 1, None  # Player 1 wins
    if case == 2:
        return -1, None  # Player 2 wins
    elif board.isfull():
        return 0, None  # Draw
```

**Key Implementation Details:**

1. **Deep Copy Strategy:**
   ```python
   temp_board = copy.deepcopy(board)
   ```
   - Creates independent board copies for each simulation
   - Prevents modifications from affecting the actual game state
   - Allows exploration of multiple branches simultaneously

2. **Recursive Call Chain:**
   - AI calls minimax with `maximizing=False` (it's the minimizing player)
   - This triggers Player 1's turn (maximizing)
   - Which triggers Player 2's turn (minimizing)
   - Continues until reaching a terminal state

3. **Move Selection:**
   ```python
   if eval < min_eval:  # For minimizing player
       min_eval = eval
       best_move = (row, col)
   ```
   - Compares current evaluation with best found so far
   - Updates best move when better option is discovered

### Example Game Tree

```
Current State: AI's turn (minimizing)
Board: X _ _
       _ O _
       _ _ _

AI explores all possible moves:
├─ Move (0,1): X X _     → Recursively evaluate
│              _ O _
│              _ _ _
├─ Move (0,2): X _ X     → Recursively evaluate
│              _ O _
│              _ _ _
├─ Move (1,0): X _ _     → Recursively evaluate
│              O O _
│              _ _ _
└─ ... (continues for all empty squares)

Each branch explores Player 1's responses, which explore AI's responses,
until reaching game end. The AI selects the move with minimum evaluation.
```

### Why Minimax Works for Tic Tac Toe

1. **Complete Game Tree:** Tic Tac Toe has a finite, fully explorable game tree
2. **Perfect Information:** Both players can see the entire board state
3. **Deterministic:** No randomness involved in gameplay
4. **Optimal Play:** Against perfect play, the AI will never lose (best case: win, worst case: draw)

### Complexity Analysis

- **Time Complexity:** O(b^d) where:
  - b = branching factor (number of legal moves per state)
  - d = depth of the game tree (maximum moves until game end)
  - For Tic Tac Toe: approximately O(9!) in worst case, but pruned by terminal states

- **Space Complexity:** O(d) for the recursion stack depth

---

## Project Overview

This is a Tic Tac Toe game implementation using Python and Pygame that features three distinct gameplay modes:

1. **Player vs Player (PvP):** Two human players take turns
2. **Player vs Random AI:** AI makes random legal moves
3. **Player vs Minimax AI:** AI uses the minimax algorithm for optimal play

The game provides a graphical interface where players click to place marks, with visual feedback for wins and an option to switch between modes and restart.

---

## Dependencies and Setup

### Required Libraries

```python
import copy        # For deep copying board states in minimax
import sys         # For system exit functionality
import pygame      # For game graphics and event handling
import numpy as np # For board representation as 2D array
import random      # For random AI move selection
```

### Constants File

The code imports from a `constants.py` file which should contain:

```python
# Board dimensions
WIDTH = 600      # Window width in pixels
HEIGHT = 600     # Window height in pixels
ROWS = 3         # Number of rows in grid
COLS = 3         # Number of columns in grid
SQSIZE = WIDTH // COLS  # Size of each square

# Colors (RGB format)
BG_COLOR = (28, 170, 156)      # Background color
LINE_COLOR = (23, 145, 135)    # Grid line color
CIRC_COLOR = (239, 231, 200)   # Circle (O) color
CROSS_COLOR = (66, 66, 66)     # Cross (X) color

# Dimensions
LINE_WIDTH = 15    # Grid line thickness
CIRC_WIDTH = 15    # Circle line thickness
CROSS_WIDTH = 20   # Cross line thickness
RADIUS = 60        # Circle radius
OFFSET = 50        # Offset from square edges for drawing marks
```

### Pygame Initialization

```python
pygame.init()
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Tic Tac Toe")
screen.fill(BG_COLOR)
```

- Initializes Pygame library
- Creates display window with specified dimensions
- Sets window title
- Fills initial background color

---

## Code Structure

The project is organized into four main classes:

1. **Board:** Manages game state and win condition detection
2. **AI:** Implements artificial intelligence strategies
3. **Game:** Orchestrates gameplay, rendering, and user interaction
4. **Main Function:** Contains the main game loop

---

## Detailed Class Documentation

### Class: Board

The Board class encapsulates all logic related to the game board state, including marking squares, checking for wins, and managing empty squares.

#### Attributes

```python
self.squares: np.array
```
- 2D NumPy array of shape (3, 3)
- Values: `0` (empty), `1` (Player 1/X), `2` (Player 2/O)
- Represents the current state of the game board

```python
self.empty_sqrs: np.array
```
- Reference to `self.squares` array
- Note: This is redundant as it references the same object

```python
self.marked_sqrs: int
```
- Counter for total marked squares
- Range: 0 to 9
- Used to check for full board (draw condition)

#### Methods

##### `__init__(self)`

**Purpose:** Initializes a new board with all squares empty.

**Implementation:**
```python
def __init__(self):
    self.squares = np.zeros((ROWS, COLS))
    self.empty_sqrs = self.squares
    self.marked_sqrs = 0
```

**Details:**
- Creates 3x3 matrix filled with zeros
- Sets marked squares counter to 0
- Prepares board for a new game

---

##### `final_state(self, show=False)`

**Purpose:** Determines if the game has reached a terminal state (win condition).

**Parameters:**
- `show` (bool): If True, draws a line through winning marks

**Returns:**
- `0`: No winner yet (game continues)
- `1`: Player 1 (X) has won
- `2`: Player 2 (O) has won

**Implementation Logic:**

1. **Vertical Win Check:**
```python
for col in range(COLS):
    if self.squares[0][col] == self.squares[1][col] == self.squares[2][col] != 0:
```
- Checks each column for three matching marks
- Condition ensures marks aren't empty (≠ 0)

2. **Horizontal Win Check:**
```python
for row in range(ROWS):
    if self.squares[row][0] == self.squares[row][1] == self.squares[row][2] != 0:
```
- Checks each row for three matching marks

3. **Descending Diagonal Check:**
```python
if self.squares[0][0] == self.squares[1][1] == self.squares[2][2] != 0:
```
- Checks top-left to bottom-right diagonal

4. **Ascending Diagonal Check:**
```python
if self.squares[2][0] == self.squares[1][1] == self.squares[0][2] != 0:
```
- Checks bottom-left to top-right diagonal

**Visual Feedback (when show=True):**
- Calculates line start and end positions based on win type
- Draws colored line through winning marks
- Uses player-specific color (CROSS_COLOR or CIRC_COLOR)

**Example:**
```python
# Vertical win in column 1
iPos = (1 * SQSIZE + SQSIZE // 2, 20)  # Top center of column
fPos = (1 * SQSIZE + SQSIZE // 2, HEIGHT - 20)  # Bottom center
pygame.draw.line(screen, color, iPos, fPos, LINE_WIDTH)
```

---

##### `mark_sqr(self, row, col, player)`

**Purpose:** Places a player's mark on the board at specified coordinates.

**Parameters:**
- `row` (int): Row index (0-2)
- `col` (int): Column index (0-2)
- `player` (int): Player identifier (1 or 2)

**Implementation:**
```python
def mark_sqr(self, row, col, player):
    self.squares[row][col] = player
    self.marked_sqrs += 1
```

**Side Effects:**
- Modifies board state
- Increments marked squares counter
- No validation (assumes valid move)

---

##### `empty_sqr(self, row, col)`

**Purpose:** Checks if a specific square is available for marking.

**Parameters:**
- `row` (int): Row index (0-2)
- `col` (int): Column index (0-2)

**Returns:**
- `True`: Square is empty (value is 0)
- `False`: Square is already marked

**Usage:**
```python
if board.empty_sqr(2, 1):  # Check if bottom-middle is empty
    # Make move
```

---

##### `get_empty_sqrs(self)`

**Purpose:** Retrieves all currently empty squares on the board.

**Returns:**
- List of tuples: `[(row, col), ...]`
- Empty list if board is full

**Implementation:**
```python
def get_empty_sqrs(self):
    empty_sqrs = []
    for row in range(ROWS):
        for col in range(COLS):
            if self.empty_sqr(row, col):
                empty_sqrs.append((row, col))
    return empty_sqrs
```

**Example Output:**
```python
# For a board with 5 marks:
[(0, 1), (1, 2), (2, 0), (2, 2)]  # Four empty squares
```

**Use Cases:**
- AI move generation (both random and minimax)
- Checking available moves
- Minimax algorithm exploration

---

##### `isfull(self)`

**Purpose:** Determines if the board has no empty squares remaining.

**Returns:**
- `True`: All 9 squares are marked (draw condition if no winner)
- `False`: At least one square is empty

**Implementation:**
```python
def isfull(self):
    return self.marked_sqrs == 9
```

**Usage in Game Logic:**
- Combined with `final_state()` to detect draw
- Terminal condition for minimax algorithm

---

##### `isempty(self)`

**Purpose:** Checks if the board is in its initial state.

**Returns:**
- `True`: No marks on board
- `False`: At least one mark exists

**Implementation:**
```python
def isempty(self):
    return self.marked_sqrs == 0
```

**Note:** Currently unused in the game logic but useful for validation.

---

### Class: AI

The AI class implements two strategies for computer-controlled play: random move selection and optimal minimax-based decision making.

#### Attributes

```python
self.level: int
```
- AI difficulty level
- `0`: Random AI (makes random legal moves)
- `1`: Minimax AI (plays optimally)

```python
self.player: int
```
- AI's player identifier (default: 2)
- Determines which marks AI places (O/Circle)

#### Methods

##### `__init__(self, level=1, player=2)`

**Purpose:** Initializes AI with specified difficulty and player assignment.

**Parameters:**
- `level` (int, default=1): AI strategy selector
- `player` (int, default=2): Which player AI controls

**Default Behavior:**
- AI plays as Player 2 (circles/O)
- Uses minimax algorithm (level 1)

---

##### `rnd(self, board)`

**Purpose:** Selects a random legal move from available squares.

**Parameters:**
- `board` (Board): Current game board state

**Returns:**
- Tuple `(row, col)`: Random empty square coordinates

**Implementation:**
```python
def rnd(self, board):
    empty_sqrs = board.get_empty_sqrs()
    idx = random.randrange(0, len(empty_sqrs))
    return empty_sqrs[idx]
```

**Algorithm:**
1. Get all empty squares from board
2. Generate random index within valid range
3. Return the square at that index

**Characteristics:**
- Unpredictable gameplay
- Easy to beat
- Fast computation (no recursion)

---

##### `minimax(self, board, maximizing)`

**Purpose:** Implements the minimax algorithm to find the optimal move.

**Parameters:**
- `board` (Board): Current board state to evaluate
- `maximizing` (bool): 
  - `True`: Maximizing player's turn (Player 1)
  - `False`: Minimizing player's turn (Player 2/AI)

**Returns:**
- Tuple `(evaluation, move)`:
  - `evaluation` (int): Score of the best move (-1, 0, or 1)
  - `move` (tuple or None): Best move coordinates (row, col)

**Detailed Implementation:**

**1. Terminal State Checks:**
```python
case = board.final_state()

if case == 1:
    return 1, None  # Player 1 wins (maximize)
if case == 2:
    return -1, None  # Player 2 wins (minimize)
elif board.isfull():
    return 0, None  # Draw
```
- Checks for game-ending conditions
- Returns evaluation immediately if game is over
- No move needed for terminal states (None)

**2. Maximizing Player Logic (Player 1's Turn):**
```python
if maximizing:
    max_eval = -100  # Start with worst possible score
    best_move = None
    empty_sqrs = board.get_empty_sqrs()
    
    for (row, col) in empty_sqrs:
        temp_board = copy.deepcopy(board)  # Create independent copy
        temp_board.mark_sqr(row, col, 1)   # Simulate Player 1's move
        eval = self.minimax(temp_board, False)[0]  # Get opponent's response
        
        if eval > max_eval:  # Found better move
            max_eval = eval
            best_move = (row, col)
    
    return max_eval, best_move
```

**Process:**
- Tries to maximize evaluation score
- Simulates each possible move for Player 1
- Recursively evaluates opponent's best response
- Selects move with highest evaluation

**3. Minimizing Player Logic (Player 2/AI's Turn):**
```python
elif not maximizing:
    min_eval = 100  # Start with worst possible score for minimizer
    best_move = None
    empty_sqrs = board.get_empty_sqrs()
    
    for (row, col) in empty_sqrs:
        temp_board = copy.deepcopy(board)
        temp_board.mark_sqr(row, col, self.player)  # AI's mark
        eval = self.minimax(temp_board, True)[0]  # Get opponent's response
        
        if eval < min_eval:  # Found better move (lower is better)
            min_eval = eval
            best_move = (row, col)
    
    return min_eval, best_move
```

**Process:**
- Tries to minimize evaluation score
- Simulates each possible move for AI
- Recursively evaluates opponent's best response
- Selects move with lowest evaluation

**Key Insights:**
- Uses `copy.deepcopy()` to avoid modifying actual board
- Alternates between maximizing and minimizing
- Explores entire game tree to terminal states
- Guarantees optimal play (AI never loses with perfect opponent)

---

##### `eval(self, main_board)`

**Purpose:** High-level method that chooses and executes AI strategy based on difficulty level.

**Parameters:**
- `main_board` (Board): Current game board state

**Returns:**
- Tuple `(row, col)`: Coordinates of chosen move

**Implementation:**
```python
def eval(self, main_board):
    if self.level == 0:
        eval = 'random'
        move = self.rnd(main_board)
    else:
        eval, move = self.minimax(main_board, False)
    
    print(f'AI has chosen to mark the square in position {move} with an evaluation of {eval}')
    
    return move
```

**Behavior:**
- **Level 0:** Calls `rnd()` for random move
- **Level 1+:** Calls `minimax()` starting as minimizing player
- Prints AI decision to console for debugging
- Returns only the move (evaluation used for logging)

**Console Output Example:**
```
AI has chosen to mark the square in position (1, 1) with an evaluation of 0
```

---

### Class: Game

The Game class orchestrates all gameplay elements, managing the board, AI, player turns, rendering, and game state.

#### Attributes

```python
self.board: Board
```
- Instance of Board class
- Manages game state

```python
self.ai: AI
```
- Instance of AI class
- Controls computer player

```python
self.player: int
```
- Current player's turn
- `1`: Player 1 (X/Cross)
- `2`: Player 2 (O/Circle)

```python
self.gamemode: str
```
- Current game mode
- `'ai'`: Player vs AI
- `'pvp'`: Player vs Player

```python
self.running: bool
```
- Game state flag
- `True`: Game in progress
- `False`: Game ended (win or draw)

#### Methods

##### `__init__(self)`

**Purpose:** Initializes a new game with default settings.

**Implementation:**
```python
def __init__(self):
    self.board = Board()
    self.ai = AI()
    self.player = 1  # Player 1 starts
    self.gamemode = 'ai'
    self.running = True
    self.show_lines()
```

**Initialization Sequence:**
1. Creates fresh board
2. Creates AI with default settings (minimax, Player 2)
3. Sets starting player to 1 (X always starts)
4. Sets default mode to AI
5. Sets game as running
6. Draws initial grid lines

---

##### `make_move(self, row, col)`

**Purpose:** Executes a move for the current player.

**Parameters:**
- `row` (int): Row index (0-2)
- `col` (int): Column index (0-2)

**Implementation:**
```python
def make_move(self, row, col):
    self.board.mark_sqr(row, col, self.player)
    self.draw_fig(row, col)
    self.next_turn()
```

**Action Sequence:**
1. Marks the board at specified position
2. Draws the visual mark (X or O)
3. Switches to next player

**Note:** No validation performed (assumes valid move)

---

##### `show_lines(self)`

**Purpose:** Draws the 3x3 grid lines on the screen.

**Implementation:**
```python
def show_lines(self):
    screen.fill(BG_COLOR)  # Clear screen
    
    # Vertical lines
    pygame.draw.line(screen, LINE_COLOR, (SQSIZE, 0), (SQSIZE, HEIGHT), LINE_WIDTH)
    pygame.draw.line(screen, LINE_COLOR, (WIDTH - SQSIZE, 0), (WIDTH - SQSIZE, HEIGHT), LINE_WIDTH)
    
    # Horizontal lines
    pygame.draw.line(screen, LINE_COLOR, (0, SQSIZE), (WIDTH, SQSIZE), LINE_WIDTH)
    pygame.draw.line(screen, LINE_COLOR, (0, HEIGHT - SQSIZE), (WIDTH, HEIGHT - SQSIZE), LINE_WIDTH)
```

**Visual Structure:**
```
┌─────┬─────┬─────┐
│     │     │     │
├─────┼─────┼─────┤
│     │     │     │
├─────┼─────┼─────┤
│     │     │     │
└─────┴─────┴─────┘
```

**Details:**
- Two vertical lines (at x = 200 and x = 400 for 600px width)
- Two horizontal lines (at y = 200 and y = 400 for 600px height)
- Creates 9 equal squares

---

##### `draw_fig(self, row, col)`

**Purpose:** Draws the appropriate mark (X or O) in the specified square.

**Parameters:**
- `row` (int): Row index (0-2)
- `col` (int): Column index (0-2)

**Implementation:**

**Drawing a Cross (Player 1):**
```python
if self.player == 1:
    # Descending line (\)
    start_desc = (col * SQSIZE + OFFSET, row * SQSIZE + OFFSET)
    end_desc = (col * SQSIZE + SQSIZE - OFFSET, row * SQSIZE + SQSIZE - OFFSET)
    pygame.draw.line(screen, CROSS_COLOR, start_desc, end_desc, CROSS_WIDTH)
    
    # Ascending line (/)
    start_asc = (col * SQSIZE + OFFSET, row * SQSIZE + SQSIZE - OFFSET)
    end_asc = (col * SQSIZE + SQSIZE - OFFSET, row * SQSIZE + OFFSET)
    pygame.draw.line(screen, CROSS_COLOR, start_asc, end_asc, CROSS_WIDTH)
```

**Cross Drawing Logic:**
- Two lines forming an X shape
- OFFSET provides margin from square edges
- Both lines drawn in CROSS_COLOR with CROSS_WIDTH thickness

**Drawing a Circle (Player 2):**
```python
elif self.player == 2:
    center = (col * SQSIZE + SQSIZE // 2, row * SQSIZE + SQSIZE // 2)
    pygame.draw.circle(screen, CIRC_COLOR, center, RADIUS, CIRC_WIDTH)
```

**Circle Drawing Logic:**
- Center calculated as midpoint of square
- Drawn with specified RADIUS
- CIRC_WIDTH determines line thickness (hollow circle)

**Coordinate Calculation Example:**
```python
# For square at row=1, col=1 (center square) with SQSIZE=200:
# Cross descending line:
start = (1*200 + 50, 1*200 + 50) = (250, 250)
end = (1*200 + 200 - 50, 1*200 + 200 - 50) = (350, 350)

# Circle center:
center = (1*200 + 100, 1*200 + 100) = (300, 300)
```

---

##### `next_turn(self)`

**Purpose:** Switches the current player to the opponent.

**Implementation:**
```python
def next_turn(self):
    self.player = self.player % 2 + 1
```

**Logic:**
- `1 % 2 + 1 = 2` (Player 1 → Player 2)
- `2 % 2 + 1 = 1` (Player 2 → Player 1)

**Elegant Toggle:** Uses modulo arithmetic to cycle between 1 and 2.

---

##### `change_gamemode(self)`

**Purpose:** Toggles between AI and PvP modes.

**Implementation:**
```python
def change_gamemode(self):
    self.gamemode = 'ai' if self.player == 'pvp' else 'pvp'
```

**Note:** There's a bug in this implementation. It should be:
```python
def change_gamemode(self):
    self.gamemode = 'ai' if self.gamemode == 'pvp' else 'pvp'
```
The current code compares `self.player` (int) with `'pvp'` (string), which will always be False, so it always switches to `'pvp'`.

---

##### `isover(self)`

**Purpose:** Checks if the game has ended (win or draw).

**Returns:**
- `True`: Game is over
- `False`: Game continues

**Implementation:**
```python
def isover(self):
    return self.board.final_state(show=True) != 0 or self.board.isfull()
```

**Conditions for Game Over:**
1. `final_state(show=True) != 0`: Someone has won
   - Also draws winning line as side effect
2. `board.isfull()`: Draw (all squares filled, no winner)

**Note:** Calls `final_state()` with `show=True` to display winning line.

---

##### `reset(self)`

**Purpose:** Resets the game to initial state for a new round.

**Implementation:**
```python
def reset(self):
    self.__init__()
```

**Effect:**
- Re-initializes entire Game instance
- Creates new board and AI
- Resets player to 1
- Clears screen and redraws grid
- Sets game to running state

**Note:** Simple but effective; could be optimized by just resetting attributes rather than full re-initialization.

---

## Main Game Loop

### Function: main()

**Purpose:** Contains the primary game loop that handles events, updates game state, and renders graphics.

**Structure:**

```python
def main():
    # Object initialization
    game = Game()
    board = game.board
    ai = game.ai
    
    # Main event loop
    while True:
        # Event handling
        # AI move execution
        # Display updates
```

### Initialization Phase

```python
game = Game()
board = game.board
ai = game.ai
```

- Creates Game instance
- Stores references to board and AI for convenience
- Initializes Pygame display with grid

### Main Loop Components

#### 1. Event Processing

```python
for event in pygame.event.get():
```
Iterates through all pending Pygame events (clicks, key presses, window close).

**Event Types Handled:**

##### Quit Event
```python
if event.type == pygame.QUIT:
    pygame.quit()
    sys.exit()
```
- Triggered by clicking window close button
- Cleanly exits Pygame and terminates program

##### Keyboard Events
```python
if event.type == pygame.KEYDOWN:
```

**Key 'G' - Change Gamemode:**
```python
if event.key == pygame.K_g:
    game.change_gamemode()
```
- Toggles between AI and PvP modes
- Note: Currently buggy due to gamemode toggle implementation

**Key 'R' - Restart Game:**
```python
if event.key == pygame.K_r:
    game.reset()
    board = game.board
    ai = game.ai
```
- Resets game state
- Updates local references to new board and AI instances
- Allows starting fresh game without closing window

**Key '0' - Random AI:**
```python
if event.key == pygame.K_0:
    ai.level = 0
```
- Switches AI to random mode
- AI will make random legal moves
- Easier difficulty for players

**Key '1' - Minimax AI:**
```python
if event.key == pygame.K_1:
    ai.level = 1
```
- Switches AI to minimax mode
- AI plays optimally
- Challenging difficulty (perfect play)

##### Mouse Click Events
```python
if event.type == pygame.MOUSEBUTTONDOWN:
    pos = event.pos  # Get click coordinates
    row = pos[1] // SQSIZE  # Convert to row index
    col = pos[0] // SQSIZE  # Convert to column index
```

**Coordinate Conversion:**
- `event.pos` returns `(x, y)` pixel coordinates
- Integer division converts pixels to grid indices
- Example: Click at (350, 450) with SQSIZE=200
  - `row = 450 // 200 = 2`
  - `col = 350 // 200 = 1`
  - Result: bottom-middle square

**Move Validation and Execution:**
```python
if board.empty_sqr(row, col) and game.running:
    game.make_move(row, col)
    
    if game.isover():
        game.running = False
```

**Conditions:**
1. Square must be empty
2. Game must be running (not ended)

**Actions:**
1. Execute move (mark board, draw figure, switch turn)
2. Check if game ended
3. If ended, set `running` to False (prevents further moves)

---

#### 2. AI Move Execution

```python
if game.gamemode == 'ai' and game.player == ai.player and game.running:
    pygame.display.update()  # Refresh display before AI move
    
    row, col = ai.eval(board)  # AI calculates move
    game.make_move(row, col)   # Execute AI move
    
    if game.isover():
        game.running = False
```

**Execution Conditions:**
- Game mode is 'ai' (not PvP)
- Current turn belongs to AI player
- Game is still running

**AI Move Sequence:**
1. Update display (shows player's move before AI responds)
2. AI evaluates board and selects move
3. Execute AI's move
4. Check if AI's move ended the game
5. If ended, stop game

**Timing Note:** Display update before AI move ensures player sees their move before AI responds, improving user experience.

---

#### 3. Display Update

```python
pygame.display.update()
```

**Purpose:**
- Refreshes the entire display window
- Makes all drawing operations visible
- Called every loop iteration

**What Gets Updated:**
- Grid lines (from initialization or reset)
- Player marks (X's and O's)
- Winning line (if game ended)

---

### Main Function Execution

```python
main()
```

**Starting
