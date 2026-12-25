# Energy Monitor Demo

## Project summary

A small browser-based prototype that demonstrates how power readings can be turned into energy and estimated electricity cost. It plots simulated readings, calculates interval energy, and shows current power, accumulated energy, estimated cost, and peak power.

## Run it

1. Open `energy-monitor-demo.html` in a current browser. No installation or internet connection is needed.
2. Click **Add reading** for individual samples or **Run simulation** for a stream of samples.
3. Enter an electricity tariff in €/kWh and click **Update**.
4. Click **Reset** to clear the demo.

Each reading represents 15 minutes. The prototype uses simulated sensor data and is not connected to a physical meter.

## Calculations

- Interval energy (kWh) = power (W) × 0.25 hours ÷ 1000
- Estimated cost (€) = accumulated energy (kWh) × tariff (€/kWh)
- Peak power (W) = highest generated reading so far

Example: 250 W for 15 minutes is 0.0625 kWh. At €0.20/kWh, the estimated interval cost is €0.0125.

## Interview walkthrough

1. State the problem: raw power readings are hard to interpret without energy and cost context.
2. Show the simulated live readings and chart.
3. Change the tariff and explain how the estimated cost responds.
4. Explain the interval-energy calculation and the peak-power metric.
5. State the current limitation: readings are simulated. A next step would be a safe, isolated meter interface and validation against a known reference.

## Suggested CV entry

Built a browser-based energy-monitor prototype with simulated power readings, interval energy calculations, tariff-based cost estimates, and peak-load visualization. Documented the measurement model and outlined a path to hardware integration.

## Files

- `energy-monitor-demo.html` — self-contained interactive demo
- `README-energy-monitor.md` — project description and demo notes

