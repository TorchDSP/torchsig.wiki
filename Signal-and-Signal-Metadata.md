Signal parameters such as center frequency, bandwidth, signal to noise ratio (SNR) and others are stored in metadata. The `SignalMetadata` class in `torchsig/signals/signal_types.py`.

# SignalMetadata

`SignalMetadata` accepts a couple of fields:
* `dataset_metadata`: The [[Dataset Metadata]] object. The dataset metadata contains reference parameters such as sample rate which are necessary to understand the metadata fields of the signal.
* `center_freq`: The center frequency of the signal. Must be in the same units as the sample rate as defined in `DatasetMetadata`, and defined within `-sample_rate/2 < center_freq < sample_rate/2`.
* `bandwidth`: The bandwidth of the signal. Must be in the same units as the sample rate as defined in `DatasetMetadata`, and defined within `0 < bandwidth < sample_rate/2`.
* `start_in_samples`: The starting sample index for the signal. It must be defined alongside the number of IQ samples in the dataset and in conjunction with `duration_in_samples` according to: `start_in_samples >= 0` and `start_in_samples < number of IQ samples - 1` and `start_in_samples + duration_in_samples < number of IQ samples`.
* `duration_in_samples`: The duration of the signal burst in number of samples. See `start_in_samples` for valid ranges.
* `snr_db`: The SNR value in decibels for the signal.
* `class_name`: The signal name to generate, ex: `'qpsk'`
* `class_index`: The index of this signal within the dataset, used as an identifier.

# Signal
Also within `torchsig/signals/signal_types.py` is the `Signal` class which contains `SignalMetadata` and an NumPy array of `np.complex64` IQ samples.