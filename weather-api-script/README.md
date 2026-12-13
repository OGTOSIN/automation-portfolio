# Weather API Script

## What it does
Reads a CSV of 8 Nigerian cities with coordinates, calls the Open-Meteo weather API for each one, and writes temperature, wind speed and humidity to a results CSV.

## Error handling
Each request sits in a try and except block, so one failed city does not stop the run.

## Sample output (run on 2026-10-17 at 19:30)
Lagos 27.7 C, Abuja 23.3 C, Kano 29.8 C (hottest), Port Harcourt 25.4 C, Ibadan 24.5 C, Enugu 25.4 C, Kaduna 25.4 C, Maiduguri 28.6 C.

## Links
Notebook: https://www.kaggle.com/code/ogtosin/your-first-script

Weather data by [Open-Meteo.com](https://open-meteo.com/), licensed CC BY 4.0.

## How to reuse
Replace the city file with any CSV that has city, latitude and longitude columns.
