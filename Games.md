# Number Game 1️⃣2️⃣3️⃣
In the Number Game, the user can guess a number selected by the MOT. The user has an infinite amounts of attempts to guess the number, if he guesses the number the MOT will show the needed attempts.

To start a Number Game, use `/numbergame`. The Bot will then choose a number in the range of 1-100.

To guess a number, use `/numb` followed by your guess: `/numb 42`.

If the user wants to set a new the number range for the MOT, use `/newnum` and a new range: `/newnum 1000`. The MOT will then select a new number in the given range.
The user can only select a new range once every game. After the new number was set, the number of tries will be reset.

To stop a running Number Game, use `/stopnumbergame`.




# Movie Guessing Game 🐼👊

The Movie Guessing Game is a game in which the User is provided a string of Emojis and has to guess the correct movie title. For this implementation the user can choose between to game play modes:

`/Easy`: In this mode the user has one guess and gets provided with 3-4 answer options through the keyboard (!! Does not work for the web application of telegram!!) and has to pick one of them

`/Hard`: In this mode the user has to guess the correct movie title with a free text input field and gets no further tips. Also, the user is only allowed five guesses

After choosing the play mode the user gets provided with the string and depending on the play mode has 1-5 guesses to guess the movie title correctly. The user does not need any special command to submit guesses.

If the user desires to stop the game before it is finished, the command:

`/stopgame`: stops the game immediately

can be used.




# Wordle  🟩🟪⬛

In Wordle you need to guess a word, which consists of five letters. There are a total of six attempts for each word. With each guess the player receives feedback about his guess in the form of different colored boxes. Green boxes are letters on the right position, purple boxes represent letters in the word, but at the wrong position, and finally black boxes represent letters that are not in the word.

Get instruction on how to play using `/howto`.

To start a game, use `/wordle`.

To take a guess, use `/guess` followed by the word i.e. `/guess apple`.

With `/stats` you can see how you performed while playing the game!

Use `/stop` to pause a running game.

# TicTacToe ⭕ ❌

**TicTacToe is currently not running in the main branch because of issues. To start a Version of TicTacToe locally see [TicTacToe](https://github.com/NoWo2000/MOT-Multi-Functional-Bot.git)**

TicTacToe is currently still under development, as there are some problems with the implementation of the input of commands. 
At the moment, the game can be started exactly once per user with the command 

`/tic` and ended again with the command 

`/stop`. During a game session, the command 

`/guess` can be used to specify the position on which the player would like to place his or her symbol, whereby it should be noted that the input corresponds to the following norm {0-2},{0-2}.
Currently, it is not possible to process the input of the `/guess` command properly.
