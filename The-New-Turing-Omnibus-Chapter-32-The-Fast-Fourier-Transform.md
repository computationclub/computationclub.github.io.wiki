## Notes

While signals in the real world have an infinite number of possible instants in time or space (known as being continuous), computers can only represent signals with a finite number of values with finite precision. These values are samples and measuring them is called sampling. Due to the reduction from infinite instants to finite samples, there is a potential for information loss in any sampled signal.

> **Sampling Theorem.** When sampling a signal, the sampling frequency must be greater than twice the signal’s bandwidth in order to be able to reconstruct it perfectly from the sampled version.

This means that any signal can be recreated perfectly by taking samples at twice its highest frequency: if the highest frequency is f Hz, the sampling rate would have to be 2f samples per second to accurately recreate the original signal. By taking too few samples of a signal (less than 2f), the reconstruction will be aliased meaning that there will be a loss of important information resulting in unwanted distortion.

As well as the finite number of values, the finite precision with which samples are represented is very important. As it is impossible to store the continuous amplitude of a signal, the value of a sample is approximated to a finite number of quantization levels. For example, if there are two consecutive quantization levels 1.1 and 1.2 then a sample value of 1.14 would become 1.1. This results in quantization error in the signal but, while there will always be a loss of precision when storing a signal on a computer, it can be minimised.

> **Fourier’s Theorem.** An infinite, periodic wave f(t) can be synthesised as an infinite sum of sine- and cosine-waves of different amplitudes. The frequencies of these waves are integer multiples of f0, the fundamental frequency of the waveform. In addition, a ‘d.c.’ term (a0) must be added.

Fourier series, as described above, allows for the representation of any periodic, infinite wave using a ‘d.c.’ term and the summation of sine and cosine waves. However, the restriction on the wave being periodic and infinite makes the use of the Fourier series limited. The Fourier transform is a generalisation of the series which allows for any signal to be represented as a sum or integral of sinusoidal functions multiplied by coefficients.