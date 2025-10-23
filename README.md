# bubble-breakup-active-learning
A closed-loop active learning method for bubble breakup in pore-throat microchannels  

Required packages are listed in `requirement.txt`  
Please also install the [jupyter notebook](https://jupyter.org/install) environment for runing ipynb files  

![al](./img/al.png)

This active learning loop encompasses bubble breakup experiments, CNN image processing, RF modelling, and ensemble variance sampling. This GitHub repo presents the application of Mask R-CNN model for automatic extraction of bubble size statistics from videos, as well as the cross-validation and experimental point sampling using RF.

[**cnn.ipynb**](https://github.com/zsy0016/bubble-breakup-active-learning/blob/master/cnn.ipynb)  
This notebook includes codes for processing videos of bubble breakup in the pore-throat microchannel  
Put [trained model weights](https://www.dropbox.com/scl/fi/uid83ucj3ezd4irejarra/maskrcnn_resnet50.ckpt?rlkey=3x2ov4q7dumj97928a2qyva11&e=1&dl=0) under the `ckpt` folder  
This code is mainly composed of three parts as below with used techniques noted

- Microchannel region recognition 
    - Gaussian blur for denoising and sobel operator for detecting edges
    - Hough line transform for identifying microchannel boundary
    - identifying throat part of the microchannel
- Mask R-CNN bubble recognition
    - Load trained Mask R-CNN weights
    - Video opening and frame sampling (every 4 frames)
    - Mask R-CNN inference
- Bubble size statistics collection
    - Classifying bubbles to upstream and downstream
    - Volume equivalent diameter calculation and collection

[**rf.ipynb**](https://github.com/zsy0016/bubble-breakup-active-learning/blob/master/rf.ipynb)  
This notebook includes codes for modeling bubble behaviors in the pore-throat microchannel using RF and ensemble variance sampling for efficient experimental exploration  
Steps of this code can be listed one-by-one as below:
- Initial dataset sampling by generalized subset design
- RF model establishment for predicting di/Wi
- Addition of predicted di/Wi to the input of following RF models
- RF model establishment for predicting breakup occurrence, do/Wo, and σo
- Calculation and add-up of uncertainties derived from ensemble variance sampling