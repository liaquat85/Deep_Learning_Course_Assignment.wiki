In class exercise:
## 1. Program a new simple version game for CartPole without considering DQN

 The new simple version of the game CartPole without DQN is as follows [Simple version of CartPole](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/non-dqn.py)

 Output is 

![Result with score](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/result%20DQN.png)
![Running of game](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/game%20running.png)

## 2. Try the same code with another game like MountainCar

 After trying the same code [Non-DQN for MountainCar](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/non-dqn-mc.py) with MountainCar we get 

 Output is
![MountainCar](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/Mountain%20card.png)

## 3. After trying this game, try to understand which part you can change in the code so that this code performs well in this game also.(try changing the hyperparameter self.state_size = state_size
  
 The parameters are as
```     
        self.gamma = 0.97    # discount rate
        self.epsilon = 1.0  # exploration rate
        self.epsilon_min = 0.001
        self.epsilon_decay = 0.995
        self.learning_rate = 0.01
        self.model = self._build_model()s and then analysis the of the scores and how it moves)
```
We get the output as 

![Result with score](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/result%20DQN.png)

changing the parameters to 
```
self.gamma = 0.60    # discount rate
        self.epsilon = 1.2  # exploration rate
        self.epsilon_min = 0.002
        self.epsilon_decay = 0.997
        self.learning_rate = 0.001
```
the output become
![New score](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/DL_CIE7/new_Score.png)

conclusion: 
It means that decreasing the learning rate from 0.01 to 0.001 actually lower the score however it take more time for the algorithm to work as in the end the scores get high at the end. 
