# CamCussion

Webcam eye tracking for concussion screening.

After a concussion, the eyes often lose the ability to follow a moving target
smoothly (*smooth pursuit*). CamCussion runs that test with only a laptop and
its webcam: a red dot travels around the edge of the screen, the patient
follows it with their eyes, and the software records where each pupil is in
every frame. Comparing the pupil path with the dot's path shows how well the
gaze keeps up.

```mermaid
flowchart LR
    C[Calibrate<br/>5 s on a centre dot] --> D[Moving target<br/>pygame, full screen]
    D --> W[Webcam capture<br/>1280×720 @ 30 fps]
    W --> Q[Worker queue]
    Q --> P[Pupil detection<br/>OpenCV + dlib landmarks]
    P --> CSV[(data.csv<br/>pupils + target per frame)]
    CSV --> A[Analysis<br/>gaze angle vs target angle]
```

## How it works

1. **Calibration.** The patient looks at a dot in the centre of the screen for
   5 seconds. The average pupil positions become the reference point.
2. **Test.** The dot moves clockwise around the screen for up to 5 minutes.
3. **Capture.** A timed capture loop grabs frames at the camera's frame rate
   and stores the dot's position at the same instant. Frames go into a queue,
   so slow pupil detection never delays capture.
4. **Detection.** A worker thread finds both pupils in each frame using facial
   landmarks (dlib) and image processing (OpenCV) and appends them to
   `outs/data.csv`.
5. **Analysis.** `plot_processed_pupil_coordinates.py` converts pupil and target
   positions into angles around the calibration point (unwrapped over time) and
   plots how closely each eye's angle follows the target, along with pupil
   velocity.

## Files

| File | What it does |
| --- | --- |
| `main.py` | Calibration, capture loop, worker queue |
| `display.py`, `trajectory.py`, `point.py` | The moving target (pygame) |
| `plot_pupil_coordinates.py` | Raw pupil positions per frame |
| `plot_processed_pupil_coordinates.py` | Gaze angle vs target angle, velocity |
| `environment.yml`, `Dockerfile` | Environment (NumPy, OpenCV 3.4, dlib 19.17) |

## Status

Research prototype from my time at KIT. It runs on Windows (the display uses
the Win32 API for screen size). The pupil detector builds on the open-source
GazeTracking project and is imported as a separate package. It is a screening
aid for research, not a medical device.
