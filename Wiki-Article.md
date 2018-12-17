# Radio Signal Identification using Neural Networks

In modern day communications a lot of data is transmitted over radio waves.
For an amateur radio enthusiast or a security researcher it's necessary to be
be able to identify and demodulate unknown signals in order to make sense of them.
In this project we aimed to train a machine to do this identification for us.

## Radio Signal Basics and Fourier Transformation
The transmission of a radio signal is comparable to the transmission of a sound
signal. Just instead of pressure waves we transmit electromagnetic waves; instead
of a speaker to transmit the signal an antenna is used and instead of a microphone
to pick up the signal yet another antenna is used.

To receive radio signals for our project we use a [software-defined radio](https://en.wikipedia.org/wiki/Software-defined_radio) (SDR). One can compare the
functionality of an SDR to the one of a USB sound card. It's basically a very fast
analog-digital-converter with some extra electronics to tune into different frequencies.
For immedaite dataprocessing we use [GNU Radio](https://www.gnuradio.org/).

One way to represent a signal is time based - meaning that for each point in time
we have a value. This is the same a the wave representation of an audio track.
On the x-axis we have the time and on the y-axis we have the amplitude.

![Audacity screenshot](https://upload.wikimedia.org/wikipedia/commons/5/53/Audacity_2-2-0_Light_theme.png)

Another way to represent a signal is call frequency based - meaning fo each frequency
of the spectrum we get a value indicating how much of that frequency is part of
the signal. To get from the time based to the frequency representation a function
called [Fourier transform](https://en.wikipedia.org/wiki/Fourier_transform) is used.
Since we work with digital data, we use the [discrete Fourier transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform).

![](https://upload.wikimedia.org/wikipedia/commons/7/72/Fourier_transform_time_and_frequency_domains_%28small%29.gif)

## Lessons Learned

### Less is more
In our first iterations of designing and training a network we wanted to use 2048
complex typed samples which result in 4096 floats as input. by testing how low we
can go we discovered that 128 samples (256 floats) are enough to get an accuracy
of >99% while consuming less memory and training faster.