# Soft Corners

**Author:** Vinícius de Souza Bispo

Rounded corners for every window in GNOME Shell, with one shader effect, the native shadow and no trail with wobbly windows.

## Description

Soft Corners is a native GNOME Shell extension that rounds the corners of normal windows and dialogs. A single shader effect is applied directly to each window, with no extra actors for shadows, borders or masks, so nothing lags behind a window while it moves or deforms.

The native shadow is kept and reshaped to follow the curve, instead of sticking out as a square around it. The effect also works with wobbly windows: the window bends already rounded.

By default the corners match macOS windows: a 10 px radius with continuous corners, which ease into the curve. The radius goes from 0 to 48 px and looks the same size at any monitor scale.

Choose which corners to round, adjust the smoothness, and add a border with your own width and color. Maximized and fullscreen windows stay square by default; maximized, tiled and dialog windows each have their own setting, and any app can be added to the exceptions. Every setting applies instantly.
