# Exploration of Fast Fourier Transform and Implementation in Field Programmable Gate Arrays


## Overview

### Introduction 

In our current time, almost everywhere, we know that different kinds of waves exist. Light
itself is also a wave, our phones; produces radio waves. They can both transmit and receive these waves and turn them into meaningful information. How exactly did that work? How are we able to interpret a phenomenon where we can't even depict through our naked eyes, and turn them into something we can utilize? This project explores that exact inquiry, by uncovering how Fourier Transform works and implementing it ourselves. 

### Objectives

To be able to understand the mathematical theory of Fast Fourier Transform and how it is applied in engineering, as well as implementing on a Tang Nano 9K FPGA (Field Programmable Gate Array) board. This will be achieved by steadily uncovering the theory behind Discrete Fourier Transform, understanding why the Fast Fourier Transform is essential, and applying it on an FPGA board by first writing a VHDL equivalent of the Fast Fourier Transform. 

### Introducing Fast Fourier Transform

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
