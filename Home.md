**ColorFill - yet another Flood-It clone (game and solver algorithm)**

The game called Flood-It has been around for some years. There are many
clones and variants available for desktop and mobile platforms.

The game board is a grid of squares, colored at random in multiple colors. In each
move the player changes the color of the "start square" (top left corner) and
all squares of the same color that are connected to it. The objective is to
fill the entire grid in a single color using as few moves as possible.

This program, ColorFill, is yet another clone of this game. It includes an
interactive GUI mode which lets you play the puzzles and explore the solutions
that its integrated solver algorithms have found.

The program also has a dedicated "solver mode" that uses the algorithms to
solve two competition tasks that I've found on the internet:
- "Programming Challenge 19" (1000 14x14 boards; see directory pc19)
- "Code Golf 26232" (100000 19x19 boards; see directory codegolf26232)

Java SE Runtime Environment (JRE version 8 or newer) is required to run
this program. You can download Java [here (oracle.com)](https://www.oracle.com/java/technologies/javase-downloads.html) or [here (adoptopenjdk.net)](https://adoptopenjdk.net/).

### [Download ColorFill 1.3.1 (2020-12-19)](https://github.com/smack42/ColorFill/releases/download/1.3.1/ColorFill_1.3.1.zip)

Find the list of new features and other changes on the [releases page](https://github.com/smack42/ColorFill/releases).

Here are some screenshots.

[![screenshot of a 14x14 game in progress](https://github.com/smack42/ColorFill/wiki/v0.1.12_a_game14.png)](v0.1.12_a_game14.png)  
**Your Game**: click the colored buttons 1-6 to fill the area starting at the top left corner

[![screenshot of a 14x14 solver solution being shown](https://github.com/smack42/ColorFill/wiki/v0.1.12_b_solution14.png)](v0.1.12_b_solution14.png)  
**Computed Solution**: look at the steps the computer has found

[![screenshot of settings dialog](https://github.com/smack42/ColorFill/wiki/v0.1.12_c_settings.png)](v0.1.12_c_settings.png)  
**Settings**: change size and starting position of the game; choose your color scheme

[![screenshot of a 25x25 game in progress](https://github.com/smack42/ColorFill/wiki/v0.1.12_d_game25.png)](v0.1.12_d_game25.png)  
**Your game**: now playing a larger board and starting at the central position, using a hint
