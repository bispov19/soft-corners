<p align="center"><img src="icons/soft-corners-mark.svg" width="128" alt="Soft Corners icon"></p>

# Soft Corners

**Rounded corners for every window in GNOME Shell, with one shader effect, the native shadow and no trail with wobbly windows.**

| Rounded windows | Corner radius |
| --- | --- |
| ![Rounded corners on every window](store/screenshots/01-rounded-windows.png) | ![Without rounding, at 10 px and at 24 px](store/screenshots/02-corner-radius.png) |

| Border | Settings |
| --- | --- |
| ![Optional border along the rounded edge](store/screenshots/03-border.png) | ![Appearance settings](store/screenshots/04-preferences.png) |

## Description

Soft Corners is a native GNOME Shell extension that rounds the corners of normal windows and dialogs. A single shader effect is applied directly to each window, with no extra actors for shadows, borders or masks, so nothing lags behind a window while it moves or deforms.

The native shadow is kept and reshaped to follow the curve, instead of sticking out as a square around it. The effect also works with wobbly windows: the window bends already rounded.

By default the corners match macOS windows: a 10 px radius with continuous corners, which ease into the curve. The radius goes from 0 to 48 px and looks the same size at any monitor scale.

Choose which corners to round, adjust the smoothness, and add a border with your own width and color. Maximized and fullscreen windows stay square by default; maximized, tiled and dialog windows each have their own setting, and any app can be added to the exceptions. Every setting applies instantly.

## How it works

- **One effect per window, no extra actors.** A single `Clutter.ShaderEffect` is applied directly to each `Meta.WindowActor`. There are no separate actors for shadows, borders or masks, so nothing can lag behind the window while it moves or deforms.
- **Native shadow, rounded.** Mutter's own shadow (or the app's client-side shadow) is kept. Around the four corners the shader rebuilds it from the native shadow along the straight edges, so the shadow follows the curve instead of sticking out as a square of "glass".
- **No cached geometry.** The frame position and the radius are recalculated and uploaded as uniforms on every paint. Resizes and animations never leave stale shapes behind.
- **Works with wobbly windows.** Clutter applies the last effect in an actor's list to the window first. Soft Corners keeps its effect last, so wobbly windows' `DeformEffect` bends a window that is already rounded.
- **Maximized and fullscreen windows** keep square corners. The rounding comes back when they leave those states.
- Rounds normal windows and dialogs. Menus, tooltips, popups, docks and the desktop are ignored.

## macOS-style corners

By default the corners match macOS windows: a 10 px radius with *continuous* corners. A circular corner jumps from straight to curved; macOS corners ease into the curve. For a radius r, the macOS curve starts 1.53·r from the corner. Soft Corners draws a superellipse fitted to that curve (exponent 3.26, extent 1.53·r). It is within 0.1 px of the macOS shape at 10 px, against 0.22 px for a circular arc.

## Settings

**Appearance**
- Corner radius (0–48 px, default 10, like macOS windows before Tahoe), in logical pixels so it looks the same size at any monitor scale
- Continuous corners, from a circular arc to macOS-style continuous corners (the default)
- Which corners to round (for example, only the top ones)
- Rounded shadow, on or off
- Border along the rounded edge, with width and color (drawn in the same shader)

**Windows**
- Keep maximized windows rounded (off by default)
- Round half-screen tiled windows
- Round dialogs and utility windows
- Exceptions by `WM_CLASS` or app id (for example `org.gnome.Calculator`), with a picker for installed apps

## Requirements

GNOME Shell 51.

## Install from source

```sh
git clone https://github.com/bispov19/soft-corners.git
cd soft-corners
glib-compile-schemas schemas/
ln -s "$PWD" ~/.local/share/gnome-shell/extensions/soft-corners@viniciusbispo19
```

On Wayland, log out and log back in, then run:

```sh
gnome-extensions enable soft-corners@viniciusbispo19
gnome-extensions prefs soft-corners@viniciusbispo19
```

## Known limitations

- **X11 apps with a Mutter title bar, with Compiz windows effect:** while wobbling, the part of Mutter's shadow outside the window can disappear until the animation ends. Clutter gives inner effects only the actor's allocation box when an outer effect reports an unknown paint volume, which that extension does. Wobbly effects that report their paint volume, like the one in Orla Dock, are not affected.
- **libadwaita apps** already draw their own rounded corners, so with a smaller radius the difference is barely visible.

---

## Em português

Extensão do GNOME Shell que arredonda os cantos de todas as janelas, de qualquer app e tamanho. Usa um único shader GLSL aplicado direto no ator de cada janela, sem atores extras, por isso funciona com o efeito wobbly sem deixar rastro. Mantém a sombra nativa, deixa os cantos retos em janelas maximizadas e em tela cheia, e tem raio configurável e lista de exceções por WM_CLASS ou app-id.

## Créditos / Credits

- **Autor / Author:** Vinícius de Souza Bispo
- **GitHub:** <https://github.com/bispov19/soft-corners>

## Licença / License

Copyright (c) 2026 Vinícius de Souza Bispo

**English.** Soft Corners uses a custom license based on MIT, with mandatory attribution (`LicenseRef-MIT-Attribution`). If you distribute or make available a copy, a fork, a modified version or a project with substantial portions of this code, you must:

- **Keep the copyright:** the notice "Copyright (c) 2026 Vinícius de Souza Bispo", the file headers and the license text.
- **Show the credit** below, with the link, in the README and on the "About" screen, if there is one. An unmodified copy only has to keep the ones already here.
- **State that you modified the code**, if you did, and not present your version as the original project.

Anyone who distributes it without meeting these conditions has no permission to use the code. If you only use the extension on your own computer, you don't have to do anything.

Required credit (exact text):

```text
Based on Soft Corners by Vinícius de Souza Bispo
https://github.com/bispov19/soft-corners
```

**Português.** O Soft Corners usa uma licença própria baseada na MIT, com atribuição obrigatória (`LicenseRef-MIT-Attribution`). Quem distribuir ou disponibilizar uma cópia, um fork, uma versão modificada ou um projeto com partes substanciais deste código deve:

- **Manter o copyright:** o aviso "Copyright (c) 2026 Vinícius de Souza Bispo", os cabeçalhos dos arquivos e o texto da licença.
- **Mostrar o crédito** acima, com o link, no README e na tela "Sobre", se houver. Uma cópia sem modificações só precisa manter os que já estão aqui.
- **Avisar que modificou o código**, se for o caso, e não se passar pelo projeto original.

Quem distribuir sem cumprir essas condições não tem permissão para usar o código. Quem só usa a extensão no próprio computador não precisa fazer nada.

> **Nota / Note:** esta não é a licença MIT pura, e o GitHub pode mostrá-la como "Other". / This is not the plain MIT License, and GitHub may show it as "Other".

O texto completo está em / The full text is in [LICENSE](LICENSE).
