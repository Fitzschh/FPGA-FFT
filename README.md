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
X[k] = \sum_{n=0}^{N-1} x[n]e^{\frac -{j2\pi kn}{N}}
$$

We first understand its components:

| Symbol | Meaning |
| :--- | ---: |
| $x[n]$ | Input sample |
| $X[k]$ | Output frequency component |
| $N$ | Total number of samples |
| $n$ | Input sample index |
| $k$ | Frequency bin index |
| $e^{\frac -{j2\pi kn}{N}}$ | Complex mathematical factor |

Before we proceed further toward Fourier Transform, we must first introduce the basics.

#### <ins>Signals and Sampling</ins>

Recall that our goal is to take a sequence of numerical values, process them through an FPGA, and obtain information about the frequencies contained in those values.

But where exactly do those numbers come from?

Now we start with understanding what a signal is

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

