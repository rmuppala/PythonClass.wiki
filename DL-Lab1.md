## [Link to source code](https://github.com/rmuppala/PythonClass/tree/master/DLLab1)

## Author 

Name: Trinada Rajeswari Muppala, Class Id: 32

## Introduction: 
Using tensorflow find Logistic regression for weather data.

## Objectives: 
 Build Logistic Regression using KC weather data. Tune the model for good accuracy

## Approaches/Methods:

1.	Read Kc weather data. Preprocess data by removing the date field. Replace Events ‘Snow’, ‘Rain' with 0,1 . Split the data train and test 80% and 20%

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/code1.png)

2.	Define weights and bias. Define loss function, set Gradeintdescentoptimizer to minimize the loss

Set Hyper parameters , learning rate, batch size, epochs


![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/code2.png)

3.	Tune the model with multiple epochs with batch size data and learning rate. Find the weights and bais using gradient for minimal loss. Find out the accuracy for training data and test data

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/code2.png)

## WorkFlow:
![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/workflow.PNG)


## Data Sets:

https://github.com/rmuppala/PythonClass/blob/master/DLLab1/data/kc_weather_srt1.csv

KC Weather data got the following observation 

Date	

Temp.F	

Dew_Point.F
	
Humidity.percentage	

Sea_Level_Press.in
	
Visibility.mi	

Wind.mph	

Precip.in

Events (Snow or Rain)

## Parameters:

Weight Matrix A and bias b
Hyper parameters learning rate, batch size, epochs

## Evaluation and Discussion:

Changed hyper parameters learning rate, batch size and epochs observed the accuracy for the training and test data.

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/accuracy.PNG)
![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/accuracy2.PNG)
![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/accuracy3.PNG)
![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/tensorboard.PNG)

## Conclusion

Training and test accuracy increased when number of epochs increased

![](https://github.com/rmuppala/PythonClass/blob/master/DLLab1/Documentation/conclusion.PNG)