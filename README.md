# Exploration of Fast Fourier Transform and Implementation in Field Programmable Gate Arrays


## Overview

### Introduction 

In our current time, almost everywhere, we know that different kinds of waves exist. Light
itself is also a wave, our phones; produces radio waves. They can both transmit and receive these waves and turn them into meaningful information. How exactly did that work? How are we able to interpret a phenomenon where we can't even depict through our naked eyes, and turn them into something we can utilize? This project explores that exact inquiry, by uncovering how Fourier Transform works and implementing it ourselves. 

### Objectives

To be able to understand the mathematical theory of Fast Fourier Transform and how it is applied in engineering, as well as implementing on a Tang Nano 9K FPGA (Field Programmable Gate Array) board. This will be achieved by steadily uncovering the theory behind Discrete Fourier Transform, understanding why the Fast Fourier Transform is essential, and applying it on an FPGA board by first writing a VHDL equivalent of the Fast Fourier Transform. 

### <ins>Introducing Fast Fourier Transform</ins>

To initialize this project, we must first understand what we are dealing with and why it exists. Naturally, our first inquiry would be:

$$
\text{What exactly is a Fast Fourier Transform (FFT)?}
$$

Suppose we have a receiver that records electromagnetic radiation. The receiver produces measurements over time. 

For illustrative purposes, suppose we have the following measurements:

$$
x = [1, 0, -1, 0, 1, 0, -1, 0]
$$

These are eight measurements taken at equally spaced time intervals.

We have a sequence of numbers, but there is something important we don't immediately know:

$$
\text{What frequencies are present in this signal?}
$$

This is the fundamental problem that Fourier analysis answers.

There are two ways of looking at a signal:

1. Time domain - How the signal changes over time.
2. Frequency domain - Which frequencies make up the signal.

To understand further, consider a recording, a sound recording on a phone perhaps.
- In the time domain, we see how the air pressure changes over time.
- In the frequency domain, we see different frequencies contributing to that sound.

Now Fourier analysis gives us a mathematical way to move between these representations.

It may still be quite vague for now, but it makes sense later on.

#### <ins>The Discrete Fourier Transform</ins>

Since our FPGA operates on digital values, we are interested in a discrete version of Fourier analysis.

This is called the Discrete Fourier Transform (DFT).

Its mathematical definition is:

$$
X[k] = \sum_{n=0}^{N-1} x[n]e^{-\frac{j2\pi kn}{N}}
$$

We first understand its components:

| Symbol | Meaning |
| :--- | ---: |
| $x[n]$ | Input sample |
| $X[k]$ | Output frequency component |
| $N$ | Total number of samples |
| $n$ | Input sample index |
| $k$ | Frequency bin index |
| $e^{-\frac{j2\pi kn}{N}}$ | Complex mathematical factor |

Before we proceed further toward Fourier Transform, we must first introduce the basics.

### <ins>Signals and Sampling</ins>

Recall that our goal is to take a sequence of numerical values, process them through an FPGA, and obtain information about the frequencies contained in those values.

But where exactly do those numbers come from?

Now we start with understanding what a signal is

#### <ins>Signals</ins>

A signal is a quantity that changes according to another variable, commonly time. For example, consider the voltage produced by a radio receiver. 

At one moment, the voltage might be $1V$. A little later, it might be $0.5V$. Then it might be $-1V$.

We can represent this changing voltage mathematically as:

$$
x(t)
$$

Where:
- $x$ represents the signal's value.
- $t$ represent time.

For example, a simple sinusoidal signal can be represented as:

$$
x(t) = sin(2\pi t)
$$

Consider this figure below

![Sinusoidal Signal Sample Image](images/assets/sinusoidal_signal_img.jpeg)

$$
\text{Figure 1.1}
$$

As we can see on $\text{Figure 1.1}$, notice that the signal continuously changes. At every possible instant in time, we can theoretically determine its value.

This is called a **continuous-time signal**.

Notice that it says continuous. Time is not restricted to particular intervals. We can evaluate the signal at $t = 0.1$, $t = 0.15$, $t = 0.153$, or any other valid instant.

However, our FPGA does not operate this way. It operates on digital values. This is where sampling is introduced.

#### <ins>Sampling</ins>

