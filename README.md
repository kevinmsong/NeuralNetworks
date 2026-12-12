# NeuralNetworks

Neural-network notebooks: Keras MLPs on MNIST, a 1D CNN for JunD transcription-factor binding prediction, and PyTorch logistic regression.

**Status:** Learning archive (2022), not maintained. The notebooks were written in 2020 (AdaGrad, logistic regression, MNIST) and 2022 (transcription-factor binding). They are kept as a record of learning, not as reusable code.

## Notebooks

| Notebook | What it contains | State |
|----------|------------------|-------|
| `MNIST.ipynb` | Four Keras feedforward networks for MNIST digits, trained with SGD and early stopping (patience 5) on 45,000 training / 15,000 validation images, then scored on the 10,000-image test set. Model 1 is `Dense(10, relu)` + softmax (the notebook calls it logistic regression); models 2-4 are ReLU MLPs with 2 x 64, 4 x 64 and 8 x 128 hidden units. PyTorch/torchvision is used only to download the data. | Executed; outputs saved in the notebook |
| `TranscriptionFactorBinding.ipynb` | Keras 1D CNN (three `Conv1D(15, kernel_size=10)` layers, flatten, sigmoid output) predicting JunD binding-site presence/absence from one-hot encoded 101-bp DNA fragments (276,216 training fragments), trained for 10 epochs with RMSProp and per-sample weights. | Exploratory: validation AUC stays near chance (see Results) |
| `LogisticRegression.ipynb` | PyTorch autograd walkthrough: gradients on a toy expression, then two-class logistic regression on synthetic 2-D clusters trained with manual gradient-descent updates, and a small `torch.nn.Module` layer (defined, not trained). | Needs the `DeeperDream` module, which is not included or on PyPI (see Known issues) |
| `AdaGradOptimizer.ipynb` | A short numpy `AdaGrad` class sketch (accumulated squared gradients with a decay factor `k`). | Untested sketch; does not parse (see Known issues) |

## Results

| Notebook | Model | Metric | Value | Data / split | Source |
|----------|-------|--------|-------|--------------|--------|
| MNIST | Model 4: 8 x `Dense(128, relu)` MLP, SGD, early stopping | Macro-average F1 | 0.97 | MNIST test set, 10,000 images | [`MNIST.ipynb`](MNIST.ipynb), last cell (`classification_report`) |
| MNIST | same | Accuracy | 0.97 | MNIST test set, 10,000 images | [`MNIST.ipynb`](MNIST.ipynb), last cell (`classification_report`) |
| TranscriptionFactorBinding | 3-layer 1D CNN | Validation AUC | 0.514-0.596 across 10 epochs (0.523 after the last epoch) | JunD validation split | [`TranscriptionFactorBinding.ipynb`](TranscriptionFactorBinding.ipynb), last cell (training log) |

The MNIST notebook scores only Model 4 on the test set; models 1-3 have training and validation logs only. The transcription-factor binding model is close to chance (AUC 0.5) and its training loss goes from 0.696 after epoch 1 to 1.524 after epoch 10, so it should be read as an unfinished experiment, not a working predictor. The validation AUC is computed without the validation sample weights, and the test split is loaded but never evaluated.

## Setup

The notebooks were last run with Python 3.7 (2020 notebooks) and Python 3.9 (`TranscriptionFactorBinding.ipynb`). No versions are pinned; `MNIST.ipynb` was run with standalone Keras on the TensorFlow backend, so a Keras 2.x-era environment is the closest match.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install jupyter numpy pandas matplotlib scikit-learn tensorflow keras torch torchvision tqdm
jupyter notebook
```

Per-notebook requirements:

- `MNIST.ipynb`: numpy, pandas, keras/tensorflow, torch, torchvision, scikit-learn. Downloads MNIST into the working directory on first run.
- `TranscriptionFactorBinding.ipynb`: numpy, pandas, keras/tensorflow, tqdm, matplotlib. Needs the JunD `train_X/y/w.npy`, `valid_X/y/w.npy` and `test_X/y/w.npy` arrays, which are not included; edit the hardcoded `train_path`, `valid_path` and `test_path` values to point to your copy.
- `LogisticRegression.ipynb`: torch, numpy, matplotlib, plus `DeeperDream` (not available).
- `AdaGradOptimizer.ipynb`: numpy.

## Known issues

- `AdaGradOptimizer.ipynb` has syntax errors: the constructor is declared as `def __init_(self, parameters, learn_rate, k)` (one trailing underscore and no colon), so the cell does not parse, and the class has never been run or tested.
- `LogisticRegression.ipynb` imports `DeeperDream` (used for `dd.Toy.Clusters` to generate the toy data), which is not in this repository and not on PyPI, so the notebook cannot be re-run as is. Its training-loop cell also prints all 10,000 loss values.
- `TranscriptionFactorBinding.ipynb` reads data from hardcoded absolute Windows paths, and the dataset source is not documented in the notebook. The `drop_id` argument of `conv1d_model` is unused (the model has no dropout).
- There is no requirements file.

## Third-party material

The MIT License covers only Kevin Song's original code in these notebooks. It does not cover:

- the `DeeperDream` module imported by `LogisticRegression.ipynb` (not included);
- the MNIST dataset, which `MNIST.ipynb` downloads at run time through torchvision (not redistributed here);
- the JunD transcription-factor binding data used by `TranscriptionFactorBinding.ipynb` (not included).

## Related

Classical (non-neural) ML notebooks live in [MachineLearning](https://github.com/kevinmsong/MachineLearning).

## License

Released under the [MIT License](LICENSE).
