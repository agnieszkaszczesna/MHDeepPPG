# MHDeepPPG
Implementation of MH Conv-LSTM DeepPPG for wrist-based heart-rate estimation using PPG and accelerometer signals.

# Multi-Headed Convolutional Neural Network with Long Short-Term Memory for Heart Rate Estimation from Wrist-Worn Photoplethysmography and Accelerometer Signals

This repository implements **MH Conv-LSTM DeepPPG**, the final model presented by Michał Wilkosz and Agnieszka Szczęsna in *Sensors* (2021). The model estimates heart rate during daily activities from wrist photoplethysmography (PPG) and three-axis acceleration. [Original article](https://doi.org/10.3390/s21155212)

## Model architecture

MH Conv-LSTM DeepPPG uses two parallel feature-extraction branches operating on the same four-channel input: accelerometer x/y/z and PPG.

| Branch | Conv1D layers | Kernel size | LSTM |
| --- | --- | --- | --- |
| Small-kernel head | 64 and 128 filters | 3 | 128 units |
| Large-kernel head | 96 and 192 filters | 12 | 128 units |

Each convolutional layer uses ReLU activation and is followed by max pooling. The outputs of both LSTM layers are concatenated and passed through `Dense(512)`, `Dropout(0.5)`, and a single ReLU output neuron.

The model is trained for 100 epochs using mean squared error loss, the Adam optimizer with a learning rate of 0.001, and a batch size of 128.

## Dataset and preprocessing

The model uses the **PPG-DaLiA** dataset for training, validation, and testing. It contains recordings from 15 participants performing everyday activities. The model takes PPG and acceleration signals from the Empatica E4 wristband as inputs. Heart rate derived from the chest-worn RespiBAN electrocardiogram (ECG) serves as the reference. [PPG-DaLiA at the UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/495/ppg%2Bdalia)

- BVP/PPG is downsampled from 64 Hz to 32 Hz.
- Three-axis acceleration is sampled at 32 Hz.
- The input contains four channels: ACC x, ACC y, ACC z, and PPG.
- Signals are standardized before training.
- Each sample contains 256 time steps, corresponding to an 8-second window.
- Consecutive windows are separated by 64 samples, corresponding to a 2-second step.

The subject-independent evaluation uses 12 participants for training, 2 for validation, and 1 for testing in each fold.
The notebook reuses local data when available. Otherwise, it automatically downloads the [PPG-DaLiA archive from UCI](https://archive.ics.uci.edu/dataset/495/ppg%2Bdalia) and extracts the 15 participant files.


## Results reported in the article

On the PPG-DaLiA dataset, the final MH Conv-LSTM DeepPPG model achieved:

| Metric | Result |
| --- | ---: |
| Mean absolute error | **6.28 bpm** |
| Pearson correlation | **0.85** |

These are the aggregate results reported in the article for the final model. Performance varies between participants and activities, with motion-intensive activities remaining the most difficult cases.
The notebook runs 15 leave-one-subject-out folds and saves results in `reproduction_outputs_2021_train12/`. See `table7.csv` for mean absolute error by activity and `table8.csv` for results by participant. Rerun the cell to resume an interrupted run.

## Repository contents

| File | Description |
| --- | --- |
| `model_2021.ipynb` | Final MH Conv-LSTM DeepPPG architecture, training, evaluation, and visualization code |

The original environment uses Python 3.7.10, TensorFlow/Keras 2.5.0, NumPy 1.19.5, pandas 1.1.5, and scikit-learn 0.22.2.post1. A CUDA-capable GPU is recommended for training.

## Data notice

The PPG-DaLiA data are not part of this source code and should not be stored in the GitHub repository. Download them directly from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/495/ppg+dalia).

GitHub rejects individual files larger than 100 MB. Participant `.pkl` files and trained model checkpoints should therefore be excluded before publishing the repository.


## References

1. Wilkosz, M., & Szczęsna, A. (2021). *Multi-Headed Conv-LSTM Network for Heart Rate Estimation during Daily Living Activities*. Sensors, 21(15), 5212. [DOI 10.3390/s21155212](https://doi.org/10.3390/s21155212)
2. Reiss, A., Indlekofer, I., & Schmidt, P. (2019). *PPG-DaLiA* [Dataset]. UCI Machine Learning Repository. [DOI 10.24432/C53890](https://doi.org/10.24432/C53890)

### BibTeX

```bibtex
@article{Wilkosz2021MHDeepPPG,
  author  = {Wilkosz, Michał and Szczęsna, Agnieszka},
  title   = {Multi-Headed {Conv-LSTM} Network for Heart Rate Estimation during Daily Living Activities},
  journal = {Sensors},
  volume  = {21},
  number  = {15},
  pages   = {5212},
  year    = {2021},
  doi     = {10.3390/s21155212}
}

@misc{Reiss2019PPGDaLiA,
  author       = {Reiss, Attila and Indlekofer, Ina and Schmidt, Philip},
  title        = {{PPG-DaLiA}},
  year         = {2019},
  howpublished = {UCI Machine Learning Repository},
  doi          = {10.24432/C53890},
  url          = {https://doi.org/10.24432/C53890}
}
```

## Intended use

This code is provided for research purposes. It is not a medical device and must not be used for clinical diagnosis or patient monitoring.
