# Preparation
Follow the installation page on this wiki for your platform to install the Python UHD module.

# Example: Transmitting a cosine at a frequency offset from the carrier
This has a couple tricks to it. Our initial approach, which worked in MATLAB, did not transmit the proper cosine in python. We had to follow the example from uhd/host/examples/python; using this, we came up with this code to generate the waveform prototype:

    # Generator function for low-pass equivalent signal of a cosine
    sine = lambda n, freq_offset, rate: exp(n * 2j * pi * freq_offset / rate)

    freq_offset = f1 - fc  # Low pass equivalent frequency
    n = arange(int(10 * floor(sample_rate / freq_offset)), dtype=complex64)
    x_tilde = sine(n, freq_offset, sample_rate)  # One period

We then create a `MultiUSRP()` object and call `send_waveform` on it.