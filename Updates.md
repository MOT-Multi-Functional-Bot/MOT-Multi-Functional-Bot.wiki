# Planing

Within the first week, the planning and the structure of the project was put in the foreground. At the beginning the different programming languages were compared in which one could write a Telegram bot, the closer choice thereby vile on Deno and Python. Finally, Python was chosen, because the community and the quality of the available libraries are more mature as the current state of the art. 
After determining the programming language, the basic construct of the Telegram bot was written, which means that the bot can already be accessed via the Telegram application, although it cannot yet fulfill any functionalities at this point.
In addition, a sack overflow issue has already been opened and petitioned by the community as part of the planning process. ([Stack Overflow Issue](https://stackoverflow.com/questions/71111739/is-there-a-way-to-block-commands-in-a-telegrambot-for-a-certain-time))


For the planning of the project, it was decided that the team would split up. 
- @Lea-s develops a mini-game where you try to guess a number and only get the hint from the bot if the number you are looking for is smaller or larger than the given number. 
- @Natibckr develops a game in which you are given different emojis and have to guess the title of a movie.
- @Fulachs will implement the game Worlde in the course of the project, in which you try to find a searched word within five attempts.
- @Nowo2000 is developing the game TicTacToe, where the user can play against the bot. 

# Implementation

After the planning phase, the individual members started to implement the individual functionalities. The Worlde game, the Numberguessing game and the Movieguessing game were successfully implemented. However, there were problems with the implementation of the TicTacToe game. At the moment, it is only possible to play the TicTacToe game if you start the system locally and enter the data manually in the console, as it is not yet possible to pass on the user's input from Telegram to the programme in such a way that it can be processed properly.

For a proper solution of this problem by means of the open source community, an issue was created which specifies the error.
([TicTacToe Issue](https://github.com/NoWo2000/MOT-Multi-Functional-Bot/issues/4))

After the functional games ran successfully, they were merged into the main branch and published with a release.

Furthermore, it was considered what happens when the bot is used by several users simultaneously. It turned out that the one allocated CPU core is divided by the number of users, and thus the performance suffers depending on the CPU from a number of 10 users. So one possibility for the future would be to extend the code so that the users are collected in groups of ten and a new process is started for them. With 20 players, this would be 2 processes with 10 threads each.
