# AnatoLab

**A free, interactive 3D human anatomy atlas and virtual dissection lab, built for medical students.**

**Live site: https://anatolab-peach.vercel.app/**

Open the link and explore the whole body in 3D: bones, muscles, nerves, blood vessels, organs, cartilage and more. Nothing to install, and it runs in your browser for free.

## Why AnatoLab

- **One place for the whole body.** Skeleton, muscles, nerves, vessels, lymphatics, respiratory, digestive and cartilage systems are in one app, so you don't have to juggle several atlases.
- **Real 3D, not flat pictures.** Rotate, zoom and pick any structure to see what it is and how it sits in the body.
- **Virtual dissection.** Peel layers away, make tissues transparent, and isolate one muscle at a time to see exactly where it lies.
- **Study by doing.** Search for any structure, and use the quiz options in the inspector to test yourself as you go.
- **Free and open.** MIT-licensed code, no account, no paywall, no tracking.

## Run it

Just open **https://anatolab-peach.vercel.app/**. No install needed.

To run a copy on your own computer, keep `index.html` and the `data/` folder together and start a local server:

    python3 -m http.server 8000

Then open http://localhost:8000/index.html

## Status

AnatoLab is actively being improved. Origin and insertion text for muscles is being checked region by region against Gray's Anatomy (1918). Bone attachment colouring is still in development, so treat the attachment details as work in progress and confirm them against a textbook before relying on them for exams.

## Licences

- **Code** (`index.html` and the app logic): MIT, see [LICENSE](LICENSE).
- **Data** (`data/*.b64` and the anatomy content they contain) keeps the licences of its sources, which are not MIT:
  - **BodyParts3D** (bones): © The Database Center for Life Science, CC BY-SA 2.1 Japan
  - **Z-Anatomy** (muscles, nerves, vessels, organs, cartilage): CC BY-SA 4.0
  - **Gray's Anatomy** (1918 text, origin and insertion wording): public domain
  - **TA2**: see the app credits

Data derived from CC BY-SA sources must be shared under the same licence (ShareAlike).

## Disclaimer

AnatoLab is for education and revision. It is not a medical device and is not a substitute for clinical references or your course textbooks.
