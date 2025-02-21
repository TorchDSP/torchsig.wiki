Datasets are defined by their metadata. These can be fixed values such the sample rate or number of IQ samples, or they can be ranges such as the minimum and maximum SNR, or the minimum and maximum number of signals. All of the metadata classes in this page are located in the file (`torchsig/datasets/dataset_metadata.py`). `DatasetMetadata` is used by (SignalMetadata)[[Signal and Signal Metadata]] to reference dataset parameters as part of the signal generation process.

The class `DatasetMetadata` is the parent class which is inherited by `NarrowbandMetadata` and `WidebandMetadata`. `NarrowbandMetadata` and `WidebandMetadata` are similar, with a few differences:

* `NarrowbandMetadata`: has a maximum of 1 signal, signals occupy a larger portion of the time window, signal's bandwidths occupy a larger proportion of the receiver bandwidth, and the signals are roughly basebanded
* `WidebandMetadata`: supports multiple signals, creates signals that are both very short and very long in proportion to the time window, and creates signals that are both very narrow and very wide in proportion to the receiver bandwidth.

# DatasetMetadata
`DatasetMetadata` contains the information about the dataset, which is then used as a reference by the signal generation code to modulate the signals in the IQ samples. The required fields include:
* `num_iq_samples_dataset`: number of IQ samples for each entry in the dataset
* `fft_size`: number of bins in the FFT (for the spectrogram)
* `impairment_level`: impairment level 0 (idealized), 1 (some impairments), 2 (all impairments)
* `num_signals_max`: maximum number of signals to create for each entry in the dataset

All of the other fields have defaults, but may be overwritten:

* `sample_rate`: the sample rate for the dataset
* `num_signals_min`: minimum number of signals for each entry in the dataset
* `num_signals_distribution`: A probability distribution for how often a certain number of signals is to be selected on the range `[num_signals_min,num_signals_max]` (ex: for min = 1 and max = 3, the vector [0.25, 0.3, 0.45] represents a 25% chance to generate 1 signal, 30% chance for 2 signals and 45% chance for 3 signals)
* `snr_db_min`: minimum SNR in dB
* `snr_db_max`: maximum SNR in dB
* `signal_duration_percent_min`: minimum duration of the signal as percentage of the total number of IQ samples
* `signal_duration_percent_max`: maximum duration of the signal as percentage of the total number of IQ samples
* `transforms`: a list of transforms to apply to the dataset
* `target_transforms`: a list of target transforms to apply to the dataset
* `class_list`: a list of signals for the dataset (ex: `['2fsk', 'qpsk', 'ofdm-1024', ... ]`)
* `class_distribution`: a probability distribution of a signal in `class_list` to be generated
* `num_samples`: Total number of dataset samples
* `dataset_type`: either `narrowband` or `wideband`

# NarrowbandMetadata
`NarrowbandMetadata` inherits from `DatasetMetadata` with some slight changes:
* uses a maximum number of signals of 1
* the signal bandwidths are a larger proportion of the receiver bandwidth, between 12.5% to 80% of the receiver bandwidth
* the bursts are a larger proportion of the IQ time-series, between 80% and 100% of the time-series
* the signal is roughly basebanded, with a maximum center frequency offset (CFO) of 10% of the total receiver bandwidth

Otherwise, all of the other parameters defined in `DatasetMetadata` can be customized.

# WidebandMetadata
`WidebandMetadata` inherits from `DatasetMetadata` with some slight changes:
* uses a minimum number of signals of 1
* the signal bandwidths can be a maximum of the full receiver bandwidth and a minimum bandwidth that approaches the bandwidth of a tone
* the bursts can be a handful of symbols up to 100% of the full time duration of the time-series
* signals can have any center frequency within the receiver bandwidth, such that some signals with a large center frequency (positive or negative) may lose energy across the sampling rate boundary