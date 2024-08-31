# Scripting

Click Storm embeds [Rhai](https://rhai.rs/book/language/) as the scripting language for custom input manipulation. It is a JavaScript-like language and has a lot of features out of the box; click storm has an API which is accessed in Rhai.

## Click Storm API

> [!NOTE]
> The API is still under development

Mouse coordinates use (0, 0) as the top-left corner of the screen and are always positive.

- `new_click_storm()`: Create a new Click Storm object
  - `.click_at(x, y, mouse_button)`: Clicks with the mouse button at the given X/Y coordinates
  - `.click_within(x, y, width, height, mouse_button)`: Clicks at a random coordinate within the given area. The X/Y coordinates specify the upper left corner of the area.
  - `.move_mouse_to(x, y)`: Move the mouse to the specified X/Y
  - `.add_position(x, y)`: Add the X/Y to the current mouse position
    - Positive numbers move the mouse right/down, negative numbers move left/up.
  - `.get_mouse_position()`: Get the current mouse position.
  - `.scroll(amount)`: Scrolls the mouse wheel by the amount multiplied by 15 degrees
  - `.drag_to(x, y, mouse_button)`: Presses the mouse button, then moves the mouse to the X/Y location before releasing
  - `.drag_from_to(x1, y1, x2, y2, mouse_button)`: Moves the mouse to X1/Y1, presses the mouse button, and drags to X2/Y2 before releasing the button. Absolute coordinates are used.
  - `.drag_from_to_rel(x1, y1, x2, y2, mouse_button)`: Moves the mouse to X1/Y1, presses the mouse button, and drags to X2/Y2 before releasing the button. Absolute X1/Y1, relative X2, Y2.
  - `.set_key(key, direction)`: Sets the state of a key using the direction
  - `.get_screen_size()`: Gets the screen size object
    - `.width()`: Screen width
    - `.height()`: Screen height
    - `.center()`: Screen center
  - `.rand_range(min, max)`: Generates a random value between min-max inclusive (min..=max)
  - `.rand_range_excl(min, max)`: Generates a random value between min-max exclusive (min..<max)
  - `.rand_bool()`: Generates a random true/false value at a 50% probability
  - `.rand_bool(probability)`: Generates a random true/false value with the given probability (0.0-1.0)
