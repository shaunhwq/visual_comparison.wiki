### <u> Switching file or methods </u>

| Action | Description |
| --- | --- |
| Scroll mouse | Moves the preview window |
| Click in preview window | Changes to selected file |
| Press <kbd>a</kbd> or <kbd>d</kbd> or <kbd>←</kbd> or <kbd>→</kbd> | Show previous or next file |
| Press <kbd>1</kbd> to <kbd>9</kbd> | Switches to specific mode, or toggles back to comparison mode. Shows single method |
| Press <kbd>z</kbd> or <kbd>c</kbd> or  <kbd>↑</kbd> or <kbd>↓</kbd> | Show previous or next method |
| Click on <kbd>Method:</kbd> | Popup appears to select methods to show |
| Click on <kbd>Idx:</kbd> | Popup appears to change to index, must be int and lesser than number files |
| Click on <kbd>Filter:</kbd> | Popup appears, users able to filter by image/video name, height, width, etc |

### <u> Saving / Copying to clipboard </u>
| Action | Description |
| --- | --- |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>c</kbd> | Copy current view in display to clipboard, can be pasted elsewhere |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>s</kbd> | File export window appears. More instructions below. |

### <u> Video Controls </u>
![Video Controls](https://github.com/shaunhwq/visual_comparison/assets/48981455/031a5c3a-678a-4a01-9815-db9dee0e8e8f)

| Action | Description |
| --- | --- |
| Click on <kbd>⏮</kbd> button | Restarts the video |
| Press <kbd>space</kbd>, <kbd>⏵</kbd>, or <kbd>⏸</kbd> | Pauses/Plays the video |
| Click on video slider | Skips to selected part of video |
| Click on <kbd>+1</kbd>, <kbd>-1</kbd>, <kbd>+10</kbd>, <kbd>-10</kbd> buttons or<br>Press on <kbd>-</kbd>, <kbd>=</kbd>, <kbd>_</kbd>, <kbd>+</kbd> | Skips to next or previous 1 or 10 frames |
| Click on frame number button | Specify frame to skip to |

- Video controls will not appear if there are no videos

### <u> Image Zoom </u>

| Action | Description |
| --- | --- |
| Click on image once | Filled circle appears on screen to indicate first point |
| Click on image again | Rectangle will appear on screen, and crop region will be displayed together with the original |
| Click on image again (with 2 points) | Toggle between frozen and unfrozen bounding box |

- Zoom works on all 3 modes

### <u> File exporting </u>

| Export As | Description |
| --- | --- |
| Image | Exports the current view as an image. Could be used for all modes of operation. |
| Video, Fixed(Concatenated) | Concatenates currently selected videos horizontally. Input: 5 videos with dimensions 720(w)x1280(h). Output: 3600(w)x1280(h) |
| Video, Custom | For recording user actions (e.g. specific/compare/zoomed etc.). Video writing terminates if video dimensions change during recording, which could occur if zooming/resetting zoom or changing from specific/compare to concatenate mode, and vice versa. Could be used on images/video comparison |
