# Snake Reinforcement Learning

Code for training a Deep Reinforcement Learning agent to play the game of Snake.
The agent takes 2 frames of the game as input (image) and predicts the action values for
the next action to take. Code is modified from user DragonWarrior15 from using TensorFlow to using Pytorch. 

***
Sample game:
<video width="480" controls>
  <source src="snake-rl_pytorch/images/game_visual_v17.1_200000_14_ob_4.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
***

## Code Structure
[agent.py](../agent.py) contains the agent for playing the game. It implements and trains a convolutional neural network for the action values. The main reinforcement learning agent is the implementation of DeepQLearningAgent.

[training.py](../training.py) contains the complete code to train an agent.

[game_visualization.py](../game_visualization.py) contains the code to convert the game to mp4 format.
