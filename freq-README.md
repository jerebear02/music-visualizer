# FREQ — Music Visualizer

A real-time music visualizer built with the Web Audio API and HTML5 Canvas. Drop any audio file and watch it come alive.

## Live Demo

[jerebear02.github.io/music-visualizer](https://jerebear02.github.io/music-visualizer)

## Features

- Drag and drop any audio file (mp3, wav, ogg)
- 4 visualization modes — Bars, Circle, Wave, Particles
- 4 color schemes — Fire, Ice, Neon, Mono
- Play / pause controls
- All modes react in real time to frequency and bass data

## How It Works

The Web Audio API feeds raw audio data into an `AnalyserNode`, which performs a Fast Fourier Transform (FFT) on the audio stream. Each frame, the visualizer reads the frequency and time-domain data arrays and maps them to canvas drawings at 60fps using `requestAnimationFrame`.

## Tech Stack

Vanilla JavaScript · Web Audio API · HTML5 Canvas · CSS3

## Usage

No setup needed — just open `index.html` in a browser and drop an audio file onto the page.
