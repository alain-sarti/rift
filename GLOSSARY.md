# Rift

Rift is a tiling window manager for macOS. This glossary fixes the words for what Rift manages, and marks where a word means something different from macOS's use of it.

## Language

### Displays and Spaces

**Display**:
A physical monitor attached to the Mac, including the built-in panel.
_Avoid_: Screen, monitor

**Space**:
A macOS desktop, the kind created and switched in Mission Control. Rift observes Spaces and never creates them; each display shows one Space at a time.
_Avoid_: Desktop, virtual desktop, workspace

**Activated Space**:
A Space on which Rift manages windows. On any other Space, Rift leaves every window alone.
_Avoid_: Enabled space, managed space, active space (macOS's word for the Space a display currently shows)

**Topology**:
The connected displays and the Space each one shows, as Rift last saw them in a stable state.

### Workspaces

**Workspace**:
A named, numbered set of windows that Rift shows together and puts away together. A workspace lives inside a Space and macOS doesn't know it exists, so switching workspaces never switches Space.
_Avoid_: Virtual workspace, virtual desktop, space

**Active workspace**:
The workspace a display currently shows.
_Avoid_: Current workspace, focused workspace

**Workspace mode**:
Whether each display has its own numbered set of workspaces (per-display) or one set is shared across all displays (global). In global mode a workspace still sits on exactly one display at a time.

**Workspace rule**:
A configured preference that gives one workspace a layout mode or a display.

**App rule**:
A configured match on new windows that decides their workspace, whether they float, and whether Rift manages them at all.
_Avoid_: Window rule

### Windows

**Managed window**:
A window Rift has taken responsibility for: it belongs to a workspace and Rift decides when it is shown. Any other window is unmanaged and Rift ignores it.

**Tiled window**:
A managed window whose position and size come from its workspace's layout.

**Floating window**:
A managed window that keeps the position and size the user gave it. It still belongs to a workspace.

**Parked window**:
A managed window whose workspace is not active, moved out of view to a corner of its display. macOS still considers it open and on screen.
_Avoid_: Hidden window

**Hidden**:
macOS's state for the windows of an app the user hid (Cmd+H). Rift never hides windows itself; it parks them.

**Minimized**:
macOS's state for a window sent to the Dock. A minimized window is unmanaged until it comes back.

**Claimed window**:
A managed window that an external client has temporarily taken out of Rift's management. It keeps its workspace assignment and returns there on release.

**Focused window**:
The window that receives keyboard input, in macOS's sense.

**Selection**:
The window or container a workspace's layout treats as current. Each workspace remembers its own selection, so it can differ from the focused window.

**Fullscreen**:
A managed window enlarged to cover its whole display while staying in its workspace and Space.
_Avoid_: Maximized, zoomed

**Fullscreen within gaps**:
Fullscreen that stops at the outer gaps.

**Native fullscreen**:
macOS's fullscreen, which moves the window onto a Space of its own. Rift stops managing the window until it leaves.

**Window ID**:
Rift's own identifier for a window, valid only while Rift and the owning app keep running.

**Window server ID**:
macOS's number for the same window.

### Layout

**Layout mode**:
The rule set that arranges a workspace's tiled windows: traditional, BSP, stack, master-stack, scrolling or floating.
_Avoid_: Layout type, layout style, layout engine

**Layout**:
The arrangement of one workspace's windows under its layout mode. Every workspace has exactly one.
_Avoid_: Tree

**Layout file**:
A layout saved to disk so it can be restored later.

**Tile**:
The rectangle a layout assigns to one tiled window or one stack.

**Container**:
A group of tiles, or of further containers, laid out side by side in one orientation.

**Stack**:
Several windows sharing one tile, with one in front and the others reachable through stack tabs. A stack is a part of a layout, not a layout mode.
_Avoid_: Group, tab group, accordion

**Stack tab**:
The marker Rift draws beside a stack for each of its windows. Unrelated to macOS's native window tabs, which an app merges into a single window.

**Stack layout**:
The layout mode in which the whole workspace is a single stack.

**Master area**:
In the master-stack layout, the part of the display reserved for the main window or windows.

**Stack area**:
In the master-stack layout, the part that holds every window not in the master area. It is not a stack: its windows are tiled side by side.

**Strip**:
In the scrolling layout, the row of columns that runs past the edges of the display and is scrolled into view.

**Column**:
One vertical slot of the strip, holding one window or several.

**Outer gap**:
The empty margin between tiled windows and the edge of the display.

**Inner gap**:
The empty margin between neighbouring tiled windows.

### Interface

**Overview**:
Rift's own full-display view of workspaces and their windows, used to switch workspace and drag windows between them. Commands and settings still spell it `mission_control`.
_Avoid_: Mission Control

**Mission Control**:
macOS's built-in view of windows and Spaces. Rift doesn't control it.

**Binding mode**:
A named set of key bindings that replaces the default set while it is active.
_Avoid_: Keymap, layer

### Architecture

**Reactor**:
The part of Rift that keeps its picture of windows, workspaces and Spaces in step with what macOS reports, and decides what to change in response.
