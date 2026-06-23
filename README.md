# Quick Sort Debugger & Visualiser

An interactive, single-file web app that walks through the **Quick Sort** algorithm step by step — pivot selection, partitioning, and recursion — with live code highlighting, a recursion tree, and run statistics.

🔗 **[Try it instantly →](https://github.com/KirenSaleem/Quick-Sort-Visualizer/blob/main/quicksort_visualiser.html)** 

## Features

- **Step-by-step debugging** — Play, pause, or step through the algorithm one operation at a time
- **3 pivot strategies** — Standard (last element), Random pivot, and Median-of-three, each with its own pseudocode highlighting
- **Visual array states** — Color-coded cells for normal, pivot, comparing, swapping, sorted, and active-subarray elements
- **Divide & conquer view** — See the array split into subarrays level by level as recursion unfolds
- **Recursion tree** — Live trace of recursive calls as they happen
- **Live stats** — Comparisons, swaps, recursive calls, current/max recursion depth, and elapsed time
- **Compare mode** — Run all three pivot strategies on the same input and compare performance side by side
- **Custom or generated input** — Type your own array, or generate random / sorted / reverse-sorted arrays
- **Adjustable speed** — Slider to control playback speed
- **Zero dependencies** — Pure HTML, CSS, and vanilla JavaScript; no build step, no libraries

## How to Run

No installation or server required — it's a single static HTML file.

1. **Download** `quicksort_visualiser.html`
2. **Double-click it** (or open it in any modern browser: Chrome, Firefox, Edge, Safari)

That's it. Everything runs client-side in the browser.

> Optional: serve it locally with `python3 -m http.server` and visit `http://localhost:8000/quicksort_visualiser.html` if you prefer not to open files directly with `file://`.

## Usage

1. Enter a list of numbers (space-separated) in the input box, or click **Random**, **Sorted**, or **Reverse** to auto-generate one
2. Pick a pivot strategy from the dropdown
3. Click **▶ Start** to begin
4. Use **Pause / Resume**, **Next step**, or the speed slider to control playback
5. Switch to the **Compare** tab to benchmark all three pivot strategies on the same array

## Project Structure

```
.
└── quicksort_visualiser.html   # Everything — markup, styles, and logic in one file
```
