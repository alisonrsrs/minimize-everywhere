# Minimize everywhere

Turn empty space around your taskbar into invisible shortcuts for **Show desktop**. Click inside a selected area to minimize your windows and reveal the desktop. Click again to restore them.

This mod was designed for [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) themes that leave empty space around a floating dock. With **Click-through taskbar** enabled in Taskbar Styler, you can use the wallpaper on either side of the dock as a shortcut.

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

1. Enable **Click-through taskbar** in [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) when using transparent space around a dock.
2. Move the pointer to the monitor you want to configure and press **Ctrl + Alt + F8** to open the area selector.
3. Drag a rectangle over each empty area you want to use. A thin white frame marks the taskbar bounds, and blue outlines show the selected areas.
4. Click **Confirm** to save, or **Cancel** to discard the current edits. **Reset** clears the draft selection. **Backspace** removes the last rectangle.
5. Click empty wallpaper inside a saved area to show the desktop. Click again to restore the windows.
6. Press **Ctrl + Alt + F7** to preview the saved areas. Press it again to hide the preview early.

A fresh installation is inactive until at least one area is selected and confirmed. Resetting and confirming an empty selection disables the click action. Enable **Use the whole wallpaper** explicitly to activate all empty wallpaper. Desktop icons and taskbar controls retain their own actions. Dragging a selection rectangle does not trigger Show desktop.

In **Clicked monitor only** mode, the mod restores the windows minimized by its previous click on that monitor. Windows that were already minimized are excluded.

## Related mods

[Click on empty taskbar space](https://windhawk.net/mods/taskbar-empty-space-clicks) configures actions on the taskbar window. Minimize everywhere receives clicks on the desktop wallpaper, including wallpaper exposed by Click-through taskbar. Its visual editor supports multiple arbitrary, resolution-aware regions across monitors and a configurable preview. These desktop regions and their editor are the reason for this separate mod.

[Win+D per monitor](https://windhawk.net/mods/win-d-per-monitor) provides a keyboard-based, per-monitor desktop action. The clicked-monitor setting here applies that scope to the user-defined wallpaper click areas.

Taskbar hit testing remains the responsibility of the taskbar and its styling mods. If a transparent area still belongs to the taskbar window, desktop clicks cannot reach this mod.

## Configuration

Change these options in the mod's **Settings** tab and click **Save** to apply them.

| Setting | Default | Description |
| --- | --- | --- |
| Open area selector | Ctrl + Alt + F8 | Opens the visual selection menu. Use Ctrl, Alt, Shift, or Win with F1 through F12. |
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
