<!-- Leading-underscore filename => Jekyll excludes this from the built site. Maintainer note only. -->

# Deploy copy - do not edit here (TEST, DEV-322 / D-024)

`devkitc/` and `zero/` are the unchanged build output of brain-Pico
`tools/image/build_brain_s3.py --board devkitc|zero` (see each folder's
`noknok-brain-s3-*.json` for the brain-Pico commit and the pinned CircuitPython).
The page template is brain-Pico `tools/image/s3/index.html`. Procedure: brain-Pico
`tools/image/README.md`, "ESP32-S3 brain" -> "Publish". Archive copy: brain-Pico
prerelease `brain-s3-<version>`.

The parts live here, not only in the GitHub Release, because GitHub Release downloads send no
CORS headers: ESP Web Tools on this page could not fetch them from another origin.

`index.html` in this folder (the board chooser) is the only file edited here.
The ESP32-S3 brain is NOT a product: keep the TEST marking until it is.
