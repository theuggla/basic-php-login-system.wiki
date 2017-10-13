[List of test cases currently not working herehere](https://github.com/theuggla/basic-php-login-system/wiki/Work-In-Progress-(test-cases-currently-not-working))

## Test case 1.1, Initial navigation

Normal navigation to page, TicTacToe-options are shown to play new game or quit game.

### Input:
* Navigate to site.
### Output:

* The text  "Welcome to the TicTacToe-Game! Click on the square you want to play on. If you are logged in, the difficulty will be harder." is shown.
* Links "Play new game" and "Quit" are shown.
* TicTacToe-board is not shown

## Test case 1.2: Nothing happens when quitting if no game is going on

Make sure quitting cannot happen without ongoing game.

### Input:

* Testcase 1.1
* Press "Quit" link

### Output:
* Same as Testcase 1.1

## Test case 1.3: Start new game

Make sure board is displayed on new game start

### Input:

* Testcase 1.1
* Press "Play new game" link

### Output:
* Same as Testcase 1.1
* An empty 3x3 square consisting of buttons with no text is shown

## Test case 1.4: New game with ongoing game

Make sure new game starts even of old game is going on

### Input:
* Testcase 1.3
* Press a square on the game board
* Make sure it gets an 'X'
* Press "Play new game" link

### Output:
* Same as Testcase 1.3
* No square is marked

## Test case 2.1: Logged out game

Make sure logged out AI is predictable

### Input:
* Make sure you are logged out
* Testcase 1.3
* Press top left button
* Make sure it is marked by X

### Output:
* The top middle button is marked by O

## Test case 2.2: Logged in game

Make sure logged in AI is smarter

### Input:
* Make sure you are logged in
* Testcase 2.1

### Output:
* The middle row, middle button is marked by O

## Test case 2.3 : Game is remembered on page reload

Make sure game is remembered on page reload

### Test case 2.3.1: Still logged in after reload without resending information
### Input:
* Testcase 2.2
* Reload the page without entering any information. (Select URL and press enter)

### Output:
* Same as 2.2

### Test case 2.3.2: Still logged in after reload with resend of information (f5)
### Input:
* Testcase 2.2
* Reload the page without entering any information. (Resend POST information with f5)

### Output:
* Same as 2.2

### Test case 2.3.3: Still logged in after reload when resetting the URL
### Input:
* Testcase 2.2
* Reload the page by selecting the URL-bar and removing everything after the question-mark

### Output:
* Same as 2.2

## Test case 2.4: Game is reset if logged in mid - game

Make sure game is reset if user logs in in the middle of the game

### Input:
* Testcase 2.1
* Log in

Output:
* Same as 1.1

## Test case 3.1: Quit game

Make sure game is quit when pressing quit

### Input:
* Testcase 2.1
* Press "Quit" link

Output:
* Game board disappears

## Test case 3.2: Still quit on reload

Make sure game is still gone on reloaded page

### Input:
* Testcase 3.1
* Reload the page without entering any information. (Select URL and press enter)

### Output:
* Same as 3.1

## Test case 3.2: New game after quit has not saved information

Make sure new game is actually new after quitting

### Input:
* Testcase 3.1
* Press the "Play new game" link

### Output:
* An empty board is shown

## Testcase 4.1 User wins game - logged out

Make sure celebratory message is shown on win when logged out.

### Input:
* Testcase 2.1
* Get three in a row

### Output:
* Board disappears
* The message "Game over! You won!" is shown.
* The link "Play again?" is shown.

## Testcase 4.2 User wins game - logged in

Make sure celebratory message is shown on win when logged in.

### Input:
* Testcase 2.2
* Get three in a row

### Output:
* Board disappears
* The message "Game over! You won!" is shown.
* The link "Play again?" is shown.

## Testcase 4.3 AI wins game - logged out

Make sure failure message is shown on lose when logged  out.

### Input:
* Testcase 2.1
* Let the AI get three in a row

### Output:
* Board disappears
* The message "Game over! You lost!" is shown.
* The link "Play again?" is shown.

## Testcase 4.4 AI wins game - logged in

Make sure failure message is shown on lose when logged in.

### Input:
* Testcase 2.2
* Let the AI get three in a row

### Output:
* Board disappears
* The message "Game over! You lost!" is shown.
* The link "Play again?" is shown.

## Testcase 4.5 Game is draw - logged out

Make sure draw message is shown on lose when logged out.

### Input:
* Testcase 2.1
* Let no one get three in a row.

### Output:
* Board disappears
* The message "Game over! It's a draw!" is shown.
* The link "Play again?" is shown.

## Testcase 4.6 Game is draw - logged in

Make sure draw message is shown on lose when logged in.

### Input:
* Testcase 2.2
* Let no one get three in a row.

### Output:
* Board disappears
* The message "Game over! It's a draw!" is shown.
* The link "Play again?" is shown.

## Testcase 4.7 New game-link works

Make sure new game link works after game end.

### Input:
* Testcase 4.2
* Press the "Play again?" link

### Output:
* Same as Testcase 1.3

## Testcase 4.8 New game-link does not log us out

Make sure we are still logged in on new game.

### Input:
* Testcase 4.2
* Press the "Play again?" link

### Output:
* Same as Testcase 4.7
* Text "Logged in" is shown

## Testcase 4.9 AI stays clever on new logged in game

Make sure AI is still clever on new logged in game.

### Input:
* Testcase 4.2
* Press the "Play again?" link

### Output:
* Same as Testcase 2.2