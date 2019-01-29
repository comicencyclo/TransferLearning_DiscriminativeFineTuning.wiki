In this example we are using Xception Network for Transfer learning. This was explained in the paper "Xception: Deep Learning with Depthwise Separable Convolutions" by Francois Chollet in his 2017 paper (https://arxiv.org/pdf/1610.02357.pdf). The pretrained network with 'imagenet' weights are available in Keras and one can refer to the documentation for the same here: https://keras.io/applications/#xception

The same idea can easily be adapted to other pre-trained networks. The idea of fine tuning the last few layers in case of Transfer learning (with some great examples) are shown by Francois Chollet in his notebook https://github.com/fchollet/deep-learning-with-python-notebooks/blob/master/5.3-using-a-pretrained-convnet.ipynb . Given below is an illustration from Francois Chollet's notebook that illustrates the basic idea behind Transfer learning. The image on the right hand side is illustrates the case when we keep all the layers of pre-trained network frozen and train the network on the new layers that we add.
![](https://github.com/comicencyclo/TransferLearning_DiscriminativeFineTuning/blob/master/TL.png)

Image Credit:https://github.com/fchollet/deep-learning-with-python-notebooks/blob/master/5.3-using-a-pretrained-convnet.ipynb

In our case we will be using the concept of fine tuning, where we retrain a few layers of the pre-trained network along with the new layers that we have added on top of that. 

![](https://github.com/comicencyclo/TransferLearning_DiscriminativeFineTuning/blob/master/FineTune.png)

Image Credit: https://github.com/fchollet/deep-learning-with-python-notebooks/blob/master/5.3-using-a-pretrained-convnet.ipynb