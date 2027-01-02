# Connections

An idea web app for mapping how ideas connect. It suggests two ideas, you say what links them, and each answer grows the web.

![An idea web of 28 ideas, with Human, Inference of faith, electricjelly and Artificial Intelligence among the most connected](docs/idea-web.webp)

## Getting started

Download `index.html` and open it in a modern browser. There is nothing to install or build.

## How it works

1. The app suggests a pair of ideas. Swap either one, choose your own, or click a black box to edit its wording.
2. Type an idea that connects them, or leave the box blank to connect them directly.
3. Press the blue button. A connecting idea joins the web as an idea of its own, so it can be connected to others too.

Click any idea in the web to start a new connection from it.

## Features

- **Connecting ideas are ideas too.** Use the same words again and the threads meet at one shared idea.
- **Unconnected ideas.** Add an idea to the web without linking it to anything.
- **Suggestions on or off.** Hide the bottom bar to see only your web.
- **Explore.** Drag ideas, zoom, and point at an idea to highlight what it connects to.
- **3D view.** Press **3D off** to turn it on, then drag the background to rotate the web. Closer ideas look larger and bolder. The flat layout is kept for when you switch back.
- **Fly through it.** In 3D, scroll, pinch or press W, A, S and D to move, and Q and E to go down and up. Inside the web, drag or use the arrow keys to look around. Press R to switch between turning the web and turning the camera, wherever you are. Hold Shift and drag, or use two fingers, to slide sideways. Double-click an idea to visit it, and press **Fit** to come back out.
- **Edit.** Rename or remove ideas, change or remove connections, and undo.
- **Search.** Find any idea or connection from the Connections panel.
- **Save image.** Export the whole web as a PNG, or in 3D, what you see: the whole web from outside, or just the view in front of you from inside.
- **Back up and restore.** Save the web as a JSON file and load it on another device.
- **Light and dark mode,** following your system setting.

## Your data

Your web is saved in your browser's local storage and is never sent anywhere. Each browser keeps its own copy, and clearing browsing data deletes it, so back up anything you want to keep.

The app loads its typeface from Google Fonts. Offline, it uses your system font instead.

## Changing the suggestions

Suggestions come from a built-in list of 185 ideas, not from AI or the internet. To change them, edit the `BANK` list near the top of the script in `index.html`, separating ideas with `|`.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no build step or libraries.
