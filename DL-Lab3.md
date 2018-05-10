Name: Trinada Rajeswari Muppala, Class Id: 32



## Introduction: Text classification using CNN,RNN,LSTM

Objectives:  Use Amazon baby products review data, crated rating 5,4 as positive and rating 1,2 as negative, implement text classification using CNN,RNN,LSTM

## Approaches/Methods:

1.	Use Amazon review data, use rating 4,5 data as positive and 1,2 rating as negative. 

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code1.PNG)


2.	Define hyper parameters epochs, batch size, dropout, learning rate

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code2.PNG)


3.	Define weight, bias. Define loss, accuracy.

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code3.png)

4. Define CNN. Define activation , max pool , optimizer for CNN

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code4.png)

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code42.png)


5. Build CNN model , minimize loss and find out accuracy

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code5.png)

6. Define RNN or LSTM

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code6.png)

7. Build  RNN/LSTM Model minimize loss, find out accuracy

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/code7.png)

## WorkFlow:
![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/workflow.PNG)


## Data Sets:

 Amazon baby review data, Defined 2 classifications positive and negative. Divided summary for rating 4,5 as positive and 1,2 rating as negative 
 
 https://www.kaggle.com/roopalik/amazon-baby-dataset/data
 https://github.com/rmuppala/PythonClass/tree/master/DL%20Lab3/Source/data/reviewdata

review.pos.txt

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/pos.png)

review.neg.txt

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/neg.png)

## Parameters:
Hyper parameters batch size, epochs, learning rate, drop out

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/parameters.png)

Activation function – ReLu , Pooling – Maximum pooling for CNN

## Evaluation and Discussion::

Tried with epochs 100, 200. Batch size 64, 128 . Learning rate 0.001, 0.004. Not found much difference

## Conclusion:

For the data I have used all CNN, RNN, LSTM got close accuracy

![](https://github.com/rmuppala/PythonClass/blob/master/DL%20Lab3/Documentation/Model_accuracy.PNG)