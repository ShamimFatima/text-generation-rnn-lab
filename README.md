# Text Generation with Recurrent Neural Networks (RNNs)

## Lab 18 - Deep Learning

### Overview
This project demonstrates character-level text generation using a
Recurrent Neural Network (RNN) with an LSTM layer and TensorFlow/Keras.

The model learns character patterns from Alice's Adventures in Wonderland
and generates new text based on a 100-character seed sequence.

### Objectives
- Understand recurrent neural networks.
- Preprocess a text corpus.
- Build and train a character-level LSTM model.
- Generate text using temperature-based sampling.
- Compare generated outputs at different temperatures.

### Technologies
- Python 3.12
- TensorFlow 2.17.0
- Keras 3
- NumPy 1.26.4
- Ubuntu 24.04

### Dataset
Alice's Adventures in Wonderland by Lewis Carroll.

Source:
https://www.gutenberg.org/cache/epub/11/pg11.txt

The dataset is public domain.

### Model Architecture
- Input sequence length: 100 characters
- LSTM layer: 128 units
- Dense output layer: 48 units
- Activation: Softmax
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Batch size: 128
- Epochs: 10

### Training Results

| Metric | Result |
|---|---:|
| Unique characters | 48 |
| Training sequences | 9,967 |
| Model parameters | 96,816 |
| Initial training loss | 3.0975 |
| Final training loss | 2.2498 |

### Text Generation
Two samples were generated using:

- Temperature 0.2: More conservative and repetitive output.
- Temperature 0.8: More varied output with more spelling errors.

Both outputs contain 300 characters.

### Project Structure

```text
rnn-lab/
├── alice_raw.txt
├── alice_in_wonderland.txt
├── corpus.txt
├── load.py
├── prep.py
├── rnn.py
├── requirements.txt
├── README.md
├── .gitignore
└── rnn_saved_model/
```

### Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Run

```bash
python rnn.py
```

The training script generates text and exports the model
to `rnn_saved_model/`.

### Conclusion

This project demonstrates how an LSTM-based character-level RNN
learns sequential patterns and generates text.

The results illustrate the influence of sampling temperature
and the limitations of training on a relatively small corpus.

### Author
Shamim Fatima
