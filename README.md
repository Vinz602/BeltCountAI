# BeltCountCV

Count objects moving along a conveyor using traditional computer vision in a browser. Video stays on your device. No installation or external libraries are required.

## Run

Open index.html in Chrome or Edge. Choose Open video for a local recording or Webcam for a live feed. Allow camera access if prompted.

1. Select the travel direction. Adjust line position and length so the green line spans the path of the objects.
2. Pause on a clear belt and select Calibrate empty belt. Resume playback.
3. Adjust the change threshold and minimum coverage so the line turns orange for each item and green between items. For strong contrast, try Light on dark or Dark on light.
4. Export CSV to save the item number, source type and time in seconds before changing sources or resetting.

## How counting works

Background change compares each pixel along the line with the calibrated frame using the largest absolute difference across RGB channels. The other modes use brightness. After two clear frames, two consecutive frames at or above the coverage threshold register one item. Coverage must fall below 70% of that threshold for two frames before another item can register.

Use a fixed camera and a single lane with gaps between items. Overlapping objects, camera movement, shadows, lighting changes and dropped frames can cause errors. The counter does not classify objects or determine their direction.
