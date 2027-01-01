# AnatoLab

An interactive 3D human anatomy and virtual dissection atlas for medical students.

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000/index.html

## Licences

- **Code** (`index.html` and the app logic): MIT, see [LICENSE](LICENSE).
- **Data** (`data/*.b64` and the anatomy content they contain) is not MIT. It keeps the licences of its sources:
  - **BodyParts3D** (bones): © The Database Center for Life Science, CC BY-SA 2.1 Japan
  - **Z-Anatomy** (muscles, nerves, vessels, organs, cartilage): CC BY-SA 4.0
  - **Gray's Anatomy** (1918 text, origin and insertion wording): public domain
  - **TA2**: see the app credits

Data derived from CC BY-SA sources must be shared under the same licence (ShareAlike).

This project is for education. It is not a medical device and is not a substitute for clinical references.
