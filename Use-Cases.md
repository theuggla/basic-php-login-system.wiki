# UC1 Start game of TicTacToe

## Main scenario

1. Starts when a user loads the site.
2. System presents the choice to start a game of TicTacToe.
3. User chooses to start new game.
4. System displays a TicTacToe-board.

## Alternate Scenarios

3a. User chooses to quit game.
1. Nothing happens.  

4a. User already has a game going on
1. System replaces the current board with a blank board.

# UC2 Play game of TicTacToe

## Preconditions

A user has started a game. Ex. UC1

## Main scenario
1. Starts when a user has chosen to play the game when logged out
2. The user clicks on the top left square
3. The system puts an x on that square
4. The system puts an o on the square next to it
5. Step 3 and 4 repeat until either player has 3 in a row or all squares are filled.

## Alternate Scenarios

1a. Starts when a user has chosen to play the game when logged in
1. The user clicks on the top left square
2. The system puts an x on that square
3. The system puts an o on the square in the middle of the board
4. Step 5 of main scenario

# UC2 Quit game of TicTacToe

## Preconditions

A user is playing a game. Ex. UC2

## Main scenario

1. Starts when a user no longer wants to play the game
2. The system present a quit game option
3. User tells the system he wants to quit.
4. System removes the board.

# UC4 End game of TicTacToe

A user is playing a game. Ex. UC2

## Main scenario
1. Starts when a player has selected three squares in a row
2. The system removes the board and notifies the user of who won
3. The system presents a choice to play again
