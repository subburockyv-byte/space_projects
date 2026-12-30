# space_projects
# ISS Tracker

A web page that shows the position of the International Space Station on a map.

## Features
- Latitude, longitude, altitude and speed, requested every second
- Free-move and centred map modes
- Roadmap, terrain, satellite and hybrid map styles
- Miles or kilometres

## How it works
JavaScript requests the station's data from the [Where The ISS At API](https://wheretheiss.at/w/developer), moves a marker on a Leaflet map and updates the information panel.

## Technology
HTML, CSS, JavaScript and Leaflet

## Run it
An internet connection is needed. From the repository folder:
```bash
cd ISS-Tracker
python -m http.server 8000
```
Open http://localhost:8000

## Screenshots
These use simulated positions and a placeholder map.


https://github.com/user-attachments/assets/1d16961a-fddd-4573-a418-d57a763b4427


## Limitations
- Shows the current position only, with no orbit path or pass prediction.
- Depends on third-party services. Google map tiles are loaded directly; switching to a provider whose terms allow this is advisable.
