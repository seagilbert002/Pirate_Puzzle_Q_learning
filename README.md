# Treasure Hunt Game: A Deep Q-Learning Agent

This project showcases my ability to apply foundational concepts in reinforcement learning and neural networks to solve real world problems. In this case I was teaching an intelligent agent to navigate a maze to find a treasure. It was an enjoyable way to put the theory into practice.

## The Project: Overview

For this assignment, I was given the starter code for the game environment, which included the `TreasureMaze.py` class that defines the maze, and the `GameExperience.py` class that handles the agent's memory. My task was to implement the core logic for the intelligent agent itself.

I wrote the code to train the agent using a deep Q-learning algorithm. This involved using a neural network to predict the best moves and updating those predictions based on the rewards the agent recieved. I also had to refine the agent's behavior, ensuring it could transition from a random exploration phase to a smarter exploitation phase. A key part of the work was also debugging and fixing a few critical issues, such as preventing the agent from walking through walls and correctly calculating the win rate.

## Applying to Computer Science

In the larger field of computer science, a computer scientist's job is to solve problems by designing, building, and analyzing computational systems. This is much more than just writing code; it's about finding efficient, scalable, and elegant solutions to complex challenges, from creating intelligent agents to modeling financial markets. It matters because these solutions have the power to automate mundane tasks, enable groundbreaking research, and fundamentally change how we interact with technology.
I therefore used the below process to approach this project:
1. **Define the Problem:** The problem was to find the optimal path to the treasure.
2. **Research:** I used reinforcement learning, the field focuses on how agents take actions in an environment to maximize the cumulative reward.
3. **Break Down the Problem:** I separated the environment from the agent and broke down the agent's logic into smaller pieces, like exploration and exploitation, making it easier to manage.
4. **Implement and Test:** I wrote code and ran the training loop for multiple iterations each time analyzing the Loss, Win Count, and Win Rate to debug and attempt to ensure the solution was working as intended. 
   
I will admit this process ultimately ended in an agent that trained and learned something I didn't expect. It was unfortunately unable to complete the maze during the final testing phase but it has left me with questions more exploration to do.

## My Ethical Responsibilities 

As a computer scientist, I have a clear ethical responsibility to both the end user and the organization I work for. My code must be reliable and as free from bias as possible. In this simple project, that means ensuring the game is fair and the agent is trained to win on its own merit. In a broader context, it means building AI systems that are transparent and don't discriminate.
For my organization, my responsibility is to produce clean, well documented, and maintatinable code that others can understand and build upon. This ensures the long term health and success of any project I work on, fostering collaboration and professionalism.
