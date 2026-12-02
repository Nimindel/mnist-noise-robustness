# MNIST noise robustness

**Nicolás Mínguez de León** · Artificial Intelligence course project · Università di Padova

An introductory Python project examining how additive Gaussian image noise affects
handwritten digit classification by a multilayer perceptron and a small convolutional
neural network, and whether training on noisy images improves robustness.

## Explore the project

Open [`mnist_noise_robustness.ipynb`](mnist_noise_robustness.ipynb) for code, saved
outputs, figures and interpretation. The notebook covers fixed-noise evaluation,
confusion matrices, misclassified examples, accuracy across 20 noise levels, and
clean-versus-noisy training. Figures and numerical tables are also saved in `results/`.

## Run locally

Python 3.12 was used for verification. A CPU is sufficient; full execution can take
several minutes or longer depending on hardware. Internet is needed to download MNIST
on the first run. The data are cached by Keras and are not included in this repository.

```bash
python -m venv .venv
# Windows PowerShell
.venv/Scripts/Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m ipykernel install --sys-prefix --name python3 --display-name "Python 3"
python -m jupyterlab
```

Open the notebook, select the environment's Python 3 kernel and choose **Restart Kernel
and Run All Cells**. Run from the repository folder to save results in `results/`.
Fixed random seeds and deterministic TensorFlow operations improve repeatability;
exact values can still differ across hardware and software versions.

## Contribution and provenance

The original course submission extended Laboratory 3, which supplied the MNIST
preprocessing and starter MLP/CNN implementations. My contribution was the Gaussian
noise experiments, error analysis, performance curves and discussion. The portfolio
revision reorganizes the notebook, fixes model overwriting and shared-state issues,
adds paired/repeated noise evaluation, and corrects unsupported conclusions. Results
in this version are regenerated, not the original submitted outputs.

This is a course project, not novel architecture research. Original course materials
are credited in the notebook; no blanket license is asserted over third-party teaching
materials or the dataset. The original assignment text is not reproduced.

## Scope

The comparison concerns these two configurations on MNIST. One training seed per
condition and unmatched model capacities/budgets limit generalization. Variation
across repeated noise draws is not training uncertainty. Noise sensitivity alone does
not establish overfitting. This is not a model fitted to human or neural measurements.

## Files

- `mnist_noise_robustness.ipynb`: complete analysis with saved outputs.
- `results/`: regenerated plots and CSV tables.
- `requirements.txt`: versions used for the verified run.

## Results of the verified run

| Model | Training images | Clean-test accuracy | Noisy-test accuracy (SD 0.3) |
|---|---|---:|---:|
| MLP | clean | 98.03% | 91.77% |
| CNN | clean | 97.96% | 43.54% |
| MLP | noisy | 97.63% | 95.68% |
| CNN | noisy | 97.46% | 95.40% |

These are single-training-run results, not estimates of general performance. The full noise curves and limitations are in the notebook. All code cells were executed in order without errors; MLP iteration-limit warnings are retained in the outputs.
