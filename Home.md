Welcome to the bubble-spinner-game wiki!

Bubble spinner is a classic 2D game where players shoot bubbles.
Single bubbles are catapulted against a cluster of bubbles of assorted colors.
3 or more of the same color will destroy the bubble.

Functionality & MVP

In Bubble-Spinner, user will be able to:
* Aim by changing directions of the bubble-launcher (Mouse hover)
* Shoot bubble to eliminate same-colored bubbles (Mouse right-click) 

It will be a clone of the game below:
http://www.bubblegame.org/bubble-spinner.php

Key MVPs will be:
* Player can aim and launch bubbles
* Player-launched bubbles are appended to the big-bubble-block upon contact
* Bubbles will pop if there are 3 or more of the same color-suited bubbles neighboring each other

* Big-bubble-block spins in accordance with the laws of physics upon impact

Bonus feature:

* Players can choose the shape of big-bubble-block (triangle, square, octagon, hexagon, etc)

Implementation Timeline
* Day 1: Create ball class and add appropriate properties of the ball
* Day 2: Implement code for ball collision
* Day 3: Implement code for physics of bubble spinner (acceleration, drop, etc)
* Day 4: Work on CSS and making the layout look nice & pretty
* Day 5: Work on bonus features

Technologies Used
* HTML 5 Canvas
* Javascript
* External library for game sound/audio implementation

We will use the browser DOM to display the game.
The app will user input by handling key events.


