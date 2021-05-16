# The Basics

The core of Gute is based around you implementing a game class that will respond to lifecycle events and input from the player. The [gute.Game](https://kevglass.github.io/gute/interfaces/game.html) interface describes what you need to provide.

Gute assumes there is a canvas on your page, with a ID of "gamecanvas". Everything it does will be targeted on this canvas, so make sure yoiu addd one:
```
<canvas id="gamecanvas" width="320" height="240"></canvas>
````

# Starting a Game

Gute exports a single function to start running a game. Once you've implemented your game class you start the game by calling:

```
startGame(new MyGameClass());
```

This will start the game loop and, assuming you've added the game canvas as described above, start the input and rendering.

# Initialisation

`init(context: GameContext): void`

`init` is called at the start of the game and is your chance to load any images, sounds and other assets you need using the [GameContext](https://kevglass.github.io/gute/interfaces/gamecontext.html) load methods. These resources will be asynchronously and you can check the method allResourcesLoaded() on GameContext to check if they have been.

# Input Events

`onKeyDown(context: GameContext, key: string): void`

`onKeyUp(context: GameContext, key: string): void`

`onMouseDown(context: GameContext, x: number, y: number): void`

`onMouseUp(context: GameContext, x: number, y: number): void`

These methods are called when you player taps the screen, clicks the mouse button or presses a key. The position reported on the mouse events is in the coordinate space of your canvas so you can ignore anything thats scaled it in CSS etc. Keys are generally the direct string for the key but there are a few specials that are mapped in the [Keys Utility](https://kevglass.github.io/gute/classes/keys.html)

# Game Logic

`update(context: GameContext, delta: number): void`

`update` is called once per frame and provides you the time in milliseconds since the last update. This is where you should enact your game logic and data model changes.

# Game Rendering

`render(context: GameContext, g: Graphics): void`

`render` is called once per frame and is where you can update the visuals of your game using the passed [Graphics Object](https://kevglass.github.io/gute/interfaces/graphics.html). Graphics lets you render images, rectangles, fonts etc. 