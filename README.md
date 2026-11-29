# Vertigo

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The dolly-zoom maths is
> verified numerically by an offline harness that drives the plugin's own class in a
> headless GL context, and the anchor surface doesn't move at all (0.0000 of travel)
> while the rest of the frame travels up to a quarter of the way from centre to
> corner; the numbers are under
> [Status](#status). It **runs in Resolume Arena**: I loaded it and confirmed it
> working on 2026-08-17. An outside user has run v0.1.1 in Resolume on Windows 11,
> reporting issue #2 from it, and I've since run v0.1.4 in Resolume Arena on Windows,
> on a software renderer. It's never been loaded into Resolve or any other OpenFX
> host. Check it in your own rig before trusting it in a show.

The dolly zoom (the shot where one thing holds still and the world moves) as an
[FFGL](https://github.com/resolume/ffgl) effect for [Resolume](https://resolume.com)
Arena and Avenue, and an [OpenFX](https://openeffects.org) effect for DaVinci
Resolve, Nuke, Natron and Vegas. No track, no zoom lens and nobody pushing a dolly
up a corridor.

The [project page](https://stoatworks-labs.com/software/vertigo/) has the downloads, the [user guide](https://stoatworks-labs.com/software/vertigo/guide/) and the video.

![Vertigo's geometry card put through a pull back: the centre locked, the grid opening out away from it](docs/hero.png)

<sub>The plugin's geometry card put through a pull back, rendered by the plugin's own offline
harness in a headless GL context rather than captured from Resolume. The centre is locked and the
grid opens out away from it, which is the shot: one surface holding still while everything at
another distance moves. The grid bends because Radial invents its depth as a surface of revolution
about the optical axis; a real depth map doesn't do that.</sub>

<!-- downloads:start -->

## Download

**[v0.1.8](https://github.com/stoatworks-labs/vertigo/releases/tag/v0.1.8)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`vertigo-0.1.8-macos-universal.dmg`](https://github.com/stoatworks-labs/vertigo/releases/download/v0.1.8/vertigo-0.1.8-macos-universal.dmg) | 238 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`vertigo-macos-universal.zip`](https://github.com/stoatworks-labs/vertigo/releases/latest/download/vertigo-macos-universal.zip) | 197 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`vertigo-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/vertigo/releases/latest/download/vertigo-ofx-macos-universal.zip) | 230 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`vertigo-0.1.8-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/vertigo/releases/download/v0.1.8/vertigo-0.1.8-windows-x86_64-setup.exe) | 257 KB |
| x64 · .zip archive | [`vertigo-windows-x86_64.zip`](https://github.com/stoatworks-labs/vertigo/releases/latest/download/vertigo-windows-x86_64.zip) | 132 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`vertigo-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/vertigo/releases/latest/download/vertigo-ofx-windows-x86_64.zip) | 66 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`vertigo-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/vertigo/releases/latest/download/vertigo-ofx-linux-x86_64.zip) | 710 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/vertigo/releases](https://github.com/stoatworks-labs/vertigo/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it does

A dolly zoom is one camera move and one lens move arranged to cancel. The camera
tracks along its own axis; the focal length changes to hold one surface at
exactly the size it already was. That surface doesn't move, and everything at
any other distance does, which is why it reads as the ground giving way rather
than as a zoom. Hitchcock's cameraman worked it out for a stairwell in 1958 and
it's been the shorthand for vertigo ever since.

It's a *depth* effect, and a video clip has no depth. So the question this plugin
has to answer is where the depth comes from, and there are two answers:

- **Radial** invents a field: near on the optical axis, falling away to the
  frame corners, or the reverse. Nothing is read out of the picture, so the
  geometry is a closed form with no failure cases, no holes, and no dependence on
  what the clip contains. It works on any footage at all, and what it gives you
  is the *look* of the shot.
- **Luma** and **Alpha** read a field out of the clip. Given real depth (a
  rendered depth pass, a matte, a generated depth map baked into a channel), this
  is the actual reprojection, and the picture comes apart in depth the way the
  real move does. Given an ordinary clip it turns brightness into geometry, which
  is either a mistake or an effect, depending on the clip.

## Install

Download the release for your platform, then:

**Resolume (FFGL)** — put `Vertigo.bundle` (macOS) or `Vertigo.dll` (Windows) in

```
~/Documents/Resolume Arena/Extra Effects
~/Documents/Resolume Avenue/Extra Effects
```

and restart Resolume. It shows up under Effects as **Vertigo**.

**Resolve, Nuke, Natron, Vegas (OpenFX)** — put `Vertigo.ofx.bundle` in
`/Library/OFX/Plugins` (macOS) or `C:\Program Files\Common Files\OFX\Plugins`
(Windows). It shows up under the **Stoatworks** group.

The macOS builds are Developer ID-signed and notarised, so they load with no
Gatekeeper step. The Windows builds are unsigned; see
[docs/UNSIGNED.md](docs/UNSIGNED.md) for what SmartScreen will say and what to do
about it.

## Controls

### Shot

| Control | What it does |
|---|---|
| **Dolly** | How far the camera travels. 0.5 is no move; below is a pull back, above is a push in. It is geometric in the parallax ratio between the nearest surface and infinity, so equal travel either side of the middle gives exactly reciprocal shots. |
| **Relief** | How much depth the scene has. 0.5 is flat — and a flat scene cannot be dolly-zoomed, so that is a true null however hard the dolly is driven. Below 0.5 turns the depth inside out: the middle becomes the far end, which is the stairwell shot rather than the subject shot. |
| **Anchor** | Which depth is held fixed. 1 is the nearest surface, 0 the furthest. In Radial, 1 is the optical axis and 0 the frame corners. |

### Depth

| Control | What it does |
|---|---|
| **Depth** | Radial, Luma or Alpha — see above. |
| **Falloff** | Gamma on the depth field: where between the near and far ends most of the scene sits. 0.5 is linear. |
| **Smooth** | Blurs the depth field, not the picture. Does nothing in Radial, which is already smooth; on a real depth map it is what stops a hard depth step smearing. |

### Frame

**Centre X / Centre Y** put the optical axis where the subject is; the move is
about that point. **Overscan** scales the picture to buy back the frame that a
push in gives away.

### Output

**Edges** decides what to show where a push in looks past the picture
(Transparent, Black, Clamp, Mirror, Wrap). **Quality** is supersampling: Fast is
1 sample per pixel, Good 4, Best 16. It doesn't change the geometry, only how it's
sampled.

### Presets

Seven factory shots, from **Vertigo** through **Stairwell** to **Slam**. Picking
one sets the shot controls; editing any of them afterwards falls back to Custom.
They leave **Depth** alone on purpose: whether a clip carries a usable depth map
is a fact about the footage, not a look.

**Resolume's own preset menu** (the dropdown at the top of the effect's panel)
has eleven from v0.1.8: the seven above, which also set the Preset control so
the two agree, plus four the control doesn't have. **Mirror Pull** is a hard pull
back with mirrored edges, so the widened frame shows no smear; **Far Anchor**
locks the far plane instead of the subject, so the foreground swells towards
you; **Gentle Drift** is a slow, shallow move, for under a long shot; **Punch In
Black** is a hard push in with black edges. There's nothing to install: the
first time Arena or Avenue loads Vertigo, it writes them into `Documents/Resolume
Arena/Presets/Video Effects/SW Vertigo/` before Resolume reads that folder. They
leave Depth, Centre X, Centre Y, Overscan, Quality and Arena's Opacity alone.
Vertigo only replaces a preset it wrote and you haven't changed: edit one and
yours stays, delete one and it stays gone. Delete the folder to get them all
back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Two things worth knowing

**The pull-back direction has no edge artefacts.** Pulling back magnifies the
background, which means reading from inside the picture, so nothing ever reaches
the frame edge. Pushing in shrinks the background, which means reading from
*beyond* it, and that's what Edges and Overscan are for. Both are the shot; only one
explains itself, which is why the default is a pull back.

**There are two nulls, and both are exact.** Dolly at the middle is no move.
Relief at the middle is a scene with no depth. Either one gives back the original
picture byte for byte (at Quality = Fast; supersampling still resamples).

## Watch it

[**Vertigo — the dolly zoom as a Resolume plugin**](https://www.youtube.com/watch?v=cWMUqKOl4fU) (48s)

Rendered rather than screen-recorded: an FFGL plugin doesn't have a window to
film, so the footage is actual frames through the plugin class from `vgtest --pipe`,
driven by a cue sheet that lives beside the code. Two of its beats are
checkable rather than atmospheric: the anchor ring holding on the test card,
and the null, where the dolly runs at full travel and the picture doesn't move.

## Try it in a browser

`demo/` is the plugin's own shader ported to WebGL2, running on clips generated
in the page with the parameters the constructor declares, live at
**https://vertigo-demo.stoatworks-labs.com**. Run it locally with no build step:

```bash
python3 -m http.server 8792 --directory demo
```

Two of its presets exist to make a claim checkable rather than to look like
anything: **Null: no depth** drives the dolly as hard as the range goes with
Relief flat, and **Null: no move** does the opposite. Both give the picture back
untouched, because a scene with no depth can't be dolly-zoomed and no camera
move is no camera move.

It's a port rather than the plugin. It says so on the page, and nothing on it
measures anything.

## Status

Everything below is measured by `tools/verify.sh`, which runs in about 20 seconds
on my development Mac.

| Check | Result |
|---|---|
| `vgtest --probe` — the GLSL against the C++, over dolly × relief × anchor × falloff | 180 combinations, worst disagreement **0.9 of an 8-bit level** |
| `vgtest --anchor` — the anchor surface does not move | 55 combinations, **0.0000 of travel** on the anchor while the frame travels up to 0.25 |
| `vgtest --depth` — the GPU's fixed-point depth solve against the same solve in double | 45 combinations, worst **0.8 of a level** |
| `tools/sweep.py` — no control silently dead | all 12 reach the picture |
| `tools/arena_presets_table.py --check`, and the preset kit's `build . --check` on the compiled-in XML — Resolume's preset menu matches the Preset control | pass |
| registration, OpenFX plist, ad-hoc sign, `lipo` | pass |

**What has and hasn't been checked in a host:**

- **It's been loaded into Resolume Arena and works.** That's my own report from
  2026-08-17, the day it was released, rather than something observed in a
  session. So the FFGL side is no longer only a claim about a harness: it
  registers, it instantiates, and it renders in the host it was written for.
- **It's never been loaded into Resolve**, or any other OpenFX host. The OFX
  build is still only checked against `ofxprobe`, so real texture sizes and that
  host's premultiplication behaviour are unconfirmed, and those are just what an
  offline harness can't tell you about, because it supplies its own textures.
- **The Windows build has been run in Resolume, by an outside user and since by
  me.** It compiles (the v0.1.0 release ships a Windows x64 DLL, an OpenFX bundle
  and an installer, all built in CI), and an outside user ran it on Windows and
  reported issue #2, in which choosing a factory preset snapped the dropdown back
  to Custom. That was a host-behaviour bug the harness couldn't see, fixed in
  `a0fb025`. That user's log shows an NVIDIA GeForce RTX 4070 Laptop GPU on
  driver 595.79. On 2026-08-27 I put v0.1.4 through Resolume Arena
  7.27.1 on a Windows machine with no graphics card, on a software renderer: all
  seven presets hold, and touching a control a preset covers drops it back to
  Custom as it should. That checks the preset logic in the host, not how it looks
  or performs on a GPU, and nobody has timed it on Windows.
- **Nothing has been timed.** Best quality is 16 samples per pixel and each one
  runs the depth solve three times in the Luma and Alpha modes; nobody has
  measured what that costs at 4K.
- Every number here comes from one M4 Max and none of them from CI: hosted
  runners have no GPU, so `vgtest` can't run there.

## Building

```bash
git clone --recursive https://github.com/stoatworks-labs/vertigo
cd vertigo
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
tools/verify.sh
```

Add `-DCMAKE_OSX_ARCHITECTURES=arm64` for a much faster dev build. `cmake
--install build` drops the bundle straight into Resolume's plugin folder.

`AGENTS.md` is the orientation doc (the model, the invariants and the traps),
and `CLAUDE.md` is the short command reference.

## Licence

MIT — see [LICENSE](LICENSE). Built on other people's work; see
[ATTRIBUTIONS.md](ATTRIBUTIONS.md).

*Vertigo* is a 1958 Paramount film. This plugin is named after the shot it made
famous and is not connected with, endorsed by, or derived from the film or its
rights holders.
