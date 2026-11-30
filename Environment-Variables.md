# Environment variables

| Variable | Effect |
|----------|--------|
| `COCAINE_SYSROOT` | Path to the Leopard system root |
| `COCAINE_OSK` | 64 characters OSK0+OSK1 (alternative to `.cocaine/osk`) |
| `COCAINE_DISPLAY` | Guest screen size, e.g. `1280x1024` |
| `COCAINE_UI_SCALE` | Leopard UI scale (default 1) |
| `COCAINE_VIEWER_SCALE` | `actual` / `integer` / `fit` |
| `COCAINE_VIEWER_DOUBLE` | Legacy 1 or 2 physical pixels per guest pixel |
| `COCAINE_GL_FPS` | Cap GL presentation (`120` default; `0` uncapped; `60` older cap) |
| `COCAINE_GL_LOW_LATENCY` | Present before pacing wait |
| `COCAINE_GL_LEGACY_TEXTURE_FILTER` | Linear minification default for new 2D textures |
| `COCAINE_WALLPAPER` | Desktop JPEG/PNG, or `none` |
| `COCAINE_MENU_LOGO` | `apple` keeps Apple’s menu logo |
| `COCAINE_NO_VIEWER` | Run without the window |

`cocaine --help` lists command-line options.
