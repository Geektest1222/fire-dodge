# Fire Dodge — Assets Folder

Replace these files with your own images:

| File             | What it is                          | Recommended size  |
|------------------|--------------------------------------|-------------------|
| background.png   | Full screen background image         | 1920 x 1080 px    |
| character.png    | Player sprite (or sprite sheet)      | 64 x 64 px/frame  |
| fireball.png     | Falling fireball image               | 128 x 128 px      |

## Sprite sheet support

If your character.png is an animated sprite sheet (multiple frames side by side),
open index.html and update the SPRITE config near the top of the <script>:

  const SPRITE = {
    frameCount:  6,      // how many frames total
    frameWidth:  64,     // width of ONE frame in pixels
    frameHeight: 64,     // height of ONE frame in pixels
    fps:         8,      // animation speed
  };

## Fallback

If any image is missing or fails to load, the game automatically falls back
to the built-in drawn shapes so nothing breaks.

## Supported formats

.png  .jpg  .jpeg  .gif  .webp
