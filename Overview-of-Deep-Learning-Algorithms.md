## What is Deep Learning?

<p><img src="https://miro.medium.com/max/1400/1*Jw65b47kTwPdC-9qhe5qfQ.jpeg" width=480> 

[Image Credit: TowardsAI.net](https://pub.towardsai.net/what-is-deep-learning-34767bb10366)

***

From Wikipedia: 

> Deep learning is part of a broader family of [machine learning](https://en.wikipedia.org/wiki/Machine_learning) methods based on [artificial neural networks](https://en.wikipedia.org/wiki/Artificial_neural_network) with [representation learning](https://en.wikipedia.org/wiki/Representation_learning). Learning can be [supervised](https://en.wikipedia.org/wiki/Supervised_learning), [semi-supervised](https://en.wikipedia.org/wiki/Semi-supervised_learning) or [unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning).

> Deep-learning architectures such as [deep neural networks](https://en.wikipedia.org/wiki/Deep_learning#Deep_neural_networks), [deep belief networks](https://en.wikipedia.org/wiki/Deep_belief_network), [deep reinforcement learning](https://en.wikipedia.org/wiki/Deep_reinforcement_learning), [recurrent neural networks](https://en.wikipedia.org/wiki/Recurrent_neural_networks), [convolutional neural networks](https://en.wikipedia.org/wiki/Convolutional_neural_networks) and [Transformers](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) have been applied to fields including [computer vision](https://en.wikipedia.org/wiki/Computer_vision), [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition), [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing), [machine translation](https://en.wikipedia.org/wiki/Machine_translation), [bioinformatics](https://en.wikipedia.org/wiki/Bioinformatics), [drug design](https://en.wikipedia.org/wiki/Drug_design), [medical image analysis](https://en.wikipedia.org/wiki/Medical_image_analysis), [climate science](https://en.wikipedia.org/wiki/Climatology), and [board game](https://en.wikipedia.org/wiki/Board_game) programs, where they have produced results comparable to and in some cases surpassing human expert performance.

<p><img src="https://greydanus.github.io/assets/what-is/bio_vs_dl.png" width=640>

[Image credit: Sam Greydanus.](https://greydanus.github.io/2016/08/05/what-is/)

### What is the difference between Machine Learning and Deep Learning?

<p><img src="https://miro.medium.com/max/1400/1*WwcRvBluU8YXligP8Rhzvg.png" width=640>

[Image Credit: TowardsAI.net](https://pub.towardsai.net/what-is-deep-learning-34767bb10366)

The process of training a model in Deep Learning is directly inputting the data into the model. The model will learn and perform the classification. 


### Single Layer Neural Network

<p><img src="https://github.com/rasbt/python-machine-learning-book/blob/master/code/ch12/images/12_01.png" width=640> 

[Image credit: Sebastian Raschka](https://github.com/rasbt/python-machine-learning-book-3rd-edition/blob/master/ch12/ch12.ipynb)

At a basic level, a neural network is comprised of four main components: inputs, weights, a bias (or threshold or intercept), and an output. Similar to [linear regression](https://en.wikipedia.org/wiki/Linear_regression), the algebraic formula would look something like this:

$$
 \hat{y} = \sum_{i=1}^{m}  w_{i} x_{i} + bias = w_{0} + w_{1} x_{1} + w_{2} x_{2} + \ldots + w_{m} x_{m}  
$$

The above equation for the prediction value $\hat{y}$ can be expressed as a dot product of a weight vector $\vec{w} \in R^{d}$ and a feature vector $\vec{x} \in R^{d}$ plus some bias or intercept $b$. Both $\vec{w}$ and $\vec{x}$ are elements of a real $d$-dimensional space.

$$
\hat{y} = \vec{w}^{T} \vec{x} + b
$$

***

**Example:** Whether or not you should order a pizza for dinner. This will be our predicted outcome, or $\hat{y}$. 

Let’s assume that there are three main factors that will influence your decision:

* If you will save time by ordering out (Yes: 1; No: 0)
* If you will lose weight by ordering a pizza (Yes: 1; No: 0)
* If you will save money (Yes: 1; No: 0)

Then, let’s assume the following, giving us the following inputs:

* $x_1 = 1$, since you’re not making dinner
* $x_2 = 0$, since we’re getting ALL the toppings
* $x_3 = 1$, since we’re only getting 2 slices

For simplicity purposes, our inputs will have a binary value of 0 or 1. This technically defines it as a perceptron as neural networks primarily leverage sigmoid neurons.

Next need to assign some weights to determine importance. Larger weights make a single input’s contribution to the output more significant compared to other inputs.

* $w_1 = 5$, since you value time
* $w_2 = 3$, since you value staying in shape
* $w_3 = 2$, since you've got money in the bank

Finally, we’ll also assume a threshold value of 5, which would translate to a bias value of –5.

Using the following activation function, we can now calculate the output (i.e., our decision to order pizza):

$$ 
{\rm output}: \ \ \ f(x) =  1 \ \  if \ \ \hat{y} \ge 0 \ \ \  else \ \ \ f(x) = 0  \\
$$

In summary:

  $\hat{y}$ (our predicted outcome) = Decide to order pizza or not

$$
\begin{eqnarray}
 \hat{y} & = & (5 * 1) + (3 * 0) + (2 * 1) - 5 \\
         & = & 5 + 0 + 2 – 5 \\
         & = & 2 \\
\end{eqnarray}
$$

Since $\hat{y}$ is 2, the output from the activation function will be 1, meaning that we will order pizza.

***
 
#### Loss function

Loss functions quantify the distance between the real and predicted values of the target. The loss will usually be a non-negative number where smaller values are better and perfect predictions incur a loss of 0. For regression problems, the most common loss function is squared error.

<p><img src="https://d2l.ai/_images/fit-linreg.svg">

[Image Credit: d2l.ai](https://d2l.ai/chapter_linear-regression/linear-regression.html)

When we measure the loss as a sum of squares of the differences, we may end up with large quantities, especially when there are some outlier data. To measure the quality of a model on the entire dataset of $n$ examples, we simply average (or equivalently, sum) the losses on the training set:

$$
\begin{eqnarray}
L(\vec{w},b) & = & \frac{1}{n} \sum_{i=1}^{n} l^{(i)} (\vec{w},b) \\
             & = & \frac{1}{n} \sum_{i=}^{n} \frac{1}{2} ( \vec{w}^{T} \vec{x}^{(i)} + b - y^{(i)} )^{2} \\
\end{eqnarray}
$$

When training the model, we want to find the optimal parameters $(\vec{w}^{∗},b^{*})$ that minimize the total loss across all training examples.

#### Stochastic Gradient Descent

The key technique for optimizing nearly any deep learning model consists of iteratively reducing the error by updating the parameters in a direction that incrementally lowers the loss function. This algorithm is called stochastic gradient descent.

<p><img src="https://optimization.cbe.cornell.edu/images/thumb/6/69/Gradient_Descent_Visualization.png/800px-Gradient_Descent_Visualization.png" width=480>

<p><img src="https://optimization.cbe.cornell.edu/images/thumb/f/f8/Visualization_of_stochastic_gradient_descent.png/800px-Visualization_of_stochastic_gradient_descent.png" width=480>

[Image Credit: Cornell's University Computational Optimization Textbook](https://optimization.cbe.cornell.edu/index.php?title=Main_Page)

### Multi-layer Neural Network

<p><img src="https://github.com/rasbt/python-machine-learning-book-3rd-edition/blob/master/ch12/images/12_02.png" width=640>

[Image credit: Sebastian Raschka](https://github.com/rasbt/python-machine-learning-book-3rd-edition/blob/master/ch12/ch12.ipynb)

The simplest deep networks are called multilayer perceptrons, and they consist of multiple layers of neurons each fully connected to those in the layer below (from which they receive input) and those above (which they, in turn, influence).

Let's exemplify with a neural network with L=3 layers.

<p><img src="https://github.com/rasbt/python-machine-learning-book-3rd-edition/blob/master/ch12/images/12_03.png" width=640>

[Image credit: Sebastian Raschka](https://github.com/rasbt/python-machine-learning-book-3rd-edition/blob/master/ch12/ch12.ipynb)

### From Linear to Nonlinear Equations

The above model with m=3 input variables (3 variables with $n$ observations each), 1 hidden layer with d=4 hidden units, and t=3 output units.
 
If $\vec{X} \in R^{n \times m}$ represents the input variable, with a weight vector $\vec{W}^{(1)} \in R^{m \times d}$ and bias $b^{(1)} \in R^{1 \times d}$, then this 3 layers neural network model can be described by the set of equations

$$
\begin{eqnarray}
\vec{H} & = & \vec{X} \vec{W}^{(1)} + b^{(1)} \\
\vec{O} & = & \vec{H} \vec{W}^{(2)} + b^{(2)} \\
\end{eqnarray}
$$

where $\vec{H} \in R^{n \times d}$ are the values of the variables in the hidden layer, with a corresponding weight vector  $\vec{W}^{(2)}\in R^{d \times t}$ and 
bias $b^{(2)} \in R^{1 \times t}$. 

The prediction of the model is given by the output vector $\vec{O} \in R^{n \times t}$.

### Activation Functions

In order to realize the potential of multilayer architectures, we need one more key ingredient: a nonlinear activation function $σ$ to be applied to each hidden unit following the affine transformation. For instance, a popular choice is the ReLU (Rectified Linear Unit) activation function $σ(x) = max(0,x)$ operating on its arguments element-wise. The outputs of activation functions $σ(⋅)$  are called activations. In general, with activation functions in place, it is no longer possible to collapse our multilayer neural network into a linear model:

$$
\begin{eqnarray}
\vec{H} & = & \sigma (\vec{X} \vec{W}^{(1)} + b^{(1)}) \\
\vec{O} & = & \vec{H} \vec{W}^{(2)} + b^{(2)} \\
\end{eqnarray}
$$

To build more general multilayer neural networks, we can continue stacking such hidden layers, e.g.,  $\vec{H}^{(1)} = \sigma_1 (\vec{X} \vec{W}^{(1)} + b^{(1)})$ and 
$\vec{H}^{(2)} = \sigma_2 (\vec{H}^{(1)} \vec{W}^{(2)} + b^{(2)})$, one atop another, yielding ever more expressive models.

There is no definitive guide for which activation function works best on specific problems. It’s a trial and error process where one should try a different set of functions and see which one works best on the problem at hand.

There are several options for selecting activation functions:

* _Rectified Linear Unit_ (ReLU): 

$$
ReLU(x) = \max(0,x)
$$

<p><img src="https://d2l.ai/_images/output_mlp_76f463_15_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

* The _sigmoid function_ transforms its inputs, for which values lie in the domain R, to outputs that lie on the interval (0, 1):
 
$$
sigmoid = \frac{1}{1 + \exp(-x)}
$$

<p><img src="https://d2l.ai/_images/output_mlp_76f463_39_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

* Like the sigmoid function, the _tanh_ (hyperbolic tangent) function also squashes its inputs, transforming them into elements on the interval between -1 and 1:

$$
\tanh(x) = \frac{1 - \exp(-2x)}{1 + \exp(-2x)}
$$

<p><img src="https://d2l.ai/_images/output_mlp_76f463_63_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

### Forward & Backward propagation

The input $\vec{X}$ provides the initial information that then propagates to the hidden units at each layer and finally produces the output $\hat{y}$. 

The architecture of the network entails determining its depth, width, and activation functions used on each layer. _Depth_ is the number of hidden layers. _Width_ is the number of units (nodes) on each hidden layer since we don’t control either the input layer or output layer dimensions.

 Research has proven that deeper networks outperform networks with more hidden units. Therefore, it’s always better and won’t hurt to train a deeper network.

If we have a multi-layer neural network, we can picture forward propagation (passing the input signal through a network while multiplying it by the respective weights to compute an output) as follows:

<p><img src="https://sebastianraschka.com/images/faq/visual-backpropagation/forward-propagation.png" width=480>

And in backpropagation, we “simply” backpropagate the error (the “cost” that we compute by comparing the calculated output and the known, correct target output, which we then use to update the model parameters):

<p><img src="https://sebastianraschka.com/images/faq/visual-backpropagation/backpropagation.png" width=480>

[Images credit: Sebastian Raschka](https://sebastianraschka.com/faq/docs/visual-backpropagation.html)

## Neural Network Types

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2019/04/NeuralNetworkZoo20042019.png" width=640>

[Image credit: Fjodor Van Veen](https://www.asimovinstitute.org/neural-network-zoo/)


## Most commonly used Deep Learning Libraries

<p><img src="https://pic1.zhimg.com/v2-4894a8aaa7c56fd11c0cca6355943b33_b.jpg" width=640>

[Image credit: zhuanlan.Zhihu.com](https://zhuanlan.zhihu.com/p/108722416)

There is a [wide variety of deep learning libraries](https://en.wikipedia.org/wiki/Comparison_of_deep_learning_software), 
but currently, you will find that many applications use one of the following:

* [Tensorflow](https://en.wikipedia.org/wiki/TensorFlow) developed by [Google Brain](https://en.wikipedia.org/wiki/Google_Brain), 
* [Keras](https://keras.io), a user-friendly framework that works on top of Tensorflow 2.0.
* [Pytorch](https://en.wikipedia.org/wiki/PyTorch) developed originally by [Meta AI](https://en.wikipedia.org/wiki/Meta_AI) and now under the umbrella of the [Linux Foundation](https://en.wikipedia.org/wiki/Linux_Foundation), and 
* [Apache MXNet](https://en.wikipedia.org/wiki/Apache_MXNet).

### Tensorflow

The latest version is [Tensorflow 2.0](https://www.tensorflow.org). 

You can find all the Tensorflow documentation and learning resources [in this link](https://www.tensorflow.org/resources/learn-ml). 

More Tensorflow resources:

* [Models and datasets](https://www.tensorflow.org/resources/models-datasets)
* [Tools](https://www.tensorflow.org/resources/tools)
* [Libraries extensions](https://www.tensorflow.org/resources/libraries-extensions)
* [Responsible AI](https://www.tensorflow.org/responsible_ai)
* [Tensorflow Github Repo](https://github.com/tensorflow/tensorflow)

### Pytorch

The latest version is [Pytorch 1.13](https://pytorch.org). 

You can find the Pytorch Learning Resources [in this link](https://pytorch.org/tutorials/). 

More Pytorch resources:

* [Getting started](https://pytorch.org/get-started/locally/)
* [Documentation](https://pytorch.org/docs/stable/index.html)
* [Resources](https://pytorch.org/resources/)
* [Pytorch Github Repo](https://github.com/pytorch/pytorch)

### Apache MXNet

The latest version is [MXNet 1.9.1](https://mxnet.apache.org/versions/1.9.1/). 
 
More Apache MXNet resources:

* [Getting started](https://mxnet.apache.org/versions/1.9.1/get_started?)
* [Documentation and Tutorials](https://mxnet.apache.org/versions/1.9.1/api)
* [Apache MXNet Github Repo](https://github.com/apache/mxnet) 


***

## References

* [Deep Learning](https://en.wikipedia.org/wiki/Deep_learning#Neural_networks). Wikipedia. 
* [Deep Learning](https://www.ibm.com/cloud/learn/deep-learning). IBM Cloud Education.
* [A Visual and Interactive Guide to the Basics of Neural Networks](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/). Jay Alammar.
* [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/). Fjodor Van Veen, The Asimov Institute. 
* [Three Perspectives on Deep Learning](https://greydanus.github.io/2016/08/05/what-is/). Sam Greydanus. 
* [Dive into Deep Learning](https://d2l.ai/index.html). Aston Zhang, Zachary C. Lipton,  Mu Li,  and Alexander J. Smola.
* [Python Machine Learning, 3rd. Ed.](https://github.com/rasbt/python-machine-learning-book-3rd-edition), Sebastian Raschka,  and Vahid Mirjalili.
* [The Principles of Deep Learning Theory](https://arxiv.org/abs/2106.10165). Roberts, Daniel A. and Yaida, Sho and Hanin, Boris.

### Cheat Sheets

* [CS-229 Machine Learning](https://stanford.edu/~shervine/teaching/cs-229/). Shervine Amidi, Stanford University; Afshine Amidi, MIT.
* [CS-230 Deep Learning](https://stanford.edu/~shervine/teaching/cs-230/). Shervine Amidi, Stanford University; Afshine Amidi, MIT.

***

Created: 11/25/2022 

Updated: 11/29/2022

Carlos Lizárraga


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

The University of Arizona. Data Science Institute, 2022.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
