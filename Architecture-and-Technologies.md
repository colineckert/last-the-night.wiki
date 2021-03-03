## Architecture and Technologies

This project will be implemented using the following technologies:
* Javascript
* HTML5
* CSS3
* Canvas
* Babel/Webpack

JavaScipt will be used for game logic, with the `player.js` housing player movement code and `enemy.js` responsible for enemy vector movement as well as their `aliveState` (`true` or `false`).

`light.js` used to house the flashlight damage logic. `batteryState` will use `setTimeout` to update the flashlight battery status bar as time progresses. Light pulses will subtract a set amount of battery and update `batteryState` when called.

`game.js` will keep track of all the objects in the game and delegates rendering of individual objects to the objects themselves, each of which will have its own #draw method. `game_view.js` will be responsible for rendering the game area view, as well as `Win` and `Lose` splashes, to the DOM. 

Player and enemy characters, levels, and effects will be drawn using HTML5 Canvas, with all styling housed in `master.css`.