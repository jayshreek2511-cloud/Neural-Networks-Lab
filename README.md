# Neural Networks Lab — Programs 1–10

This repository contains ten progressive neural-network practicals, from a single artificial neuron to convolutional, recurrent, attention-based, and Transformer models. Each program is provided as a Jupyter notebook with explanatory Markdown, runnable code, plots, and saved outputs.

## Notebook index

| Program | Notebook | Main work |
| --- | --- | --- |
| 1 | [01-neuron.ipynb](./01-neuron.ipynb) | Artificial neuron; Sigmoid, Tanh, ReLU, Leaky ReLU, GELU, and SiLU with derivatives; gradient-flow visualizations. |
| 2 | [02-mlp.ipynb](./02-mlp.ipynb) | Perceptron/XOR limitation; NumPy MLP and backpropagation; numerical gradient check; initialization comparison; Fashion-MNIST. |
| 3 | [03-optimization.ipynb](./03-optimization.ipynb) | Batch, stochastic, and mini-batch descent; optimizers and learning-rate schedules; overfitting, dropout, L2, augmentation, early stopping, and residual MLP comparison. |
| 4 | [04-cnn.ipynb](./04-cnn.ipynb) | Hugging Face Hub/dataset-card introduction; NumPy convolution and max-pooling; CIFAR-10 CNN. |
| 5 | [05-residual-cnn.ipynb](./05-residual-cnn.ipynb) | Plain/residual CNNs; augmentation and batch normalization; frozen versus partially fine-tuned MobileNetV2; feature maps and Grad-CAM. |
| 6 | [06-text-cnn.ipynb](./06-text-cnn.ipynb) | AG News mean-pooled embedding baseline versus multi-kernel 1D CNN; gated-convolution extension and ablation. |
| 7 | [07-rnn.ipynb](./07-rnn.ipynb) | NumPy RNN and BPTT; numerical gradient check; hidden-state visualization; MFCC-based spoken-digit classification. |
| 8 | [08-rnn-lstm-gru.ipynb](./08-rnn-lstm-gru.ipynb) | SimpleRNN/LSTM/GRU delayed-memory comparison; vanishing/exploding gradients and clipping; masked stacked/bidirectional IMDb sentiment classifier. |
| 9 | [09-attention.ipynb](./09-attention.ipynb) | Fashion-MNIST row-patch sequences; recurrent baseline; learned and gated attention pooling with attention visualization. |
| 10 | [10-transformer.ipynb](./10-transformer.ipynb) | Scaled dot-product/multi-head attention; positional encoding and padding masks; CIFAR-10 Transformer, CNN baseline, attention visualization, and learned 2D position/convolutional-stem extension. |

The separate AAT briefing is a course/assignment briefing rather than a numbered coding program, so it is not represented by an additional notebook.

## Setup

Use Python with a TensorFlow-supported version. The notebooks were executed with Python 3.12 and TensorFlow 2.22. Install the main dependencies with:

```powershell
python -m pip install tensorflow-cpu numpy pandas matplotlib scikit-learn scipy datasets huggingface_hub jupyter ipykernel
```

Open a notebook in Jupyter or VS Code and run its cells from top to bottom. GPU hardware is optional; the experiments use small subsets and short training runs so they can be explored on CPU. Increase the subset sizes or epoch counts in a notebook to run longer experiments.

## Data and execution notes

- The notebooks contain executed cells and saved outputs; their metrics are results from the displayed subset experiments, not full-dataset benchmark claims.
- An internet connection is needed the first time a notebook downloads data: CIFAR-10, Fashion-MNIST, IMDb, AG News from the Hugging Face Hub, or the Free Spoken Digit Dataset.
- Program 5 also downloads pretrained ImageNet MobileNetV2 weights on first use.
- Program 10 reports GPU memory only when a GPU and TensorFlow's memory API are available; on CPU it explicitly reports that GPU memory is not applicable.
- Dataset licenses, provenance, and limitations should be checked before using the data beyond these educational experiments.

## Technologies

- Python, NumPy, SciPy, Pandas, and Matplotlib
- TensorFlow/Keras for CNN, RNN, and Transformer experiments
- Hugging Face `datasets` and Hub tooling for dataset/model-card concepts and AG News
- scikit-learn for data splitting and evaluation metrics
- Jupyter Notebook / VS Code

## Learning outcomes

Across the ten programs, students implement and compare neural-network building blocks, optimization and regularization methods, convolution and pooling, recurrent networks and BPTT, attention pooling, and Transformer encoders. Experiments emphasize gradient verification, controlled comparisons, evaluation metrics, visualization, and reproducible subset training.
