# CS 370 Module Eight Journal – Pirate Treasure Hunt Agent

## Project Overview
In this project, I built a reinforcement learning agent (a “pirate”) to navigate a maze, collect treasure, and avoid traps. I was given skeleton code with pseudocode for training, a maze environment (TreasureMaze), and a replay memory class. My main responsibility was to implement the Q-learning training loop, fill in missing logic for exploration vs. exploitation, and debug the model until it successfully completed the maze.

Through this work I:
- Implemented the `qtrain` function to train the model.
- Experimented with hyperparameters such as epochs, epsilon (exploration factor), memory size, and data size.
- Added debug utilities (`failing_starts`, `debug_start`) to understand why the model sometimes failed.
- Learned through trial and error how tuning exploration vs. exploitation impacts learning.

---

## Reflection

### What code did I create?
I replaced pseudocode with a working Q-learning loop, added stopping conditions, and created debugging functions to analyze failing states. I also experimented with different values for epsilon to balance exploration and exploitation, which was critical to achieving a 100% win rate.

### Connection to Computer Science

**What do computer scientists do and why does it matter?**  
Computer scientists solve problems by designing, testing, and refining algorithms that can generalize to new situations. This matters because it allows us to create intelligent systems that extend beyond narrow tasks — from robots navigating environments to AI agents assisting with healthcare or mental health support.

**How do I approach a problem as a computer scientist?**  
I approached this project iteratively: break the problem into parts (environment, agent, training loop), implement, test, and refine. I treated errors and failed runs not as dead ends but as feedback to improve my solution. This reflects the scientific mindset of experimenting, learning from data, and adapting.

**What are my ethical responsibilities to the end user and organization?**  
Even though this project was a maze, it raised questions relevant to AI applied in real life. A poorly tuned or biased system could mislead or harm users. As a computer scientist, I have a responsibility to ensure that models are trained fairly, tested thoroughly, and communicated transparently. Trust, interpretability, and accountability are just as important as technical success.

---

## Reflection on Learning
This project helped me see that reinforcement learning is not magical — it’s a process of repetition, trial, and adjustment. Early on, my model failed completion checks even with high win rates, showing me the importance of balancing exploration and exploitation over time. Eventually, by lowering epsilon after initial training, I achieved reliable results.  

Overall, this project gave me both the technical practice of coding a Q-learning loop and the perspective to see AI as a tool that requires persistence, collaboration, and ethical responsibility to be useful in the real world.
