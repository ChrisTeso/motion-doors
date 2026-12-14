![Motion Doors by Chris Teso · 2008–2026](assets/motion-doors.svg)

<p align="center">
  <strong>Wave a hand. A door swings open. A word falls out, one letter at a time.</strong>
</p>

<p align="center">
  <a href="https://vimeo.com/2300282">Watch the 2008 original</a> &nbsp; · &nbsp;
  <a href="#try-it">Try it</a> &nbsp; · &nbsp;
  <a href="index.html">Read the source</a>
</p>

## Eighteen years apart

Chris Teso built the original installation in ActionScript in 2008. He imagined projecting it on a wall so tall you’d have to jump to reach the highest doors.

In 2026, he gave an AI the Vimeo recording and a single prompt.

> Watch this video then recreate the app so I can try it here.

The recreation fits in [one HTML file](index.html). Your webcam is the controller.

## Try it

Clone the repository and start a local server with Python 3.

```sh
git clone https://github.com/ChrisTeso/motion-doors.git
cd motion-doors
python3 -m http.server 8247 --bind 127.0.0.1
```

| Open in your browser | What falls |
| --- | --- |
| [Original](http://127.0.0.1:8247/) | 72 words exploring taboo subjects, including sex, drugs and violence. |
| [Family](http://127.0.0.1:8247/?family) | Six family names. Edit `familyWords` in `index.html` to use your own. |

Allow camera access, step back and sweep your hand across the grid. Try holding still, then moving just one finger. For the wall-sized experience, go fullscreen and connect a projector.

**Camera privacy** · The app compares frames in your browser. It never records or uploads video, and it doesn’t request microphone access. Close the tab to stop the camera.

## Behind the doors

1. **Detect movement.** About ten times a second, the browser compares a small mirrored image with the previous frame.
2. **Pick the doors.** Each door watches an 8 × 8 patch. Up to three of the most active doors open at once. A sudden change across most of the image is ignored.
3. **Release a word.** Each door picks a word at random. Its letters drift apart as they accelerate down the screen, leaving a faint outline where the door opened.
