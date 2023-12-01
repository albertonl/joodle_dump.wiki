In the source code of Joodle Dump, we have defined a set of macros to avoid unnecessary repetition of hardcoded values in the code and possible conflicts with non-updated sections of the code. The value of these macros may be modified at the user's discretion, bearing in mind that it might alter the program's overall functionality.

### `WIDTH`

_Default value: 480_

The width of the window (in pixels).

### `HEIGHT`

_Default value: 640_

The height of the window (in pixels).

### `BLOCK_MAXN`

_Default value: 50_

The maximum number of blocks that can be displayed on the screen at the same time. Lowering this value might make it impossible to move between platforms, and on the other hand, increasing it may flood the screen with blocks.

### `JUMP_HEIGHT`

_Default value: 150_

The maximum height of a single jump (in pixels). This value corresponds to the amplitude of the sinusoidal function that is in charge of calculating the movement across the Y-axis.

## Function-like macros

### `height(x)`

Used for getting the height of the sprite as a simpler alternative to using `player->h` every time.

```c
#define height(x) x->h
```

### `width(x)`

Used for getting the width of the sprite as a simpler alternative to using `player->w` every time.

```c
#define width(x) x->w
```