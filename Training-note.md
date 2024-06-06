**To properly get the higher sample rate, you'll need to train a vocoder model from scratch.**

Config:
        hop_size = 200,                             # Tacotron uses 12.5 ms frame shift (set to sample_rate * 0.0125)
        win_size = 800,                             # Tacotron uses 50 ms frame length (set to sample_rate * 0.050)
When we generate a spectrogram from an audio file, we run a FFT process that converts every 200 samples of the wav file into 1 spectrogram frame. This 200:1 ratio is set by the hop size. The vocoder model is the inverse of this process and converts each spectrogram frame into 200 waveform samples.