Now what is sampling? - Sampling is the process of measuring a continuous signal at specific intervals. Imagine measuring the voltage of our sine wave every 0.125 seconds. Instead of observing every possible point, we only record selected points. 

For example:

$$
 \begin{aligned} 
 t_0 = 0 \qquad \\ 
 t_1 = 0.125 \\ 
 t_2 = 0.250 \\ 
 t_3 = 0.375 \\ 
 t_4 = 0.500 
 \end{aligned} 
$$

We then evaluate the original signal at these times.

For our signal:

$$
x(t) = sin(2\pi t)
$$

We obtain:

| Time | Calculation | $\qquad \qquad \qquad$ Measured value |
| :--- | :---: | ---: |
|0|$sin(0)$|$0$|
|0.125|$sin(\frac{\pi}{4})$|$0.7071$|
|0.250|$sin(\frac{\pi}{2})$|$1$|
|0.375|$sin(\frac{3\pi}{4})$|$0.7071$|
|0.500|$sin(\pi)$|$0$|

We now have a collection of numbers instead of a continuously changing signal.

$$
x = [0, 0.7071, 1, 0.7071, 0]
$$

This is the fundamental idea behind digital signal processing. We take something that changes continuously and represent it through discrete measurements. Which is what our FPGA will be processing, not the original continuous waveform.

#### <ins>Sampling Frequency</ins>

Sampling frequency tells us how many measurements we take per second. It is represented as:

$$
f_s
$$

Its unit is Hertz (Hz).

For example:

| Sampling frequency | Meaning |
| :--- | ---: |
| 1Hz | 1 sample per second |
| 10Hz | 10 samples per second |
| 100Hz | 100 samples per second |
| 1000Hz | 1000 samples per second |
| 1MHz | 1000000 samples per second |

If we sample a signal 1000 times per second, our sampling frequency is:

$$
f_s = 1000Hz
$$

The interval between two consecutive samples is called the sampling period:

$$
T_s = \frac{1}{f_s}
$$

For our example:

$$
T_s = \frac{1}{1000}
$$
$$
T_s = 0.001 \text{seconds}
$$

Therefore, we take one measurement every millisecond.

Notice that:
- Higher sampling frequency means smaller intervals.
- Lower sampling frequency means larger intervals.

#### <ins>Importance in FFT</ins>

We already have two important concepts:
1. Sampling frequency $(f_s)$: how frequently we measure the signal.
2. Number of samples $(N)$: how many measurements we collect.

These two quantities determine something important, which is our frequency resolution. 

Consider an FFT that receives 8 samples.

If our sampling frequency is 8Hz:

$$
f_s = 8Hz
$$

The total number of samples is:

$$
N = 8
$$

The time required to collect these samples, assuming consecutive samples starting at time zero, is:

$$
T_{observation} = \frac{N}{f_s}
$$
$$
T_{observation} = \frac{8}{8} = 1 \text{ second}
$$

Our FFT observes one second of signal data.

The frequency spacing between consecutive FFT bins is:

$$
\Delta f = \frac{f_s}{N}
$$

Therefore:

$$
\Delta f = \frac{8}{8} = 1Hz
$$

This means our FFT frequency bins are spaced 1Hz apart.

For this particular example, the bins represent:

$$
0, 1, 2, 3, 4, 5, 6, 7 Hz
$$

Why is the number of samples so important and why does it matter?

Let's consider two configurations.

| Labels $\qquad$ | $\qquad$ Configuration A $\qquad$ | $\qquad$ Configuration B $\qquad$ |
| :--- | :---: | ---: |
| Sampling frequency | 1000Hz | 1000Hz|
| Number of samples | 100 | 1000 |
| Frequency resolution | 10Hz | 1Hz |
| Solution | $\Delta f = \frac{1000}{100} = 10Hz$ | $\Delta f = \frac{1000}{1000} = 1Hz$ |

Both systems sample at the same rate.

However, Configuration B collects ten times more samples. Consequently, it can distinguish more closely spaced frequency components, assuming suitable signal conditions. This is one of the reasons FFT size matters.

#### <ins>Nyquist Frequency</ins>

This is also one of the other problems that we need to understand for FFT.

Suppose our signal contains a frequency of 100Hz. What happens if we sample it at only 100 samples per second? We would be taking only one measurement per cycle. That is insufficient to reliably reconstruct the original sinusoidal signal.

