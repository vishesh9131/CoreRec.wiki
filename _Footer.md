# This section will be updated later

This document provides a summary of the models used to benchmark the `CoreRec` model. The models are categorized into different types of graph-based algorithms.

| Category                          | Model Name                        | Description                                                                                       |
|-----------------------------------|-----------------------------------|---------------------------------------------------------------------------------------------------|
| **Graph Neural Networks (GNNs)**  | Graph Convolutional Networks (GCNs) | Extend convolutional networks to graph data, capturing local neighborhood information.            |
|                                   | Graph Attention Networks (GATs)    | Use attention mechanisms to weigh the importance of neighboring nodes differently.                |
|                                   | GraphSAGE                          | Generates node embeddings in an inductive manner, handling new, unseen nodes during training.     |
...
| **graphtransformer**                  | dngscore                       | The model being benchmarked against the above models.                                             |

## Usage

To benchmark the `CoreRec` model against the above models, follow the steps in the provided Jupyter notebook.

## Results

The results of the benchmarking will be visualized in a bar chart, comparing various metrics such as precision, recall, F1 score, accuracy, specificity, and sensitivity across all models.