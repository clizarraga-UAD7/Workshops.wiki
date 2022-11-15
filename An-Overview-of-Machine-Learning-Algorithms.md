## What is Machine Learning?

<p><img src="https://i0.wp.com/vinodsblog.com/wp-content/uploads/2018/11/ML-1.png" height=400><br> 

[Image credit: AI Lab Page](https://vinodsblog.com/2018/11/28/machine-learningml-introduction-to-basics/)

***

#### Learning Problems

1. [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning). Supervised model algorithms learn relationships using a dataset that already contains the label that the model should predict. However, they can only recognize and learn structures that are contained in the training data (Ex. classification of images. Using images that are already assigned to a class, they learn to recognize relationships that they can then apply to new images).

<p><img src="https://miro.medium.com/max/1400/1*589X2eXJJkatGRG-z-s_oA.png" height=300><br>

[Image credit: Jorge Leonel - Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)

<p><img src="https://miro.medium.com/max/1400/1*SS51laVNAHEXIcJDyHk3iw.png" height=300><br>

[Image credit: Jorge Leonel - Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)

2. [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning). Unsupervised model algorithms learn from a dataset, but one that does not yet have these labels. They try to recognize their own rules and structures in order to be able to classify the data into groups that have the same properties as far as possible. (Ex. when you want to divide customers into groups based on common characteristics. For example, order frequency or order amount can be used for this purpose. However, it is up to the model itself to decide which characteristics it uses).

<p><img src="https://miro.medium.com/max/977/1*5f8VujKLQKhQZRafA2t9hw.png" height=300><br>

[Image credit: Prerna Aditi - Medium](https://aditi22prerna.medium.com/unsupervised-learning-a24caf362e79)

3.[Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning). The main difference is that the model does not need much data to train. It learns structures by being rewarded for desired behaviors and punished for bad ones.

<p><img src="https://techvidvan.com/tutorials/wp-content/uploads/sites/2/2020/08/Reinforcement-Learning-in-ML-TV.jpg" height= 300><br>

[Image credit: TechVidvan](https://techvidvan.com/tutorials/reinforcement-learning/) 

#### Hybrid Learning Problems

4. [Semi-Supervised Learning](https://en.wikipedia.org/wiki/Weak_supervision#Semi-supervised_learning). It is a mixture of [supervised](https://en.wikipedia.org/wiki/Supervised_learning) learning and [unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning) learning. The model has a relatively small data set with labels available and a much larger data set with unlabeled data. The goal is to learn relationships from the small amount of labeled information and test those relationships in the unlabeled data set to learn from them.

5. [Self-Supervised Learning](https://en.wikipedia.org/wiki/Self-supervised_learning). It learns from unlabeled sample [data](https://en.wikipedia.org/wiki/Data). It can be regarded as an intermediate form between [supervised](https://en.wikipedia.org/wiki/Supervised_learning) and [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning). It is based on an [artificial neural network](https://en.wikipedia.org/wiki/Artificial_neural_network) or other model such as a [decision list](https://en.wikipedia.org/wiki/Decision_list). The model learns in two steps. First, the task is solved based on pseudo-labels which help to initialize the model parameters. Second, the actual task is performed with supervised or unsupervised learning. Self-supervised learning has produced promising results in recent years and has found practical application in [audio processing](https://en.wikipedia.org/wiki/Audio_signal_processing) and is being used by [Facebook](https://en.wikipedia.org/wiki/Facebook) and others for [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition).

6. [Multi-Instance Learning](https://en.wikipedia.org/wiki/Multiple_instance_learning). It is a type of [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning). Instead of receiving a set of instances which are individually labeled, the learner receives a set of labeled bags, each containing many instances. In the simple case of multiple-instance [binary classification](https://en.wikipedia.org/wiki/Binary_classification), a bag may be labeled negative if all the instances in it are negative. On the other hand, a bag is labeled positive if there is at least one instance in it which is positive. From a collection of labeled bags, the learner tries to either (i) induce a concept that will label individual instances correctly or (ii) learn how to label bags without inducing the concept.

#### [Statistical Inference](https://en.wikipedia.org/wiki/Statistical_inference). 

Statistical inference is the process of using [data analysis](https://en.wikipedia.org/wiki/Data_analysis) to infer properties of an underlying [distribution of probability](https://en.wikipedia.org/wiki/Probability_distribution).
<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Normality_Histogram.png/800px-Normality_Histogram.png" height=300><br>

[Image credit: Wikipedia](https://en.wikipedia.org/wiki/Statistical_inference)

7. [Concept Learning](https://en.wikipedia.org/wiki/Concept_learning). Concept learning is a strategy which requires a learner to compare and contrast groups or categories that contain concept-relevant features with groups or categories that do not contain concept-relevant features. 
<p><img src="https://blogs.kcl.ac.uk/aflkings/files/2018/08/what-is-a-concept-map-768x650.gif" height=300><br> 

[Image credit: King's Academy](https://blogs.kcl.ac.uk/aflkings/students-directing-their-own-learning/concept-mapping/)

8. [Deductive Reasoning](https://en.wikipedia.org/wiki/Deductive_reasoning). It is the mental process of drawing deductive [inferences](https://en.wikipedia.org/wiki/Inference). An inference is deductively [valid](https://en.wikipedia.org/wiki/Validity_(logic)) if its conclusion follows logically from its [premises](https://en.wikipedia.org/wiki/Premise), i.e. if it is impossible for the premises to be true and the conclusion to be false.
<p><img src="https://oercommons.s3.amazonaws.com/media/courseware/openstax/m49013/CNX_Psych_02_01_Reasoning.jpg" height=300><br> 

[Image credit: OER Commons](https://www.oercommons.org/courseware/module/15299/student/?task=3)

9. [Transductive Learning](https://en.wikipedia.org/wiki/Transduction_(machine_learning)). In logic, statistical inference, and supervised learning, transduction or transductive inference is reasoning from observed, specific (training) cases to specific (test) cases. In contrast, induction is reasoning from observed training cases to general rules, which are then applied to the test cases.
<p><img src="https://machinelearningmastery.com/wp-content/uploads/2017/08/Relationship-between-Induction-Deduction-and-Transduction.png" height=300><br> 

[Image credit: Jason Brownlee - Machine Learning Mastery](https://machinelearningmastery.com/transduction-in-machine-learning/)

#### Learning Techniques

10. [Multi-Task Learning](https://en.wikipedia.org/wiki/Multi-task_learning).  Multiple learning tasks are solved at the same time, while exploiting commonalities and differences across tasks.
<p><img src="https://miro.medium.com/max/1130/1*iMoxNEoJQgYTj1eyZWYypw.webp" height=300><br> 

[Image credit: Sebastian Ruder](https://ruder.io/multi-task/)

11. [Active Learning](https://en.wikipedia.org/wiki/Active_learning_(machine_learning)). It is the case when a learning algorithm can interactively query a user (or some other information source) to label new data points with the desired outputs.
<p><img src="https://miro.medium.com/proxy/0*POknmzUrVHynYIZY.png" height=300><br> 

[Image credit: Chris Zhu - Towards Data Science](https://chriszhu12.medium.com/light-bulb-machine-learning-made-easy-43e64f5124bd)

12. [Transfer Learning](https://en.wikipedia.org/wiki/Transfer_learning). This type of learning focuses on storing knowledge gained while solving one problem and applying it to a different but related problem. 
<p><img src="https://miro.medium.com/proxy/1*1CxVzTNILTHgDs5yJO4W9A.png" height=300><br> 

[Image credit: Purnasai Gudikandula - Medium](https://purnasaigudikandula.medium.com/deep-view-on-transfer-learning-with-iamge-classification-pytorch-5cf963939575)

13. [Ensemble Learning](https://en.wikipedia.org/wiki/Ensemble_learning). This method uses multiple learning algorithms to obtain better [predictive performance](https://en.wikipedia.org/wiki/Predictive_inference) than could be obtained from any of the constituent learning algorithms alone.
<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4a/Ensemble_Aggregation.png/800px-Ensemble_Aggregation.png" height=300><br> 

[Image credit: Wikipedia](https://en.wikipedia.org/wiki/Ensemble_learning)

***

## Classical Machine Learning

Classical Machine Learning Methods can be classified into 3 major classes:

- [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning). In [supervised learning](https://scikit-learn.org/stable/supervised_learning.html#supervised-learning), the algorithms construct a function from input-output examples, and then it will predict the outcome given an unlabeled input.

- [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning). In [unsupervised learning](https://scikit-learn.org/stable/unsupervised_learning.html), the algorithms learn to detect regularity or patterns from untagged data.
    
- [Weak Supervised Learning](https://en.wikipedia.org/wiki/Weak_supervision). This process lands between supervised and unsupervised learning methods. It occurs when there is only a noisy, limited or imprecise set of data used in a supervised training for labeling large amounts of training data.

***

### Jupyter Notebook Examples

[Download the Jupyter Notebook from Github](https://github.com/clizarraga-UAD7/Notebooks/blob/main/OverviewMLAlgorithms.ipynb)

***

## References

- [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning). Wikipedia.
- [Machine Learning Tutorial](https://techvidvan.com/tutorials/machine-learning-tutorial/). TechVidvan.
- [Scikit-Learn Library](https://scikit-learn.org/stable/). 
- [What is Scikit-Learn](https://databasecamp.de/en/python-coding/scikit-learns). DatabaseCamp.de.
- [Introduction to Machine Learning](https://github.com/clizarraga-UAD7/Workshops/wiki/Introduction-to-Machine-Learning). 

***

Created: 11-14-2022<br>
Last update: 11-15-2022

Carlos Lizárraga

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
