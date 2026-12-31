# Stream Simulator

A mountain stream you can play with, live in your browser. Real water physics, computed on the CPU. One HTML file, no installation, works offline.

**Play: https://wangmiaowei.github.io/stream-simulator/**

![Stream Simulator](preview.jpg)

## What you can do

- **Water temp** 0 to 95 °C: ice and snow when it is cold, steam when it is hot
- **Pressure** 0 to 100 kPa: more water, faster water
- **Drop** 0.3 to 10 m: from a brook to a waterfall
- **Rock size**: tap the scene to add a rock, drag it to move it, choose it to resize it. Small stones are carried away when the water is strong enough
- **W A S D** move, **Q / E** up and down, drag to look around, **R** resets
- **Sound: off** turns on the water sound, computed live from the same water

## How it works

- Shallow-water equations on a 192 x 96 grid, with falling sheets of water at the steps
- Rocks are rigid bodies moved by the drag, buoyancy and friction of the computed water
- Drawn with WebGL 2; the sound is synthesised, there are no recordings

It is a simplified model, not an engineering tool. Freezing and melting are shown as a time-lapse.

Measured at 1920 x 1080 on a MacBook with Apple M4 Pro: 60 frames per second, 2 to 3 ms per frame for the water.

## Contact

Miaowei Wang, wangmiaowei20@gmail.com
