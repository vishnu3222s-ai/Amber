# Heliostat Track Lab

A dependency-free interactive heliostat tracking simulator. Adjust solar time,
switch between automatic and manual tracking, and inspect how the two-axis
azimuth/elevation drives affect the reflected beam and receiver aim error.

## Run

Serve the project from its root directory:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080`. In manual mode, use the azimuth and
elevation sliders to move the mirror; choose **Re-align tracker** to return to
automatic sun tracking.

The solar-position and reflection model is a conceptual demonstration, not a
field-ready controller or structural design.
