## [Link to source code](https://github.com/rmuppala/PythonClass/tree/master/DLLab2)

## Author 

Name: Trinada Rajeswari Muppala, Class Id: 32

## Introduction: 

Multiclass text classification using CNN.

## Objectives:  

Use Amazon baby products review data predict the overall rating using reviewText

## Approaches/Methods:

1.	Load data and label (reviewText, overall) from baby_review.zip


![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code1.png)

2.	Define place holders, weight Bias


![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code2.png)



3.	Define cnn with strides 1 , activation function ReLU , and maximum pool

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code3.png)

4.Define dropout

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code4.PNG)

5. Define Gradient – reduce mean loss

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code5.PNG)

6. Train model

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code6.PNG)

7. Test Mode

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/cnn_code7.PNG)

## WorkFlow:
![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/work_flow.PNG)


## Data Sets:

Amazon baby review data 
https://www.kaggle.com/roopalik/amazon-baby-dataset/data

## Parameters:

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/work_flow.PNG)

Activation function – ReLu , Pooling – Maximum pooling

## Evaluation and Discussion:

Trained with learning rate  with 0.01

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/result_new1.PNG)

Trained with learning rate  with 0.03 

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/results_new2.PNG)

## Conclusion

Learning rate with 0.03 improved accuracy to 0.75

## Tensor Board

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab2/Documentation/tensor_board.PNG)