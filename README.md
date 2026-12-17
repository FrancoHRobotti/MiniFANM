# MiniFANM

**Less compute for locomotion. More room for onboard intelligence.**

MiniFANM (Feedforward Action Neural Motion) is a compact neural locomotion controller trained through reinforcement learning. Its actor turns each observation into the robot’s next action, freeing onboard compute for perception, navigation and other tasks.

## Benchmarks & Demos

<p>
<a href="https://youtu.be/05u0-R_fWy8"><img src="./minifanm-go2-flat-oblique.jpg" alt="Unitree Go2 Flat: MiniFANM and reference controller" width="49%"></a>
<a href="https://youtu.be/05u0-R_fWy8"><img src="./minifanm-go2-rough-stairs-support.jpg" alt="Unitree Go2 Rough: MiniFANM on uneven terrain" width="49%"></a>
</p>

[Go2 Flat & Rough demo](https://youtu.be/05u0-R_fWy8) · [Latency demo](https://youtu.be/QZVoLThkAaI) · [Foot-slip demo](https://youtu.be/m-wy3sCKjB0)

### Less compute for locomotion

Unitree Go2 in MuJoCo (mjlab). MiniFANM and the reference multilayer perceptron (MLP) used the same task and reward function within each comparison.

| Simulated task | Reference MLP | MiniFANM | Fewer actor parameters |
| :--- | ---: | ---: | ---: |
| Go2 Flat | 190,348 | 22,172 | **88.35%** |
| Go2 Rough | 286,092 | 44,092 | **84.59%** |

[See the launch post](https://www.linkedin.com/feed/update/urn:li:activity:7538028210027094016/)

### Less time to compute the next action

| Go2 Flat inference | Reference MLP | MiniFANM | Reduction |
| :--- | ---: | ---: | ---: |
| Median latency | 219.06 µs | 51.42 µs | **76.53%** |

Both measurements include the CPU → GPU → CPU round trip on an NVIDIA T4.

[![Watch the latency illustration](./minifanm-latency.jpg)](https://youtu.be/QZVoLThkAaI)

The grate scene illustrates how an earlier action can give the robot more room to react. [See the latency post](https://www.linkedin.com/feed/update/urn:li:activity:7538105683028770816/).

### Foot slip in simulation

[![Watch the foot-slip demo](./minifanm-foot-slip-halo.jpg)](https://youtu.be/m-wy3sCKjB0)

## Integration and licensing

Give your next idea room to run on your robot. MiniFANM is available for integration and licensing.

[Contact Franco H. Robotti on LinkedIn](https://www.linkedin.com/in/franco-h-robotti-44662b386/) · [Follow MiniFANM on X](https://x.com/FRANHR14)

*Space for Intelligence, Freedom for Innovation.*
