## Data Science as a Discipline

<p><img src="https://datascience.usc.edu/wp-content/uploads/2021/09/DS-AI-CS-Graphic-UPDATED-Aug2021.jpg" width=900>

(Image credit: CC [Viterbi School of Engineering, University of Souther California](https://datascience.usc.edu/about/))


## What is Deep Learning?

<p><img src="https://miro.medium.com/max/1400/1*Jw65b47kTwPdC-9qhe5qfQ.jpeg" width=480> 

[Image Credit: TowardsAI.net](https://pub.towardsai.net/what-is-deep-learning-34767bb10366)

***

From Wikipedia: 

> Deep learning is part of a broader family of [machine learning](https://en.wikipedia.org/wiki/Machine_learning) methods based on [artificial neural networks](https://en.wikipedia.org/wiki/Artificial_neural_network) with [representation learning](https://en.wikipedia.org/wiki/Representation_learning). Learning can be [supervised](https://en.wikipedia.org/wiki/Supervised_learning), [semi-supervised](https://en.wikipedia.org/wiki/Semi-supervised_learning) or [unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning).

> Deep-learning architectures such as [deep neural networks](https://en.wikipedia.org/wiki/Deep_learning#Deep_neural_networks), [deep belief networks](https://en.wikipedia.org/wiki/Deep_belief_network), [deep reinforcement learning](https://en.wikipedia.org/wiki/Deep_reinforcement_learning), [recurrent neural networks](https://en.wikipedia.org/wiki/Recurrent_neural_networks), [convolutional neural networks](https://en.wikipedia.org/wiki/Convolutional_neural_networks) and [Transformers](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) have been applied to fields including [computer vision](https://en.wikipedia.org/wiki/Computer_vision), [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition), [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing), [machine translation](https://en.wikipedia.org/wiki/Machine_translation), [bioinformatics](https://en.wikipedia.org/wiki/Bioinformatics), [drug design](https://en.wikipedia.org/wiki/Drug_design), [medical image analysis](https://en.wikipedia.org/wiki/Medical_image_analysis), [climate science](https://en.wikipedia.org/wiki/Climatology), and [board game](https://en.wikipedia.org/wiki/Board_game) programs, where they have produced results comparable to and in some cases surpassing human expert performance.

A [biological neuron](https://en.wikipedia.org/wiki/Neuron) is the basic unit of the nervous system, transmitting information via electrical and chemical signals. It receives and processes signals through its [dendrites](https://en.wikipedia.org/wiki/Dendrite) and cell body, then sends outputs through its [axon](https://en.wikipedia.org/wiki/Axon). This process facilitates critical interactions for thought, sensation, movement, and body function regulation.

An [artificial neuron](https://en.wikipedia.org/wiki/Artificial_neuron) is a mathematical model that behaves like a biological neuron. It takes one or more inputs, each weighted by importance, sums them, and processes the sum through a nonlinear [activation function](https://en.wikipedia.org/wiki/Activation_function). The output can then feed into other neurons. The weight adjustments based on network performance are the basis of learning in artificial neural networks.

When comparing biological neurons to artificial ones, the soma (cell body) is similar to the node, dendrites (signal receivers) correspond to the inputs, synapses (connections between neurons) are equivalent to weights or interconnections, and the axon (signal transmitter) parallels the output.

<p><img src="https://greydanus.github.io/assets/what-is/bio_vs_dl.png" width=640>

[Image credit: Sam Greydanus.](https://greydanus.github.io/2016/08/05/what-is/)

### What is the difference between Machine Learning and Deep Learning?

<p><img src="https://miro.medium.com/max/1400/1*WwcRvBluU8YXligP8Rhzvg.png" width=640>

[Image Credit: TowardsAI.net](https://pub.towardsai.net/what-is-deep-learning-34767bb10366)

The evolution of neural networks, a captivating journey through AI progression, introduced sophisticated models for complex problems. Here are the key milestones and their contributions:

- The [perceptron model](https://en.wikipedia.org/wiki/Perceptron)
- The multilayer perceptron (MLP)
- [Convolutional neural networks](https://en.wikipedia.org/wiki/Convolutional_neural_network) (CNNs)
- Sequential models
- [Transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture))
- [Large language models](https://en.wikipedia.org/wiki/Large_language_model) (LLMs)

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


<details><summary>Example</summary>
<p>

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

</p>
</details>

 :computer: [Try this visual interactive neural network](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/)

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

[Optimization algorithms](https://en.wikipedia.org/wiki/Mathematical_optimization#Solvers) train neural networks. These algorithms are also called optimizers. There are [various types of optimizers](https://neuralnetwork101.com/algorithms); each type has its characteristics. The performance-optimizing algorithms depend on the processing speed, memory requirement, and computational accuracy. The process of optimization can either be one-dimensional or multidimensional.

The key technique for optimizing nearly any deep learning model consists of iteratively reducing the error by updating the parameters in a direction that incrementally lowers the [loss function](https://en.wikipedia.org/wiki/Loss_function).
This algorithm is called [stochastic gradient descent](https://en.wikipedia.org/wiki/Stochastic_gradient_descent).

<p><img src="https://optimization.cbe.cornell.edu/images/thumb/6/69/Gradient_Descent_Visualization.png/800px-Gradient_Descent_Visualization.png" width=480>

<p><img src="https://optimization.cbe.cornell.edu/images/thumb/f/f8/Visualization_of_stochastic_gradient_descent.png/800px-Visualization_of_stochastic_gradient_descent.png" width=480>

[Image Credit: Cornell's University Computational Optimization Textbook](https://optimization.cbe.cornell.edu/index.php?title=Main_Page)

[Gradient descent](https://en.wikipedia.org/wiki/Gradient_descent) is typically the slowest training algorithm. The [Levenberg-Marquardt algorithm](https://en.wikipedia.org/wiki/Levenberg–Marquardt_algorithm) may be the fastest one, but it typically takes a lot of memory. The [quasi-Newton approach](https://en.wikipedia.org/wiki/Quasi-Newton_method) could be a reasonable compromise. The Levenberg-Marquardt algorithm might be the best choice if we have many neural networks to train. The quasi-Newton approach would fit well in the majority of the scenarios.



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

<details><summary>View function</summary>
<p>

<p><img src="https://d2l.ai/_images/output_mlp_76f463_15_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

</p>
</details>

* The _sigmoid function_ transforms its inputs, for which values lie in the domain R, to outputs that lie on the interval (0, 1):
 
$$
sigmoid = \frac{1}{1 + \exp(-x)}
$$

<details><summary>View function</summary>
<p>

<p><img src="https://d2l.ai/_images/output_mlp_76f463_39_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

</p>
</details>

* Like the sigmoid function, the _tanh_ (hyperbolic tangent) function also squashes its inputs, transforming them into elements on the interval between -1 and 1:

$$
\tanh(x) = \frac{1 - \exp(-2x)}{1 + \exp(-2x)}
$$

<details><summary>View function</summary>
<p>

<p><img src="https://d2l.ai/_images/output_mlp_76f463_63_0.svg" width=480>

[Image credit: d2l.ai](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)

</p>
</details>

### Forward & Backward propagation

The input $\vec{X}$ provides the initial information that then propagates to the hidden units at each layer and finally produces the output $\hat{y}$. 

The architecture of the network entails determining its depth, width, and activation functions used on each layer. _Depth_ is the number of hidden layers. _Width_ is the number of units (nodes) on each hidden layer since we don’t control either the input layer or output layer dimensions.

 Research has proven that deeper networks outperform networks with more hidden units. Therefore, it’s always better and won’t hurt to train a deeper network.

If we have a multi-layer neural network, we can picture forward propagation (passing the input signal through a network while multiplying it by the respective weights to compute an output) as follows:

<p><img src="https://sebastianraschka.com/images/faq/visual-backpropagation/forward-propagation.png" width=480>

And in [backpropagation](https://en.wikipedia.org/wiki/Backpropagation), we “simply” backpropagate the error (the “cost” that we compute by comparing the calculated output and the known, correct target output, which we then use to update the model parameters):

<p><img src="https://sebastianraschka.com/images/faq/visual-backpropagation/backpropagation.png" width=480>

[Images credit: Sebastian Raschka](https://sebastianraschka.com/faq/docs/visual-backpropagation.html)

## Neural Network Types

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2019/04/NeuralNetworkZoo20042019.png" width=640>

[Image credit: Fjodor Van Veen](https://www.asimovinstitute.org/neural-network-zoo/)

<details><summary>Feedforward neural networks (FF or FFNN) and perceptrons (P)</summary>
<p>

### Feedforward neural networks (FF or FFNN) and perceptrons (P)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/ff.png" height=200>

A [feedforward neural network](https://en.wikipedia.org/wiki/Feedforward_neural_network) is an artificial neural network wherein connections between the nodes do not form a cycle. As such, it is different from its descendant: recurrent neural networks. The feedforward neural network was the first and simplest type of artificial neural network devised.

Examples: 
* [Single Layer Perceptron](https://en.wikipedia.org/wiki/Perceptron)
* [Multi-layer Perceptron (MLP)](https://en.wikipedia.org/wiki/Multilayer_perceptron)

</p>
</details>


<details><summary>Radial Basis Function (RBF)</summary>
<p>

### Radial Basis Function (RBF)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/rbf.png" height=200>

In the field of mathematical modeling, a [radial basis function network](https://en.wikipedia.org/wiki/Radial_basis_function_network) is an artificial neural network that uses radial basis functions as activation functions. The output of the network is a linear combination of radial basis functions of the inputs and neuron parameters.

</p>
</details>

<details><summary>Recurrent neural networks (RNN)</summary>
<p>

### Sequential Models
#### Recurrent neural networks (RNN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/rnn.png" height=200>

A [recurrent neural network](https://en.wikipedia.org/wiki/Recurrent_neural_network) is a class of artificial neural networks where connections between nodes can create a cycle, allowing output from some nodes to affect subsequent input to the same nodes. This allows it to exhibit temporal dynamic behavior.

</p>
</details>


<details><summary>Long / short-term memory (LSTM)</summary>
<p>

#### Long / short-term memory (LSTM)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/lstm.png" height=200>

[Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory) is an artificial neural network used in the fields of artificial intelligence and deep learning. Unlike standard feedforward neural networks, LSTM has feedback connections. Such a recurrent neural network can process not only single data points but also entire sequences of data.

</p>
</details>


<details><summary>Gated recurrent units (GRU)</summary>
<p>

#### Gated recurrent units (GRU)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/gru.png"  height=200>

[Gated recurrent units](https://en.wikipedia.org/wiki/Gated_recurrent_unit) are a gating mechanism in recurrent neural networks, introduced in 2014 by Kyunghyun Cho et al. The GRU is like a long short-term memory with a forget gate, but has fewer parameters than LSTM, as it lacks an output gate.

</p>
</details>


<details><summary>Bidirectional recurrent neural networks, bidirectional long/short-term memory networks, and bidirectional gated recurrent units (BiRNN, BiLSTM, and BiGRU respectively)</summary>
<p>

### Bidirectional recurrent neural networks, bidirectional long/short-term memory networks, and bidirectional gated recurrent units (BiRNN, BiLSTM, and BiGRU respectively)

<p><img src="https://images.deepai.org/glossary-terms/8d1e2044880e4017babab4f023ba26ec/bidirectionalrnn.png" height=200>

[Bidirectional recurrent neural networks](https://en.wikipedia.org/wiki/Bidirectional_recurrent_neural_networks) connect two hidden layers of opposite directions to the same output. With this form of generative deep learning, the output layer can get information from past and future states simultaneously.

</p>
</details>

<details><summary>Autoencoders (AE)</summary>
<p>

### Autoencoders (AE) 

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/ae.png"  height=200>

An [autoencoder](https://en.wikipedia.org/wiki/Autoencoder) is a type of artificial neural network used to learn efficient codings of unlabeled data. The encoding is validated and refined by attempting to regenerate the input from the encoding. The autoencoder learns a representation for a set of data, typically for dimensionality reduction, by training the network to ignore insignificant data.

</p>
</details>

<details><summary>Variational autoencoders (VAE)</summary>
<p>

### Variational autoencoders (VAE) 

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/vae.png"  height=200>

In machine learning, a [variational autoencoder](https://en.wikipedia.org/wiki/Variational_autoencoder), is an artificial neural network architecture introduced by Diederik P. Kingma and Max Welling, belonging to the families of probabilistic graphical models and variational Bayesian methods.

</p>
</details>

<details><summary>Denoising autoencoders (DAE)</summary>
<p>

### Denoising autoencoders (DAE)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/dae.png"  height=200>

The [Denoising Autoencoder (DAE)(https://en.wikipedia.org/wiki/Autoencoder#Regularized_autoencoders)  approach is based on the addition of noise to the input image to corrupt the data and masking some of the values, which is followed by image reconstruction.

</p>
</details>

<details><summary>Sparse autoencoders (SAE)</summary>
<p>

### Sparse autoencoders (SAE)

<p><img src = "https://www.asimovinstitute.org/wp-content/uploads/2016/09/sae.png"  height=200>

A [sparse autoencoder](https://en.wikipedia.org/wiki/Autoencoder#Regularized_autoencoders) is one of a range of types of autoencoder artificial neural networks that work on the principle of unsupervised machine learning. Autoencoders are a type of deep network that can be used for dimensionality reduction – and to reconstruct a model through backpropagation.

</p>
</details>

<details><summary>Markov chains (MC or discrete time Markov Chain, DTMC)</summary>
<p>

### Markov chains (MC or discrete time Markov Chain, DTMC)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/mc.png"  height=200>

In probability, a [Markov chain](https://en.wikipedia.org/wiki/Discrete-time_Markov_chain) is a sequence of random variables, known as a stochastic process, in which the value of the next variable depends only on the value of the current variable, and not any variables in the past. For instance, a machine may have two states, A and E.

</p>
</details>

<details><summary>Hopfield network (HN)</summary>
<p>

### Hopfield network (HN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/hn.png"  height=200>

A [Hopfield network](https://en.wikipedia.org/wiki/Hopfield_network) is a form of recurrent artificial neural network and a type of spin glass system popularised by John Hopfield in 1982 as described earlier by Little in 1974 based on Ernst Ising's work with Wilhelm Lenz on the Ising model.

</p>
</details>

<details><summary>Boltzmann machines (BM)</summary>
<p>

### Boltzmann machines (BM) 

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/bm.png"  height=200>

A [Boltzmann machine](https://en.wikipedia.org/wiki/Boltzmann_machine) is a stochastic spin-glass model with an external field, i.e., a Sherrington–Kirkpatrick model, that is a stochastic Ising Model. It is a statistical physics technique applied in the context of cognitive science. It is also classified as Markov random field.

</p>
</details>

<details><summary>Restricted Boltzmann machines (RBM)</summary>
<p>

### Restricted Boltzmann machines (RBM)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/rbm.png"  height=200>

A [restricted Boltzmann machine](https://en.wikipedia.org/wiki/Restricted_Boltzmann_machine) is a generative stochastic artificial neural network that can learn a probability distribution over its set of inputs. RBMs were initially invented under the name Harmonium by Paul Smolensky in 1986 and rose to prominence after Geoffrey Hinton and collaborators invented fast learning algorithms for them in the mid-2000.

</p>
</details>

<details><summary>Deep belief networks (DBN)</summary>
<p>

### Deep belief networks (DBN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/dbn.png"  height=200>

In machine learning, a [deep belief network](https://en.wikipedia.org/wiki/Deep_belief_network) is a generative graphical model, or alternatively a class of deep neural network, composed of multiple layers of latent variables, with connections between the layers but not between units within each layer.

</p>
</details>

<details><summary>Convolutional neural networks (CNN)</summary> (*)
<p>

### Convolutional neural networks (CNN or deep convolutional neural networks, DCNN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/cnn.png"  height=200>

<p><img src="https://ci3.googleusercontent.com/meips/ADKq_NaJlSRyfuv2B2_uHilrtXIsn-1b69Q7L9EPnRwNYfKoKKg41eAJz0anTTBEm3cAbq7GvUArrRU_dq66eYhSm--Y88EKjNvLdi2sj-XZ68ypePzUqwv3AOSPkMiCqu_7kYeIPPcbBrCWzQ=s0-d-e1-ft#https://learn.educative.io/hs-fs/hubfs/CNN.gif?width=1120&upscale=true&name=CNN.gif" height=200>

(CNN Classification example. Image credit: Fahim at Educative <fahim.u@educative.io> )

In deep learning, a [convolutional neural network](https://en.wikipedia.org/wiki/Convolutional_neural_network) is a class of artificial neural networks, most commonly applied to analyze visual imagery. CNN's are also known as Shift Invariant or Space Invariant Artificial Neural Networks, based on the shared-weight architecture of the convolution kernels or filters that slide along input features and provide translation-equivariant responses known as feature maps.

</p>
</details>

<details><summary>Deconvolutional networks (DN)</summary>
<p>

### Deconvolutional networks (DN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/dn.png"  height=200>

[Deconvolutional networks](https://www.techopedia.com/definition/33290/deconvolutional-neural-network-dnn are convolutional neural networks (CNN) that work in a reversed process. Deconvolutional networks, also known as deconvolutional neural networks, are very similar in nature to CNN's run in reverse but are a distinct application of artificial intelligence. 

</p>
</details>

<details><summary>Deep convolutional inverse graphics networks (DCIGN)</summary>
<p>

### Deep convolutional inverse graphics networks (DCIGN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/dcign.png"  height=200>

The [deep convolutional inverse graphics network (DC-IGN)](https://www.techopedia.com/definition/33291/deep-convolutional-inverse-graphics-network-dc-ign) is a particular type of convolutional neural network that is aimed at relating graphics representations to images. Experts explain that a deep convolutional inverse graphics network uses a “vision as inverse graphics” paradigm that uses elements like lighting, object location, texture, and other aspects of image design for very sophisticated image processing.

</p>
</details>

<details><summary>Generative adversarial networks (GAN)</summary>
<p>

### Generative adversarial networks (GAN) 

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/gan.png"  height=200>

A [generative adversarial network](https://en.wikipedia.org/wiki/Generative_adversarial_network) is a class of machine learning frameworks designed by Ian Goodfellow and his colleagues in June 2014. Two neural networks contesting with each other in the form of a zero-sum game, where one agent's gain is another agent's loss.

</p>
</details>

<details><summary>Liquid state machines (LSM)</summary>
<p>

### Liquid state machines (LSM)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/lsm.png"  height=200>

A [liquid state machine](https://en.wikipedia.org/wiki/Liquid_state_machine) is a type of reservoir computer that uses a spiking neural network. An LSM consists of a large collection of units. Each node receives time-varying input from external sources as well as from other nodes. Nodes are randomly connected to each other.

</p>
</details>

<details><summary>Extreme learning machines (ELM)</summary>
<p>

### Extreme learning machines (ELM)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/elm.png" height=200>

[Extreme learning machines](https://en.wikipedia.org/wiki/Extreme_learning_machine) are feedforward neural networks for classification, regression, clustering, sparse approximation, compression, and feature learning with a single layer or multiple layers of hidden nodes, where the parameters of hidden nodes need not be tuned.

</p>
</details>

<details><summary>Echo state networks (ESN)E</summary>
<p>

### Echo state networks (ESN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/esn.png" height=200>

An [echo state network](https://en.wikipedia.org/wiki/Echo_state_network) is a type of reservoir computer that uses a recurrent neural network with a sparsely connected hidden layer. The connectivity and weights of hidden neurons are fixed and randomly assigned. The weights of output neurons can be learned so that the network can produce or reproduce specific temporal patterns.

</p>
</details>

<details><summary>Deep residual networks (DRN)</summary>
<p>

### Deep residual networks (DRN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/drn.png" height=200>

A [residual neural network](https://en.wikipedia.org/wiki/Residual_neural_network) is an artificial neural network. It is a gateless or open-gated variant of the HighwayNet, the first working very deep feedforward neural network with hundreds of layers, much deeper than previous neural networks. Skip connections or shortcuts are used to jump over some layers.

</p>
</details>

<details><summary>Neural Turing machines (NTM)</summary>
<p>

### Neural Turing machines (NTM)

<p><img src="" height=200>

A [Neural Turing machine](https://en.wikipedia.org/wiki/Neural_Turing_machine) is a recurrent neural network model of a Turing machine. The approach was published by Alex Graves et al. in 2014. NTMs combine the fuzzy pattern-matching capabilities of neural networks with the algorithmic power of programmable computers.

</p>
</details>

<details><summary>Differentiable Neural Computers (DNC)</summary>
<p>

### Differentiable Neural Computers (DNC)

<p><img src="" height=200>

In artificial intelligence, a [differentiable neural computer](https://en.wikipedia.org/wiki/Differentiable_neural_computer) is a memory-augmented neural network architecture, which is typically recurrent in its implementation. The model was published in 2016 by Alex Graves et al. of DeepMind.

</p>
</details>

<details><summary>Capsule Networks (CapsNet)</summary>
<p>

### Capsule Networks (CapsNet)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2019/04/CN-1400x792.png" height=200>

A [Capsule Neural Network](https://en.wikipedia.org/wiki/Capsule_neural_network) is a machine learning system that is a type of artificial neural network that can be used to better model hierarchical relationships. The approach is an attempt to mimic biological neural organization.

</p>
</details>

<details><summary>Kohonen networks (KN) or Self-organising (feature) map SOM (SOFM)</summary>
<p>

### Self-organising (feature) map SOM (SOFM) 

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2016/09/kn.png" height=200>

A [self-organizing map or self-organizing feature map](https://en.wikipedia.org/wiki/Self-organizing_map) is an unsupervised machine learning technique used to produce a low-dimensional representation of a higher dimensional data set while preserving the topological structure of the data. These are also known as Kohonen networks.

</p>
</details>

<details><summary>Attention networks (AN)</summary>
<p>

### Attention networks (AN)

<p><img src="https://www.asimovinstitute.org/wp-content/uploads/2019/04/AN-1400x702.png" height=200>

In artificial neural networks, [attention](https://en.wikipedia.org/wiki/Attention_(machine_learning)) is a technique that is meant to mimic cognitive attention. The effect enhances some parts of the input data while diminishing other parts — the motivation being that the network should devote more focus to the small, but important, parts of the data.

</p>
</details>

<details><summary>Transformers</summary>
<p>

### Transformers

<p><img src="https://ci3.googleusercontent.com/meips/ADKq_NZ9MnACJ4jFJ5DoiElMbyzJyFaOje3aXtwtfJCSJSwEPsxrPHg_bZarxvvDJHgTMnLGh2Liff45x-2_jVQVnLENgPIVEAs4z5B3osgji5s21y1r1dOjQOWAYFrTp89SoQbfG7Gi-arSZdDDIp51t_9MCaPwvLoxnU4=s0-d-e1-ft#https://learn.educative.io/hs-fs/hubfs/Transformer.gif?width=1120&upscale=true&name=Transformer.gif" height=500>

Transformers, with their attention mechanism, revolutionized sequential data handling and greatly improved language processing tasks like translation, text generation, and complex question answering. Their flexibility and efficiency have made them a leader in AI research and applications.

</p>
</details>

<details><summary>Large Language Models (LLM)</summary>
<p>

### Large Language Models (LLM)

<p><img src="https://camo.githubusercontent.com/99b95b32dcf8f08817f9a651e05295c256e7841551c49481871e27d3d35bd69d/68747470733a2f2f6d616368696e656c6561726e696e676d6173746572792e636f6d2f77702d636f6e74656e742f75706c6f6164732f323032312f30382f617474656e74696f6e5f72657365617263685f312d37363878313038322e706e67" height=600>

LLMs such as GPT, BERT, and T5 stand at the forefront of neural network research, revolutionizing natural language processing and extending their use across diverse fields. Trained on extensive textual data, they generate relevant text, answer questions, summarize, translate, and create human-like content. They aid legal research, healthcare inquiries, and personalized education. Their scalability and adaptability set new AI benchmarks in understanding and generating human language, offering previously unreachable big data insights. As LLMs evolve, focus grows on ethical considerations and bias mitigation to ensure AI's positive, equitable societal impact.

</p>
</details>


***


<p><img src="https://www.mdpi.com/diagnostics/diagnostics-11-01523/article_deploy/html/images/diagnostics-11-01523-g003-550.jpg" width=480>


## Most commonly used general Deep Learning Libraries

<p><img src="https://pic1.zhimg.com/v2-4894a8aaa7c56fd11c0cca6355943b33_b.jpg" width=640>

[Image credit: zhuanlan.Zhihu.com](https://zhuanlan.zhihu.com/p/108722416)

There is a [wide variety of deep learning libraries](https://en.wikipedia.org/wiki/Comparison_of_deep_learning_software), 
but currently, you will find that many applications use one of the following:

* [Tensorflow](https://www.tensorflow.org). TensorFlow is a free and open-source software library for machine learning and artificial intelligence. It can be used across a range of tasks but has a particular focus on training and inference of deep neural networks. TensorFlow was developed by the Google Brain team for internal Google use in research and production.
* [Keras](https://keras.io). Keras is an open-source software library that provides a Python interface for artificial neural networks. Keras acts as an interface for the TensorFlow library.
* [Pytorch](https://pytorch.org). PyTorch is a machine learning framework based on the Torch library, used for applications such as computer vision and natural language processing, originally developed by Meta AI and now part of the Linux Foundation umbrella. It is free and open-source software released under the modified BSD license. 
* [fast.ai](https://www.fast.ai/). fast.ai is a non-profit research group focused on deep learning and artificial intelligence. It was founded in 2016 by Jeremy Howard and Rachel Thomas with the goal of democratizing deep learning.
* [Apache MXNet](https://mxnet.apache.org/versions/1.9.1/). Apache MXNet is an open-source deep learning software framework, used to train and deploy deep neural networks. It is scalable, allowing for fast model training and supports a flexible programming model and multiple programming languages. The MXNet library is portable and can scale to multiple GPUs as well as multiple machines. It was co-developed by Carlos Guestrin at University of Washington.
* [Caffe](http://caffe.berkeleyvision.org). Caffe is a deep learning framework, originally developed at the University of California, Berkeley. It is open source, under a BSD license. It is written in C++, with a Python interface.
* [Google JAX](https://jax.readthedocs.io/en/latest/). Google JAX is a machine learning framework for transforming numerical functions. It is described as bringing together a modified version of autograd and TensorFlow's XLA. It is designed to follow the structure and workflow of NumPy as closely as possible and works with various existing frameworks such as TensorFlow and PyTorch. 

### Tensorflow

TensorFlow has become the foremost popular Deep Learning framework. It supports multiple languages for creating deep learning models. Researchers of the Google brain team have developed this with the machine intelligence organization of Google.

The latest version is [Tensorflow 2.0](https://www.tensorflow.org). 

You can find all the Tensorflow documentation and learning resources [in this link](https://www.tensorflow.org/resources/learn-ml). 

More Tensorflow resources:

* [Models and datasets](https://www.tensorflow.org/resources/models-datasets)
* [Tools](https://www.tensorflow.org/resources/tools)
* [Libraries extensions](https://www.tensorflow.org/resources/libraries-extensions)
* [Responsible AI](https://www.tensorflow.org/responsible_ai)
* [Tensorflow Github Repo](https://github.com/tensorflow/tensorflow)

### Pytorch

PyTorch is the prime software tool after tensorflow. It operates with a dynamically updated graph. It supports data parallelism and distributed learning models. PyTorch is better for small projects and prototyping. 

The latest version is [Pytorch 1.13](https://pytorch.org). 

You can find the Pytorch Learning Resources [in this link](https://pytorch.org/tutorials/). 

More Pytorch resources:

* [Getting started](https://pytorch.org/get-started/locally/)
* [Documentation](https://pytorch.org/docs/stable/index.html)
* [Resources](https://pytorch.org/resources/)
* [Pytorch Github Repo](https://github.com/pytorch/pytorch)


### Fast.ai

[fast.ai](https://docs.fast.ai) is a deep learning library for Python that is designed to be easy to use and powerful. It is built on top of PyTorch, and provides a high-level API that makes it easy to train and deploy deep learning models. fast.ai is used by a wide range of people, from researchers to data scientists to engineers. It is a popular choice for both beginners and experienced users.

Here are some of the things that fast.ai can be used for:

* Image classification
* Natural language processing
* Speech recognition
* Object detection
* Machine translation
* Recommender systems
* Medical image analysis
* Financial forecasting
* And much more!

fast.ai is a powerful tool that can be used to solve a wide range of problems. It is easy to learn and use, and it is constantly being updated with new features and improvements. If you are interested in deep learning, fast.ai is a great place to start.

More fast.ai resources:

* [Practical Deep Learning](https://course.fast.ai/)
* [fast.ai software documentation](https://docs.fast.ai/)
* [fast.ai Blog](https://www.fast.ai/)
* [fast.ai forum](https://forums.fast.ai/)
* [fast.ai GitHub repository](https://github.com/fastai/fastai)


### Apache MXNet

MXNet is another high-level library like [Keras](https://keras.io). It supports distributed computing. MXNet allows users to train networks over multiple GPU/CPU machines. 

The latest version is [MXNet 1.9.1](https://mxnet.apache.org/versions/1.9.1/). 
 
More Apache MXNet resources:

* [Getting started](https://mxnet.apache.org/versions/1.9.1/get_started?)
* [Documentation and Tutorials](https://mxnet.apache.org/versions/1.9.1/api)
* [Apache MXNet Github Repo](https://github.com/apache/mxnet) 


***

## Neural Network Applications

Neural Networks are used in every field: data science, cybersecurity, aviation, education, health sciences,  manufacturing, geosciences, and finances, to mention a few. 

1. [Speech recognition](https://en.wikipedia.org/wiki/Speech_recognition). Speech recognition is an interdisciplinary subfield of computer science and computational linguistics that develops methodologies and technologies that enable the recognition and translation of spoken language into text by computers with the main benefit of searchability.

2. [Facial recognition systems](https://en.wikipedia.org/wiki/Facial_recognition_system). A facial recognition system is a technology capable of matching a human face from a digital image or a video frame against a database of faces. Such a system is typically employed to authenticate users through ID verification services and works by pinpointing and measuring facial features from a given image. Development began on similar systems in the 1960s, beginning as a form of computer application. Since their inception, facial recognition systems have seen wider uses in recent times on smartphones and in other forms of technology, such as robotics.

3. [Optical character recognition](https://en.wikipedia.org/wiki/Optical_character_recognition). Optical character recognition or optical character reader is the electronic or mechanical conversion of images of typed, handwritten, or printed text into machine-encoded text, whether from a scanned document, a photo of a document, a scene photo, or from subtitle text superimposed on an image.

4. [Signature recognition](https://en.wikipedia.org/wiki/Signature_recognition). Signature recognition is an example of behavioral biometrics that identifies a person based on their handwriting. It can be operated in two different ways: Static: In this mode, users write their signature on paper, and after the writing is complete, it is digitized through an optical scanner or a camera to turn the signature image into bits

5. [Machine translation](https://en.wikipedia.org/wiki/Machine_translation). Machine translation, sometimes referred to by the abbreviation MT, is a sub-field of computational linguistics that investigates the use of software to translate text or speech from one language to another.

6. [Natural language generation](https://en.wikipedia.org/wiki/Natural_language_generation). Natural language generation is a software process that produces natural language output. In one of the most widely-cited surveys of NLG methods, NLG is characterized as "the subfield of artificial intelligence and computational linguistics that is concerned with the construction of computer systems that can produce understandable texts in English or other human languages from some underlying non-linguistic representation of information".

7. [Text-to-image](https://en.wikipedia.org/wiki/Text-to-image_model). A text-to-image model is a machine learning model which takes as input a natural language description and produces an image matching that description. Such models began to be developed in the mid-2010s, as a result of advances in deep neural networks.

8. [Automatic summarization](https://en.wikipedia.org/wiki/Automatic_summarization). Automatic summarization is the process of shortening a set of data computationally, to create a subset that represents the most important or relevant information within the original content. In addition to text, images and videos can also be summarized. (Examples: [Scholarcy](https://www.scholarcy.com/), [Wordtune](https://app.wordtune.com/account/signup?product=read), [genei](https://www.genei.io/), ... ) 

9. [Behavioral analytics](https://en.wikipedia.org/wiki/Behavioral_analytics). Behavioral analysis focuses on understanding how consumers act and why enabling accurate predictions about how they are likely to act in the future. It enables marketers to make the right offers to the right consumer segments at the right time. Behavioral analytics can be useful for authentication and security purposes. 

10. [Object Detection](https://en.wikipedia.org/wiki/Object_detection). Object detection is a computer technology related to computer vision and image processing that deals with detecting instances of semantic objects of a certain class in digital images and videos. Well-researched domains of object detection include face detection and pedestrian detection. Object detection has applications in many areas of computer vision, including image retrieval and video surveillance.

11. [Image segmentation](https://en.wikipedia.org/wiki/Image_segmentation). In digital image processing and computer vision, image segmentation is the process of partitioning a digital image into multiple image segments, also known as image regions or image objects. The goal of segmentation is to simplify and/or change the representation of an image into something that is more meaningful and easier to analyze.

12. [Gesture recognition](https://en.wikipedia.org/wiki/Gesture_recognition). Gesture recognition is a topic in computer science and language technology with the goal of interpreting human gestures via mathematical algorithms. It is a subdiscipline of computer vision. Gestures can originate from any bodily motion or state but commonly originate from the face or hand.


### Special Deep Neural Network Examples

* [Stable Diffusion](https://jalammar.github.io/illustrated-stable-diffusion/). AI image generation.
* [HuggingFace](https://huggingface.co) | [Tasks Library](https://huggingface.co/tasks) | [Models](https://huggingface.co/models)
* [Transformers](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)). A transformer is a deep learning model that adopts the mechanism of [self-attention](https://en.wikipedia.org/wiki/Attention_(machine_learning)), differentially weighting the significance of each part of the input data. It is used primarily in the fields of natural language processing and computer vision. Examples: Google's [Bidirectional Encoder Representations from Transformers (BERT)](https://en.wikipedia.org/wiki/BERT_(language_model)), OpenAI's[Generative Pre-trained Transformer 3 (GPT-3)](https://en.wikipedia.org/wiki/GPT-3), Google's [Language Model for Dialogue Applications (LaMDA)](https://en.wikipedia.org/wiki/LaMDA)

### Deep Neural Network by method (PapersWithCode - PWC)

* [Computer Vision - PWC](https://paperswithcode.com/methods/area/computer-vision). [Computer vision](https://en.wikipedia.org/wiki/Computer_vision) is an interdisciplinary scientific field that deals with how computers can gain high-level understanding from digital images or videos. From the perspective of engineering, it seeks to understand and automate tasks that the human visual system can do.
* [Natural Language Processing - PWC](https://paperswithcode.com/methods/area/natural-language-processing). [Natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing) is a subfield of linguistics, computer science, and artificial intelligence concerned with the interactions between computers and human language, in particular how to program computers to process and analyze large amounts of natural language data.
* [Reinforcement Learning - PWC](https://paperswithcode.com/methods/area/reinforcement-learning). [Reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) is an area of machine learning concerned with how intelligent agents ought to take actions in an environment in order to maximize the notion of cumulative reward. Reinforcement learning is one of three basic machine learning paradigms, alongside supervised learning and unsupervised learning.
* [Audio - PWC](https://paperswithcode.com/methods/area/audio). [Audio signal processing](https://en.wikipedia.org/wiki/Audio_signal_processing) is a subfield of signal processing that is concerned with the electronic manipulation of audio signals. Audio signals are electronic representations of sound waves—longitudinal waves which travel through the air, consisting of compressions and rarefactions.
* [Sequential - PWC](https://paperswithcode.com/methods/area/sequential). [Sequential pattern mining](https://en.wikipedia.org/wiki/Sequential_pattern_mining) is a topic of data mining concerned with finding statistically relevant patterns between data examples where the values are delivered in a sequence. It is usually presumed that the values are discrete, and thus time series mining is closely related, but usually considered a different activity.
* [Graphs - PWC](https://paperswithcode.com/methods/area/graphs). In computer science, a [graph](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)) is an abstract data type that is meant to implement the undirected graph and directed graph concepts from the field of graph theory within mathematics. A graph data structure consists of a finite set of vertices, together with a set of unordered pairs of these vertices for an undirected graph or a set of ordered pairs for a directed graph. 
 
***

## References

* [Artificial Neural Networks Explained](https://blog.goodaudience.com/artificial-neural-networks-explained-436fcf36e75) | [Jupyter Notebook](https://github.com/AegeusZerium/DeepLearning/blob/master/Deep%20Learning/Artificial%20Neural%20Network.ipynb). Aegeus Zerium.
* [A Visual and Interactive Guide to the Basics of Neural Networks](https://jalammar.github.io/visual-interactive-guide-basics-neural-networks/). Jay Alammar.
* [Deep Learning](https://en.wikipedia.org/wiki/Deep_learning#Neural_networks). Wikipedia. 
* [Deep Learning](https://www.ibm.com/cloud/learn/deep-learning). IBM Cloud Education. 
* [Deep Learning Methods](https://www.wolfram.com/language/introduction-machine-learning/deep-learning-methods/). Wolfram Research. 
* [Dive into Deep Learning](https://d2l.ai/index.html). Aston Zhang, Zachary C. Lipton,  Mu Li,  and Alexander J. Smola.
* [Neural Network 101](https://neuralnetwork101.com). NeuralNetwork101.com.
* [PapersWithCode](https://paperswithcode.com). Free and open resource with Machine Learning papers, code, datasets, methods, and evaluation tables.
* [Python Machine Learning, 3rd. Ed.](https://github.com/rasbt/python-machine-learning-book-3rd-edition), Sebastian Raschka,  and Vahid Mirjalili.
* [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/). Fjodor Van Veen, The Asimov Institute.
* [The Principles of Deep Learning Theory](https://arxiv.org/abs/2106.10165). Roberts, Daniel A. and Yaida, Sho and Hanin, Boris.
* [Three Perspectives on Deep Learning](https://greydanus.github.io/2016/08/05/what-is/). Sam Greydanus. 
* [Understanding Deep Learning](https://udlbook.github.io/udlbook/). Simon J.D. Prince. 

### Cheat Sheets

* [CS-229 Machine Learning](https://stanford.edu/~shervine/teaching/cs-229/). Shervine Amidi, Stanford University; Afshine Amidi, MIT.
* [CS-230 Deep Learning](https://stanford.edu/~shervine/teaching/cs-230/). Shervine Amidi, Stanford University; Afshine Amidi, MIT.

### Research overview papers

* [A guide to machine learning for biologists](https://www.nature.com/articles/s41580-021-00407-0). Greener, J. G., Kandathil, S. M., Moffat, L., & Jones, D. T. (2022). Nature Reviews Molecular Cell Biology, 23(1), 40-55. 
* [A primer on deep learning in genomics](https://www.nature.com/articles/s41588-018-0295-5#Sec8). Zou, J., Huss, M., Abid, A., Mohammadi, P., Torkamani, A., & Telenti, A. (2019). Nature genetics, 51(1), 12-18.
* [Deep learning for plant genomics and crop improvement](https://www.sciencedirect.com/science/article/pii/S1369526619301256). Wang, H., Cimen, E., Singh, N., & Buckler, E. (2020). Current opinion in plant biology, 54, 34-41.


***

Created: 11/25/2022 

Updated: 05/25/2022

Carlos Lizárraga


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

The University of Arizona. Data Science Institute, 2022.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