This brings us to the Nyquist-Shannon sampling theorem. For a band-limited signal, the sampling frequency must satisfy:

$$
f_s > 2f_{max}
$$

Where:
- $f_s$ is the sampling frequency.
- f_{max} is the highest frequency we want to represent.

We need to understand why this condition exists, what happens when we violate it.

Recall that,

A continuous-time signal can be represented as:

$$
x(t) = sin(2\pi ft)
$$

Where:
- $t$ is time.
- $f$ is the signal frequency.
- $2\pi$ is a constant related to a complete cycle.

Suppose we have a 10Hz sinusoidal signal.

This means the signal completes 10 cycles every second.

![Sample Image](images/assets/example_1_img.jpeg)

$$
\text{Figure 1.2}
$$

Consider $\text{Figure 1.2}$, imagine connecting this signal to an ideal analog-to-digital converter (ADC).

The ADC cannot record every possible instant. Instead, it measures the signal at predetermined intervals.

For example, suppose we sample it 100 times per second.

$$
f_s = 100Hz
$$

The sampling interval becomes:

$$
T_s = \frac{1}{100} = 0.01 \text{ seconds}
$$

Therefore, our ADC records one measurement every 0.01 seconds.

Mathematically, we can describe the sampled signal as:

$$
x[n] = x(nT_s)
$$

Substituting our original sinusoid:

$$
x[n] = sin(2\pi fnT_s)
$$

Since:

$$
T_s = \frac{1}{f_s}
$$

We obtain:

$$
x[n] = sin(2\pi \frac{f}{f_s}n)
$$

This equation describes what happens when we convert a continuous-time sinusoidal signal into discrete samples.

Notice that the original continuous frequency $f$ and sampling frequency $f_s$ now appear as a ratio. The ratio determines how the sampled sinusoid behaves.

So the Nyquist frequency is:

$$
f_N = \frac{f_s}{2}
$$

For example, if:

$$
f_s = 1000Hz
$$

Then:

$$
f_N = 500Hz
$$

Frequencies above 500Hz cannot be uniquely distinguished from lower frequencies using these samples alone.

This phenomenon is called aliasing.

![Aliasing Sample Image](images/assets/aliasing_img.jpeg)

$$
\text{Figure 1.3}
$$

Why does aliasing occur?

<ins>**Deriving Aliasing**</ins>

Now what happens when we sample too slowly?

Suppose our original signal is:

$$
x(t) = sin(2\pi(10)t)
$$

Its frequency is 10Hz

Consider the following configurations:

**Case A**

Sampling at 100Hz

$$
f_s = 100Hz
$$
$$
\frac{f_s}{f} = 10
$$

We get 10 samples per cycle.

**Case B**

Sampling at 20Hz

$$
f_s = 20Hz
$$
$$
\frac{f_s}{f} = 2
$$

We get 2 samples per cycle.

**Case C**

Sampling at 15Hz

$$
f_s = 15Hz
$$
$$
\frac{f_s}{f} = 1.5
$$

We only get 1.5 samples per cycle

Observe our results.

In Case A, we have plenty of measurements to represent the sinusoid.

In Case B, we are exactly at the theoretical minimum sampling rate for this 10Hz signal.

In Case C, we have insufficient samples to distinguish the original 10Hz sinusoid from another, lower-frequency sinusoid.

Now we will examine exactly what happens in Case C.

Our original signal is:

$$
x(t) = sin(2\pi (10)t)
$$

And our sampling frequency is:

$$
f_s = 15Hz
$$

The sampling period is:

$$
T_s = \frac{1}{15}
$$

Recall our discrete sampling equation:

$$
x[n] = sin(2\pi \frac{f}{f_s} n)
$$

Substitute the values:

$$
x[n] = sin(2\pi \frac{10}{15} n)
$$

Simplifying:

$$
x[n] = sin(\frac{4\pi}{3} n)
$$

Now comes the interesting part.

We can rewrite this expression:

$$
\frac{4\pi}{3} = 2\pi - \frac{2\pi}{3}
$$

Therefore:

$$
x[n] = sin(2\pi n - \frac{2\pi}{3} n)
$$

Using the periodicity of sine:

$$
sin(2\pi n - 0) = -sin(\theta)
$$

for integer $n$.

Consequently:

$$
x[n] = -sin(2\pi \frac{5}{15} n)
$$
