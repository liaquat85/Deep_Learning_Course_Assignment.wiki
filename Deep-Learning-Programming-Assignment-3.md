
# I. Introduction
We have studied the different neural network. namely convolutional Neutral Network and Recurrent Neural Network. We have performed the text classification with these neural networks.

# II. Objectives.
In this assignment, we have assigned to do this task
1. Implement the Text classification with RNN model with new data set which is not used in class
the new dataset text file is a short story by name of regret and it is uploaded here also in the folder the file name is 

The file that has the python code is Filename:[task1_lab3.py](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task1_lab3.py) the file is there in the GitHub folder. 

2. Implement the Text classification with LSTM model with new data set which is not used in class

The file that has the python code is Filename:[task2_lab3.py](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task2_lab3.py) the file is there in the GitHub folder. 

3. Compare results of CNN, RNN, and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results

The file that has the python code is Filename:[task3_lab3_train.py](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_train.py)
[task3_lab3_eval.py](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_eval.py) the file is there in the GitHub folder. I have used the ICE4 for the measuring the accuracy and loss of the CNN network.


# III. Approaches/Methods
I use the method that was described in the ICE 4 and ICE5. That is, I used a text file to train the model on that and then evaluate the mode and get its accuracy to compare all results. In RNN I measure the accuracy by giving two different text file each of which has different words for different fields. In the evaluation, I give the python two different sentences and then print out whether the computer can recognize the words from the field or not. Whereas in the RNN model I program the python in such a way that it creates a short story based on the two words that I give to the program. 

# IV. Workflow
The workflow is in a way that I have used two different approaches for comparing the result of RNN and CNN network. I will define both networks in term of accuracy by applying both the network on the same dataset by name of the regret.txt file.

# V. Datasets
The new dataset is text file by name of regret.txt, which is a short story by copied from the internet. which is also attached in the folder. 

# VI. Parameters

Parameters for task1 are 
```
# Parameters
learning_rate = 0.001
training_iters = 10000
display_step = 1000
n_input = 10

# number of units in RNN cell
n_hidden = 100
```

Parameters for task2 are 
```
# Parameters
learning_rate = 0.001
training_iters = 10000
display_step = 1000
n_input = 2

# number of units in RNN cell
n_hidden = 10
```
There are no parameters for the CNN network as we are giving the program two different set of data so that it can measure the accuracy itself. 


# VII. Evaluation & Discussion
Let first post the results for RNN network done in task1_lab3.py file 

![Task 1 result](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task1_lab3_result.PNG)
![Task 1 Graph](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task1_lab3_graph.PNG)
![Task 1 scalar](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task1_lab3_scalar.PNG)

Now the results for LSTM model as done in task2_lab3.py file 

![Task 2 result](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task2_lab3_result.PNG)
![Task 2 Graph](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task2_lab3_graph.PNG)
![Task 2 scalar](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task2_lab3_scalar.PNG)

now results for the CNN network as done in the task3_lab3.py file

![Task 3 result](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task2_lab3_result.PNG)
![Task 3 Graph](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_graph.PNG)
![Task 3 scalar](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_scalar.PNG)
![Task 3 histograms](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_histrograms.PNG)
![Task 3 distributions](https://github.com/liaquat85/Deep_Learning_Course_Assignment/blob/master/lab%203/task3_lab3_distributions.PNG)


# VIII. Conclusion

They are both different architectures of neural nets that perform well on different types of data. RNNs are good with series of data (one thing happens after another) and are used a lot in problems that can be framed as “what will happen next given…” while CNNs are especially good at problems like image classification.

RNNs (recurrent neural networks) are made up of one node. It is fed data then outputs a result back into itself, and continues to do this. Breakthroughs like LSTM (long short-term memory) make it smart at remembering things that have happened in the past and finding patterns across time to make its next guesses make sense.

CNNs (convolutional neural networks) essentially have three parts, convolution layers, pooling layers, and fully-connected layers. It usually takes a 2D (sometimes more dimensions) matrix and outputs a result.

Convolution starts at the top left and takes a small window with a certain width and height and performs an operation on that, the operation is usually a matrix multiplication where the matrix to multiply by is decided via gradient descent to get the best final results. It then moves according to a stride parameter and does the same. It does this all the way across the image and outputs a new image.

Pooling is similar in the sense that it breaks the image down using small windows; however, the operation it runs on this small window is usually (average, max, or min) to combine the small window into a single pixel.

After a set amount of convolutions and pooling, the final output is put through a fully connected layer, which is a conventional feed-forward neural network to output a result.

You can think of the pooling and convolution layers as a form of image pre-processing similar to what was done in traditional computer vision, except the parameters like the matrix in each convolution layer is decided by gradient descent.
