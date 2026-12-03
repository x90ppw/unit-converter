# Unit Converter

A fast, dependency-free unit converter that runs entirely in the browser.
Open `index.html` — no build step, no server, no tracking.

## Features

- **6 categories**: Length, Weight, Volume, Speed, Data, Temperature
- **40+ units**, from millimeters to nautical miles, bytes to terabytes
- Live conversion as you type, with a one-click swap button
- Copy-result button and a readable conversion formula line
- Temperature handled with proper formulas (not just factors)
- Works fully offline — just open the file

## Usage

1. Open `index.html` in any modern browser, or serve the folder with any
   static file server, e.g. `python3 -m http.server`.
2. Pick a category tab, type an amount, choose the **From** and **To** units.
3. The result updates instantly. Use the swap button (⇆) to reverse the
   direction, or **Copy result** to copy it to the clipboard.

## How it works

Each category defines its units as factors against one base unit
(meter, kilogram, liter, …), so converting is a two-step multiply/divide
through the base. Temperature is the exception: it uses explicit
to/from-Celsius formulas because its scales have different zero points.

## License

MIT — do whatever you like with it.
