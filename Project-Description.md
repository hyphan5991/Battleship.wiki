Welcome to the Battleship wiki!

# Project 2 – Battleship Game

In this project you will create a Java program to implement a simple interactive game that challenges the user to locate and destroy enemy surface ships by guessing the location of the ships hidden randomly on a rectangular game board.

* You can work on this project alone or with one partner. However, in case you are working with a partner, only ONE of you should submit your solution to Moodle, with both your names and x500s placed in a "group.txt" file in the root of your project. See the Moodle submission instructions here https://ay15.moodle.umn.edu/mod/page/view.php?id=1005748.
* In addition to this writeup, it is suggested that you check the forums (and post in them) should you have any questions as other students may have the same question too. 
* The project is due Wednesday, March 2, 2016 at 11:55 PM.

# The Game Basics and Its Representation

## Here's a list of the features that your game should have:

1. The rectangular game board (must be represented in your program as a 2-dimensional array) is sized by the user at the start of a game.
2. A ship will consist of three consecutive (vertical or horizontal, but not diagonal) board locations chosen randomly by your program at start-up. The locations of the ships will be indicated in the 2-dimensional array.  Be careful that ships do not get positioned partially off the board!  See item 4 below for the number of ships to include.
3. In addition to the hidden ships, there should also be randomly placed mines on the board. If the user hits a mine, the user will get a message that a mine exploded and the user will be charged an extra turn.  Be sure that mines and ships are not placed in the same board locations!  See the next item for the number of mines to include.
4. The board size is minimally 3 X 3 (9 locations), and the maximum size is 10 X 10 (100 locations). For board sizes containing between 9 and 16 locations, 1 ship and 1 mine should be hidden, for board sizes containing between 17 and 36 locations, 2 ships and 2 mines should be hidden, and for board sizes containing more than 36 locations, 3 ships and three mines should be hidden.
5. The user should be told how many ships are hidden once the board dimensions are entered by the user, but the locations are not revealed to the user.
6. The user is given as many chances as needed to locate and sink the ships.  However, the objective is to sink the ships in as few moves as possible.
7. On each turn, the user should enter a set of board coordinates. If the location specified by the coordinates entered is occupied by a ship, this is considered a "hit." If the coordinates do not correspond to a location that is occupied by a ship, the turn is a "miss." 
8. A ship is sunk when all three of the ship's (consecutive) board locations have been selected ("hit") by the user. The game is over when all ships have been sunk.
9. The program should keep score by tracking the total number of attempts it takes until the ships are sunk. If the user selects the same coordinates more than once, each subsequent selection of previously selected coordinates counts as two turns instead of one (because it is a waste of ammunition). 
For example: if the player targets (5,5), it counts as 1 turn. But if the player targets (5,5) again during the game, it counts as 2 turns each time (after the first) it is targeted.  In addition, if the user hits a mine, it counts as 2 turns because there is a one-turn penalty for hitting a mine.
10. After each turn, the program should notify the user of hit/miss, a redundant strike, and total score so far. Like in golf, lower scores are better.
11. Save the best score (lowest) the player has achieved. If I play a game and beat it in 12 turns, the next time I play, it should say "Best Score: 12" when I play again. The default should be "Best Score: Not Set".
12. There needs to be a “test/debug” mode that can be selected by the user at the start of the game.  If in test/debug mode, the board will be displayed along with the ship and mine locations at the start of each game  Normally, this information is hidden from the user, but for testing and debugging purposes it is necessary to see where the ships and mines are located in order to verify that the program is working correctly.  An optional enhancement is to include a verbose mode where the board configuration is displayed after each “hit” (not miss) to show how the hit was represented on the ship.
Finally, when the ships are eventually sunk, the program must indicate that the game is over and show the final score (based on number of guesses as explained above). A nice additional feature (not required) is to ask the use if he would like to play again after the game is over by entering "yes" or "no."

# Additional Implementation Requirements and Some Hints

* At each turn within a game, the user will be prompted to enter a row and a column, and given a chance to enter them. You should do error checking to see if the coordinates are within the game board, but no other validation is needed. Assume that the input will be two integers, example: "1 5" is entered by the player. (You've done this in the labs before.). It is up to you to decide how you will use the array to represent to represent the board.  How will you use the game board array represent a ship, a hit, and a mine?  Will the user will enter coordinates that begin from 0..n-1 or 1..n. Please mention in the program greeting what the corner coordinates are.  For example, "The upper left coordinates in my awesome battleship game are (1,1), so enter moves between (1, 1) and (n, n).”
* After each turn, your program should give an additional hint to the user in the following situations:
*If a shot is within 1 square (1 location) in either direction, but not diagonal, of a part of a ship, print: "A Miss, but Very Close"
*If a shot is within 2 squares in either direction, but not diagonal, of a part of a ship, print: "A Miss, but Close” Here is an illustration:
                        (The ship is labelled with 's', hits within one location are labeled as 'a', and hits within two locations are labeled as 'c')

                                                   c   c   c
                                                   
                                                   a   a   a

                                           c   s   a   a   a   s   c 

                                                   a   a   a

                                                   c   c   c


Hint: Create a BattleShipBoard class that has a constructor that builds the board and completes all moves. But, leave I/O and user inputer to a main driver program.
Hint: The BattleShipBoard(m, n) constructor should initialize the board (of size m x n) and place the ships. Should there be a default constructor? If so, what should it do?
Hint: Use the same 2-dimensional array to keep track of hits, misses, and duplicate attack locations in addition to the ship locations.
Hint: Other than the 2-dimensional array, very few additional variables should be required to keep track of the game state. But, a point total variable should be maintained.
Note: Your final version of the project should be in such a way that clicking the run button in Eclipse would allow us to play your epic battleship game.

# Random Positioning of the Ships

To have your program place the ships randomly when a new game begins, use the Math.random() and perhaps Math.floor() methods from the Math class. Recall, they work as follows:

* Math.random() returns a double in the range 0.0 <= x < 1.0
* Math.floor(double) returns largest whole value less than the argument. For example, Math.floor(7.838) is 7.0.

Using random(), floor() and some simple math, you can produce random integers in the range 0 through n. You can use this location as the center of the ship; then since the ship occupies three consecutive board locations, you can randomly decide whether to arrange the remaining two locations of the ship above and below or left and right of the center location. This will also be subject to keeping all of the ship on the board (this is a game of battleships, we can't have a half a ship on the board and the other half someplace else). So, be careful not allow ships to be partially off the game board. 

The positioning part of your program will need to take care that the ships are not positioned in such a way that any part of the ships overlap each other. Placing the ships is likely to be the most challenging part of this project.

# What to Turn In

Testing will need to be extensive enough to show that all features work and to verify that ships are properly randomly positioned. For demonstration purposes, print out the ships' locations immediately even though this would not normally be part of the production game. So, having an option in your code to turn on or off the printing of the location of the ships is recommended as it makes it easier for you to see if your ship is placed correctly, and for us to grade. Place all files in a .ZIP file as you've done in the previous labs. To your positions!
