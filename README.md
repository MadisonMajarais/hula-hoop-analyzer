# Hula Hoop Analyzer

A Flask web app that detects motion in an uploaded video using OpenCV. Upload a video and currently it will:

- Detects hoop movement and identifies the center of the hoop
- Calculate stats including number of revolutions, rpm and average angle.
- Displays a video with the center of the hoop circled
- Displays a plot showing how the hoop drifts horizontally while hula hooping and a plot showing a wave representing how the hoop moved relative to the person

Note: Currently only works with a video that includes a bright blue hoop. (Planning to later add a colour picker to select the hoop)

## Goal

I grew up hula hooping a lot and thought it would be fun to use computer vision to track how the hoop moves while hula hooping.

Note this project is currently ongoing.

I recorded videos hula hooping and added a bright piece of tape onto the hoop to help track the angle and speed the that the hoop moves. I eventually found that it was easier to detect the whole hoop rather than just the tape.

## Setup

1. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running

```bash
python3 app.py
```

Then open `http://127.0.0.1:5000/` in a browser.

## Usage

1. Choose a video file (that contains a bright blue hula hoop) and click Upload.
2. Once processing finishes, the page shows a video with the center of the hoop circled.  It also shows stats and plots.

## Project structure

- `app.py` — Flask routes (upload handling, rendering)
- `hoop_tracker.py` — OpenCV hoop detection logic
- `hoop_stats.py` - Calculates stats including revolutions, RPM and angle
- `hoop_plot.py` - Plots graphs related to hoop center position
- `templates/` — HTML pages
- `static/uploads/` — uploaded videos (gitignored)
- `static/outputs/` — generated annotated videos (gitignored)

## Planned
- Update stats to include direction
- Add colour picker to identify hoop
