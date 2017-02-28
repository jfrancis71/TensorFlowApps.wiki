Welcome to the TensorFlowApps wiki!

Plot showing loss function on FaceNet as a function of the number of layers in the 3'rd convolutional layer after training for 6 epochs with learning rate = .01 and momentum .9

![output](https://github.com/jfrancis71/TensorFlowApps/blob/master/doc/images/FaceNetLayer3.png)

Here is equivelant for layer 1:

![output](https://github.com/jfrancis71/TensorFlowApps/blob/master/doc/images/FaceNetLayer1.png)

Layer 2:

![output](https://github.com/jfrancis71/TensorFlowApps/blob/master/doc/images/FaceNetLayer2.png)


Incidentally also tried learning l1=8,l2=8,l3=8 and got error rate of .0354


Plot of validation error versus training set size, horizontal axes in terms of 100's, ie 195 = 195,000 training samples.
Methodology was to train until validation error deteriorated. Learning rate .01, momentum=0.9 with Nesterov.

![output](https://github.com/jfrancis71/TensorFlowApps/blob/master/doc/images/FaceNetTrainingSetSize.png)

