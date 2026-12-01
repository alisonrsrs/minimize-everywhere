# Minimize everywhere

Turn empty space around your taskbar into invisible shortcuts for **Show desktop**. Click inside a selected area to minimize your windows and reveal the desktop. Click again to restore them.

This mod was designed to be used with [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) themes that crop the taskbar into a floating dock, leaving empty space around it, but it does not require Taskbar Styler. Enable **Independent taskbar buttons** to use selected empty taskbar areas without another mod or a click-through setting. If you already use **Click-through taskbar** in Taskbar Styler, wallpaper-only handling remains available as an alternative.

![Minimize everywhere demonstration](https://raw.githubusercontent.com/alisonrsrs/minimize-everywhere/main/assets/demo.gif)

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

## How to use

1. Enable **Independent taskbar buttons** to use selected empty taskbar areas without another mod. On first use, the selector opens and the buttons remain inactive until you confirm the areas. Keep your selections away from taskbar icons, Start, search, the clock, and other controls: invisible buttons receive clicks inside their rectangles. Alternatively, enable **Click-through taskbar** in [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) for wallpaper-only handling.
2. Move the pointer to the monitor you want to configure and press **Ctrl + Alt + F8** to open the area selector.
3. Drag a rectangle over each empty area you want to use. A thin white frame marks the taskbar bounds, and blue outlines show the selected areas.
4. Click **Confirm** to save, or **Cancel** to discard the current edits. **Reset** clears the draft selection. **Backspace** removes the last rectangle.
5. Click empty wallpaper inside a saved area to show the desktop. Click again to restore the windows.
6. Press **Ctrl + Alt + F7** to preview the saved areas. Press it again to hide the preview early.

A fresh installation is inactive until at least one area is selected and confirmed. Resetting and confirming an empty selection disables the click action. Enable **Use the whole wallpaper** explicitly to activate all empty wallpaper. In wallpaper-only mode, desktop icons and taskbar controls retain their own actions. Independent taskbar buttons intercept clicks inside their selected rectangles, so select empty taskbar space only. Dragging a selection rectangle does not trigger Show desktop.

In **Clicked monitor only** mode, the mod restores the windows minimized by its previous click on that monitor. Windows that were already minimized are excluded.

## Related mods

[Click on empty taskbar space](https://windhawk.net/mods/taskbar-empty-space-clicks) configures actions on the taskbar window. Minimize everywhere receives clicks on selected desktop wallpaper and optionally uses its own invisible taskbar buttons. The latter work with click-through disabled and do not alter taskbar input windows or clipping. Its visual editor supports multiple arbitrary, resolution-aware regions across monitors and a configurable preview. This submission keeps a focused Show desktop action with a region editor, stored monitor-relative layouts, previews, and optional owned invisible taskbar buttons. Adding this to the existing multi-action mod would introduce that separate configuration and persistence workflow. Such an extension is technically possible; keeping this focused workflow separate is a scope and maintenance proposal for the maintainer to assess.

[Win+D per monitor](https://windhawk.net/mods/win-d-per-monitor) provides a keyboard-based, per-monitor desktop action. The clicked-monitor setting here applies that scope to the user-defined wallpaper click areas.

Independent taskbar buttons are owned by this mod and do not modify the taskbar region, subclass InputHost windows, or read another mod's settings. They implement Show desktop shortcuts, not general click-through to other applications. They hide while editing or while fullscreen protection is active, and follow confirmed areas after monitor layout changes. With this option off, taskbar click-through remains the responsibility of the taskbar and its styling mods.

## Configuration

Change these options in the mod's **Settings** tab and click **Save** to apply them.

| Setting | Default | Description |
| --- | --- | --- |
| Open area selector | Ctrl + Alt + F8 | Opens the visual selection menu. Use Ctrl, Alt, Shift, or Win with F1 through F12. |
| Independent taskbar buttons | Off | Invisible buttons over selected taskbar areas; works without Styler or click-through. Confirm areas in the selector on first use. Select empty space only, since these buttons intercept clicks. Whole-wallpaper activation does not create buttons. |
| Use the whole wallpaper | Off | Explicitly enables all empty wallpaper. Otherwise, only selected areas are active. |
| Monitor scope | All monitors | Uses Windows Show desktop across all monitors. Choose Clicked monitor only to minimize and restore app windows assigned to the clicked monitor. |
| Allow activation with fullscreen apps | Off | Overrides fullscreen protection. **Warning: enabling this may cause problems in some games, including FPS games.** |
| Activation mouse button | Left click | Choose Left click or Right click. |
| Activation modifier | None | Choose None, Ctrl, Alt, Shift, or Ctrl + Alt. Hold the selected modifier while clicking. |
| Preview click areas shortcut | Ctrl + Alt + F7 | Shows rounded previews of the saved areas. Press again to hide. |
| Preview duration (seconds) | 5 | Time before the preview disappears automatically (1–30 seconds). Ignored while Always show preview is enabled. |
| Always show preview | Off | Keeps the saved areas visible. The preview hides while editing or while fullscreen protection is active, and follows display layout changes. |
| Preview color (HEX) | #FFFFFF | Color of the preview frame and fill, using #RRGGBB. The default is white. |
| Frame opacity (%) | 100 | Opacity of the preview outline (0–100). 0 is fully transparent and 100 is fully opaque. |
| Fill opacity (%) | 10 | Opacity inside each preview box (0–100), independent of the outline. |
| Preview corner radius | 12 | Corner radius of preview boxes in screen pixels. Use 0 for square corners. |

## License

MIT. See [LICENSE](https://github.com/alisonrsrs/minimize-everywhere/blob/main/LICENSE).
