# Introduction
This paper, prepared and published by Chen Qian, Tianchang He and Rao Zhang (all from the computer science department at Stanford), introduces the work they did on authorship identification using deep learning.
They used advanced deep learning methods at different levels in order to evaluate accuracy of authorship identification.
The main contributions of the paper are:
* Authorship identification is performed on both a news dataset (Reuters_50_50) and a story dataset (Gutenberg) at both sentence level and article level
* Gated Recurrent Unit (GRU) network and Long Short Term Memory (LSTM) network are implemented, tuned and evaluated on the performance of authorship identification.
* Siamese network is proposed to examine the similarity of two articles. It proves to be powerful on authorship verification

The original paper can be found here:
[Click here](https://web.stanford.edu/class/cs224n/reports/2760185.pdf)

# The Approach
They approach the authors took spans across the following - 
## Datasets
They used two datasets to train and test the model:
* Reuters_50_50 (news dataset): This dataset is widely used for authorship identification. It is an archive of over 800,000 manually categorized newswire stories recently made available by Reuters, Ltd. for research purposes.
The training corpus consists of 2,500 texts (50 per author) and the test corpus includes other 2,500 texts (50 per author) non-overlapping with the training texts. They organized the 5000 texts into non-overlapping 9:1 ratio (train to test).
* Gutenberg (story dataset): Established and labeled by the authors themselves. They collected multiple stories of 50 authors among the top 100 most popular authors and built up the dataset. For each author, they selected 900 paragraphs from his/her stories, hence 45000 paragraphs are maintained in our corpus. They split them into non-overlapping 9:1 ratio (train to test).

## Data Pre-processing
Consisted mainly of two parts - 
* Word representation: They used the GloVe word vectors of size 50 as the pre-trained word embeddings. The vocabulary contains 400,000 tokens. The GloVe vectors were used to initialize the word embeddings and the gradient are propagated to the embeddings.
* Input batch alignment: They adopted batch input to make use of the parallel computing advantage of graphical processing unit (GPU), in order to accelerate the training process of our model. Since the batch has a fixed length as input, they truncated the input if it exceeds the fixed length. If the input doesn’t reach the fixed length, they append several ”magic word” to the end of the input. The ”magic word” is a word created by themselves, which doesn’t exist in the world. In addition, words which cannot be found in the GloVe look-up table are also replaced by the ”magic word”.

## Models
They experimented with four deep-learning models - 
* Sentence-level GRU: Predicts the author based on a small number (typically 3) of continuous sentences (sentence bundle)
* Article-level GRU: Takes a whole or more paragraphs as the input, and predict its author. In this model, the input unit is a sentence
* Article-level LSTM: Similar to the article-level GRU, sharing the same type of input and data representation, and even the structure of the model, as shown in Figure 3. The only difference lies on the cell (they used different equations)
* Article-Level Siamese Network: Proves to be powerful too for verification task, that is, determining whether two inputs are of the same label. Although they mainly focus on authorship attribution, which is a typical identification job, it is meaningful to look into the verification job, where we make assertion whether two given articles are written by the same author

# Experiments and Results
## Baseline
They achieved a baseline accuracy of 12.5% with the Reuters_50_50 dataset, using Gradient Booster classifier with 3 high-level features of word length, average sentence length and Hapax Legomenon Ratio (fraction of unique words).
## Sentence-Level GRU
On the Reuters_50_50 dataset, they show that the larger the hidden size, the higher the accuracy. However, this model is problematic in: 
1. The test accuracy is too low compared to training accuracy.
2. The test accuracy is increasing as training accuracy increases
## Article-Level GRU
Here they tested on both Reuters_50_50 dataset and the Gutenberg dataset. They concluded that a hidden size of 150 and a regularization of 0.00005 might be the reasonable choice since they have the highest test accuracy. The best accuracy for Reuters_50_50 and Gutenberg datasets are 69.1% and 89.2% respectively.
## Article-Level LSTM
They varied the hidden size with the Reuters_50_50 dataset, but the highest test accuracy of LSTM, however, is 62.7%, lower than what the previous model can achieve.
## Article-Level Siamese Network
For this model, we varied the parameter gamma, which connects the loss from different parameters. They reached the best accuracy of 99.8% using gamma of 0.001.
# Discussion and Conclusions
They indictaed two major limitations with their models - 
* In the article-level model, the strategy of representing a sentence is averaging the word vector, which ignores the temporal relationship among words, and also the inside structure of a sentence
* if one word does not exist in our look-up dictionary, they replaced that with the magic word. For articles containing a lot of unseen word, the performance of their model has guaranteed loss.

To conclude, article-level GRU performed best on authorship identification, outputting an accuracy of 69.1% on Reuters_50_50 and 89.2% on Gutenberg dataset. In addition, Siamese network achieved an verification accuracy of 99.8% on both Reuters_50_50 and Gutenberg datasets.


