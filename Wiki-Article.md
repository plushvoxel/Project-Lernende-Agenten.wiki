# Radio Signal Identification using Neural Networks

In modern day communications a lot of data is transmitted over radio waves.
For an amateur radio enthusiast or a security researcher it's necessary to be
be able to identify and demodulate unknown signals in order to make sense of them.
In this project we aimed to train a machine to do this identification for us.


## Radio Signal Basics

The transmission of a radio signal is comparable to the transmission of a sound
signal. Just instead of pressure waves we transmit electromagnetic waves; instead
of a speaker to transmit the signal an antenna is used and instead of a microphone
to pick up the signal yet another antenna is used.


### Fourier Transformation

One way to represent a signal is time based - meaning that for each point in time
we have a value. This is the same as the wave representation of an audio track.
On the x-axis we have the time and on the y-axis we have the amplitude.

![Audacity screenshot](https://upload.wikimedia.org/wikipedia/commons/5/53/Audacity_2-2-0_Light_theme.png)

Another way to represent a signal is call frequency based - meaning fo each frequency
of the spectrum we get a value indicating how much of that frequency is part of
the signal. To get from the time based to the frequency representation a function
called [Fourier transform](https://en.wikipedia.org/wiki/Fourier_transform) is used.
Since we work with digital data, we use the [discrete Fourier transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform).

![](https://upload.wikimedia.org/wikipedia/commons/7/72/Fourier_transform_time_and_frequency_domains_%28small%29.gif)

We chose to use the FFT representation of the signal because it's also what most radio operators look at to
identify a signal.


### Signal reception

To receive radio signals for our project we use a [software-defined radio](https://en.wikipedia.org/wiki/Software-defined_radio) (SDR). One can compare the
functionality of an SDR to the one of a USB sound card. It's basically a very fast
analog-digital-converter with some extra electronics to tune into different frequencies.
For immedaite dataprocessing we use [GNU Radio](https://www.gnuradio.org/).

For training our model we use the FFT representation of the signal.
Our parameters for all captures are:
- 2 million samples per second (2MS/s)
- 75kHz low pass filter
- downsampling to 150kS/s
- FFT over 128 samples

As an example you can see here the flow graph for receiving pager signals:
![pager signal flow graph](https://i.imgur.com/fzArzQW.png?1)
The FFT outputs are written to `stdout`. Using the Unix program [split](https://en.wikipedia.org/wiki/Split_(Unix))
we then split the output stream into multiple file so that each file contains one FFT snippet (128 samples).

Each of these samples consist of an [in-phase and quadrature component](https://en.wikipedia.org/wiki/In-phase_and_quadrature_components).
This means that each samples gives us two floats - each file with 128 samples contains 256 floats.

All the files of one signal type (e.g. pager) we pack into one .tar file, upload it to a server so that later
we can use it in our program.


## Machine learning


### Colab

We wrote our code in python on [Google Colab](https://colab.research.google.com/). It's an online python
interpreter that runs on google servers and for example can use provided GPUs for faster data processing.


### Neural networks
We tried different kinds of neural networks. We started by using a fully connected neural network then
moved to a recurrent neural network but with poor results.
After having bad results we ended up using a convolutional neural network.

We used python with tensorflow and keras to implement those networks.

## Lessons Learned


### Less is more

In our first iterations of designing and training a network we wanted to use 2048
complex typed samples which result in 4096 floats as input. by testing how low we
can go we discovered that 128 samples (256 floats) are enough to get an accuracy
of >99% while consuming less memory and training faster.


### Colab is nice for playing around...

... but as soon as you want to process more data for a longer time, you have to deal with disconnects. Also loading big amounts of data into Colab is hard and cumbersome, because each sessions brings a new reset file system - you have to upload each time. There are also other [flaws in ipython notebooks](https://www.youtube.com/watch?v=7jiPeIFXb6U) and they encourage worst practices like saving a new file each time instead of using the version control system (out git repo is cluttered with notebooks).

### Python Libaries and Tensorflow
The most common libary for machine-learning algorithms Tensorflow is supported by many Tutorials which unfortunatly differentiate in important parts on how to implement processing, modeling and organising.
Finding a reliable source can save hours of work.


