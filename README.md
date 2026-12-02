# Minimize everywhere

Turn empty space around your taskbar into invisible shortcuts for **Show desktop**. Click inside a selected area to minimize your windows and reveal the desktop. Click again to restore them.

This mod was designed to be used with [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) themes that crop the taskbar into a floating dock, leaving empty space around it, but it does not require Taskbar Styler.

![Minimize everywhere demonstration](https://raw.githubusercontent.com/alisonrsrs/minimize-everywhere/main/assets/demo-v1.9.webp)

## How to use

![Area selection demonstration](https://raw.githubusercontent.com/alisonrsrs/minimize-everywhere/main/assets/area-selection-v1.8.webp)

The mod creates invisible buttons over your confirmed taskbar areas automatically, without another mod or a click-through setting. Use Windhawk's standard enable/disable control to activate or deactivate the mod.

With the mod enabled in Windhawk:

On first use, the area selector opens automatically once. Cancel or Esc closes it without activating new areas. It will not reopen automatically after cancellation, settings changes, or restarting Explorer. Use the selection shortcut below to open it again. Existing confirmed selections remain active when you cancel edits.

1. Move the pointer to the monitor you want to configure and press **Ctrl + Alt + F8** to open the area selector. This is the default shortcut; you can change it in the mod's **Settings**.
2. Drag a rectangle over each empty taskbar area you want to use. Selection is limited to the white taskbar frame, including its upper edge; blue outlines show the selected areas. Use **Enable on wallpaper** for clicks elsewhere on the desktop. Keep your selections away from taskbar icons, Start, search, the clock, and other controls.
3. Click **Confirm** to save and activate the selected areas, or **Cancel** to discard the current edits. **Reset** clears the draft selection. **Backspace** removes the last rectangle.
4. Click inside a saved area to show the desktop. Click again to restore the windows.
5. Press **Ctrl + Alt + F7** to preview the saved areas. Press it again to hide the preview early. This shortcut can also be changed in **Settings**.

A fresh installation is inactive until at least one area is selected and confirmed. Resetting and confirming an empty selection disables the click action. Turn on **Enable on wallpaper** to activate all empty wallpaper. Invisible taskbar buttons intercept clicks inside their selected rectangles, so select empty taskbar space only. Outside those rectangles, taskbar controls and desktop icons retain their own actions. Whole-wallpaper activation does not create taskbar buttons without confirmed areas. Dragging a selection rectangle does not trigger Show desktop.

In **Clicked monitor only** mode, the mod restores the windows minimized by its previous click on that monitor. Windows that were already minimized are excluded.

### Install from Windhawk

1. Download and install [Windhawk](https://windhawk.net/).
2. Open Windhawk and select **Explore**.
3. Search for **Minimize everywhere**.
4. Open the mod and click **Install**.

## Key Features

- **Invisible click areas.** Turn selected empty wallpaper into shortcuts to show the desktop and restore your windows.
- **Visual area selection.** Draw multiple rectangles, review their outlines, and confirm them together.
- **Resolution-aware areas.** Saved areas follow the monitor dimensions. Areas selected within the bottom taskbar strip also follow its height.
- **Monitor scope.** Apply the action to all monitors or only to the monitor you click.
- **Fullscreen protection.** Activation is blocked by default while a visible fullscreen application is detected.
- **Configurable gestures.** Choose left or right click, with an optional keyboard modifier.
- **Area preview.** Temporarily display rounded outlines with a custom HEX color and independent frame and fill opacity.

## Related mods

[Click on empty taskbar space](https://windhawk.net/mods/taskbar-empty-space-clicks) configures actions on the taskbar window. Minimize everywhere receives clicks on selected desktop wallpaper and uses its own invisible buttons for selected taskbar areas. The latter work with click-through disabled and do not alter taskbar input windows or clipping. Its visual editor supports multiple arbitrary, resolution-aware regions across monitors and a configurable preview. This submission keeps a focused Show desktop action with a region editor, stored monitor-relative layouts, previews, and owned invisible taskbar buttons. Adding this to the existing multi-action mod would introduce that separate configuration and persistence workflow. Such an extension is technically possible; keeping this focused workflow separate is a scope and maintenance proposal for the maintainer to assess.

[Win+D per monitor](https://windhawk.net/mods/win-d-per-monitor) provides a keyboard-based, per-monitor desktop action. The clicked-monitor setting here applies that scope to the user-defined wallpaper click areas.

Invisible taskbar buttons are owned by this mod and do not modify the taskbar region, subclass InputHost windows, or read another mod's settings. They implement Show desktop shortcuts, not general click-through to other applications. They hide while editing or while fullscreen protection is active, and follow confirmed areas after monitor layout changes. Taskbar buttons are part of the mod's standard behavior and are removed when you disable the mod in Windhawk.

## Configuration

Change these options in the mod's **Settings** tab and click **Save** to apply them. Invisible buttons are built in and activate after you confirm taskbar areas; use Windhawk's standard mod control to enable or disable the mod. The selector is limited to the taskbar frame. **Enable on wallpaper** separately enables clicks on empty desktop wallpaper.

| Setting | Default | Description |
| --- | --- | --- |
| Open area selector | Ctrl + Alt + F8 | Opens the selector for taskbar areas. Change the shortcut using Ctrl, Alt, Shift, or Win with F1 through F12. |
| Enable on wallpaper | Off | Minimize your windows by clicking empty wallpaper on the desktop. Click again to restore them. |
| Monitor scope | All monitors | Show or restore windows across all monitors, or choose Clicked monitor only. The clicked-monitor mode restores windows minimized by the previous click and excludes windows that were already minimized. |
| Allow activation with fullscreen apps | Off | By default, activation and previews are blocked while a fullscreen app is visible. Enabling this also permits invisible taskbar buttons over fullscreen content. **Warning: this may cause problems in games, including FPS games.** |
| Activation mouse button | Left click | Choose Left click or Right click to trigger Show desktop in selected areas and, when enabled, on desktop wallpaper. |
| Activation modifier | None | Choose None, Ctrl, Alt, Shift, or Ctrl + Alt. Hold the selected modifier combination while clicking. |
| Preview click areas shortcut | Ctrl + Alt + F7 | Shows the saved areas without opening the editor. Press again to hide. Change the shortcut using Ctrl, Alt, Shift, or Win with F1 through F12. |
| Preview duration (seconds) | 5 | Automatically hides a temporary preview after 1–30 seconds. Ignored when Always show preview is on. |
| Always show preview | Off | Keeps saved areas visible. Previews hide while editing or while fullscreen protection is active, and follow display layout changes. |
| Preview color (HEX) | #FFFFFF | Frame and fill color in #RRGGBB format. The default is white. |
| Frame opacity (%) | 100 | Preview frame opacity from 0 (transparent) to 100 (opaque). |
| Fill opacity (%) | 10 | Preview fill opacity from 0 (transparent) to 100 (opaque), independent of the frame. |
| Preview corner radius | 12 | Corner radius from 0 to 200 screen pixels. Use 0 for square corners. |

## License

MIT. See [LICENSE](https://github.com/alisonrsrs/minimize-everywhere/blob/main/LICENSE).
