# Skateboard Trick Detection with TinyML

> Personal project built in parallel with the [HarvardX TinyML course](https://pll.harvard.edu/course/fundamentals-tinyml). Learning notes and course progress live in a separate repo: [tinyml-harvard-portfolio](https://github.com/NICOLASOscar/tinyml-harvard-portfolio).


## Goal
Recognise skateboard tricks in real time, on-device, from inertial data.

## Hardware
- **ESP32** microcontroller
- **IMU**: 3-axis accelerometer + 3-axis gyroscope (model TBD, e.g. MPU-6050 / MPU-9250 / BMI270)
- Battery + enclosure mounted on the deck

## Challenges (known upfront)
- Tricks are short, fast and violent motions → need high sampling rate and sensor range
- Similar tricks differ by subtle rotation patterns (e.g. shove-it vs. kickflip)
- Limited RAM/flash on the ESP32 → small, quantized model
- Dataset must be recorded and labelled by me

## Plan
- [ ] Hardware setup: ESP32 + IMU wiring, mounting on the board
- [ ] Firmware to stream IMU data (fixed sample rate)
- [ ] Record & label a dataset (start with 2–3 tricks + "riding / no trick")
- [ ] Preprocessing: windowing, normalisation, (optional) features
- [ ] Train baseline model (1D CNN / small dense) in TensorFlow
- [ ] Evaluate: confusion matrix per trick
- [ ] Quantize to int8 and convert to TFLite
- [ ] Deploy with TensorFlow Lite for Microcontrollers on ESP32
- [ ] Measure accuracy on-device, latency, RAM/flash usage
- [ ] Write-up with demo video

## Structure
- `src/` — firmware and training code
- `docs/` — wiring, photos, results, write-up

## Results
_TODO_
