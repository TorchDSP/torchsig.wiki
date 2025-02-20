TorchSig has a library of synthetic, simulated signals used to train a machine learning model. Signals in TorchSig are represented by a `Signal()` class which contains metadata (center frequency, bandwidth, etc.) and a separate field for the IQ samples. The relevant signal generation code is in `torchsig/signals`.

The three key files are:
* `builder.py`
* `signal_lists.py`
* `signal_types.py`

The `SignalMetadata()` class contains all of the information used to modulate the signal into IQ samples. This includes the center frequency, bandwidth, SNR and other fields. The class is defined in `signal_types.py.` Also in the same file is the `Signal()` class which stores metadata in `self.metadata` of type `SignalMetadata()`, and `self.data` which is array of NumPy complex64 IQ samples.



