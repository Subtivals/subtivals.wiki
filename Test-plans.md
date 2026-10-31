# Manual Regression Tests


1. Open a subtitle file, play, pause, stop, and navigate to previous and next subtitles.
2. Check subtitle timing, formatting, styles, preview, and projection output.
3. Try opening and closing files, including starting playback with no file loaded if the UI permits it; confirm there is no crash.
4. Confirm remote control and file reload behavior if those features are part of your setup.
5. Install or launch the build produced by the new CMake-based packaging workflow on each supported platform, checking that translations and resources load.


# Versions

## 2.1


### Displays and projection

1. One-screen startup: On a clean profile, start with one display connected. Confirm the projection window is hidden, the operator window is usable, and the preview is visible by default.
2. Show projection on one screen: Enable Show projection on single screen. Confirm the projection appears and the main window is moved or resized so the controls remain accessible. Toggle it off and confirm projection hides.
3. Existing settings: On a profile from 2.0.3, check that the single-screen preference preserves the prior projection behavior.
4. Two displays: Connect a second display. Confirm projection appears on the selected screen and the single-screen option is disabled. Check that hide-desktop behavior is available only with multiple displays.
5. Hot-plug displays: With preferences open, connect and disconnect a display. Confirm the screen list updates and projection behavior follows the number of connected screens.
6. Projection appearance: Display subtitles and check that the projection window has no unwanted shadow.

### Screen presets

1. Select a display, adjust projection position and size, and save a preset.
2. Restart and confirm the preset restores the same display and geometry.
3. Change display order or reconnect displays in a different order. Confirm the preset follows the display name where possible.
4. Disconnect the preset’s display, then reconnect it. Confirm the screen selection recovers when that display returns.
5. Load an older preset that only stored a screen index and confirm it still works.

### Delay controls and playback

1. Try every delay step: 1/25, 1/24, 1/10, 1/4, 1/2, and 1 second.
2. For each step, use both the menu and +/− controls. Confirm the displayed delay changes by the selected amount in the correct direction.
3. Confirm the menu selection and shortcut labels update when the step changes.
4. Restart Subtivals and confirm the selected step is restored.
5. Check that delay adjustments still work through the remote control, if you use it.

### Language and shortcuts

1. Choose each language from the menu. Confirm the selected language is indicated and the restart message appears.
2. Restart after changing languages. Confirm menus and dialogs use the chosen translation; check the revised Catalan and Spanish text and the Italian interface.
3. Confirm shortcuts are unchanged by the language selection.
4. Edit a shortcut, restart, and confirm the new shortcut is retained and works.
