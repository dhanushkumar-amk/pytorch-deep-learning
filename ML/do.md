# End-to-end machine learning roadmap

## 1. Programming and data foundations

- [x] Python — functions, collections, modules, and exceptions
- [x] Jupyter notebooks, virtual environments, and dependency management
- [x] NumPy — arrays, indexing, broadcasting, and vectorized operations
- [x] pandas — filtering, joins, grouping, and aggregation
- [x] SQL — SELECT, JOIN, GROUP BY, and window functions
- [x] Data visualization — distributions, scatterplots, and trends
- [x] Git — commits, branches, and reproducible project setup

## 2. Math for machine learning

- [ ] Linear algebra — vectors, matrices, dot products, and matrix multiplication
- [ ] Probability — random variables, distributions, and conditional probability
- [ ] Bayes’ theorem
- [ ] Statistics — mean, variance, sampling, and correlation
- [ ] Statistical inference — confidence intervals and hypothesis testing
- [ ] Calculus — derivatives, partial derivatives, and gradients
- [ ] Optimization — objective functions and gradient descent

## 3. Main types of machine learning

- [ ] Supervised learning — predict from labeled examples
- [ ] Unsupervised learning — find patterns in unlabeled data
- [ ] Semi-supervised learning — use labeled and unlabeled examples together
- [ ] Self-supervised learning — derive training targets from the data itself
- [ ] Reinforcement learning — learn actions from rewards over time

## 4. Define the problem and prepare the data

- [ ] Define the prediction target, who uses it, and when it is needed
- [ ] Decide what a useful result looks like and choose a simple baseline
- [ ] Collect and inspect data, labels, and available features
- [ ] Explore distributions, relationships, duplicates, and missing values
- [ ] Split data into training, validation, and test sets
- [ ] Choose random, stratified, group-based, or time-based splits
- [ ] Identify data leakage and check which features exist at prediction time
- [ ] Handle missing values and encode categorical features
- [ ] Scale numerical features where the model needs it
- [ ] Engineer features and fit preprocessing on training data
- [ ] Build a scikit-learn Pipeline for preprocessing and modeling

## 5. Supervised learning

- [ ] Regression — predict a numeric value
- [ ] Binary classification — predict one of two classes
- [ ] Multiclass and multilabel classification
- [ ] Linear regression
- [ ] Ridge, Lasso, and Elastic Net
- [ ] Logistic regression
- [ ] k-nearest neighbors
- [ ] Naive Bayes
- [ ] Support vector machines — SVC and SVR
- [ ] Decision trees
- [ ] Bagging and random forests
- [ ] Gradient boosting
- [ ] XGBoost
- [ ] LightGBM
- [ ] CatBoost

## 6. Evaluation and model improvement

- [ ] Regression metrics — MAE, RMSE, and R²
- [ ] Classification metrics — confusion matrix, precision, recall, and F1
- [ ] ROC-AUC and precision–recall curves
- [ ] Class imbalance and decision thresholds
- [ ] Probability calibration
- [ ] Cross-validation with splits that match the problem
- [ ] Overfitting, underfitting, and bias–variance tradeoff
- [ ] Regularization and early stopping
- [ ] Hyperparameter tuning — random search and grid search
- [ ] Compare models on the same data splits and metrics
- [ ] Run error analysis by data segment and inspect individual failures
- [ ] Interpret model behavior with permutation importance or SHAP
- [ ] Evaluate the selected model on the held-out test set

## 7. Unsupervised learning

- [ ] Clustering — k-means, hierarchical clustering, and DBSCAN
- [ ] Choose distance measures and understand how scaling affects clusters
- [ ] Evaluate clusters with silhouette score and domain checks
- [ ] Dimensionality reduction — PCA
- [ ] Visualize high-dimensional data with t-SNE or UMAP
- [ ] Anomaly detection — Isolation Forest

## 8. Production ML and MLOps

- [ ] Turn notebook experiments into a reproducible training pipeline
- [ ] Track dataset versions, code versions, model versions, and experiments
- [ ] Save preprocessing and the trained model together
- [ ] Test feature transformations and prediction inputs
- [ ] Serve predictions through an API or run them as a batch job
- [ ] Package the application with Docker
- [ ] Deploy and measure latency, throughput, and cost
- [ ] Monitor input quality, data drift, and model performance
- [ ] Understand concept drift — the relationship between inputs and outcomes changes
- [ ] Collect new outcomes and define when to retrain
- [ ] Validate a new model before rollout and practice rolling back
- [ ] Review privacy, fairness, and failure cases for the intended use

## 9. Deep learning

- [ ] PyTorch tensors, datasets, and data loaders
- [ ] Neural networks — layers, activation functions, and forward passes
- [ ] Loss functions — mean squared error and cross-entropy
- [ ] Backpropagation and automatic differentiation
- [ ] Optimizers — SGD and Adam
- [ ] Write a training and validation loop
- [ ] Debug training with loss curves and small-batch experiments
- [ ] Dropout, normalization, learning-rate scheduling, and checkpoints
- [ ] Embeddings and transfer learning

## 10. NLP and large language models

- [ ] NLP basics — text classification and information extraction
- [ ] Bag of words, n-grams, and TF-IDF
- [ ] Build a text classification baseline with logistic regression
- [ ] Tokenization and text embeddings
- [ ] Attention and transformer architectures
- [ ] Language modeling — next-token and masked-token prediction
- [ ] Use a pretrained model and evaluate it on your own examples
- [ ] Fine-tuning and parameter-efficient fine-tuning such as LoRA
- [ ] Semantic search and retrieval-augmented generation (RAG)
- [ ] Evaluate retrieval, answer accuracy, grounding, latency, and cost

## 11. Computer vision

- [ ] Image preprocessing and augmentation
- [ ] Convolutional neural networks (CNNs)
- [ ] Image classification with a pretrained model
- [ ] Object detection and intersection over union (IoU)
- [ ] Image segmentation

## 12. Time series and recommendation systems

- [ ] Time series — trend, seasonality, lag features, and rolling statistics
- [ ] Forecasting — naive baselines and time-based backtesting
- [ ] Recommendations — popularity baselines and collaborative filtering
- [ ] Candidate retrieval and ranking
- [ ] Ranking metrics — Recall@K and NDCG@K

## 13. Reinforcement learning

- [ ] Agents, environments, states, actions, and rewards
- [ ] Markov decision processes
- [ ] Policies, value functions, and discounted returns
- [ ] Exploration versus exploitation
- [ ] Multi-armed bandits
- [ ] Bellman equations
- [ ] Tabular Q-learning
- [ ] Build and evaluate an agent in a grid world
- [ ] Deep Q-networks and policy gradients