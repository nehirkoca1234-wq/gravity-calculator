# 3D Local Gravity Acceleration Calculator

An interactive 3D web application developed as a **first-year Physics I Laboratory midterm assignment**. It calculates local gravitational acceleration **g(φ, h)** based on latitude, longitude, and altitude, and visualizes the selected point on a rotating 3D globe.

- **Live Demo:** [https://nehirkoca1234-wq.github.io/gravity-calculator/](https://nehirkoca1234-wq.github.io/gravity-calculator/)
- **Course:** Physics I Laboratory (1st Year — Midterm Project)

## Features
- Interactive 3D globe built with **Three.js** (OrbitControls + D3/TopoJSON land data)
- Preset locations (Equator, North Pole, Ankara, Istanbul, Everest, Tokyo, Quito, Mariana Trench)
- Custom latitude, longitude, and altitude inputs
- Breakdown of sea-level gravity g₀(φ), free-air altitude correction Δg, centrifugal component, and deviation from standard g (9.80665 m/s²)

## Formulas

    g₀(φ) = 9.780327 × (1 + 0.00193185 · sin²φ) / √(1 − 0.00669438 · sin²φ)   [m/s²]

    g(φ, h) = g₀(φ) − 3.086 × 10⁻⁶ · h   [m/s²]

## Tech Stack
- HTML5 / CSS3 / JavaScript
- Three.js
- D3.js & TopoJSON
- MathJax
