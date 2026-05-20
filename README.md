# Evasion Notes Overlay

Evasion Notes Overlay is a Windows desktop overlay for keeping two editable note pages available while you work. This open source package currently includes the overlay and notes features only.

## Files

- `Evasion.exe` - The application.
- `README.md` - This guide.
- `notes1.txt` - Created or loaded for the Notes 1 tab.
- `notes2.txt` - Created or loaded for the Notes 2 tab.

## Requirements

- Windows 10 or Windows 11.
- A GPU and driver that support the Windows DirectComposition overlay path.

## Start The App

1. Open this folder.
2. Run `Evasion.exe`.
3. The overlay opens on the Home tab.
4. Use the hotkeys below to show, hide, interact with, resize, or exit the overlay.

## Home Screen Hotkeys

| Key | Action |
| --- | --- |
| `F1` | Show or hide the overlay. |
| `F4` | Toggle interactive mode. |
| `F5` | Toggle resize mode. This works only while `F4` interactive mode is active. |
| `F11` | Exit the application. |

## Status Indicators

The top-left indicators show the current interaction state.

| Indicator | Green | Red |
| --- | --- | --- |
| `F4 Interactive` | Click-through mode. Mouse clicks pass to apps underneath. | Interactive mode. You can click tabs, edit notes, drag, and scroll. |
| `F5 Resize` | Fixed size. | Resize mode. Drag edges or corners to resize the overlay. |

## Using Notes

1. Press `F4` to enable interactive mode.
2. Click the `Notes 1` or `Notes 2` tab.
3. Click inside the note area and type.
4. Use `Paste` to insert clipboard text.
5. Use `Clear` to empty the current note.
6. Use `Save` to write the current note to disk.
7. Press `F4` again to return to click-through mode.

Saved notes are stored as `notes1.txt` and `notes2.txt`. Keep those files in the same folder as the application if you want the app to load them again next time.

## Resizing

1. Press `F4` to enable interactive mode.
2. Press `F5` to enable resize mode.
3. Drag an edge or corner of the overlay.
4. Press `F5` again to lock the size.
5. Press `F4` again to return to click-through mode.

Minimum size is 400 x 200 pixels.

## Overlay Behavior

The app renders its notes UI as a hardware-accelerated desktop overlay. Use `F1` when you need to temporarily hide or show it, and use `F4` when you need to switch between interacting with the overlay and working with windows underneath it.
