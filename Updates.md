# Planning

Within the first week, the planning and the structure of the project was put in the foreground. At the beginning the different programming languages were compared in which one could write a Telegram bot, the closer choice thereby vile on Deno and Python. Finally, Python was chosen, because the community and the quality of the available libraries are more mature as the current state of the art.
After determining the programming language, the basic construct of the Telegram bot was written, which means that the bot can already be accessed via the Telegram application, although it cannot yet fulfill any functionalities at this point.
In addition, a sack overflow issue has already been opened and petitioned by the community as part of the planning process. ([Stack Overflow Issue](https://stackoverflow.com/questions/71111739/is-there-a-way-to-block-commands-in-a-telegrambot-for-a-certain-time))

For the planning of the project, it was decided that the team would split up.

- @Lea-s develops a mini-game where you try to guess a number and only get the hint from the bot if the number you are looking for is smaller or larger than the given number.
- @Natibckr develops a game in which you are given different emojis and have to guess the title of a movie.
- @Fulachs will implement the game Wordle in the course of the project, in which you try to find a searched word within five attempts.
- @Nowo2000 is developing the game TicTacToe, where the user can play against the bot.

For the further course of the implementation, the following structure was used as a guideline so that the project can be expanded systematically and in a structured way.

![image](https://user-images.githubusercontent.com/56127795/161095862-ab9ecc22-f042-49db-9322-7a84e5a25b4a.png)

# Implementation

After the planning phase, the individual members started to implement the individual functionalities. The Wordle game, the NumberGuessing game and the MovieGuessing game were successfully implemented. However, there were problems with the implementation of the TicTacToe game. At the moment, it is only possible to play the TicTacToe game if you start the system locally and enter the data manually in the console, as it is not yet possible to pass on the user's input from Telegram to the program in such a way that it can be processed properly.

For a proper solution of this problem by means of the open source community, an issue was created which specifies the error.
([TicTacToe Issue](https://github.com/NoWo2000/MOT-Multi-Functional-Bot/issues/4))

**Update:** The game TicTacToe has been implemented in full functionality and tested for errors.

After the functional games ran successfully, they were merged into the main branch and published with a release.

Furthermore, it was considered what happens when the bot is used by several users simultaneously. It turned out that the one allocated CPU core is divided by the number of users, and thus the performance suffers depending on the CPU from a number of 10 users. So one possibility for the future would be to extend the code so that the users are collected in groups of ten and a new process is started for them. With 20 players, this would be 2 processes with 10 threads each.
([Multiprocessing Issue](https://github.com/NoWo2000/MOT-Multi-Functional-Bot/issues/53))

The following illustration shows a section of how the individual branches were used to put the project together like a puzzle.

![image](https://user-images.githubusercontent.com/56127795/158974400-48281aac-6fe4-4f12-9b04-a67cf9afc5fe.png)


To ensure that the user has a perfect user experience, all possible commands of the MOT have also been inserted so that they are always displayed to the user. 


<img src="https://user-images.githubusercontent.com/56127795/161210305-275948c0-701b-4cd7-a6b9-28e134c6c825.png" width="310" height="672" />



# Testing

As with the rest of the project, an orderly and consistent structure for testing should be established. A “testing” directory was created with subfolders that have a uniform naming convention (test_FEATURE/GAME) and in these folders there is a test_FILENAME.py file for each file in which the unit tests for a file are located.

![image](https://user-images.githubusercontent.com/56127795/158973937-7e8085bd-da32-4249-8575-7932658c2660.png)


Overall, various tests have been implemented and realized at the current time. Overall, all of these tests have been implemented and successfully completed.


![t1](https://user-images.githubusercontent.com/56127795/161097556-97f0cd59-383b-4c14-98d0-95d0541e67db.png)
![t2](https://user-images.githubusercontent.com/56127795/161097560-aeca5f41-e122-4495-b98a-60426e85d5df.png)

