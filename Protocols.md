# Project Lernende Agenten

## Goal
- Train machine to recognize different signal modulation.

## Protocols

### 2018-09-24
- Focus on AM and FM in the beginning

#### ToDo

| Jorge | Ahmad | Markus                  |
|-------|-------|-------------------------|
|Read about Python libraries and CNN | Look into Google API and [Jupyter](https://jupyter.org/) | Create training data set|
| | Implement a small Application on Colab using Thensaflow which can categorize a small TestDataSet of signals|                     |


## Protocols

### 2018-10-01
- worked out repository structure
- using [Google colab](https://colab.research.google.com) for data processing and machine learning
- using [Tensorflow](https://www.tensorflow.org/) for implementing a CNN.
- using[Panda](https://pandas.pydata.org/) for data preparation.
- data structure
  - files with 500k float pairs (1M floats)
  - filename `fm_$randomsting.iq` and `am_$randomsting.iq`
  - translate binary float to python float with [struct unpack](https://docs.python.org/3/library/struct.html#struct.Struct.unpack)

#### Ahmad Link collection
- Welcome to Colab: https://colab.research.google.com/notebooks/welcome.ipynb#scrollTo=-Rh3-Vt9Nev9 
- First Stepts with TF: https://developers.google.com/machine-learning/crash-course/first-steps-with-tensorflow/programming-exercises 
- The Same: https://colab.research.google.com/notebooks/mlcc/first_steps_with_tensor_flow.ipynb?utm_source=mlcc&utm_campaign=colab-external&utm_medium=referral&utm_content=firststeps-colab&hl=en#scrollTo=r0eVyguIU80m