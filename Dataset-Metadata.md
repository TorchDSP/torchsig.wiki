Parameters of datasets contained within metadata. These can be fixed values such the sample rate or number of IQ samples, or they can be ranges such as the minimum and maximum SNR, or the minimum and maximum number of signals.

The class `DatasetMetadata` (`torchsig/datasets/dataset_metadata.py`) is the parent class which is inherited by `NarrowbandMetadata` and `WidebandMetadata`. `NarrowbandMetadata` and `WidebandMetadata` are similar, with a few differences:

* `NarrowbandMetadata`: has a maximum of 1 signal, signals occupy a larger portion of the time window, signal's bandwidths occupy a larger proportion of the receiver bandwidth, and the signals are roughly basebanded
* `WidebandMetadata`: supports multiple signals, creates signals that are both very short and very long in proportion to the time window, and creates signals that are both very narrow and very wide in proportion to the receiver bandwidth.