---
layout: page
title: iterative DHOCBF
description: Safe navigation among moving obstacles with iterative MPC and discrete-time high-order control barrier functions (Julia package).
img: assets/img/dhocbf/card.gif
importance: 3
category: lab
related_publications: true
---

A robot has to reach its goal while obstacles cross its path. **iMPC-DHOCBF** plans with model predictive control and keeps the robot outside every obstacle with discrete-time high-order control barrier functions (DHOCBFs). Each control step solves a sequence of quadratic programs: the barrier constraints and the dynamics are linearized around the latest predicted trajectory, the QP is solved with OSQP, and the loop repeats until the prediction stops changing. This was my bachelor's thesis at Hanoi University of Science and Technology, implemented as the Julia package [DHOCBFiMPC4DyEnv.jl](https://github.com/Huy-Quang-Dao/DHOCBFiMPC4DyEnv.jl).

{% include video.liquid path="assets/video/dhocbf/paper.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true caption="Four obstacles cross the corridor at different speeds and angles. Blue: the robot and its path. Green dashes: the predicted trajectory at that step. Shaded discs: the 0.5 m unsafe region around each obstacle, with its predicted path." %}

All results on this page were produced by running the package, with the scripts in its `problems/PointRobot` folder as the starting point.

## Setup

| | |
| --- | --- |
| Robot | unicycle point robot, state $(x, y, \theta, v)$, inputs $u_1 = \dot\theta$, $u_2 = \dot v$ |
| Input limits | $\lvert u_1 \rvert \le 7$, $\lvert u_2 \rvert \le 5$ |
| Sampling time, horizon | $\Delta t = 0.1$ s, $N = 24$ (2.4 s) |
| Barrier | second order, $\gamma_1 = \gamma_2 = 4$, with a relaxation variable per obstacle and order |
| Obstacles | constant velocity, known to the planner; safe radius $r = 0.5$ m |
| Iterations | stop when the relative change of the prediction is below $10^{-2}$ and its RMS change below $10^{-4}$, at most 1000 |
| Solver | OSQP, one QP per iteration |

## Four moving obstacles

The robot starts at $(-4, 0)$ and must reach $(4, 0.1)$. Two obstacles come down from the top, two come up from the bottom, one of them diagonally. The robot first lifts above the purple and red obstacles, then dips back under the orange one as it crosses, and arrives at the goal. Its closest approach to any obstacle is **0.591 m**, against a safe radius of 0.5 m, and it ends 0.105 m from the goal after 7 s.

{% include figure.liquid loading="eager" path="assets/img/dhocbf/paper_timelapse.png" class="img-fluid rounded z-depth-1" caption="Snapshots of the same run." %}

{% include figure.liquid path="assets/img/dhocbf/paper_distance.png" class="img-fluid rounded z-depth-1" caption="Distance from the robot to each obstacle. The dashed line is the safe radius; no curve crosses it." %}

{% include figure.liquid path="assets/img/dhocbf/paper_states.png" class="img-fluid rounded z-depth-1" caption="States and inputs. The speed input $u_2$ sits at its limit of 5 for the first 0.3 s as the robot sets off; the heading input peaks at 4.2, inside its limit of 7." %}

## How the iterations converge

At every control step the linearization is refined until the predicted trajectory settles. The left panel shows the prediction at $t = 0.6$ s after 1, 2, 3, 5, 10, 20 and 50 iterations and at the last one: the first QP gives a rough path, and later iterations bend it around the obstacles' predicted positions. Most control steps need a few dozen iterations (median 40). Three steps hit the cap of 1000 (at $t$ = 3.5, 5.0 and 6.5 s); the controller then applies the last iterate.

{% include figure.liquid path="assets/img/dhocbf/paper_convergence.png" class="img-fluid rounded z-depth-1" %}

## Choosing $\gamma$ and the horizon

$\gamma_1 = \gamma_2 = \gamma$ sets how fast the barrier may shrink as the robot approaches an obstacle. A small $\gamma$ makes the robot keep its distance (closest approach 0.721 m at $\gamma = 2$). A large one lets it pass close: at $\gamma = 10$ it reaches 0.494 m, 6 mm inside the safe radius, because the barrier is enforced on a linearization at discrete time steps. With $\gamma = 6$ the QP became infeasible at $t = 0.4$ s, a known limitation of hard barrier constraints.

{% include figure.liquid path="assets/img/dhocbf/gamma_compare.png" class="img-fluid rounded z-depth-1" %}

The horizon matters as much. With $N = 24$ the robot sees the crossing early and goes over the first pair of obstacles. With $N = 8$ or $12$ it only reacts once they are close and passes underneath. All three reach the goal, but the short horizons arrive later (0.527 m and 0.224 m short at 7 s), and $N = 12$ comes to 0.479 m, 2 cm inside the safe radius.

{% include figure.liquid path="assets/img/dhocbf/horizon_compare.png" class="img-fluid rounded z-depth-1" %}

## Six obstacles

The same controller with six obstacles of radius 0.45 m: two streams crossing the corridor, one obstacle coming head-on and one drifting diagonally. The robot weaves through and reaches the goal (0.079 m away at 9 s), with a closest approach of 0.92 m.

{% include video.liquid path="assets/video/dhocbf/swarm.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}

## Random scenes

A stress test: 40 scenes with four obstacles each, starting at random points along the top and bottom edges and crossing at random speeds of up to about 1.7 m/s, with the same controller and settings.

- **32 of 40** scenes ran to the end. In the other 8, the QP became infeasible within the first 3 s.
- In the 32 complete runs, the median closest approach was 0.53 m. 27 runs stayed outside the 0.5 m safe radius; the other 5 came at most 3.5 cm inside it.
- 20 of the 32 runs ended within 0.3 m of the goal after 7 s. The others were still on their way after long detours.

{% include figure.liquid path="assets/img/dhocbf/monte_carlo.png" class="img-fluid rounded z-depth-1" %}

Infeasibility and small violations are the two known limits of the method: the barrier constraints are hard, and they are enforced on a linearization at discrete time steps.

## A static obstacle

The simplest case, from the package's first example: an obstacle with a 1 m safe radius sits on the straight line between start and goal. The robot goes around it with a closest approach of 1.049 m.

{% include video.liquid path="assets/video/dhocbf/static.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}

## Links

- Code: [DHOCBFiMPC4DyEnv.jl](https://github.com/Huy-Quang-Dao/DHOCBFiMPC4DyEnv.jl)
- Thesis: *iterative Discrete-time High-order Control Barrier Function in Dynamic Environment*, Hanoi University of Science and Technology, 2025.
