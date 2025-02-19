## What is Machine Learning?

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/JPM_MLAI.png" height=400><br> 

[Image credit: J.P.Morgan Macro QDS](https://www.cfasociety.org/cleveland/Lists/Events%20Calendar/Attachments/1045/BIG-Data_AI-JPMmay2017.pdf)

***

### Please see: [A Python for Data Science Refresher](https://tinyurl.com/DataAnalysisPython)

***

#### Learning Problems

1. [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning). Supervised model algorithms learn relationships using a dataset that already contains the label that the model should predict. However, they can only recognize and learn structures that are contained in the training data.

There are two main types of supervised learning problems: they are _classification_ which involves predicting a class label and _regression_ which involves predicting a numerical value.

* _Classification_: Supervised learning problem that involves predicting a class label.
* _Regression_: Supervised learning problem that involves predicting a numerical label.

Both classification and regression problems may have one or more input variables and input variables may be any data type, such as numerical or categorical.

<details>
<summary>:paperclip: Examples:</summary>

</details>






<p><img src="https://miro.medium.com/max/1400/1*589X2eXJJkatGRG-z-s_oA.png" height=300><br>

[Image credit: Jorge Leonel - Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)

<p><img src="https://miro.medium.com/max/1400/1*SS51laVNAHEXIcJDyHk3iw.png" height=300><br>

[Image credit: Jorge Leonel - Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)

<details>
<summary>:paperclip: Examples:</summary>

* Credit card fraud detection. The input data would be the features of a credit card transaction, such as the amount of the transaction, the type of card, and the location of the transaction. The output data would be whether the transaction is fraudulent or not. The model would be trained on a dataset of fraudulent and non-fraudulent transactions, and it would learn to predict whether a new transaction is fraudulent or not. 

* Classification of images. Using images that are already assigned to a class, they learn to recognize relationships that they can then apply to new images.

</details>

2. [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning). Unsupervised model algorithms learn from a dataset, but one that does not yet have these labels. They try to recognize their own rules and structures in order to be able to classify the data into groups that have the same properties as far as possible. 

There are many types of unsupervised learning, although there are two main problems that are often encountered by a practitioner: they are clustering which involves finding groups in the data and density estimation which involves summarizing the distribution of data.

* Clustering: Unsupervised learning problem that involves finding groups in data.
* Density Estimation: Unsupervised learning problem that involves summarizing the distribution of data.

Clustering and density estimation may be performed to learn about the patterns in the data.

Additional unsupervised methods may also be used, such as visualization which involves graphing or plotting data in different ways and projection methods which involves reducing the dimensionality of the data.

* Visualization: Unsupervised learning problem that involves creating plots of data.
* Projection: Unsupervised learning problem that involves creating lower-dimensional representations of data.

<p><img src="https://miro.medium.com/max/977/1*5f8VujKLQKhQZRafA2t9hw.png" height=300><br>

[Image credit: Prerna Aditi - Medium](https://aditi22prerna.medium.com/unsupervised-learning-a24caf362e79)

<details>
<summary>:paperclip: Examples:</summary>

Customer segmentation is the process of grouping customers based on shared characteristics to understand their behavior and target marketing campaigns effectively.

Unsupervised learning can be used for customer segmentation, image clustering, and text clustering to gain insights from data. 

</details>

3. [Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning). The main difference is that the model does not need much data to train. It learns structures by being rewarded for desired behaviors and punished for bad ones.

<p><img src="https://techvidvan.com/tutorials/wp-content/uploads/sites/2/2020/08/Reinforcement-Learning-in-ML-TV.jpg" height= 300><br>

[Image credit: TechVidvan](https://techvidvan.com/tutorials/reinforcement-learning/) 

<details>
<summary>:paperclip: Examples:</summary>

The use of an environment means that there is no fixed training dataset, but rather a goal or set of goals that an agent is required to achieve, actions they may perform, and feedback about performance toward the goal.

Reinforcement learning is a powerful tool in machine learning that can be used to train agents to take actions that maximize rewards in complex environments, such as playing games, robotics, and stock trading.

The agent is given a reward for taking actions that lead to a desired outcome, and over time, the agent learns to take actions that maximize the reward through trial and error.

</details>

#### Hybrid Learning Problems

4. [Semi-Supervised Learning](https://en.wikipedia.org/wiki/Weak_supervision#Semi-supervised_learning). It is a mixture of [supervised](https://en.wikipedia.org/wiki/Supervised_learning) learning and [unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning) learning. The model has a relatively small data set with labels available and a much larger data set with unlabeled data. The goal is to learn relationships from the small amount of labeled information and test those relationships in the unlabeled data set to learn from them.

<details>
<summary>:paperclip: Examples:</summary>


Semi-supervised learning can be used to train a model to classify images by using a small dataset of labeled images and a large dataset of unlabeled images. This method helps the model to learn important features for classification and generalize to new images, making it a powerful tool for improving prediction accuracy with limited labeled data. 

Semi-supervised learning can be used for text classification and speech recognition. It involves training a model on a small dataset of labeled data and a large dataset of unlabeled data to learn important features and generalize to new data. 


</details>


5. [Self-Supervised Learning](https://en.wikipedia.org/wiki/Self-supervised_learning). It learns from the unlabeled sample [data](https://en.wikipedia.org/wiki/Data). It can be regarded as an intermediate form between [supervised](https://en.wikipedia.org/wiki/Supervised_learning) and [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning). It is based on an [artificial neural network](https://en.wikipedia.org/wiki/Artificial_neural_network) or other models such as a [decision list](https://en.wikipedia.org/wiki/Decision_list). The model learns in two steps. First, the task is solved based on pseudo-labels which help to initialize the model parameters. Second, the actual task is performed with supervised or unsupervised learning. Self-supervised learning has produced promising results in recent years and has found practical application in [audio processing](https://en.wikipedia.org/wiki/Audio_signal_processing) and is being used by [Facebook](https://en.wikipedia.org/wiki/Facebook) and others for [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition).

<details>
<summary>:paperclip: Examples:</summary>

Self-supervised learning can be used to denoise images, such as faces, without the need for labeled data, improving prediction accuracy. The model would be trained on a dataset of noisy images of faces, and it would learn to predict the original, denoised image from the noisy image.

Self-supervised learning can be used for text completion and speech enhancement. Models are trained on datasets to predict the next word in a sentence or enhance speech with high accuracy. For example, a model could be trained to complete text in news articles. The model would be trained on a dataset of news articles, and it would learn to predict the next word in a sentence from the previous words in the sentence. 

</details>


6. [Multi-Instance Learning](https://en.wikipedia.org/wiki/Multiple_instance_learning). It is a type of [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning). Instead of receiving a set of instances that are individually labeled, the learner receives a set of labeled bags, each containing many instances. In the simple case of multiple-instance [binary classification](https://en.wikipedia.org/wiki/Binary_classification), a bag may be labeled negative if all the instances in it are negative. On the other hand, a bag is labeled positive if there is at least one instance in it that is positive. From a collection of labeled bags, the learner tries to either (i) induce a concept that will label individual instances correctly or (ii) learn how to label bags without inducing the concept.

<details>
<summary>:paperclip: Examples:</summary>

Multiple instance learning can be used to classify images by training a model on a dataset of bags of instances. This approach can improve prediction accuracy for a variety of problems where data is in the form of bags of instances. For example, a model could be trained to classify text as spam or not spam. The model would be trained on a dataset of text, where each text is a bag of instances. The instances in a bag could be the words in the text, or they could be features extracted from the text.

Multiple instance learning can be used for text classification and drug discovery. The model is trained on a dataset of bags of instances, where the instances are related to each other, and the model learns to predict the label or activity based on the instances in the bag. The instances in a bag could be the chemical structure of the drug, or they could be features extracted from the chemical structure. 

</details>


#### [Statistical Inference](https://en.wikipedia.org/wiki/Statistical_inference). 

Statistical inference is the process of using [data analysis](https://en.wikipedia.org/wiki/Data_analysis) to infer properties of an underlying [distribution of probability](https://en.wikipedia.org/wiki/Probability_distribution).
<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Normality_Histogram.png/800px-Normality_Histogram.png" height=300><br>

[Image credit: Wikipedia](https://en.wikipedia.org/wiki/Statistical_inference)

8. [Concept Learning](https://en.wikipedia.org/wiki/Concept_learning). Concept learning is a strategy that requires a learner to compare and contrast groups or categories that contain concept-relevant features with groups or categories that do not contain concept-relevant features. 
<p><img src="https://blogs.kcl.ac.uk/aflkings/files/2018/08/what-is-a-concept-map-768x650.gif" height=300><br> 

[Image credit: King's Academy](https://blogs.kcl.ac.uk/aflkings/students-directing-their-own-learning/concept-mapping/)

<details>
<summary>:paperclip: Examples:</summary>

Concept mapping can aid in feature selection for machine learning models, as demonstrated in the example of fruit classification. The concept map could be used to identify the most important concepts for fruit classification, such as color, shape, and size. The features that are related to those concepts, such as the red, green, and blue values of the pixels in the image, could be selected for the model.

Concept mapping can aid in visualizing data for machine learning models, allowing for identification of patterns and relationships to improve model accuracy. For example, a model could be trained to predict the price of a house. The concept map could be used to create a visual representation of the data, such as a scatter plot of the price of the house and the square footage of the house. 

Concept mapping can aid in discovering knowledge from data for machine learning models, improving accuracy by identifying patterns and relationships in the data. 
Sure, here are some examples of concept mapping in machine learning:

* Feature selection. 
Concept mapping can be used to select features for machine learning models. The concept map can be used to identify the most important concepts for the task at hand, and the features that are related to those concepts can be selected for the model.

For example, a model could be trained to classify images of fruits. The concept map could be used to identify the most important concepts for fruit classification, such as color, shape, and size. The features that are related to those concepts, such as the red, green, and blue values of the pixels in the image, could be selected for the model.

* Data visualization. 
Concept mapping can be used to visualize data for machine learning models. The concept map can be used to create a visual representation of the data, which can help to identify patterns and relationships in the data.

For example, a model could be trained to predict the price of a house. The concept map could be used to create a visual representation of the data, such as a scatter plot of the price of the house and the square footage of the house. The patterns and relationships in the data can be identified from the visual representation, which can help to improve the accuracy of the model.

* Knowledge discovery. 
Concept mapping can be used to discover knowledge from data for machine learning models. The concept map can be used to identify patterns and relationships in the data, which can be used to discover new knowledge about the data.

For example, a model could be trained to predict the risk of a patient developing a disease. The concept map could be used to identify patterns and relationships in the data, such as the patient's age, gender, and medical history. 

</details>

9. [Deductive Reasoning](https://en.wikipedia.org/wiki/Deductive_reasoning). It is the mental process of drawing deductive [inferences](https://en.wikipedia.org/wiki/Inference). An inference is deductively [valid](https://en.wikipedia.org/wiki/Validity_(logic)) if its conclusion follows logically from its [premises](https://en.wikipedia.org/wiki/Premise), i.e. if it is impossible for the premises to be true and the conclusion to be false.
<p><img src="https://oercommons.s3.amazonaws.com/media/courseware/openstax/m49013/CNX_Psych_02_01_Reasoning.jpg" height=300><br> 

[Image credit: OER Commons](https://www.oercommons.org/courseware/module/15299/student/?task=3)

<details>
<summary>:paperclip: Examples:</summary>

Deductive reasoning is used in machine learning for spam filtering and fraud detection based on a set of rules. These rules can be based on the content of the email, the sender's address, or other factors. For example, a rule might state that any email that contains the word "free" is likely to be spam.

Deductive reasoning can improve the accuracy of machine learning models in medical diagnosis by classifying patients based on a set of rules. For example, a rule might state that any patient who has a fever, cough, and shortness of breath is likely to have pneumonia. 

</details>


10. [Transductive Learning](https://en.wikipedia.org/wiki/Transduction_(machine_learning)). In logic, statistical inference, and supervised learning, transduction or transductive inference is reasoning from observed, specific (training) cases to specific (test) cases. In contrast, induction is reasoning from observed training cases to general rules, which are then applied to the test cases.
<p><img src="https://machinelearningmastery.com/wp-content/uploads/2017/08/Relationship-between-Induction-Deduction-and-Transduction.png" height=300><br> 

[Image credit: Jason Brownlee - Machine Learning Mastery](https://machinelearningmastery.com/transduction-in-machine-learning/)

<details>
<summary>:paperclip: Examples:</summary>

Transductive learning trains a model to classify images using both labeled and unlabeled datasets.
It is a powerful tool that improves prediction accuracy with limited labeled data.

For example, a model could be trained to classify images of cats and dogs. The model would be trained on a dataset of labeled images, such as images of cats with the label "cat" and images of dogs with the label "dog." The model would also be trained on a dataset of unlabeled images, such as images of animals that are not cats or dogs. Over time, the model would learn to classify images of cats and dogs with high accuracy.

</details>

#### Learning Techniques

10. [Multi-Task Learning](https://en.wikipedia.org/wiki/Multi-task_learning).  Multiple learning tasks are solved at the same time while exploiting commonalities and differences across tasks.
<p><img src="https://miro.medium.com/max/1130/1*iMoxNEoJQgYTj1eyZWYypw.webp" height=300><br> 

[Image credit: Sebastian Ruder](https://ruder.io/multi-task/)

<details>
<summary>:paperclip: Examples:</summary>

Multi-task learning in machine learning can be used for image classification and object detection, where a model is trained to predict the label of an image and the location of objects within it.

Multi-task learning can train a model to classify text and analyze sentiment, improving accuracy over time.

Multi-task learning can train a model to recognize speech and model language by predicting the transcript of speech and the next word in text, leading to high accuracy in speech recognition and language modeling.


</details>

11. [Active Learning](https://en.wikipedia.org/wiki/Active_learning_(machine_learning)). It is the case when a learning algorithm can interactively query a user (or some other information source) to label new data points with the desired outputs.
<p><img src="https://miro.medium.com/proxy/0*POknmzUrVHynYIZY.png" height=300><br> 

[Image credit: Chris Zhu - Towards Data Science](https://chriszhu12.medium.com/light-bulb-machine-learning-made-easy-43e64f5124bd)

<details>
<summary> :paperclip: Examples:</summary>

Active learning can be used to train machine learning models for image classification by querying humans for labels of unlabeled images, resulting in improved accuracy.

Active learning can train a model to classify text by querying a human for labels of unlabeled text and retraining the model on the updated dataset until the desired accuracy is achieved.
For instance, a model can be trained to classify emails as spam or not spam by learning from labeled and queried text.

Active learning can be used to train a model for medical diagnosis by querying a human for diagnoses of unlabeled data and retraining the model until desired accuracy is achieved.

Active learning in machine learning can improve accuracy, reduce labeling cost, increase efficiency, and improve interpretability. However, it can also be expensive, challenging with limited labeled data, and difficult to use with complex models or to improve interpretability.

</details>



12. [Transfer Learning](https://en.wikipedia.org/wiki/Transfer_learning). This type of learning focuses on storing knowledge gained while solving one problem and applying it to a different but related problem. 
<p><img src="https://miro.medium.com/proxy/1*1CxVzTNILTHgDs5yJO4W9A.png" height=300><br> 

[Image credit: Purnasai Gudikandula - Medium](https://purnasaigudikandula.medium.com/deep-view-on-transfer-learning-with-iamge-classification-pytorch-5cf963939575)

<details>
<summary> :paperclip: Examples:</summary>

Transfer learning can be used in machine learning for image classification, text classification or speech recognition, by training a pre-trained model on a large dataset of images and fine-tuning it on a smaller dataset specific to the task at hand.

Transfer learning can be used to train a model for  by fine-tuning a pre-trained model on a smaller dataset specific to the task at hand.

Transfer learning in machine learning can improve accuracy, reduce training time, and increase model flexibility, but it also poses challenges such as data compatibility, model complexity, and interpretability. 

</details>

13. [Ensemble Learning](https://en.wikipedia.org/wiki/Ensemble_learning). This method uses multiple learning algorithms to obtain better [predictive performance](https://en.wikipedia.org/wiki/Predictive_inference) than could be obtained from any of the constituent learning algorithms alone.
<p><img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Ensemble_Aggregation.png" width=800><br> 

[Image credit: Wikipedia](https://en.wikipedia.org/wiki/Ensemble_learning)

<details>
<summary> :paperclip: Examples:</summary>

Ensemble learning in machine learning includes methods like bagging, which creates multiple models from bootstrapped samples of training data and combines their predictions to create a final prediction.

Boosting is an ensemble learning method that creates multiple models in sequence by training on residuals of the previous model, and the predictions of the individual models are combined to create a final prediction.

Voting is an ensemble learning method that combines the predictions of multiple models to create a final prediction, with weights based on accuracy. 

Ensemble learning can improve accuracy, reduce overfitting, and increase robustness of machine learning models, but challenges include model selection and computational complexity.

</details>

***

## Classical Machine Learning

<p><img src="https://github.com/clizarraga-UAD7/MLWorkshops/blob/main/images/ML-map.jpeg?raw=true" width=600>

Classical Machine Learning Methods can be classified into 3 major paradigms:

* [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning). 
* [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning)
* [Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning)

## Supervised Learning

In [supervised learning](https://scikit-learn.org/stable/supervised_learning.html#supervised-learning), the algorithms construct a function from input-output examples, and then it will predict the outcome given an unlabeled input.

Example problems are [classification](https://en.wikipedia.org/wiki/Statistical_classification) and [regression analysis](https://en.wikipedia.org/wiki/Regression_analysis).

The most widely used learning algorithms are:

* [Support-vector machines](https://en.wikipedia.org/wiki/Support-vector_machine) ([Visual example](https://cs.stanford.edu/people/karpathy/svmjs/demo/))
* [Linear regression](https://en.wikipedia.org/wiki/Linear_regression) ([Visual example](https://setosa.io/ev/ordinary-least-squares-regression/))
* [Logistic regression](https://en.wikipedia.org/wiki/Logistic_regression)
* [Naive Bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
* [Linear discriminant analysis](https://en.wikipedia.org/wiki/Linear_discriminant_analysis)
* [Decision trees](https://en.wikipedia.org/wiki/Decision_tree_learning) ([Visual example](http://www.r2d3.us/visual-intro-to-machine-learning-part-1/))
* [Random Forest](https://en.wikipedia.org/wiki/Random_forest) ([Visual example](https://cs.stanford.edu/~karpathy/svmjs/demo/demoforest.html))
* [K-nearest neighbor algorithm](https://en.wikipedia.org/wiki/K-nearest_neighbor_algorithm)
* [Neural networks](https://en.wikipedia.org/wiki/Artificial_neural_network) ([Multilayer perceptron](https://en.wikipedia.org/wiki/Multilayer_perceptron)) ([Visual example](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/))
* [Similarity learning](https://en.wikipedia.org/wiki/Similarity_learning)

## Unsupervised Learning

In [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning), the algorithms learn to detect regularity or patterns from untagged data.

Some of the most common algorithms used in unsupervised learning include: 
1. Clustering, 
2. Anomaly detection,
3. Approaches for learning latent variable models. 

Each approach uses several methods as follows:

* [Clustering](https://en.wikipedia.org/wiki/Data_clustering) methods include: 
[hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering),
[k-means](https://en.wikipedia.org/wiki/K-means),
[mixture models](https://en.wikipedia.org/wiki/Mixture_models), 
[DBSCAN](https://en.wikipedia.org/wiki/DBSCAN), and 
[OPTICS algorithm](https://en.wikipedia.org/wiki/OPTICS_algorithm)

* [Anomaly detection](https://en.wikipedia.org/wiki/Anomaly_detection) methods include: 
[Local Outlier Factor](https://en.wikipedia.org/wiki/Local_Outlier_Factor), and 
[Isolation Forest](https://en.wikipedia.org/wiki/Isolation_Forest)

* Approaches for learning [latent variable models](https://en.wikipedia.org/wiki/Latent_variable_model) such as 
[Expectation–maximization algorithm](https://en.wikipedia.org/wiki/Expectation%E2%80%93maximization_algorithm) (EM),  [Method of moments](https://en.wikipedia.org/wiki/Method_of_moments_(statistics)), and  [Blind signal separation](https://en.wikipedia.org/wiki/Blind_signal_separation) techniques ([Principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis), [Independent component analysis](https://en.wikipedia.org/wiki/Independent_component_analysis), [Non-negative matrix factorization](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization), [Singular value decomposition](https://en.wikipedia.org/wiki/Singular_value_decomposition)) ([Visual example of PCA](https://setosa.io/ev/principal-component-analysis/))

### Weak Supervised Learning
   
- [Weak Supervised Learning](https://en.wikipedia.org/wiki/Weak_supervision). This process lands between supervised and unsupervised learning methods. It occurs when there is only a noisy, limited, or imprecise set of data used in supervised training for labeling large amounts of training data.

## Reinforcement Learning

Reinforcement learning (RL) is an area of [machine learning](https://en.wikipedia.org/wiki/Machine_learning) concerned with how [intelligent agents](https://en.wikipedia.org/wiki/Intelligent_agent) ought to take [actions](https://en.wikipedia.org/wiki/Action_selection) in an environment in order to maximize the notion of [cumulative reward](https://en.wikipedia.org/wiki/Reward-based_selection).

Examples of reinforcement learning algorithms:
* [Monte Carlo](https://en.wikipedia.org/wiki/Monte_Carlo_method)
* [Q-learning](https://en.wikipedia.org/wiki/Q-learning)
* [SARSA](https://en.wikipedia.org/wiki/State%E2%80%93action%E2%80%93reward%E2%80%93state%E2%80%93action)
* [Deep Q-learning](https://en.wikipedia.org/wiki/Q-learning#Deep_Q-learning)
* [Deep reinforcement learning](https://en.wikipedia.org/wiki/Deep_reinforcement_learning)

***

### General references

* [Awesome Machine Learning Visualizations](https://medium.com/analytics-vidhya/awesome-machine-learning-visualizations-5208f1617ec5) ([Github](https://github.com/mdnoorit/letslearnai/blob/master/awesome_machine_learning_visualizations.md)). Mohamed Kedir Noordeen.

***

### Using the Scikit-Learn to build ML models.


<p><img src="https://camo.githubusercontent.com/e6b52020035786abc6a3a7f9811df7f46d1eb85ce153513c4e6d4df110d6f398/68747470733a2f2f7363696b69742d6c6561726e2e6f72672f312e342f5f7374617469632f6d6c5f6d61702e706e67">

[Image credit: Scikit-learn](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html)


Scikit-learn is a machine-learning library for Python. It features various [classification](https://en.wikipedia.org/wiki/Statistical_classification), [regression analysis](https://en.wikipedia.org/wiki/Regression_analysis), [cluster analysis](https://en.wikipedia.org/wiki/Cluster_analysis), and efficient tools for [data mining](https://en.wikipedia.org/wiki/Data_mining) and [data analysis](https://en.wikipedia.org/wiki/Data_analysis). It’s built on [NumPy](https://en.wikipedia.org/wiki/NumPy), [SciPy](https://en.wikipedia.org/wiki/SciPy), and [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib).

#### Steps in building an ML Model

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/MLProcess.png?raw=true">

1. **Loading the data**

Load the as a standard Pandas dataframe.

```
import pandas as pd
df = pd.read_csv(filename)
```
2. **Split data: Train & Test** 

Split the dataset into training and test sets for both the X and y variables.

_Function:_ [sklearn.model_selection.train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
```
from sklearn.model_selection import train_test_split
X_train,X_test,y_train,y_test = train_test_split(X, y, test_size=0.2, random_state = 0)
```

3. **Preprocessing the data**

Getting the data ready before the model is fitted.

* [Standarization](https://en.wikipedia.org/wiki/Standard_score)

Standardize the features by removing the mean and scaling to unit variance.

_Function:_ [sklearn.preprocessing.StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)

```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train)
standarized_X = scaler.transform(X_train)
standarized_X_test = scaler.transform(X_test)
```
* [Normalization](https://en.wikipedia.org/wiki/Normalization_(statistics))

Each sample with at least one non-zero component is rescaled independently of other samples so that its norm equals one.

_Function:_ [sklearn.preprocessing.Normalizer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.Normalizer.html)

```
from sklearn.preprocessing import Normalizer
scaler = Normalizer().fit(X_train)
normalized_X = scaler.transform(X_train)
normalized_X_test = scaler.transform(X_test)
```
* [Binarization](https://en.wikipedia.org/wiki/Binary_number)

Binarize data (set feature values to 0 or 1) according to a threshold.

_Function:_ [sklearn.preprocessing.Binarizer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.Binarizer.html)

```
from sklearn.preprocessing import Binarizer
binarizer = Binarizer(threshold = 0.0).fit(X)
binary_X = binarizer.transform(X_test)
```
* [Encoding Categorical Features](https://en.wikipedia.org/wiki/Character_encoding)

Encode’s target labels with values between 0 and n_classes-1.

_Function:_ [sklearn.preprocessing.LabelEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html)

````
from sklearn import preprocessing
le = preprocessing.LabelEncoder()
le.fit_transform(X_train)
````

* [Imputing Missing Values](https://en.wikipedia.org/wiki/Imputation_(statistics))

Imputation transformer for completing missing values.

_Function:_ [sklearn.impute.SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html)

````
from sklearn.impute import SimpleImputer
imp = SimpleImputer(missing_values = 0, strategy = 'mean')
imp.fit_transform(X_train)
````

* [Generating Polynomial Features](https://en.wikipedia.org/wiki/Polynomial)

Generate a new feature matrix consisting of all polynomial combinations of the features with degrees less than or equal to the specified degree.

_Function:_ [sklearn.preprocessing.PolynomialFeatures](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html)

````
from sklearn.preprocessing import PolynomialFeatures
poly = PolynomialFeatures(5)
poly.fit_transform(X)
````

4. **Create the model**

Creation of various supervised and unsupervised learning models.

##### Supervised Learning

* [Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)

````
from sklearn.linear_model import LinearRegression
lr  = LinearRegression(normalize = True)
````

* [Linear Support Vector Machines Classifier (SVC)](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html)

````
from sklearn.svm import SVC
svc = SVC(kernel = 'linear')
````
* [Gaussian Naive Bayes](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html)

````
from sklearn.naive_bayes import GaussianNB
gnb = GaussianNB()
````

* [k Nearest Neighbors Classifier (k-NN)](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)

`````
from sklearn import neighbors
knn = neighbors.KNeighborsClassifier(n_neighbors = 5)
`````
##### Unsupervised Learning

* [Dimension Reduction: Principal Component Analysis (PCA)](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)

````
from sklearn.decomposition import PCA
pca = PCA(n_components = 0.95)

````

* [Cluster: K Means](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)

````
from sklearn.cluster import KMeans
k_means = KMeans(n_clusters = 3, random_state = 0)
````

5. **Fit the model**

Fitting supervised and unsupervised learning models onto data.

* Supervised Learning

[Fit the model](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html?highlight=fit#sklearn.linear_model.LinearRegression.fit) to the data

```
lr.fit(X, y)
knn.fit(X_train,y_train)
svc.fit(X_train,y_train)
```


* Unsupervised Learning

Fit the model to the data

```
 k_means.fit(X_train)
```

[Fit the data, then transform it](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html?highlight=fit_transform#sklearn.decomposition.PCA.fit_transform)

```
pca_model = pca.fit_transform(X_train)
````



6. **Making predictions**

Predicting test sets using trained models.

* [Predict labels](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html?highlight=predict#sklearn.linear_model.LinearRegression.predict)

````
#Supervised Estimators
y_pred = lr.predict(X_test)

#Unsupervised Estimators
y_pred = k_means.predict(X_test)
`````

* [Estimate probability of a label](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html?highlight=predict_proba#sklearn.neighbors.KNeighborsClassifier.predict_proba)

```
y_pred = knn.predict_proba(X_test)
```

7. **Evaluating model performance**

Various regression and classification metrics that determine how well a model performed on a test set.

###### Classification Metrics

* [Accuracy Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html)

```
knn.score(X_test,y_test)

from sklearn.metrics import accuracy_score
accuracy_score(y_test,y_pred)
````

* [Classification Report](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html)

````
from sklearn.metrics import classification_report
print(classification_report(y_test,y_pred))
`````

* [Confusion Matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)

```
from sklearn .metrics import confusion_matrix
print(confusion_matrix(y_test,y_pred))
````

###### Regression Metrics

* [Mean Absolute Error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_error.html)

```
from sklearn.metrics import mean_absolute_error
mean_absolute_error(y_test,y_pred)
````

* [Mean Squared Error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_squared_error.html)

```
from sklearn.metrics import mean_squared_error
mean_squared_error(y_test,y_pred)
````

* [R² Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html)

```
from sklearn.metrics import r2_score
r2_score(y_test, y_pred)
````

###### Clustering Metrics

* [Adjusted Rand Index](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html)

```
from sklearn.metrics import adjusted_rand_score
adjusted_rand_score(y_test,y_pred)
````

* [Homogeneity Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.homogeneity_score.html)

```
from sklearn.metrics import homogeneity_score
homogeneity_score(y_test,y_pred)
````

* [V-measure Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.v_measure_score.html)

```
from sklearn.metrics import v_measure_score
v_measure_score(y_test,y_pred)
````

###### Cross-Validation Score

Evaluate a [score by cross-validation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_val_score.html)

```
from sklearn.model_selection import cross_val_score
print(cross_val_score(knn, X_train, y_train, cv=4))
````


8. **Model tuning** 

Finding correct parameter values that will maximize a model’s prediction accuracy.

###### Grid Search

A [Grid Search](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) is an exhaustive search over specified parameter values for an estimator. The example below attempts to find the right amount of clusters to specify for `knn` to maximize the model’s accuracy.

```
from sklearn.model_selection import GridSearchCV

params = {'n_neighbors': np.arange(1,3), 'metric':['euclidean','cityblock']}

grid = GridSearchCV(estimator = knn, param_grid = params)
grid.fit(X_train, y_train)
print(grid.best_score_)
print(grid.best_estimator_.n_neighbors)
````

###### Randomized Parameter Optimization

[Randomized search](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html) on hyperparameters. In contrast to Grid Search, not all parameter values are tried out, but rather a fixed number of parameter settings is sampled from the specified distributions. The number of parameter settings that are tried is given by `n_iter`.

```
from sklearn.model_selection import RandomizedSearchCV
params = {'n_neighbors':range(1,5), 'weights':['uniform','distance']}
rsearch = RandomizedSearchCV(estimator = knn, param_distributions = params, cv = 4, n_iter = 8, random_state = 5)
rseach.fit(X_train, y_train)
print(rsearch.best_score_)
````


***

### Jupyter Notebook Examples

1. [Overview of ML Algorithms](https://github.com/clizarraga-UAD7/Notebooks/blob/main/OverviewMLAlgorithms.ipynb)

2. [Introduction to Unsupervised Learning](https://github.com/clizarraga-UAD7/Notebooks/blob/main/Intro_UnsupervisedLearning.ipynb)

***

## References

- [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning). Wikipedia.
- [Machine Learning Tutorial](https://techvidvan.com/tutorials/machine-learning-tutorial/). TechVidvan.
- [ML Papers Explained](https://github.com/dair-ai/ML-Papers-Explained). DAIR.AI (Democratizing Artificial Intelligence Research, Education, and Technologies).
- [Scikit-Learn Library](https://scikit-learn.org/stable/). 
- [What is Scikit-Learn](https://databasecamp.de/en/python-coding/scikit-learns). DatabaseCamp.de.
- [Introduction to Machine Learning](https://github.com/clizarraga-UAD7/Workshops/wiki/Introduction-to-Machine-Learning). 

***

Created: 11/14/2022<br>
Last update: 05/23/2023

Carlos Lizárraga

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
