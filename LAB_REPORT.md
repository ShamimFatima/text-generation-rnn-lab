# Lab 18: Text Generation with RNNs

## 1. Objectives
- Understand recurrent neural networks.
- Preprocess text data.
- Build a character-level LSTM model.
- Generate text using temperature sampling.
- Analyze model performance and limitations.

## 2. Dataset
Alice's Adventures in Wonderland.

Source:
https://www.gutenberg.org/cache/epub/11/pg11.txt

Original cleaned text: 144599 characters.
Preprocessed corpus: 30000 characters.

## 3. Preprocessing
- Converted text to lowercase.
- Replaced newline characters with spaces.
- Limited corpus to 30000 characters.
- Created character-to-index mappings.

Unique characters: 48
Training sequences: 9967

## 4. Model Architecture
- Input sequence length: 100
- LSTM units: 128
- Dense output units: 48
- Activation: Softmax
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Batch size: 128
- Epochs: 10

Total parameters: 96816

## 5. Training Results

| Epoch | Training Loss |
|---|---:|
| 1 | 3.0975 |
| 2 | 2.9221 |
| 3 | 2.8443 |
| 4 | 2.6998 |
| 5 | 2.5729 |
| 6 | 2.4769 |
| 7 | 2.4006 |
| 8 | 2.3379 |
| 9 | 2.2893 |
| 10 | 2.2498 |

The training loss decreased from 3.0975 to 2.2498.

## 6. Text Generation Results

### Temperature 0.2

The output was more repetitive and conservative.
The model repeatedly generated familiar character patterns.

### Temperature 0.8

The output was more varied and creative.
However, it contained more spelling errors and incoherent sequences.

### Comparison

A lower temperature makes sampling more conservative.
A higher temperature increases randomness and diversity.

## 7. Limitations of Character-Level RNNs

1. RNNs can struggle to retain information over long sequences.
2. Limited training data can result in poor language coherence.
3. Character-level prediction may produce incorrect spelling.
4. Repeated patterns can cause repetitive text generation.
5. Short training can prevent the model from learning complex language structures.

## 8. Possible Improvements

- Train on a larger text corpus.
- Increase training epochs.
- Experiment with different LSTM sizes.
- Use different sequence lengths.
- Experiment with sampling temperatures.
- Explore GRU and Transformer architectures.

## 9. Model Saving

The trained model was exported successfully
to the rnn_saved_model directory.

## 10. Conclusion

This experiment demonstrated character-level text
generation using an LSTM-based Recurrent Neural Network.

The model learned sequential character patterns and
generated text using temperature-based sampling.

Training loss decreased throughout the ten epochs.
The comparison between temperatures demonstrated
the relationship between randomness and text coherence.

The experiment also highlighted limitations of
character-level RNNs, including repetition,
spelling errors and difficulty learning long-range
dependencies.

## 15. Actual Generated Text Evidence

### Temperature 0.2

```text
[illustration]     alice’s adventures in wonderland  by lewis carroll  the millennium fulcrum editio the the the the the the the soull the the the the the the the the the the the the sout the the the sout the sout the the the the the the tous the the the the the the
```

### Temperature 0.8

```text
[illustration]     alice’s adventures in wonderland  by lewis carroll  the millennium fulcrum edition at  an enit the tot and youring con thove  thove it betee sued tnme tout ousenr jar opar as ang tf the yops, a.d the fous wos meno ba the she mou ined ad . whele waws ae ao ho the, wlolasg” konte to
```

### Comparative Analysis

At temperature 0.2, the model produced more repetitive text with familiar character patterns.

At temperature 0.8, the model produced more diverse character combinations, but spelling errors and incoherent sequences increased.

These observations demonstrate the effect of temperature on randomness and text generation quality.

Both outputs contained 300 characters, consisting of the original 100-character seed and 200 newly generated characters.
