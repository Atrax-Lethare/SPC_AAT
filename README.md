# SPC_AAT

"Snake Xenia": An arcade game application for a console version based on the C programming 
language. Its main aim is to recreate the classic gameplay experience associated with the retro 
"Snake Game" using a modern command line environment. The application is a good example 
implementation of procedural programming techniques and is based on the Windows API 
functions defined in the windows.h header file. The primary goal for the gamers revolves around 
guiding a snake character with a specified size in a defined grid area with "fruits," accumulating 
points along with increasing the size of the snake. 

From a technical point of view, the application is organized around a game loop with a 
distinctive separation of the rendering process, the management of user input, and game logic. 
To provide performance and rendering stability, the project uses a custom function called 
SetCursorPosition instead of the screen erase function, thus removing the flicker effect that is a 
common problem in console graphics. The game logic uses an array (tailX, tailY) to keep record 
of the coordinates of the snake’s body in a shifting manner that follows the path of the head as 
the entity grows. 

The interface is interactive in nature and responds to user input through asynchronous 
management of user input accomplished through _kbhit() and _getch() functions in order to 
facilitate control without blocking using the regular WASD keys. The system has accurate 
algorithms that regularly monitor the snake’s positions in relation to the walls of the boundaries 
and its body to indicate the "Game Over" condition. "Snake Xenia" adequately depicts basic 
computer science principles of array manipulation, geometry of coordinates, use of enumerated 
data types, and management of infinite loops using flags. 
