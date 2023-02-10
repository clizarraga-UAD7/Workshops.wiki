<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/ML_Landscape.png?raw=true", width=840>

A brief Machine Learning Landscape

***

## An Introduction to Machine Learning

[Machine learning (ML)](https://en.wikipedia.org/wiki/Machine_learning) focuses on the study of computer 
[algorithms](https://en.wikipedia.org/wiki/Algorithm) that are feed on collections of data, and can be improved automatically or by the intervention of the users. 

Machine learning can be seen as a part of [Artificial Intelligence](https://en.wikipedia.org/wiki/Artificial_intelligence). And within Machine learning there is a whole other field of knowledge called [Deep learning (DL)](https://en.wikipedia.org/wiki/Deep_learning). 

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/23/Fig-y_Part_of_ML_as_subfield_of_AI_or_AI_as_subfield_of_ML.jpg/640px-Fig-y_Part_of_ML_as_subfield_of_AI_or_AI_as_subfield_of_ML.jpg", width=480>

With Machine learning algorithms, models are built based on sample data, known as training data. The goal of these models is to make predictions or decisions without being explicitly programmed to perform this. 

Machine learning algorithms are used in a wide variety of current applications, for example they can be used for:
* [Object Recognition](https://en.wikipedia.org/wiki/Outline_of_object_recognition), a [computer vision](https://en.wikipedia.org/wiki/Computer_vision) task to automatically identify objects form a digital image or video.
* [Automatic Summarization](https://en.wikipedia.org/wiki/Automatic_summarization), for extracting the most relevant information form a text document.  
* [Prediction](https://en.wikipedia.org/wiki/Predictive_analytics), which form analyzing current or historical data a future event can be predicted.
* [Classification](https://en.wikipedia.org/wiki/Statistical_classification), which is used to identify an object based on its main features and assign it to a set of similar objets.  
* [Clustering](https://en.wikipedia.org/wiki/Cluster_analysis), being the action of grouping objects with similar characteristics. 
* [Recommender systems](https://en.wikipedia.org/wiki/Recommender_system), generalized application in digital platforms that seeks to predict the "rating" or "preference" a user will sign to a specific item. 
* and more.

<p><img src="https://d1m75rqqgidzqn.cloudfront.net/wp-data/2020/09/15184900/march-15-infographic-13.png", height=840>

(Image Credit: mygreatlearning.com)

***

## The Scikit-learn Library

![Scikit-learn](https://upload.wikimedia.org/wikipedia/commons/thumb/0/05/Scikit_learn_logo_small.svg/260px-Scikit_learn_logo_small.svg.png)

In Python, there is [Scikit-learn](https://scikit-learn.org/stable/) Library for solving machine learning problems built on top of [Numpy](https://numpy.org) and [SciPy](https://scipy.org/).  It features a lot of machine learning algorithms such as support vector machines, and random forests, as well as a lot of utilities for general pre-and post-processing of data. There is a large set of [worked examples](https://scikit-learn.org/stable/auto_examples/index.html) we can use to adapt them to whatever is our case.

Scikit-learn's implementation of [neural networks](https://en.wikipedia.org/wiki/Neural_network) is limited. Unlike scikit-learn, [TensorFlow](https://www.tensorflow.org) and [PyTorch](https://pytorch.org) allow you to use a custom architecture, and they support [GPUs](https://en.wikipedia.org/wiki/Graphics_processing_unit) for a massive training scale.

There is also a well-known specialized Python library dedicated to [digital image processing](https://en.wikipedia.org/wiki/Digital_image_processing) called [scikit-image](https://scikit-image.org/). It includes algorithms for [image segmentation](https://en.wikipedia.org/wiki/Image_segmentation), [geometric transformations](https://en.wikipedia.org/wiki/Geometric_transformation), color space manipulation, [image analysis](https://en.wikipedia.org/wiki/Image_analysis), [filtering](https://en.wikipedia.org/wiki/Filter_(signal_processing)), morphology, [feature detection](https://en.wikipedia.org/wiki/Feature_(computer_vision)), and more.

Scikit-Learn also provides a collection of datasets for learning machine learning, that can be accessed thru the function [`sklearn.datasets`](https://scikit-learn.org/stable/datasets.html). 

[Machine Learning Process - Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%201.jpg)

***

## Classical Machine Learning Algorithms

Classical Machine Learning Methods can be classified into 3 major classes:
* [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning). In [supervised learning](https://scikit-learn.org/stable/supervised_learning.html#supervised-learning), the algorithms construct a function from input-output examples, and then it will predict the outcome given an unlabeled input. 
* [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning). In [unsupervised learning](https://scikit-learn.org/stable/unsupervised_learning.html), the algorithms learn to detect regularity or patterns from untagged data.  
* [Weak Supervised Learning](https://en.wikipedia.org/wiki/Weak_supervision). This process lands between supervised and unsupervised learning methods. It occurs when there is only a noisy, limited or imprecise set of data used in supervised training for labeling large amounts of training data. 

***

### Supervised Machine Learning Algorithms

1. **Classification**. Classification is an algorithm for predicting to which set of items, class,es or categories an object belongs to.
> Some examples of [Classification algorithms](https://en.wikipedia.org/wiki/Statistical_classification): <br>
> [Decision Trees](https://en.wikipedia.org/wiki/Decision_tree_learning) | [Examples](https://scikit-learn.org/stable/modules/tree.html)  <br>
> [K-Nearest Neighbors](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm) | [Examples](https://scikit-learn.org/stable/modules/neighbors.html) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%207.jpg))<br>
> [Naive Bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) | [Examples](https://scikit-learn.org/stable/modules/naive_bayes.html) <br>
> [Perceptron](https://en.wikipedia.org/wiki/Perceptron) | [Examples](https://scikit-learn.org/stable/modules/neural_networks_supervised.html) <br> 
> [Random Forest](https://en.wikipedia.org/wiki/Random_forest) | [Example](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) <br>
> [Support Vector Machine](https://en.wikipedia.org/wiki/Support-vector_machine) | [Examples](https://scikit-learn.org/stable/modules/svm.html) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%2012.jpg)) <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Svm_separating_hyperplanes_%28SVG%29.svg/555px-Svm_separating_hyperplanes_%28SVG%29.svg.png", width=480>


2. **Regression (Prediction)**. Regression algorithms are used for predicting continuous values.
> Some examples of [Regression algorithms](https://en.wikipedia.org/wiki/Regression_analysis):<br>
> [Linear Regression](https://en.wikipedia.org/wiki/Linear_regression) | [Examples](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html?highlight=linear%20regression#sklearn.linear_model.LinearRegression) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%202.jpg))<br>
> [Least Squares](https://en.wikipedia.org/wiki/Least_squares) | [Examples](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares)<br>
> [Polynomial Regression](https://en.wikipedia.org/wiki/Polynomial_regression) | [Examples](https://scikit-learn.org/stable/modules/linear_model.html#polynomial-regression-extending-linear-models-with-basis-functions) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%203.jpg))<br>
> [Nonlinear Regression](https://en.wikipedia.org/wiki/Nonlinear_regression) <br>
> [Logistic Regression](https://en.wikipedia.org/wiki/Logistic_regression) | [Examples](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html?highlight=logistic%20regression#) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%204.jpg))<br>

<p><img src="Linear Regression](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Linear_regression.svg/438px-Linear_regression.svg.png", width=480>

***

#### Supervised Learning Evaluation

**Classifier evaluation metrics**:
* [Precision and Recall](https://en.wikipedia.org/wiki/Precision_and_recall). 
* Precision = TP/(TP + FP), is the ratio of the correctly identified positive cases to all the predicted positive cases. 
* Recall = TP/(TP + FN), also known as sensitivity, is the ratio of the correctly identified positive cases to all the actual positive cases.
* [Accuracy](https://en.wikipedia.org/wiki/Evaluation_of_binary_classifiers#Single_metrics).  Accuracy is a statistical measure that is defined as the quotient of correct predictions (both True positives (TP) and True negatives (TN)) made by a classifier divided by the sum of all predictions made by the classifier, including False positives (FP) and False negatives (FN). Accuracy = (TP + TN)/(TP + TN + FP + FN).
* [F1-score](https://en.wikipedia.org/wiki/F-score). F1 = 2(Precision * Recall)/(Precision + Recall) = 2TP/(2TP + FP + FN).
* [Area under the curve - AUC](https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve)  
* The [Confusion Matrix](https://en.wikipedia.org/wiki/Confusion_matrix), is a specific table layout that allows visualization of the performance of an algorithm

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/ConfusionMatrix.png?raw=true", width=480>

**Regression Learning Evaluation**:
* [Mean Absolute Error - MAE](https://en.wikipedia.org/wiki/Mean_absolute_error)
* [Mean Square Error - MSE](https://en.wikipedia.org/wiki/Mean_squared_error)
* [R squared or the coefficient of determination](https://en.wikipedia.org/wiki/Coefficient_of_determination)

More on [Evaluation Metrics in Scikit-Learn](https://scikit-learn.org/stable/modules/classes.html?highlight=metrics#module-sklearn.metrics).
 

***

#### Jupyter Notebook Regression Examples

* [Machine Learning Algorithms](https://github.com/clizarraga-UAD7/Notebooks/blob/main/machine_learning_algorithms_for_beginners.ipynb)
* [ML Classification](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ML_Classification.ipynb)


***

### Unsupervised Machine Learning Algorithms

3. **Dimensionality reduction**, is a transformation of data set from a high-dimensional space into a low-dimensional space so that this representation preserves the meaningful properties of the original data. Dimensionality reduction is common in fields that deal with large numbers of observations and/or large numbers of variables, such as [signal processing](https://en.wikipedia.org/wiki/Signal_processing), [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition), [neuroinformatics](https://en.wikipedia.org/wiki/Neuroinformatics), and [bioinformatics](https://en.wikipedia.org/wiki/Bioinformatics).

Some examples of [Dimensionality Reduction Algorithms](https://en.wikipedia.org/wiki/Dimensionality_reduction): <br>
> [Linear Discriminant Analysis - LDA](https://en.wikipedia.org/wiki/Linear_discriminant_analysis) | [Examples](https://scikit-learn.org/stable/modules/lda_qda.html) <br>
> [Latent Semantic Analysis - LSA](https://en.wikipedia.org/wiki/Latent_semantic_analysis) | [Examples](https://scikit-learn.org/stable/modules/decomposition.html#truncated-singular-value-decomposition-and-latent-semantic-analysis) <br>
> [Principal Component Analysis - PCA](https://en.wikipedia.org/wiki/Principal_component_analysis) | [Examples](https://scikit-learn.org/stable/modules/decomposition.html#principal-component-analysis-pca) <br>
> [Singular Value Decomposition - SVD](https://en.wikipedia.org/wiki/Singular_value_decomposition)  <br>
> [t-distribuited Stochastic Neighbor Embedding - t-SNE](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)  <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/GaussianScatterPCA.svg/480px-GaussianScatterPCA.svg.png", width=480>

4. **Association Rule Learning**, is a [rule-based machine learning](https://en.wikipedia.org/wiki/Rule-based_machine_learning) method meant to discover the rules that determine how or why certain items are connected.
> Some examples of [Association Rule Learning Algorithms](https://en.wikipedia.org/wiki/Association_rule_learning#FP-growth_algorithm): <br>
> [Apriori](https://en.wikipedia.org/wiki/Association_rule_learning#Apriori_algorithm)  <br>
> [Equivalent Class Transformation - Eclat](https://en.wikipedia.org/wiki/Association_rule_learning#Eclat_algorithm)  <br>
> [Frequent Pattern - FP-Growth](https://en.wikipedia.org/wiki/Association_rule_learning#FP-growth_algorithm)  <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/0/0c/FrequentItems.png", width=480>

5. **Clustering** is the action of defining groups of objects (clusters) that are very similar to each other, compared with objects from other groups.  
> Some examples of [Clustering algorithms](https://en.wikipedia.org/wiki/Cluster_analysis) [Comparison](https://scikit-learn.org/stable/modules/clustering.html#clustering):  <br>
> _Connectivity models_: for example, [hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering) builds models based on distance connectivity. | [Examples](https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%2054.jpg))<br>
> _Centroid models_: for example, the [k-means algorithm](https://en.wikipedia.org/wiki/K-means_clustering) represents each cluster by a single mean vector. | [Examples](https://scikit-learn.org/stable/modules/clustering.html#k-means) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%2043.jpg)) <br>
> _Distribution models_: clusters are modeled using statistical distributions, such as the [multivariate normal distributions](https://en.wikipedia.org/wiki/Multivariate_normal_distribution).  <br>
> _Density models_: for example, the [Density-based spatial clustering of applications with noise - DBSCAN](https://en.wikipedia.org/wiki/DBSCAN) and the [Ordering Points to Identify the Clustering Structure - OPTICS](https://en.wikipedia.org/wiki/OPTICS_algorithm), which defines clusters as connected dense regions in the data space. | [DBSCAN Examples](https://scikit-learn.org/stable/modules/clustering.html#dbscan) | [OPTICS Examples](https://scikit-learn.org/stable/modules/clustering.html#optics) <br>
> _Soft Clustering_: Each object belongs to each cluster to a certain degree, example [Fuzzy Clustering](https://en.wikipedia.org/wiki/Fuzzy_clustering).  <br>
> There is a large collection of [Cluster Analysis Algorithms](https://en.wikipedia.org/wiki/Category:Cluster_analysis_algorithms).  <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e5/KMeans-Gaussian-data.svg/446px-KMeans-Gaussian-data.svg.png", width=480>

#### Unsupervised Learning Evaluation (Clustering)

* [Silhouette](https://en.wikipedia.org/wiki/Silhouette_(clustering)) ([Examples](https://scikit-learn.org/stable/modules/clustering.html#silhouette-coefficient))
* [Davies-Boulding Index](https://en.wikipedia.org/wiki/Davies–Bouldin_index) ([Examples](https://scikit-learn.org/stable/modules/clustering.html#davies-bouldin-index))
* [More examples](https://scikit-learn.org/stable/modules/clustering.html#clustering-performance-evaluation)

****

#### Unsupervised Learning Jupyter Notebook Examples

[Dimensionality Reduction and Clustering Examples](https://github.com/clizarraga-UAD7/Notebooks/blob/main/Intro_UnsupervisedLearning.ipynb)

***

## Reinforcement Learning

**Reinforcement learning** is the third Machine Learning paradigm, alongside supervised learning and unsupervised learning.

Reinforcement learning focus on finding a balance between exploration (of uncharted territory) and exploitation (of current knowledge).

> Some examples of [Reinforcement Learning Algorithms](https://en.wikipedia.org/wiki/Reinforcement_learning):  <br>
> [Monte Carlo method](https://en.wikipedia.org/wiki/Monte_Carlo_method)   <br> 
> [Q-learning](https://en.wikipedia.org/wiki/Q-learning)   <br>
> [State-action-reward-state-action - SARSA](https://en.wikipedia.org/wiki/State–action–reward–state–action)   <br>

<p><img = src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Reinforcement_learning_diagram.svg/497px-Reinforcement_learning_diagram.svg.png", width=480)


### Decision Tree Learning

[Decision Tree learning](https://en.wikipedia.org/wiki/Decision_tree_learning) ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%2023.jpg))

***

## Ensemble Learning

[Ensemble learning](https://en.wikipedia.org/wiki/Ensemble_learning) uses a combination of algorithms to improve its prediction performance. 
Examples of [Ensemble learning algorithms](https://scikit-learn.org/stable/modules/ensemble.html):
* [Random Forest](https://en.wikipedia.org/wiki/Random_forest) ([Examples](https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees)) is an ensemble learning algorithm used for classification and regression ([Infograph](https://github.com/Avik-Jain/100-Days-Of-ML-Code/raw/master/Info-graphs/Day%2033.jpg)).

<p><img src="https://upload.wikimedia.org/wikipedia/commons/7/76/Random_forest_diagram_complete.png", width=480>

* [Boostrap aggregating or Bagging](https://en.wikipedia.org/wiki/Bootstrap_aggregating) ([Examples](https://scikit-learn.org/stable/modules/ensemble.html#bagging-meta-estimator))

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Ensemble_Bagging.svg/640px-Ensemble_Bagging.svg.png", width=480)

* [Boosting](https://en.wikipedia.org/wiki/Boosting_(machine_learning)) ([Examples](https://scikit-learn.org/stable/modules/ensemble.html#gradient-tree-boosting)) <br>
> [Adaptive Boosting - AdaBoost](https://en.wikipedia.org/wiki/AdaBoost) ([Examples](https://scikit-learn.org/stable/modules/ensemble.html#adaboost)) <br>
> [Gradient Boosting](https://en.wikipedia.org/wiki/Gradient_boosting) ([Examples](https://scikit-learn.org/stable/modules/ensemble.html#gradient-tree-boosting)) <br>
> [XGBoost - eXtreme Gradient Boosting](https://en.wikipedia.org/wiki/XGBoost) <br>
> [LightGBM - Light Gradient Boosting Machine](https://en.wikipedia.org/wiki/LightGBM) <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Ensemble_Boosting.svg/640px-Ensemble_Boosting.svg.png", width=480>



***

## References

* [Artificial Intelligence and Machine Learning Explained.](https://steveblank.com/2022/05/17/artificial-intelligence-and-machine-learning-explained/) Steve Blank.
* [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning). Wikipedia.org.
* [Scikit-Learn Library](https://scikit-learn.org/stable/index.html) | [User guide](https://scikit-learn.org/stable/user_guide.html) | [API](https://scikit-learn.org/stable/modules/classes.html)
* Andreas C. Müller, Sarah Guido. [Introduction to Machine Learning with Python - Code Repository](https://github.com/amueller/introduction_to_ml_with_python)
* Bernd Klein. [Intro to Machine Learning with Python](https://python-course.eu/machine-learning/). Python-course.eu. 
* [Machine Learning Tutorial for Complete Beginners](https://www.mygreatlearning.com/blog/machine-learning-tutorial/). Great Learning Team. mygreatlearning.com.  
* Pratik, Shukla and Iriondo, Roberto and Chen, Sherwin (2020). [Machine Learning Algorithms For Beginners with Code Examples in Python](https://pub.towardsai.net/machine-learning-algorithms-for-beginners-with-python-code-examples-ml-19c6afd60daa). Towards AI.
* Raschka, Sebastian, Liu Yuxi (Hayden), and Mirjalili, Vahid (2022). [Machine Learning with PyTorch and Scikit-Learn Book](https://github.com/rasbt/machine-learning-book#machine-learning-with-pytorch-and-scikit-learn-book). Code & notes. Packt Publishing. 
* [11 Dimensionality Reduction Techniques You Should Know in 2021](https://towardsdatascience.com/11-dimensionality-reduction-techniques-you-should-know-in-2021-dcb9500d388b). Rukshan Pramoditha. Towards Data Science.
* Avik Jain. [100 Days of ML Code](https://github.com/Avik-Jain/100-Days-Of-ML-Code).

### Cheat Sheets
* Shervine Amidi. [Supervised Machine Learning Cheat Sheet](https://stanford.edu/~shervine/teaching/cs-229/cheatsheet-supervised-learning)
* Shervine Amidi. [Unsupervised Machine Learning Cheat Sheet](https://stanford.edu/~shervine/teaching/cs-229/cheatsheet-unsupervised-learning) 


***

Created: 04/24/2022 (C. Lizárraga); 
Last update: 06/07/2022 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)


