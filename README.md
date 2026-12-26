# MiniAI_V1.0
A small decoder-only Transformer language model built from scratch with PyTorch.

# MiniAI

**The first experimental language model.**

MiniAI is a small GPT-like language model trained from scratch using Python and PyTorch.

This project is an experiment in building a language model with a relatively small number of trainable parameters.

## Features

- GPT-like neural network architecture.
- Approximately 87,616 trainable parameters.
- Trained from scratch.
- UTF-8 byte-level text processing.
- Simple educational tokenizer.
- Model weights and optimizer state saved in `weights.pt`.
- Ability to resume training from a saved checkpoint.
- Text generation through a separate chat script.

## Model specifications

| Specification | Value |
|---|---|
| Architecture | GPT-like |
| Parameters | ~87,616 |
| Text encoding | UTF-8 bytes |
| Training framework | PyTorch |
| Main checkpoint | `weights.pt` |
| Best checkpoint | `weights_best.pt` |

The exact parameter count is displayed when the model starts.

## Requirements

- Python 3.10 or newer
- PyTorch
- Windows, Linux or macOS

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/MiniAI.git
cd MiniAI
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The training dataset is stored in `dataset.txt`.

MiniAI processes text as UTF-8 bytes instead of using conventional word-based tokenization.

The quality and diversity of the training dataset affect the generated text.

## Training

Start training:

```bash
python train.py
```

MiniAI saves its model weights and optimizer state in `weights.pt`.

When training is started again, the script can continue from the previously saved state.

## Chat

To start the chat interface:

```bash
python chat.py
```

## Project structure

```text
MiniAI/
├── model.py
├── train.py
├── chat.py
├── dataset.txt
├── weights.pt
├── weights_best.pt
├── requirements.txt
├── README.md
└── LICENSE
```

## Project status

MiniAI is an early experimental language model.

It is not a production-ready conversational AI. Its generation quality and ability to generalize are limited.

This repository preserves the first experimental generation of MiniAI.

## License

MIT License.

See the `LICENSE` file for details.

## Author

Created by YOUR_GITHUB_USERNAME.
