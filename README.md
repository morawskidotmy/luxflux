# luxflux

A tiny f.lux alternative for X11/XFCE, built on `xgamma`. **One slider.**

The slider is the sun's position: 100% is neutral noon daylight (6500 K,
gamma 1:1:1), 0% is candlelight (1700 K). As you dim, the screen reddens
along the sun's own blackbody curve — so there is no second
"color temperature" slider, because brightness and warmth are the same
physical thing for a setting sun.

The icon in the panel is a sun disc painted in the exact blackbody color
of the current slider position (white at noon, deep orange at 0%).

## Run

```sh
./luxflux            # tray app (xfce4-panel systray)
```

Needs: `python3-gi` + GTK3 (tray), and `xgamma` (package `xorg-x11-utils`;
falls back to `xrandr` if `xgamma` is missing).

- **click the sun icon** → a small borderless popup appears next to the
  panel with the slider. Drag it — changes apply live and are saved.
  It closes by clicking elsewhere or pressing Escape.
- **Enabled** checkbox: off restores your original gamma and stops applying.
- **Quit**: always restores the gamma the screen had when luxflux started.
- The shebang is pinned to `/usr/bin/python3` on purpose: Debian/Ubuntu's
  `python3-gi` installs into `/usr/lib/python3/dist-packages`, which
  pyenv/conda interpreters don't see.

### CLI (for keybindings, scripts, no tray)

```sh
luxflux set 35      # apply 35% now and save
luxflux neutral     # same as: set 100
luxflux on / off    # enable / disable (off restores original gamma)
luxflux show        # print backend, state and the exact xgamma command
luxflux autostart   # install ~/.config/autostart/luxflux.desktop
```

## The curve

Slider `s ∈ [0,1]` maps onto the sun:

- color temperature `T(s) = 1700 + 4800·s^1.5` (Kelvin) — the exponent
  mimics the sun lingering near the horizon: warmth hangs around at low
  s, then clears quickly toward noon.
- chromaticity `(r,g,b)` = blackbody color at `T`, normalized to max 1
  (Tanner Helland's Planckian-locus approximation).
- overall dim factor `d(s) = 0.5 + 0.5·s^1.5` — the sun also *dims* as it
  sets.
- per-channel `xgamma` value: `γ_c = d / (1 − d·log₂ c)`, clamped to
  [0.1, 10].

Derivation of the last line: `xgamma g` makes a channel's output
`in^(1/g)`. We want channel `c` (color ratio ≤ 1) scaled by `c·d`
relative to the dimmed neutral `in^(1/d)`. A pure power law can't do that
exactly, so match at midtones (`in = 0.5`):

```
0.5^(1/γ) = c · 0.5^(1/d)
    1/γ   = 1/d − log₂(c)
    γ     = d / (1 − d·log₂ c)
```

Sanity: `c=1` → `γ=d` (pure dim); `c=0.5, d=1` → `γ=0.5` (blue midtones
at ¼ brightness). All values land in [0.1, 1]: everything darkens, blue
the most — dim and warm.

| slider | Kelvin | sun (r,g,b)     | dim | xgamma r:g:b        |
|-------:|-------:|-----------------|----:|---------------------|
|   0    |  1700  | 1.00, 0.47, 0.00| 0.50| 0.50 : 0.33 : 0.10  |
|   25   |  2300  | 1.00, 0.59, 0.20| 0.56| 0.56 : 0.40 : 0.24  |
|   50   |  3400  | 1.00, 0.74, 0.53| 0.68| 0.68 : 0.53 : 0.42  |
|   75   |  4800  | 1.00, 0.88, 0.78| 0.82| 0.82 : 0.72 : 0.65  |
|  100   |  6500  | 1.00, 1.00, 1.00| 1.00| 1.00 : 1.00 : 1.00  |

`xgamma` semantics (verified on real hardware by probing the actual
XF86VidMode ramps): value `g` ⇒ ramp `in^(1/g)`, so `g < 1` darkens.

## XFCE notes

The icon appears in the panel's **systray / Status Tray Plugin** area
(add that plugin to the panel if you don't see it). It uses the classic
`Gtk.StatusIcon` (XEmbed) — deprecated but deliberate: appindicator/DBus
menus are rendered by the shell and cannot host an interactive slider
widget, and a slider you can drag is the whole point here.

X11 only (xgamma drives the XF86VidMode extension). On Wayland use
`wlsunset` or `gammastep` instead.

## License

AGPL-3.0 — see `LICENSE`.
