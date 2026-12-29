I implemented the most vanilla policy gradient method, REINFORCE, from scratch in PyTorch to revisit it. I ran it on the Cart Pole environment, first without a baseline and then with one. These are my notes. Code is [here](https://github.com/sourabhmadur/Reinforcement-Learning-Playground).

## REINFORCE

The algorithm, from Sutton-Barto:

![REINFORCE algorithm from Sutton-Barto](https://raw.githubusercontent.com/sourabhmadur/Reinforcement-Learning-Playground/0aa4f5be26f236fe5e7051f16de03940c5b353fc/policy_gradient_methods/REINFORCE/algorithm.png)

**Design choices**

- **Policy network:** one hidden layer of 128 units with ReLU. The inputs (4 state values) and output (probability of pushing right) are fixed by the environment. I kept it shallow because deeper networks are harder to train on noisy gradients.
- **Discount factor:** `gamma = 0.99`, raised from `0.9`. I chose it by how many steps ahead the current action should get credit for: `0.9` looks only about 10 steps ahead, while `0.99` looks about 100, which suits episodes of up to 500 steps better.
- **Learning rate:** `alpha = 1e-4`, lowered from `1e-2`. Each update is scaled by the return `G`, which can reach about 100 with `gamma = 0.99` (about 10 with `0.9`), so a large `alpha` makes the steps too big and noisy.

**Problems**

- **NaN log probs:** clamped the policy network's output between a small epsilon and 1 - epsilon.
- **Single episode rewards are too spiky:** averaged rewards over time to see the trend.

**Results**

![Episode length over training, with the 100-episode average](https://raw.githubusercontent.com/sourabhmadur/Reinforcement-Learning-Playground/0aa4f5be26f236fe5e7051f16de03940c5b353fc/policy_gradient_methods/REINFORCE/reinforce_from_scratch_cartpole.png)

The trained policy:

![Trained policy balancing the pole for the full 500 steps](https://raw.githubusercontent.com/sourabhmadur/Reinforcement-Learning-Playground/0aa4f5be26f236fe5e7051f16de03940c5b353fc/policy_gradient_methods/REINFORCE/reinforce_cartpole.gif)

[Full-quality video (mp4)](https://github.com/sourabhmadur/Reinforcement-Learning-Playground/blob/0aa4f5be26f236fe5e7051f16de03940c5b353fc/policy_gradient_methods/REINFORCE/reinforce_cartpole.mp4)

## REINFORCE with baseline

Using a baseline reduces the variance in Monte-Carlo REINFORCE. The baseline here is a value function approximator.

**Problems**

- **Episode length collapse:** a bug in the code.
- **Learning rate sensitivity:** see below.

**What I tried for the policy learning rate**

- **1e-3:** wild oscillations. The policy doesn't converge and gets stuck in local optima.
- **1e-5:** too slow to learn anything.
- **1e-4:** learns, but slowly. Doesn't converge even after 5000 episodes.
- **1e-4 with cosine annealing:** doesn't help much. Still too slow for 3000 episodes.
- **Scaling the learning rate by the distance from the optimal episode length:** stuck at local optima. Too noisy, as the policy keeps oscillating from feedback based on just the previous 100 episodes.
- **Increasing the value network learning rate along with the policy's:** doesn't help the policy converge.

**What worked**

- **3e-4:** converges in about 2500 episodes.
- **3e-4 with cosine annealing:** still converges, with slightly lower variance than the static learning rate, although oscillations increased.

**Results**

![Episode length over training, with the 100-episode average](https://raw.githubusercontent.com/sourabhmadur/Reinforcement-Learning-Playground/main/policy_gradient_methods/REINFORCE/REINFORCE_MC_baseline/reinforce_from_scratch_cartpole_baseline.png)

Solved at episode 1407 (100-episode average of at least 475) with `gamma = 0.99`, `alpha_theta = 3e-4`, `alpha_w = 1e-4` and cosine annealing over 6000 episodes.

- The reward climbs a bit more steadily than plain REINFORCE at the same learning rate.
- Gradient steps are smaller, as we subtract the V term. That's probably why learning is slower, which made me use a larger learning rate.

The trained policy from this run:

![Trained policy balancing the pole for 495 steps](https://raw.githubusercontent.com/sourabhmadur/Reinforcement-Learning-Playground/main/policy_gradient_methods/REINFORCE/REINFORCE_MC_baseline/reinforce_cartpole_baseline.gif)

[Full-quality video (mp4)](https://github.com/sourabhmadur/Reinforcement-Learning-Playground/blob/main/policy_gradient_methods/REINFORCE/REINFORCE_MC_baseline/reinforce_cartpole_baseline.mp4)

It lasts 495 of 500 steps here. Over 20 test episodes, always taking the likelier action, it averaged 488 steps (worst 412).
