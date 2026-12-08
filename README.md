# Downstream Keyer with Thumbnails for OBS Studio

**See every overlay before you put it on air.** A downstream keyer (DSK) dock for OBS Studio where logos,
lower thirds, tickers and clocks are shown as **live thumbnails** with **tally** borders.
One left click keys a scene over your program, one right click takes it off.

[**⬇ Download for Windows**](https://github.com/studiokrause/obs-dsk-with-thumbnails/releases/latest) · OBS Studio 31.1 or newer · free and open source (GPL-2.0)

![Downstream Keyer dock with thumbnail view](docs/dsk-dock.png)

![OBS Studio with the Downstream Keyer dock](docs/dsk-screenshot.png)

*The dock in the full OBS window (demo content). The dimmed dock on the left is [SceneWall](https://github.com/studiokrause/SceneWall),
a separate plugin that shows all your scenes as live thumbnails.*

> This is a fork of [**Downstream Keyer**](https://github.com/exeldro/obs-downstream-keyer) by [**Exeldro**](https://github.com/exeldro).
> All credit for the original plugin goes to Exeldro.

## Features

| Feature | What it does |
|---|---|
| **Thumbnail view** | The scenes of every DSK tab as a grid of live previews; transparent areas on a checkerboard |
| **One-click keying** | Left click shows the scene, right click on the shown scene hides it |
| **Tally** | Red border while a scene is visible in the program output: keyed, current program scene, or nested in it |
| **Thumbnail size** | Slider or **Ctrl + mouse wheel** (48–480 px), or **Autosize** to fit the dock width |
| **Scene Change Transition** | Its own transition for switching between two scenes of the same DSK, also over obs-websocket |
| **Per-keyer settings** | Saved in the scene collection |

Everything the original Downstream Keyer does is still there: several keyers in tabs, show and hide
transitions, *Tie*, *Hide After*.

Typical uses: station logo (bug), lower thirds, news ticker, on-screen clock, sponsor boards, "be right back" cards.

## Quick start

1. Make a scene with only your overlay in it (logo, lower third, ticker...).
2. Add it to a tab in the **Downstream Keyer** dock with **+**.
3. Open the gear menu and switch on **Thumbnails**.
4. Left click to put it on air, right click to take it off.

With the **Tie** (lock) box ticked, a click does not change the DSK until you switch the main scene.

## Install (Windows x64)

1. Close OBS Studio.
2. Download the zip from the [releases page](https://github.com/studiokrause/obs-dsk-with-thumbnails/releases/latest).
3. Extract it into the OBS Studio installation folder (e.g. `C:\Program Files\obs-studio`), so that you get:
   - `obs-plugins/64bit/downstream-keyer.dll`
   - `data/obs-plugins/downstream-keyer/locale/*.ini`
4. Start OBS.

It **replaces** the original Downstream Keyer (same module name, compatible settings).
The `.pdb` file on the releases page is optional debug symbols.

## Performance

Thumbnails are rendered on the OBS graphics thread at a reduced size (about 10 fps per scene at most,
a few scenes per frame) and only while the DSK tab is visible, so the extra GPU load is small.

## obs-websocket

The vendor requests of the original plugin work as before. `dsk_set_transition` additionally accepts
`transition_type: "change"` for the Scene Change Transition.

## Fixes compared to upstream

- New keyers no longer get a random *Hide After* value (the field was not initialized). A tiny value made
  the DSK hide immediately, so no scene could be selected. Saved values below 100 ms are treated as off.
- Thumbnails wider than the dock no longer leave an empty row above the scenes.

## Versions

`0.4.4.5` = upstream Downstream Keyer 0.4.4 + fork release 5.

## Build

```
cmake --preset windows-x64
cmake --build build_x64 --config RelWithDebInfo
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

The preset uses the Visual Studio 2022 generator; with only Visual Studio 2026 installed, add
`-G "Visual Studio 18 2026"` to the first command. OBS sources, obs-deps and Qt6 are downloaded
automatically as defined in `buildspec.json`.

<details>
<summary><b>Opis po polsku</b></summary>

Fork wtyczki [Downstream Keyer](https://github.com/exeldro/obs-downstream-keyer) autorstwa Exeldro.

- **Widok miniatur** – sceny każdej zakładki DSK jako siatka podglądów na żywo (menu zębatki → *Miniatury*).
  Przezroczyste obszary widać na szachownicy.
- **Lewy przycisk** włącza DSK z tej sceny, **prawy przycisk** na włączonej scenie ją wyłącza.
- **Tally** – czerwona ramka, gdy scena jest widoczna w programie.
- **Wielkość miniatur** – suwak lub **Ctrl + kółko myszy** (48–480 px), albo **Autosize (Dopasuj)**.
- **Przejście między scenami DSK** – używane przy przełączaniu między scenami tego samego DSK.
  Gdy nie jest ustawione, działa zwykłe *Przejście*.
- **Tie** (pole z kłódką) – gdy zaznaczone, zmiana następuje dopiero przy przełączeniu sceny głównej.

Instalacja: zamknij OBS i rozpakuj zip do folderu instalacyjnego OBS Studio.

</details>

## License

GPL-2.0, same as the original plugin – see [LICENSE](LICENSE).

## Original author / donations

Original plugin by Exeldro: https://obsproject.com/forum/resources/downstream-keyer.1254/ –
donations to the original author: https://www.paypal.me/exeldro
