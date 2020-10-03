## Good Stuff
<https://pytorch.org/docs/torch>
<https://pytorch.org/docs/nn>
<https://pytorch.org/docs/stable/notes/serialization.html>
## Document about Auto Gradient Function in PyTorch
https://pytorch.org/docs/stable/autograd.html#function
## Neural Networks
![PyTorch Neural Networks](https://pytorch.org/tutorials/_images/mnist.png)

## Wicked  Stuff that doesn't make sense
Note
``torch.nn`` only supports mini-batches. The entire ``torch.nn`` package only supports inputs that are a mini-batch of samples, and not a single sample.

For example, ``nn.Conv2d`` will take in a 4D Tensor of
``nSamples x nChannels x Height x Width``.
 
If you have a single sample, just use ``input.unsqueeze(0)`` to add
a fake batch dimension.</p></div>
Question is what do they mean by mini-batch the example wasn't clear
# Question:
output = net(input)
target = torch.randn(10)  # a dummy target, for example
target = target.view(1, -1)  # make it the same shape as output
criterion = nn.MSELoss()
What I didn't understand is why Target wasn't already the same shape as the output unless the output is something other than a scalar..actually what is the output?
### Here is the output of both
Target before view tensor([ 0.8419, -0.7674,  1.7998,  2.0828, -1.1231, -0.0780, -2.0351, -0.1785,
         0.7221, -0.0825])
Target after view   tensor([[ 0.8419, -0.7674,  1.7998,  2.0828, -1.1231, -0.0780, -2.0351, -0.1785,
          0.7221, -0.0825]])
/* Its these dimension issues that make using these libraries difficult. You have to know what is expected else it will throw errors.
# Activation Functions:  
https://pytorch.org/docs/stable/generated/torch.nn.ReLU.html
Gotta review my 25 year old notes on activation functions, but these are used to transform the weighted inputs to the next layer of the Back propagation network (forward).  You can can use different activation functions but this one is the most common. The reason for this function is mimic the firing of synapses is the neural brain cells and is fundamental to neural network architecture. 
Read Later:

The neural network package contains various modules and loss functions that form the building blocks of deep neural networks. A full list with documentation is here.