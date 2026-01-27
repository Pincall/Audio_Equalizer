# Three-Band Audio Equalizer with Power Amplification

ECE 20007 Final Project – Analog Signal Processing  
**Team**: Daniel Li, Arnav Juneja, Ariman Anbu  
**Date**: December 2025

![Built Circuit]()  
![Overall Schematic](images/schematic_overall.png)

A three band (bass/mid/treble) analog audio equalizer utilizing RC passive filters, op-amp buffers, adjustable inverting gain stages (potentiometers), summing amplifiers, and an LM386 power amp to drive an 8 Ω speaker.

### Features / Achievements
- Independent gain control for low (<320 Hz), mid (320–3200 Hz), high (>3200 Hz) bands
- Input buffer to prevent loading
- Meets specs: Vamp 100 mV ±10% max, <15 mV ripple, >400 mW to speaker
- Total harmonic output power ~551 mW demonstrated

### Key Circuit Blocks
- **Input buffer** → signal splitting
- **RC Filters**: LPF / HPF / BPF (cutoffs 320 Hz & 3200 Hz)
- **Adjustable gain** per band using potentiometers in feedback
- **Summing amplifier** for recombination + master volume
- **LM386 power amplifier** stage

### Results Highlights
- Filter responses closely match theory (within ~10%)
- Ripple measured at 11.44 mV RMS (spec ≤ 15 mV)
- Max output power > 550 mW into ~7.5–8 Ω load

## Table of Contents
- [Abstract & Objectives]()
- [Theory & Circuit Design]()
- [Build Procedure]()
- [Measurement Results]()
- [Conclusion & Lessons Learned]()
- [Full Lab Report (PDF)]()
- [Schematics & Simulations]()

## Technologies / Components
- Op-amps: LM324 (quad)
- Power amp: LM386
- Passives: 4.7 kΩ resistors, 0.1 µF / 0.01 µF capacitors, potentiometers
- Tools: Breadboard, Function generator, Oscilloscope, FRA (Frequency Response Analyzer)

Feel free to ⭐ the repo if you find it useful!

License: MIT
