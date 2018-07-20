# Introduction
This paper, prepared and published by Chen Qian, Tianchang He and Rao Zhang (all from the computer science department at Stanford), introduces the work they did on authorship identification using deep learning.
They used advanced deep learning methods at different levels in order to evaluate accuracy of authorship identification.
The main contributions of the paper are:
* Authorship identification is performed on both a news dataset (Reuters 50 50) and a story dataset (Gutenberg) at both sentence level and article level
* Gated Recurrent Unit (GRU) network and Long Short Term Memory (LSTM) network are implemented, tuned and evaluated on the performance of authorship identification.
* Siamese network is proposed to examine the similarity of two articles. It proves to be powerful on authorship verification

# The Approach
They approach the authors took spans across the following - 
## Datasets
They used two datasets to train and test the model:
* Reuters_50_50 (news dataset): This dataset is widely used for authorship identification. It is an archive of over 800,000 manually categorized newswire stories recently made available by Reuters, Ltd. for research purposes.
* Gutenberg (story dataset): Established by the authors themselves

