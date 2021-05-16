# Loading Assets

Gute supports loading assets you use in your game. Generally these should be loaded in [init](https://kevglass.github.io/gute/interfaces/game.html#init) but nothing prevents you loading them later.

## Images

The [Bitmap](https://kevglass.github.io/gute/interfaces/bitmap.html) class represents images that are loaded. Web compatible images (PNG, JPG, GIF) can be loaded and displayed using [drawBitmap](https://kevglass.github.io/gute/interfaces/graphics.html#drawbitmap)

## Sounds

The [Sound](https://kevglass.github.io/gute/interfaces/sound.html) class represents both music and sound effects loaded into the game using [loadSound](https://kevglass.github.io/gute/interfaces/gamecontext.html#loadsound) or [loadMusic](https://kevglass.github.io/gute/interfaces/gamecontext.html#loadmusic). Web compatible sound files (WAV, MP3) can be played through the [play method](https://kevglass.github.io/gute/interfaces/sound.html#play).

The only difference between loading with `loadSound` and `loadMusic` is how the audio is treated when you try to play multiple buffers. If the sound is music then only one sound loaded as music will be played at a time - and it'll be looped. If you load with `loadSound` then sounds are independent and can played at the same time.

## Fonts

The (Font)[https://kevglass.github.io/gute/interfaces/font.html] class represents font glyph rendering. You can load a web compatible font (generally TTF) using [loadFont](https://kevglass.github.io/gute/interfaces/gamecontext.html#loadfont). This font can then be set into the graphics context with [setFont](https://kevglass.github.io/gute/interfaces/graphics.html#setfont) and used to render text. 

Gute disables anti-aliasing of fonts wherever possible to maintain that retro pixel heavy feel.

## Others

### Tileset

Tileset are a special cases of bitmap. They're used to cut an image into pieces, sometimes referred to as a sprite sheet. The gute implementation of tileset is very simple - it takes a tile width and height - then cuts the image into pieces and provides them as bitmaps to be drawn. Tileset is loaded from the `GameContext` and implemented in the [Tileset class](https://kevglass.github.io/gute/interfaces/tileset.html)
