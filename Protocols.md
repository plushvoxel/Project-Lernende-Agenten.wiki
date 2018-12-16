## Protocols

### 2018-09-24
The files we want to analyze will be stored in the [I/Q format](https://en.wikipedia.org/wiki/In-phase_and_quadrature_components). They will be generated using [GNU Radio](https://wiki.gnuradio.org/index.php/Main_Page). In the beginning we want to focus on AM and FM signals.

#### ToDo
| Jorge | Ahmad | Markus                  |
|-------|-------|-------------------------|
|Read about Python libraries and CNN | Look into Google API and [Jupyter](https://jupyter.org/) | Create training data set|
|| Implement a small Application on Colab using Tensorflow, which categorizes a small Set of test-data-signals||

### 2018-10-01
- worked out repository structure
- using [Google colab](https://colab.research.google.com) for data processing and machine learning
- using [Tensorflow](https://www.tensorflow.org/) for implementing a CNN.
- using [Panda](https://pandas.pydata.org/) for data preparation.
- data structure
  - files with 500k float pairs (1M floats)
  - filename `fm_$randomsting.iq` and `am_$randomsting.iq`
  - translate binary float to python float with [struct unpack](https://docs.python.org/3/library/struct.html#struct.Struct.unpack)

#### Ahmad Link collection
- Welcome to Colab: https://colab.research.google.com/notebooks/welcome.ipynb#scrollTo=-Rh3-Vt9Nev9 
- First Stepts with TF: https://developers.google.com/machine-learning/crash-course/first-steps-with-tensorflow/programming-exercises 
- The Same: https://colab.research.google.com/notebooks/mlcc/first_steps_with_tensor_flow.ipynb?utm_source=mlcc&utm_campaign=colab-external&utm_medium=referral&utm_content=firststeps-colab&hl=en#scrollTo=r0eVyguIU80m


### 2018-10-08
We tried to alter an example notebook to accept our dataset. We had success uploading the files, importing them and converting them to pandas DataFrame. We had problems with the features. Our approach was to input the tuples into the training, which is not supported by the API.
[Link to last notebook](https://github.com/plushvoxel/Project-Lernende-Agenten-colab/blob/master/training_test.ipynb)

Another problem we ran into is that our feature size is too big (1 Mio discrete floats). After some research we found a [paper](https://www.sciencedirect.com/science/article/pii/S016516849600165X) where they state that they reached a success rate of 98% using only 2048 samples.
While this paper also talks about using more signal processing to reduce the input node amount to 5, we want to omit the additional signal processing and try to use 4096 input nodes.

#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
| Work through [crash course](https://developers.google.com/machine-learning/crash-course/) | Work through [crash course](https://developers.google.com/machine-learning/crash-course/) | Work through [crash course](https://developers.google.com/machine-learning/crash-course/), Create new training data set |
| retry last notebook | retry last notebook | retry last notebook |
| Create a routine to prepare Features and Targets|Implement the routine to train the network and process the results

### 2018-10-17
We are using a TensorFlow DNNClassifier to classify 2040 sample-signal-sets.
So far the Network can distinguish between am and fm.
Our best Results had been with the configuration
* training_set_size = 1530
* validating_set_size = 510
* learning_rate = 0.03
* steps = 153
* batch_size = 10
* hidden_layer = [2048, 1024]
reaching 96-97% accuracy
![](https://github.com/plushvoxel/Project-Lernende-Agenten/blob/master/image.png?raw=true)
Looking at the loggloss over time, the training-loss is steadily decreasing, so as the validating.
To smooth the loss out and increase the accuracy, we are implementing an automated routine, testing different configuration, saving the results in logg-files.
To make things more interesting, we try to record real radio signals, using them as test-samples in the future.
#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
|Implement the routine for automatized testing of different configurations.|Implement a useful way of test-logging and saving the best networks|recording real radio-signals and put them into usable tar-files. Also increasing the self-created sample size.|


### 2018-10-24
We implemented an automatitisation of testing different configurations by using each multiple times and calculating an average over them. We started to interpret the test results and found promising configurations.

* training_set_size = 1224
* validating_set_size = 408
* test_set_size = 408
* learning_rate = 0.1
* steps = 1224
* batch_size = 1
* hidden_layer = [4096, 2048, 1024]
reaching 95% accuracy

![Confussion Matrix](https://github.com/plushvoxel/Project-Lernende-Agenten/blob/master/confussion.png)
![LogLoss Error](https://github.com/plushvoxel/Project-Lernende-Agenten/blob/master/logloss.png)

We also implemented code to receive signals out of the air. So far we can only receive 2 classes of signal-files.

#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
|working into field of saving models|implent a way to add more classes into the classifier| add more signal-types into our data-set|


### 2018-11-05
The addition of new data is in progress. We have samples of [FM radio](https://de.wikipedia.org/wiki/UKW-Rundfunk), [pager signals](https://de.wikipedia.org/wiki/POCSAG) and [remote controlled power sockets](https://en.wikipedia.org/wiki/Wireless_light_switch).
We ran into some problems with Google colab. The amount of data is so much that memory warnings appear and the runtime resets. We want to address that problem on the one hand by getting the code to run on our local machine or maybe switch to the HAW compute cloud, and on the other and by reducing / trimming the data and boiling it down to essential features.
We also work on saving models for each configuration.

#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
|continue working on saving of models|reducing data samples|adapting code to run on local machine|

### 2018-11-14
In addition to adding recorded samples we also quartered the sample size from 2048 samples to 512 samples (1024 floats in total). Putting this into our [current code](https://colab.research.google.com/github/plushvoxel/Project-Lernende-Agenten-colab/blob/master/2018_11_12_marble_512samples.ipynb) yielded good results - down to `0.56` LogLoss error on validation data - using a fully connected NN with three hidden layers with `1024, 512, 256` nodes.
![LogLoss vs. Period](https://i.imgur.com/OP5FsDH.png)
![Confusion Matrix](https://i.imgur.com/tkGDwZY.png)

Another approach we want to try is to reduce the feature size even more, by calculating meta information, e.g. the ration between maximum and average amplitude.

We implemented the saving of the best model. Next step is to be able to load a saved model and test samples with it.
We are also still lacking the third signal type that we wanted to introduce at this point.

The achievements of this week are that we managed to get the code running in the Google colab and that it yields good results so far. Also the graph indicates no drastic overfitting.


#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
| Implement the loading and testing of a saved model| Defining new features | Adding third signal type and adapting code to it. |

### 2018-11-18 First results for 3 classes
Sadly the runtime disconnected after the first calculation, but the results of this calculation look promising.

<a href="https://colab.research.google.com/github/plushvoxel/Project-Lernende-Agenten-colab/blob/master/2018_11_18_marble_3classes_512samples.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

![LogLoss vs. Period](https://i.imgur.com/mghCsx8.png)
![Confusion Matrix](https://i.imgur.com/POmfHrR.png)
```
Training model...
LogLoss error (on validation data):
  period 00 : 4.36
  period 01 : 2.66
  period 02 : 1.46
  period 03 : 1.03
  period 04 : 1.00
  period 05 : 1.24
  period 06 : 2.06
  period 07 : 0.57
  period 08 : 0.73
  period 09 : 0.45
Model training finished.
Final accuracy (validation data): 0.99
[input: 1024, 1024, 512, output 3]
0.1
19704
6568
1
0.9878197320341048
```

### 2018-12-01
After some code adaption we managed to get the code running on a local machine. We also refactored the [code](https://github.com/plushvoxel/Project-Lernende-Agenten/tree/dev/src) into sperate python modules.

| Hidden Nodes | learning_rate | batch_size | Final accuracy     |
|--------------|---------------|------------|--------------------|
| 258, 129     | 0.1           | 1          | 0.9925395858708892 |
| 258, 129, 64 | 0.1           | 1          | 0.9922350791717418 |

#### 258, 129
![](https://i.imgur.com/9mTjVQf.png)
![](https://i.imgur.com/MdhNQA8.png)

#### 258, 129, 64
![](https://i.imgur.com/JWUoer9.png)
![](https://i.imgur.com/DR6rJdF.png)

<details>
    <summary>
        Detailed Training output
    </summary>
    
```
Training model...
LogLoss error (on validation data):
  period 00 : 1.23
  period 01 : 0.96
  period 02 : 0.52
  period 03 : 0.61
  period 04 : 0.40
  period 05 : 0.68
  period 06 : 0.41
  period 07 : 0.46
  period 08 : 0.28
  period 09 : 0.26
Model training finished.
Final accuracy (validation data): 0.99
[258, 129]
0.1
19704
6568
1
0.9913215590742996
Training model...
LogLoss error (on validation data):
  period 00 : 1.33
  period 01 : 0.60
  period 02 : 0.66
  period 03 : 0.60
  period 04 : 0.71
  period 05 : 0.34
  period 06 : 0.31
  period 07 : 0.26
  period 08 : 0.35
  period 09 : 0.25
Model training finished.
Final accuracy (validation data): 0.99
[258, 129]
0.1
19704
6568
1
0.9920828258221681
Training model...
LogLoss error (on validation data):
  period 00 : 1.07
  period 01 : 1.15
  period 02 : 0.62
  period 03 : 0.48
  period 04 : 0.53
  period 05 : 0.45
  period 06 : 0.36
  period 07 : 0.38
  period 08 : 0.32
  period 09 : 0.24
Model training finished.
Final accuracy (validation data): 0.99
[258, 129]
0.1
19704
6568
1
0.9925395858708892
Training model...
LogLoss error (on validation data):
  period 00 : 1.21
  period 01 : 0.67
  period 02 : 0.53
  period 03 : 0.49
  period 04 : 0.41
  period 05 : 0.33
  period 06 : 0.27
  period 07 : 0.35
  period 08 : 0.33
  period 09 : 0.24
Model training finished.
Final accuracy (validation data): 0.99
[258, 129, 64]
0.1
19704
6568
1
0.9899512789281364
Training model...
LogLoss error (on validation data):
  period 00 : 1.60
  period 01 : 1.21
  period 02 : 0.60
  period 03 : 0.62
  period 04 : 0.43
  period 05 : 0.41
  period 06 : 0.51
  period 07 : 0.28
  period 08 : 0.30
  period 09 : 0.28
Model training finished.
Final accuracy (validation data): 0.99
[258, 129, 64]
0.1
19704
6568
1
0.9922350791717418
Training model...
LogLoss error (on validation data):
  period 00 : 1.49
  period 01 : 0.87
  period 02 : 0.72
  period 03 : 0.41
  period 04 : 0.48
  period 05 : 0.38
  period 06 : 0.62
  period 07 : 0.29
  period 08 : 0.25
  period 09 : 0.33
Model training finished.
Final accuracy (validation data): 0.99
[258, 129, 64]
0.1
19704
6568
1
0.991626065773447
```

</details>



#### Meeting Today
We discussed wheter a RNN or a CNN would be a better fit to our use case.
Regardless of that we need to generate new data. The goal is to have data where the center tune frequency is not in the middle of the spectrum, i.e. the samples are shifted to the left or to the right.
This is to adress the problem that we currently train our machine to recognize "the cat in the middle of the picture" which might/will result in the machine not recognizing when "the cat is on the right side of the picture".
The current goal is to conduct more online research to either write an implementation from scratch or to find an implementation that we can modify.

#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
| Research | Research and implementation of LSTM | Capture new data / modify the existing data. Refactor more. |

### 2018-12-07
We trained our network with the four classes (FM radio, pager, power socket remote, and no signal). The result yielded an accuracy of 90.2%. As one can see, the log loss error was still in a downward trend at the end of training, indicating that more training would result in a better accuracy.
![LogLoss vs. Period](https://i.imgur.com/u1AfB8H.png)
![Confusion Matrix](https://i.imgur.com/43Vd4ii.png)
To make out System more consistent, once the signal is not being centered, we decided to try an LSTM.
After disappointing results of unter 30% accuracy, we now decided to go for a CNN.
#### ToDo
| Jorge | Ahmad | Markus |
|-------|-------|--------|
|  |Implementing a basic CNN application for first testing|Creating the new classification "noSignal" and measuring the accuracy|
### 2018-12-16
We managed to make the CNN work, but duo the big amount of channels we opened, the network takes too long to train. To make the network more usable, we may lower the amount of channels in each layer and see if can reduce the amount of layers.
The fine-tuning of the network will be held in the class tomorrow and we hope to find a suitable result for our needs.
After that we may work on making the application more user-friendly and start preparing us for the big presentation in the next year.
| Jorge | Ahmad | Markus |
|-------|-------|--------|
|  |Debugging the CNN-Implementation|Debugging the CNN-Implementation|