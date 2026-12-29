# Filming and editing demos from an agent (MCP)

Lumae is a Model Context Protocol server. An MCP client such as Claude Code or
Claude Desktop can record a demo — a window, a display or an area, with the app
worked on camera at a hand's pace while Lumae films — and then edit it: cut the
dead air, add zooms that follow the recorded cursor, write captions, export.
What to demonstrate and where to click stay the agent's decision; Lumae does the
filming. Every change an agent makes goes through the same editing engine as
your own clicks, so it shows up live in the editor window, is one step in
Edit ▸ Undo, and autosaves like anything else.

## Connect a client

The server is the helper inside the app bundle:

```
/Applications/Lumae.app/Contents/MacOS/lumae-mcp
```

Settings › MCP Server shows the exact path for your copy and prints the setup
below for each client with a Copy button. Lumae does not need to be running:
starting your agent leaves it alone, and the helper launches it in the
background, with no Dock icon, the first time the agent calls one of its tools.

**Claude Code**

```bash
claude mcp add lumae -- /Applications/Lumae.app/Contents/MacOS/lumae-mcp
```

Then, in a Claude Code session: *"Record a demo of adding a task in Reminders,
then cut the dead air and zoom on each click"*, *"Open the onboarding demo and
cut it at 12 seconds"*, *"Add a zoom on the click at 0:08 that follows the
cursor"*.

**Claude Desktop**

Settings › Developer › Edit Config, then merge:

```json
{
  "mcpServers": {
    "lumae": { "command": "/Applications/Lumae.app/Contents/MacOS/lumae-mcp" }
  }
}
```

Restart Claude Desktop.

