# Final exam 

1. One regularization technique is to start with lots of connections in a neural network, and then remove those that are least useful to the task at hand (removing connections is the same as setting their weight to zero). Which of the following regularization techniques is best at removing connections that are least useful to the task that the network is trying to accomplish?
* Early stopping
* L2 weight decay
* Weight noise
* L1 weight decay **(checked)**

***

2. Why don't we usually train Restricted Boltzmann Machines by taking steps in the exact direction of the gradient of the objective function, like we do for other systems?
* Because it's unsupervised learning (i.e. there are no targets), there is no objective function that we would like to optimize.
* That would lead to severe overfitting, which is exactly what we're trying to avoid by using unsupervised learning.
* That gradient is intractable to compute exactly. **(checked)**

***

3. When we want to train a Restricted Boltzmann Machine, we could try the following strategy. Each time we want to do a weight update based on some training cases, we turn each of those training cases into a full configuration by adding a sampled state of the hidden units (sampled from their distribution conditional on the state of the visible units as specified in the training case); and then we do our weight update in the direction that would most increase the goodness (i.e. decrease the energy) of those full configurations. This way, we expect to end up with a model where configurations that match the training data have high goodness (i.e. low energy).

However, that's not what we do in practice. Why not?
* Correctly sampling the state of the hidden units, given the state of the visible units, is intractable.
* That would lead to severe overfitting, which is exactly what we're trying to avoid by using unsupervised learning. **(checked)**
* High goodness (i.e. low energy) doesn't guarantee high probability.
* The gradient of goodness for a configuration with respect to the model parameters is intractable to compute exactly.

***

4. CD-1 and CD-10 both have their strong sides and their weak sides. Which is the main advantage of CD-10 over CD-1?
* The gradient estimate from CD-10 takes less time to compute than the gradient estimate of CD-1.
* CD-10 gets its negative data (the configurations on which the negative part of the gradient estimate is based) from closer to the model distribution than CD-1 does. (**checked**, see https://www.elen.ucl.ac.be/Proceedings/esann/esannpdf/es2016-6.pdf)
* The gradient estimate from CD-10 has more variance than the gradient estimate of CD-1.
* CD-10 is less sensitive to small changes of the model parameters.
* The gradient estimate from CD-10 has less variance than the gradient estimate of CD-1.

***

5. CD-1 and CD-10 both have their strong sides and their weak sides. Which are significant advantages of CD-1 over CD-10? Check all that apply.
* The gradient estimate from CD-1 has more variance than the gradient estimate of CD-10.
* The gradient estimate from CD-1 takes less time to compute than the gradient estimate from CD-10. **(checked)**
* The gradient estimate from CD-1 has less variance than the gradient estimate of CD-10. **(checked)**
* CD-1 gets its negative data (the configurations on which the negative part of the gradient estimate is based) from closer to the model distribution than CD-10 does.

***

6. With a lot of training data, is the perceptron learning procedure more likely or less likely to converge than with just a little training data?

Clarification: We're not assuming that the data is always linearly separable.
* More likely.
* Less likely. **(checked)**

***

7. You just trained a neural network for a classification task, using some weight decay for regularization. After training it for 20 minutes, you find that on the validation data it performs much worse than on the training data: on the validation data, it classifies 90% of the data cases correctly, while on the training data it classifies 99% of the data cases correctly. Also, you made a plot of the performance on the training data and the performance on the validation data, and that plot shows that at the end of those 20 minutes, the performance on the training data is improving while the performance on the validation data is getting worse.

What would be a reasonble strategy to try next? Check all that apply.
* Redo the training with fewer hidden units.
* Redo the training with less weight decay.
* Redo the training with more hidden units.
* Redo the training with more weight decay.
* Redo the training with more training time.