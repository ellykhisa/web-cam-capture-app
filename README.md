# Browser Camera App 📷

A lightweight, responsive web application that accesses a device's webcam directly in the browser and captures live photo snapshots using pure HTML5, CSS3, and vanilla JavaScript.

## ✨ Features

* **Live Camera Preview:** Streams real-time video directly from the user's webcam using the `MediaDevices.getUserMedia()` API.
* **Instant Photo Capture:** Captures the current video frame onto a hidden HTML5 `<canvas>` and renders it as a PNG image.
* **Clean, Responsive UI:** Simple dark-themed interface built with standard CSS color names and Flexbox layout.
* **Zero Dependencies:** No external libraries, frameworks, or build tools required.

## 📁 Project Structure

```text
├── test.html     # Main HTML structure (video feed, controls, canvas, and image preview)
├── test.css      # Styling and layout for the camera interface
├── text.js       # JavaScript logic for camera permissions, streaming, and capturing photos
└── README.md     # Project documentation