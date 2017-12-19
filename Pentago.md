# Pentago
## Not that easy as you think!
Pentago is a simple, diverting game with similarities to the Austrian "vier gewinnt".

## Rules
The rules are very simple. Two players alternately place their symbol (a cross or a circle) at any free place. The first one who has five of his symbols in a row is the glorious winner! Looks easy, does it?

But there is one additional rule: after each placement the player must turn one of the four game areas around 90 degrees.

### Here is an example to make things clearer:
This is the game field at the start, before the first player places his symbol.
![Blank Game Field](https://github.com/rstropek-teaching/real-time-game-quiz-4ahif-valentin4ahif/blob/master/blanket.PNG)

Than the game starts: The first player presses at any free space to place a cross or a circle and chooses one of the four game areas which he would like to turn around 90 degrees.

Next, player two placed his symbol and turns any game field.

After a few minutes, the game could look like this:
![Field During Game](https://github.com/rstropek-teaching/real-time-game-quiz-4ahif-valentin4ahif/blob/master/beforeLastTurn.PNG)

Now keep in mind that the player with the green circle is on turn. Think of where he can place one more circle and which game area he has to turn to win the game.

In case you did not spot it, here is the solution:
![Before Last Turn](https://github.com/rstropek-teaching/real-time-game-quiz-4ahif-valentin4ahif/blob/master/duringGame.PNG)

He placed the circle near the right bottom of the fourth game field. Now, figure out which field he has to turn to finally win the game.

You were right! In this case, it is the same field he just places his circle.
Now the game is over, because the player has five of his in a row:
![Finished Game](https://github.com/rstropek-teaching/real-time-game-quiz-4ahif-valentin4ahif/blob/master/finishedGame.PNG)
## Technical concept
This application gets written in Typescript and HTML/CSS.
Additionally, to the basic functions of the script language, I will need some npm-packages who make it easier for me to code.
To see something on the screen, I use the SnapSVG library. Also, to recognise clicks at the screen I have to use the touch events from MDN.
The connection between the Clients and a Web Server are Web Sockets.
The hole application will run on the node.js engine.