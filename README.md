<p><img src=".github/banner.svg" width="100%" alt="RL Boids: predator and prey flocking in C++20"></p>

A flock of 1,000 prey and 5 predators, drawn with raylib. The goal is to teach them to survive with PPO, written by hand in LibTorch.

**Where it is now:** the simulation runs, but the agents still move at random. The learning part is next.

| Step | Piece | Job |
|---|---|---|
| 1 | `Observation` | what each boid can see |
| 2 | `BoidNet` | the actor-critic network |
| 3 | `PpoMemory` | what happened, and what it was worth |
| 4 | `Reward` | stay alive, stay together |
| 5 | `Trainer` | the PPO update |

## Run it

1. Open `RLBois.sln` in Visual Studio 2022
2. Restore the NuGet packages
3. Build and run `Release | x64`

[Design notes](docs/GUIDE.md)
