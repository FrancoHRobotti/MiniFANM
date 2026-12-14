# MiniFANM

**Less compute for locomotion. More room for onboard intelligence.**

MiniFANM (Feedforward Action Neural Motion) is a compact neural locomotion controller trained through reinforcement learning. Its actor turns each observation into the robot’s next action. The goal is to leave more onboard computing capacity for perception, navigation and other tasks.

[Watch the introduction](https://www.linkedin.com/feed/update/urn:li:activity:7538028210027094016/) · [Watch the latency illustration](https://www.linkedin.com/feed/update/urn:li:activity:7538105683028770816/)

## Unitree Go2 in MuJoCo

I used mjlab to compare MiniFANM with a reference multilayer perceptron (MLP) on two simulated Go2 tasks. Both controllers used the same task and reward function within each comparison.

| Task | Reference MLP | MiniFANM | Fewer actor parameters |
| :--- | ---: | ---: | ---: |
| Go2 Flat | 190,348 | 22,172 | **88.35%** |
| Go2 Rough | 286,092 | 44,092 | **84.59%** |

## Median inference latency on Go2 Flat

On **Go2 Flat**, median inference latency fell from **219.06 µs** with the reference controller to **51.42 µs** with MiniFANM, a **76.53% reduction**. Both measurements include the CPU → GPU → CPU round trip on an NVIDIA T4.

The grate scene illustrates where those microseconds can matter. If the new command is ready by the next motor update, the robot can begin shifting its foot onto firm ground on that cycle. The measured reduction applies to inference latency.

## Integration and licensing

Give your next idea room to run on your robot. MiniFANM is available for integration and licensing.

[Contact Franco H. Robotti on LinkedIn](https://www.linkedin.com/in/franco-h-robotti-44662b386/) · [Follow the project on X](https://x.com/FRANHR14)

*Space for Intelligence, Freedom for Innovation.*
