What is the game: A Flappy bird like game, where the player must avoid incoming obstacles/enemies.

How do you win/lose: There is no way to win, you just survive for as long as possible. To lose you die by colliding with other objects.

What keys are used to play: W for up .

What vars, constants and functions are needed?:

Variables: playerYpos, playerSize(Const), playerYspeed, playerXpos(Const) (Only Yspeed will be needed since the player only needs to move up/down)
gameRun = true // this is for running game and game over

Array: Enemies (old multiple objects for enemy info)

Object:
enemy Enemy variables
enemyXpos, enemyYpos, enemySize, enemyXspeed (I will only be needing these axis because the enemy will have a fixed random y position and will move along the x axis)

Events: Keydown // runs keyPressed function
Keyup // runs keyPressed function

Functions:
Mainloop // runs 60 times per second basic runs game //if gameRun == true then run all functions inside it // if gameRun is false then display endgame score and username

playerMove // if keypressed == true (eg left_key) Then change playerYpos by playerYspeed

makeEnemy // get all enemy variables // create enemy object that holds variables // push enemy object into enemies array

drawEnemies //forEach loop through enemies array and draw using colorRect function

moveEnemies
//forEach loop through enemies array moving changing x and y pos (edit needed) // if touching player then set gamerun to false

drawText // puts text on screen for lose & score colorRect // draws rectangle gets x,y,w,h, color

Relevant implications:

Functionality- ensuring that the program functions consistently in all cases without bugs or ambiguity. This is to ensure the users can all consistently get the most out of the experience when playing the game. I provided instructions underneath the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed.

Aesthetics - ensuring that the game looks pleasing to the human eye. This is to ensure the user doesn't feel the game to be unplayable due to it's looks. I made the colours and shapes obvious so the user can differentiate them, e.g. making the player green and enemies red. I also made the background black so everything in the foreground stands out and is clear to see while not being harsh on the eyes/ blinding.