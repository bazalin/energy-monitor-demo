# Energy Monitor Demo

A laptop-only browser prototype that turns power readings into energy and estimated electricity cost. It plots simulated readings and shows current power, accumulated energy, estimated cost, and peak power.

> **Prototype scope:** readings are simulated. This demo is not connected to a physical meter and does not report real appliance measurements.

## Run the demo

1. Download energy-monitor-demo.html from this repository.
2. Open it in Chrome, Edge, or another modern browser. No installation or internet connection is needed.
3. Click **Add reading** for individual samples or **Run simulation** for a stream of samples.
4. Enter a tariff in €/kWh and click **Update**. Use **Reset** to clear the demo.

## What it demonstrates

- Simulated power readings and a live power chart
- Energy integration across 15-minute intervals
- Tariff-based cost estimate
- Peak-power tracking
- Responsive, self-contained HTML/CSS/JavaScript with no external libraries

## Calculation

Each sample represents 15 minutes (0.25 hours):

- Interval energy (kWh) = power (W) × 0.25 hours ÷ 1000
- Estimated cost (€) = accumulated energy (kWh) × tariff (€/kWh)
- Peak power (W) = highest generated reading so far

Example: 250 W for 15 minutes is 0.0625 kWh. At €0.20/kWh, the estimated interval cost is €0.0125.

## Interview walkthrough

1. Explain the problem: raw power readings are hard to interpret without energy and cost context.
2. Start the simulation and point out power, energy, cost, and peak power.
3. Change the tariff and show how the estimated cost responds.
4. Explain the interval-energy formula.
5. Discuss the limitation: data is simulated. A next step would be a safe, isolated meter interface and validation against a known reference.

## CV summary

Built a browser-based energy-monitor prototype with simulated power readings, interval energy calculations, tariff-based cost estimates, and peak-load visualization. Documented the measurement model and outlined a path to hardware integration.

## Next steps

- Add CSV import/export for logged readings
- Replace simulated input with readings from a low-voltage test source or appropriately isolated energy meter
- Validate energy and cost calculations against known reference values