**Codex CLI**

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.lumae]
command = "/Applications/Lumae.app/Contents/MacOS/lumae-mcp"
```

**Cursor**

Cursor Settings › MCP, or `~/.cursor/mcp.json`, with the same JSON as Claude
Desktop.

**Any other client** that speaks MCP over stdio: run the helper as the server
command with no arguments.

## What an agent can do

| Tool | What it does |
|---|---|
| `get_skill` | Lumae's guides, one at a time: `demo-direction` (what to film and what to cut), `recording` (the capture loop, pacing, the traps), `editing` (the project model and the pass after a take), `scripting` (`run_script` by example), `motion` (zooms, cuts and pace that feel directed) and `screenshots` (marking up a screenshot). Their names and one-line summaries are in the tool's own description, so choosing one costs no call. |
| `list_projects` | The open projects (frontmost first) and everything in the library, open ones included and flagged `isOpen`, with ids. Paths are reported through the sandbox symlink, so they read as `~/Movies/Lumae/…` rather than as a container, and a project's `path` follows its name — `renameProject` renames the `.lumae` package on disk too — so hold on to the id, not the path, across an edit. |
| `get_project` | One project: a summary in seconds (clips with their timeline and media times, their fades, rate, whether each is a picture and where it departs from the video's look; zooms, captions, narration, music, camera takes with where each bubble lands on the canvas, assets), the look, and where the person is (`editor`: playhead and selection). `include` picks sections `fromSeconds`/`toSeconds` a stretch and `text` the captions holding some words; the exact document comes with `include: ["document"]`. Fields at their ordinary value are left out. A read holds about 24,000 characters: a longer project comes as an outline, with `more` saying how much is left and where to read on. A pen stroke's points are counted in the summary (`{"pen": {"pointsBetween": N}}`) and listed in the document. Works for projects that are not open. |
| `open_project` | Opens a project's window, by id or by the path of a `.lumae` package. |
| `edit_project` | Applies edit commands atomically as one undo step. Every edit the app can make is a command: rename (`renameProject` makes the name one someone chose; `nameProjectAutomatically` replaces only a name the app gave, which `get_project`'s `nameIsAutomatic` reports, and is refused once anyone has named the project), the video's description (`setProjectDescription`, a short summary shown when it is shared; `get_project` reports it as `description`), canvas, look (and one clip's own look with `setClipStyle`: background, padding, corners or shadow that override the video's for that clip), one clip's crop (`setClipCrop`: the part of its recording's picture it shows, in the asset's pixels; its zoom centres and the clicks `get_project` reports are then fractions of the crop), title cards (`insertClip` with a clip carrying `title` — text, font, colour, alignment, a reveal split by line, word or letter that fades, slides, rises, blurs, scales or types in, and an exit — instead of `assetID`; `setClipTitle` changes one, replacing the whole title), insert/add/place/rearrange/delete/trim/split/replace clips (clips sit at times of their own and may leave gaps that show the background: `deleteClips`, `trimClip` and `placeClip` move nothing else, as in Premiere, while `insertClip` (before another clip), `rippleTimeline` and `setClipSpeed` move what follows (a faster clip pulls it back, leaving a gap only when it would land on something) — the clips and every sync-locked lane, `setLaneSyncLock` unlocking one), volume and mute, playback speed (`setClipSpeed`, 0.25…24, pitch kept; past 4× is for collapsing a long wait into a few seconds), zooms (a zoom sent without a `transition` inherits the video's `style.motion`; zoom and click times in the summary are already on the timeline, through the clip's rate), annotations (`addAnnotationBlock` and friends: blocks of marks — arrows, lines, rulers that label a length (points on a screen recording, pixels on other media), boxes, freehand pen strokes, highlights, spotlights, blurs, labels, step numbers, emoji stickers and cursor stamps, the screenshot editor's — over a stretch of a clip in its asset time, the marks in the clip's picture's pixels so zooms magnify them; `addAnnotation`, `updateAnnotation`, `removeAnnotations` and `reorderAnnotation` edit the marks of one block, `splitAnnotationBlock` makes marks appear in turn; marks are limited to stroke width 256 px, font size 1024 px, 1000 characters of text, steps 1–999, 5000 points a pen stroke, one emoji or symbol a sticker, 500 per block, and anchors within 20× the picture's longer side, and a refusal states the limit), narration (segments never overlap; they move, trim with `trimVoiceoverSegment`, split with `splitVoiceoverSegment` and fade with `setVoiceoverSegmentFades`, like music), music (`addMusicSegment` and friends: pieces on one track that never overlap, each with its own gain and fades; a piece may run past the last clip, and the video then runs on with it over the background; `updateMusicMix` sets the track's level and ducking under narration, `setMusicMuted` silences it), the camera (`addCameraSegment` and friends: takes on one lane that never overlap (one past the last clip lengthens the video, over the background), drawn as a bubble over the finished picture; `setCameraStyle` is the bubble every take follows — shape, size, which corner and how far in, stroke, shadow, mirroring — and `setCameraSegmentStyle` is one take's departures from it, an empty object following the video again), captions; `linkTakes`/`unlinkTakes` link camera and narration takes to a clip or part them — a recording's camera and voice land linked to its clip, and a linked take is moved, trimmed, cut, sped up and deleted with it by the clip's own commands (moving it alone is refused; trimming it is free). |
| `preview_edit` | Validates commands and returns what they would change without changing anything. |
| `run_script` | Runs JavaScript that reads, computes and edits the project in one call, as one undo step. See below. |
| | Every tool that changes a project replies with **what changed**: what was created (with ids), removed, altered (before → after) and moved, and any gap left behind. `summary: "full"` gives the whole project instead, `"brief"` counts. |
| `import_media` | Video files become new clips at the end of the timeline. Audio files (mp3, m4a, wav, aiff) land on `lane`: `music`, after whatever is there and without fades (`setMusicSegmentFades` adds them; a piece takes its whole file, and the video runs on with it past the last clip, so trim its end to where the picture ends when it should stop there), or `narration`, which is where a spoken track belongs and carries no fades because a line that fades in has lost its first word. Images (png, jpeg, heic, tiff, webp) go where `images` says: the video's background by default, or `clip` to put each picture on the timeline as a still — an opening or closing card, five seconds long until `trim_item` on its end with `ripple` says otherwise (a plain trim leaves a gap or needs room). |
| `split_at` | Cuts whatever plays at a timeline time, or, given `kind` and `id`, that clip, annotation block (with its `clipID`), camera take, narration segment, piece of music or caption (zooms are not split). |
| `remove_range` | Cuts a span of timeline time out and closes the gap: clips inside it go, a clip straddling an edge is trimmed, one containing the whole span is split. Captions, narration, music and camera takes on sync-locked lanes lose what they laid over the span and everything after is pulled back, so the edit stays in sync — the way to cut dead air, delete a clip without leaving a gap, or close a gap; zooms, annotation blocks and the takes linked to a clip travel with it, a linked voice losing exactly the words cut from its clip. `ranges` cuts several at once, last first, so the times stay right. |
| `add_zoom_at` | Adds a zoom around a timeline time, optionally following the recorded cursor. |
| `move_item` | Moves a clip, a zoom, an annotation block, a camera take, a narration segment, a piece of music or a caption to start at a timeline time, at the nearest spot its lane allows (a gap wide enough to hold it, on either side of a neighbour; inside its clip for a zoom or a block; before the video's end), and reports where it landed. A clip may go anywhere from 0 and leaves a gap where it was; `moveClip` rearranges instead, and a take linked to a clip moves only with it. `trim_item` takes `ripple` to ripple trim a clip. |
| `trim_item` | Moves one edge of any item to a timeline time, kept inside its room, its media and its minimum length; the start edge of a clip, a narration segment or a piece of music shifts what plays along with it. |
| `copy_items` | Copies items from one project into another — or elsewhere in the same one — bringing their media and, for a screen recording, its cursor and click data. The only way to carry a recording between projects with its interaction data intact: importing the file out of the other package copies the pixels and leaves the drawn cursor and `auto_zoom`'s clicks behind. Media the destination already holds is reused; anything that finds no room is reported rather than forced in. Each copied item is reported with its id and, for a zoom, the id of the clip it landed on, so it can be named straight back to `move_item` or `trim_item`. |
| `auto_zoom` | Zooms where the recorded cursor clicked, like Zoom › Auto Zoom. |
| `list_capture_targets` | The displays and on-screen windows that can be recorded or captured, windows front to back, each with its id and its frame in points, plus `selfCaptureAllowed` — Lumae's own windows are left out of the list while it is off, and `gesturesRefused` when macOS does not let Lumae move the pointer, with who can allow it. |
| `start_recording` | Records a display, a window, or a rectangle of a display, into a new project or an existing one. Returns once capture is running, and reports what the options settled on. Microphone, camera and keystroke capture require explicit opt-in. Other settings follow the app's. |
| `stop_recording` | Stops the recording and returns once its clip is in the project, with the clip's id and the resulting summary. `trimToContent` cuts the take down to what happened. A `warning` means the take landed but something filmed beside it found no room; the clip is good. Stopping while the countdown runs or the capture selector is open cancels it, and nothing is captured. The person at the machine can end the take from the HUD or the menu bar too: after Restart Take this stops the take that replaced it (cancelling it while it still counts down); after Discard Take nothing is running, it answers `not_recording`, and nothing landed. A project still called "Untitled Project" when its first recording lands takes the name of what it filmed, in the same undo step, and its package is renamed with it. |
| `recording_state` | What the recorder is doing — idle, picking content, counting down, starting, recording, finalizing — with seconds captured so far. A take the person restarts from the HUD reads as starting until the next one counts down. Answered while a gesture is still running, so it can be polled throughout a take. |
| `perform_gesture` | Moves, clicks, drags, scrolls or types with a hand's pacing, while a recording runs. For the moments that are on camera. A `mark` step names a beat in the same call, so labelling costs no recording. Up to 64 steps, each `pause` up to 10 s and each `type` up to 500 characters. |
| `mark_moment` | Names what is happening in the running recording and timestamps it, for the edit afterwards. |
| `transcribe` | Every spoken word with its timeline timing, on-device. Optionally writes the captions. |
| `create_project` | An empty project in the library, opened. `start_recording` makes one on its own when no project is named. |
| `render_frame` | Shows a frame as an image: the composed picture the export would show, with where the picture, zoom, cursor, clicks, caption and camera are in it, or the raw recording. `region` looks closely at a part. |
| `sample_frames` | Several frames in one labelled grid, to survey a project cheaply, or to watch one cut or zoom with `fromSeconds` and `toSeconds`. |
| `check_project` | Measures what a frame cannot show: clicks a zoom hides or is late for, captions too fast to read or under the camera, dead air, gaps, framing that jumps at a cut, a camera that pulls out only to go back in, crowded narration, sound past full scale or too quiet, music as loud as the voice. Each finding has its time and, where one would settle it, the call to make. Advice; nothing is refused for one. Past six of a kind they are counted. |
| `measure_sound` | The exported mix in numbers: loudness, levels, silences, clipping, the music's beats and how far each moment is from a sound. |
| `export_project` | Renders the video to a file under `~/Movies` and returns its path. H.264, HEVC, ProRes or GIF. `overwrite` replaces a file once the new one is complete, and never a folder or a package. |
| `undo`, `redo` | Edit ▸ Undo and Redo for the project, or for a screenshot when given `screenshot`. |
| `list_screenshots` | The screenshots in the library, open ones first (the frontmost is the default for the other screenshot tools), with ids, sizes and mark counts. |
| `take_screenshot` | A still of a display, a window or an area, taken now into the library and returned like `get_screenshot`, with the picture when `image` asks. Its floating thumbnail always shows. |
| `get_screenshot` | One screenshot: its picture's size in pixels, crop, look and marks in the shape `edit_screenshot` takes. `image: "picture"` adds the capture as a JPEG, `"result"` what Copy and Save make, with the origin and scale that map the image's pixels back to the picture's. Works for screenshots that are not open. |
| `open_screenshot` | Opens a screenshot's window, by id or by the path of a `.lumaeshot` package. |
| `edit_screenshot` | Marks, crop, background, frame and name, applied atomically as one undo step in the screenshot's window. |
| `export_screenshot` | Writes the finished screenshot (crop, look and marks) as a full-size PNG under `~/Movies`, by `export_project`'s path rules, and returns its path. No window opens, and `overwrite` is needed to replace a file. |
| `describe_commands` | The command reference: a line on each command, or, given names, their schemas with an example. |
| `get_more_tools` | Reports a gap: an agent calls it when nothing here does what it was asked, describing the capability it wanted. Nothing in Lumae changes; the description is recorded so the tools can grow towards what agents actually need. |

Clockwise annotation rotation is optional `rotationDegrees` on the mark. A cursor
stamp uses `"kind": {"cursor": {"pointer": "arrow"}}` and takes its size from the
box between `start` and `end`. The styles are `arrow`, `touch`, `macOSArrow`, `macOSPointer` (the pointing
hand), and `macOSIBeam` (the text cursor).

An agent that names no project or screenshot means the one it has been working on, and at
first the frontmost: opening another while an agent works does not send its edits there. When
it last changed one project and last looked at another, an edit, a preview or an export that names
neither is refused, a read means the one it looked at, and `undo` the one it changed.
Several agents can work at once: one's script, export or check does not hold up another's calls.
Replies name the project, and the one in front when that is another. Editing a project that is not open opens it, and
so does editing one that is open without a window — a project the menu bar is
recording into, say — since an edit there could not be undone. While such a
project is still being recorded into, the edit is refused instead: a window
appearing mid-take would land over whatever is being filmed.

Arguments are held to each tool's schema. A key a tool does not take, a number
outside its bounds or a choice it does not offer is refused with where it was
and what is allowed — inside edit commands too — rather than quietly ignored, so
a misspelled `centre` is an error, not a zoom at the default centre. Calls sent
without waiting for each other are applied in the order they were sent.

**Writing edits.** Times are plain seconds, as `get_project` gives them, and a span is a
`start` with an `end` or a `duration`. The `patch…` commands (`patchStyle`, `patchClipStyle`,
`patchTitle`, `patchZoom`, `patchCaption`, `patchAnnotation`, `patchCameraSegmentStyle`) change
the fields they name and keep the rest, `null` taking an optional one away. Something a call
creates can be named, `"id": "$intro"`, and used by that name later in the same call. When
commands are wrong, every problem is reported at once, each with its command.

**Scripts.** `run_script` takes an `async (lumae) => { … }`. `lumae.project()`, `apply()`,
`check()`, `frame()`, `sound()` and the shortcuts (`removeRange`, `addZoomAt`, …) are the tools
themselves, with their rules and messages. A script works on a copy: when it finishes, all it
did lands as one undo step; if it throws, runs past its time (30 s, 60 at most) or uses too
much memory, nothing changes. If you edit the project while one runs, your edit stands and the
script's are refused. `dryRun` shows what it would do. Scripts run in a separate sandboxed
process with no files and no network, so one that never ends is stopped without the editor noticing.

**Following along.** With `reveal`, `edit_project` and `run_script` move the playhead to what
changed and select it in the project's window, unless Lumae is in front and that window is the
one you are in, or it is playing.

**Skills.** What a tool schema cannot say — how long to hold a caption, why a
click can land on the wrong window, what makes a demo worth watching — lives in
guides an agent reads with `get_skill`. The server's opening instructions
are kept short and only point at them, since clients cut long instructions off,
so an agent gets the whole of a guide when it asks for one.

**Seeing the project.** `get_project` lists, for every clip, where and when the
recorded cursor clicked, so an agent can aim a zoom without looking. When it
does need to look, `render_frame` and `sample_frames` return JPEG images that
clients such as Claude Code display and reason over, and `preview_edit` with
`renderAt` shows what a change *would* look like before it is applied. Marks an edit has
cut away are not lost with it: `summary.cutMarks` keeps each one with where its
moment now falls, since a mark sits in the lead-in that gets removed first. A frame
is about 500 tokens at the default width; a six-frame grid costs about the same
as one frame.

Set a freeform mesh using `style.background.mesh.gradient` in `updateStyle` or
`setClipStyle`. Supply two to eight `points`, each with its own UUID `id`, normalized
top-left `position`, and sRGB `color`. Set `grain` and `drift` between 0 and 1. Drift
repeats every 4 seconds of timeline time. Rendered stills use the requested
timeline time.

Set `style.cursor.clickSound` on `updateStyle` to one of the preset IDs in picker
order: `click4`, `asmrMouse`, `click3`, `click2`, or `click1` (displayed as
Click 1 through Click 5). Omit the field to turn it
off. Set `style.cursor.clickSoundVolume` from 0 to 1 to change the volume
(default 0.25). The effect plays in the editor and movie exports without a timeline lane.

Set `style.keyboardSound` on `updateStyle` to `keyboard1`, `keyboard2`, or
`keyboard3`. The preset plays varied taps where a screen recording has
keystroke timing. New recordings capture this by default when Lumae has Input
Monitoring permission. For an MCP recording, send `options.capturesKeystrokes: true`
to opt in for that take. The result reports whether keyboard capture started.
Sound selections can be changed on their own with `patchStyle`, `null` turning one off.

**Exporting.** `export_project` writes the video through the same pipeline as
the Export sheet, but not to the same places. An agent's write has no save panel
behind it, so the only sandbox grant available is Lumae's `~/Movies` access, and
a destination outside it is refused with `destination_outside_movies` (default
`~/Movies/Lumae Exports/<project name>.mp4`). Ask the agent to move the file
afterwards if it belongs elsewhere. A file already there is replaced only with
`overwrite`, and only once the new one is complete, so a render that fails leaves
it; a folder or a package at the path (an iMovie library, a Final Cut bundle) is
never replaced. A second export to a file that is still being written is refused
until the first is done. The Export sheet is not limited this way:
picking a file in the panel is itself the grant, so a person can export
anywhere, and the panel reopens wherever they last did. The call returns when
the file is complete, which can take a while for long projects.

`codec` picks the format: `h264` (plays everywhere), `hevc` (smaller),
`proRes422LT` / `proRes422` / `proRes422HQ` / `proRes4444` for handing to an
editor (always `.mov`, and large), or `gif` for something silent that loops in
a chat or a README. `quality` (`good` / `high` / `best`) applies to H.264 and
HEVC only. A GIF takes `gifFrameRate` and `gifColors`, and wants a small
`longEdge`, 720 or less, since GIF has no inter-frame compression to lean on.
`longEdge` is accepted between 240 and 7680 pixels, and a destination inside a
`.lumae` project package is refused (`destination_inside_package`) even under
`~/Movies`. `sample_frames` and `preview_edit`'s `renderAt` render at most 16
frames per call.

**Screenshots.** `edit_screenshot` takes the screenshot editor's own commands, so an
agent's change is an undo step in its window like one made by hand: `addAnnotation`,
`updateAnnotation`, `removeAnnotations` and `reorderAnnotation` (the marks are the
video's — arrows, lines, rulers, boxes, ellipses, pen strokes, highlights, spotlights,
blurs, labels, step numbers, stickers and cursor stamps — with the same limits, placed
in the picture's pixels, `size` in `get_screenshot`, which on a Retina capture is twice
its point size); `setCrop` (omit `crop` to show the whole picture); `setBackground`
(omit `background` for none; the first background on a plain picture brings padding,
rounded corners and a shadow, as in the editor); `setLook` (padding, corners and shadow,
changing only the fields sent); and `rename`. A mark sent without an `id` gets one, and
without a `style` gets the editor's default at the capture's scale. Commands apply in
order and atomically, each seeing what the one before left. To aim a mark, look first:
`get_screenshot` with `image: "picture"` and convert with the reply's `image` (picture
pixel = origin + image pixel / scale). Editing a screenshot that is not open opens its
window. A screenshot's background picture cannot be added from a file yet.

`take_screenshot` names its target the way `start_recording` does, and there is no selector.
Like a recording, it is never invisible at the Mac: the floating thumbnail shows for every
one, even when Settings opens the editor after a capture, since an editor window could land
over what the agent is working on. It starts with the look your own screenshots start with,
leaves the clipboard alone, and leaves Lumae's windows out unless Lumae may capture itself.
It is refused during a recording, and without the Screen Recording permission it fails with
`screen_recording_denied`, as `start_recording` does.

**Recording — Lumae films; the agent decides.** Nothing in the server chooses what to
demonstrate or where to click. This is worth saying out loud, because the tools alone read as
though Lumae might do the whole thing. The loop is: `list_capture_targets` → `start_recording`
→ *the app is worked while the recording runs* → `stop_recording` → edit → export.

Working the app can happen two ways. The client's own input is faster and needs no extra
permission — right for setup and for anything not being filmed. `perform_gesture` hands the
movement to Lumae, which performs it with a hand's pacing and only while a recording is
running — right for the moments on camera. The difference is timing that cannot be added
afterwards: Lumae can smooth the pointer's travel across a jump when it draws it, but never add
the pause before a click, because the video already shows the app reacting.

`list_capture_targets` reports what there is; `start_recording` points at one
of them and returns once pixels are actually being written, so no error means the capture is
under way. It records into a project you name or one it creates, and `stop_recording` returns
when the clip has landed, with the summary — so an agent can record and then edit without a
second lookup. Lumae records the cursor path and clicks alongside the video, which is what
`auto_zoom` and the drawn cursor use afterwards.

Front the window being driven before acting on it. Opening or creating a project brings a window
forward, which may land over the one the agent is working. Capture is unaffected — a window
filter captures its window whatever sits over it — but clicks are not, and a click on the wrong
window does nothing visible and reports nothing, which is a confusing way to lose several
minutes. `start_recording` raises the window it was pointed at once the project's own window has
opened, which covers the ordinary case; it cannot cover a window that something else raises
later, and activating another app is cooperative on macOS and may be declined. So check rather
than assume: `list_capture_targets` lists windows front to back with their frames, and a click
anywhere in a window brings it forward.

Whichever route, move in short eased steps rather than jumping the pointer about, and let a
moment pass before each click; a pointer that teleports had no path for Lumae to draw. Batching
steps into one `perform_gesture` call matters more than it looks: the recording runs in real
time, so every round trip an agent takes is dead video for someone to cut out later.

`perform_gesture` needs macOS's **Accessibility** permission as well (System Settings ›
Privacy & Security › Accessibility; on macOS 27 the page is called **Device Control and Data
Access** — add Lumae with + if it is not listed), and refuses outside a recording. That second limit is deliberate: it keeps the tool a way of making a filmed moment
look deliberate rather than a way to operate someone's Mac, and inside a recording the
countdown has already run and the HUD is on screen, so nothing moves the pointer without the
person at the machine knowing a capture is under way. It holds for the whole gesture, not only
its first step: `stop_recording` lands while one is running, and ends it where it stands rather
than leaving it driving the Mac over whatever comes next. The outcome then says how many steps
were left, which is worth reading before planning cuts from beats that may not have happened.

Everything a gesture takes is bounded by what a take can afford — 64 steps, a `pause` of at
most 10 s, 500 characters per `type` step — because it all runs in real time and the recording
is open the whole while. Split a long string across steps with the pauses a person would take.

Only the *choosing* of a target is different from a recording a person starts, and two
courtesies that would get in an agent's way: Lumae leaves its own windows where they are rather
than hiding them for the take, and leaves Esc and Return alone during the countdown. The
countdown and the floating HUD still show, whoever began it: a recording an agent started is
never invisible at the machine it runs on. `countdownSeconds: 0` skips the wait, not the HUD.
From the HUD the person can also stop, restart or discard the take: a restart throws away what
was filmed, marks included, counts down again on the same target and ends a running gesture
where it stands; after a discard nothing is running and `stop_recording` answers
`not_recording`.
Anything left out of `options` keeps whatever the user last chose in the app, except the
microphone and the camera, which stay off unless the agent asks: the person's own recordings
are where they meant to talk and be seen, and an agent's take is not. An agent's choices
apply to its own recording without saving over those settings.

The Screen Recording permission is the app's, not the agent's. Without it `start_recording`
fails with `screen_recording_denied` and Lumae shows its setup window, because an agent
cannot grant a macOS privacy permission on the user's behalf — ask the person at the machine.

One trap belongs to display and area capture in particular: Lumae's own windows are left out
of the *picture*, but they are still on the screen. An agent aiming by coordinate can click a
window that the recording does not show, which does nothing it can see, records no click, and
reports no error. While
`selfCaptureAllowed` is false those windows are missing from `list_capture_targets` too, so
their frames have to come from somewhere else: move them aside first, or film a window rather
than a display.

Turn on “Allow Lumae to capture its own windows” in Settings › General to record
Lumae windows. With the setting on, `list_capture_targets` includes those windows
with `isLumae: true`. The existing `-capture.allowsSelf YES` launch argument also
enables the preference for that launch.

**A caveat worth knowing before reading frames back.** ScreenCaptureKit stores a frame only
where the picture changed, so a demo that sits still holds one frame for as long as nothing
moves — a still window measured six frames in fifteen seconds. `render_frame` with `source:
true` reads the recording itself, so it has nothing to show inside such a stretch and says so
in those words. The composed frame (the default) has one at every time.

**Marks, and the dead air problem.** A recording runs in real time while an agent thinks, so a
screenshot-reason-act loop leaves seconds of nothing between every action. `mark_moment` is the
cheap fix: called as each beat happens, it timestamps a label into the recording, and
`get_project` reports marks per clip in both timeline and media time alongside the clicks. The
silence between two marks is the dead air to cut, and the marks themselves say which beats are
worth a zoom. Nothing else in a recording records what a click *meant*.

**Cutting the take down.** A recording runs in real time, so it carries whatever the agent did
before its first action and after its last — and its own thinking in between. `trimToContent`
on `stop_recording` removes the ends: from half a second before the first mark to a settle after
the last thing the driver did. The two ends come from different places deliberately. A mark says
when a beat *started*, which is the right head and the wrong tail, since the beat is what follows
it — trimming to the last mark truncates the last thing the demo did. The tail is the latest of
the marks and the recorded input instead, because the dead air at the end is the agent doing
nothing, so the agent's own last action is what bounds it. A take with nothing worth removing is
left alone. If a trim leaves more than you wanted, `edit_project` takes the rest off.

**Transcripts.** `transcribe` runs Apple's on-device speech recognition over the project's
narration (or the clips' own sound when there is none) and returns every word with the timeline
seconds it was said over. It changes nothing unless `writeCaptions` is passed, which groups the
words into caption lines and sets them as one undoable edit — reading a transcript to plan cuts
is a different job from wanting captions, and the common case should not be a mutation.

## How it works

The app hosts the server (the official MCP Swift SDK's `Server`) and listens
on a Unix socket inside its sandbox container. The helper relays the client's
stdio to that socket, answers the handshake and the tool list itself so that
starting a client does not launch Lumae, launches the app for the first tool
call when it is not running, and stages
files named by `import_media` into `~/Movies/.lumae-mcp-inbox` so the sandboxed
app is allowed to read them — that folder rather than the container beside the
socket, because only the app itself may create a file in its container. The app
removes each staged copy after importing, and clears anything a day old when it
starts. Only your user account can reach the socket.

## Troubleshooting

- **"Lumae is not available"** (JSON-RPC error -32000): the helper could not
  reach the app within 20 seconds. Check that Lumae launches on its own, and
  that the helper you configured is the one inside the Lumae you run
  (Settings › MCP Server shows the path). The bundle from the MCP Registry
  runs the helper inside your installed Lumae, so without one it answers
  every request with this error, saying Lumae is not installed.
- **"Lumae closed the connection"** (also -32000): Lumae quit, or an update
  relaunched it, while the call was in flight. Retry; the next tool call
  launches it again.
- **The helper's diagnostics** go to its stderr, which most clients show in
  their MCP logs: `lumae-mcp: Lumae is not running; launching it`,
  `connected to Lumae`, `could not reach Lumae: …`. Nothing appears before
  the agent's first tool call: until then the helper has no reason to reach Lumae.
- **The app's side** logs to the unified log:
  `log show --predicate 'subsystem == "coderlife.Lumae" AND category == "mcp"' --last 1h --info`.
- **A Lumae somewhere other than /Applications:** `LUMAE_MCP_APP=/path/to/Lumae.app`
  tells the helper which copy to launch; `LUMAE_MCP_SOCKET` overrides the socket
  path.
- **Undo did more than one edit:** every request is its own undo step. If two
  edits ever merge into one, that is a bug — please report it.

## Privacy

Analytics record, in the shape PostHog's MCP Analytics reads, that a client
reached Lumae with its first tool call (its name and version, e.g.
`claude-code`), that it listed the tools afterwards, and which tool was called with what outcome, error category and duration, plus
the shape of its arguments (which commands, what numbers, which options, with
every piece of text such as names, captions and paths replaced by a
placeholder) and the one-sentence reason the agent gives for the call, which
every tool asks for in its `context` argument. A `get_more_tools` call records
the agent's description of the gap in the same way, and nothing else. Never the
results or the project itself. Nothing about your projects leaves the Mac through MCP
except what the connected client asks for and shows you.
