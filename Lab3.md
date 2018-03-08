# Github Link : 
[Link to source Code](https://github.com/rmuppala/PythonClass/tree/master/Lab3/source)

# Author 
Name: Trinada Rajeswari Muppala, Class Id: 32

# Problem 1:  
Use own data set find out LDA provide the convincible explanation about LDA and Logistic Regression

# Features: LDA , Logistic Regression

# Configuration: 
Install sklearn, pandas

# Input:  

admission.csv , admission2.csv 

https://github.com/rmuppala/PythonClass/blob/master/Lab3/data/admission.csv
https://github.com/rmuppala/PythonClass/blob/master/Lab3/data/admission2.csv


admission2.csv got GPA score, GMAT score, status (admitted, notadmit)  - 2 classifications
admission.csv got GPA score, GMAT score, status (admitted, notadmit, border) – 3 classifications

# Output:

LDA , Logistic regression accuracy for 5 iterations with 2 classifications. 
For 2 classifications both LDA and Logistic regression got good stable accuracy for 5 iterations. 
 
![](https://github.com/rmuppala/PythonClass/blob/master/Lab3/Documentation/LDA_Log_out.PNG)

LDA , Logistic regression accuracy for 5 iterations with 3 classifications. 
For 3 classifications only LDA accuracy is stable for each iteration, Logistic Regression accuracy is very variance 

![](https://github.com/rmuppala/PythonClass/blob/master/Lab3/Documentation/LDA_Log_out1.PNG)



# Explain the code:

https://github.com/rmuppala/PythonClass/blob/master/Lab3/source/Lab3_1_LDA.py

1.	Read the input data from admission.csv / admission2.csv. Identify the independent features x and dependent variable y dataset 

dataset = pd.read_csv('admission2.csv')

x = dataset.iloc[:, 0:2].values

y = dataset.iloc[:, 2].values

2.	For 5 iteration split the data to train and test  80% , 20% and build LDA , Logistic regression models , find out accuracy with test data

for i in range(0,5):

    x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)

    #LDA
    
    lda = LDA(n_components = 2)
    
    lda.fit_transform(x_train, y_train)
    
    y_pred = lda.predict(x_test)
    
    print(i , "LDA accuracy                 = " ,lda.score(x_test,y_test))

    #LogisticRegression
    
    model=LogisticRegression()
    
    model.fit(x_train,y_train)
    
    y_pred = model.predict(x_test)
    
    print(i , "Logistic Regression accuracy = " ,model.score(x_test,y_test))


# References:  
Online tutorial

# Problem 2

Implement SVM , apply SVM Linear Kernel , RBF kernel

# Features
SVM


# Configuration
Install sklearn package

# Input
Iris dataset

# Output 

When iterate 5 times and find out the SVC accuracy using SVC linear RBF kernal. few times RBF model got good accuracy

![](https://github.com/rmuppala/PythonClass/blob/master/Lab3/Documentation/svm_out.PNG)



# Explain the code:

https://github.com/rmuppala/PythonClass/blob/master/Lab3/source/lab3_2svm.py

1.	Use datasets to load iris data, get data and target

irisdatasets=datasets.load_iris()

x=irisdatasets.data

y=irisdatasets.target

2.Iterate 5 times , Split training and test data 80% and 20% . Build SVC using linear and RBF kernal findout accuracy

for i in range (1,6):
    # split the data for training and testing
    x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2)

3.	Create svm model using linear kernel  using training data findout accuracy using test data


svcl = svm.SVC(kernel='linear')

svcl.fit(x_train, y_train)

print("SVC Accuracy Linear Kernal  = ", svcl.score(x_test,y_test))

4.	Create svm model using Rbf kernel  using training data findout accuracy using test data


svcr = svm.SVC(kernel='rbf')

svcr.fit(x_train, y_train)

print("SVC Accuracy RBF Kernal    = ",svcr.score(x_test,y_test))


# Explain about the deployment :

Install sklearn , run program 

# Limitation:


# References :

Online tutorials,  In class slides

# Problem 3 : 

Find most repeating top 5 bigrams in the text input file sentences and summarize

# Features
NLTK ,WordNetLennatizer, Word Tokenizer, Sentence Tokenizer, Bigrams, FreqDist, Dictionary, List, 


# Configuration
Install Python , pyCharm, install NLTK, download all related NLTK packages


# Input
Captured blood cancers, complications, diagnosis from below website to Cancer.txt

https://github.com/rmuppala/PythonClass/blob/master/Lab3/data/cancer.txt

https://www.themmrf.org/multiple-myeloma/what-is-multiple-myeloma/blood-cancers/

# Output 

Top 5 bigrams and the sentences from cancer.txt which got top 5 bigrams.

![](https://github.com/rmuppala/PythonClass/blob/master/Lab3/Documentation/biagrams_output.PNG)

# Explain the code

https://github.com/rmuppala/PythonClass/blob/master/Lab3/source/Lab3_3.py


1. Read the file

#read cancer details

infile = open('cancer.txt','r', encoding="utf-8")

text = infile.read();





2. Using Lemmatization, apply lemmatization on the words

#tokenize all the words

lwords = word_tokenize(text.lower())

words = list()

#apply Lemmatization

lem = WordNetLemmatizer()

for word in lwords:

  words.append(word)

3. Apply the bigram on the text

#generage bigrams

bgs = nltk.bigrams(words)

4. Calculate the word frequency (bi-gram frequency) of the words (bi-grams)

#findout the frequency of the bigrams

fdist = nltk.FreqDist(bgs)

freq = dict()

for k,v in fdist.items():

    key = k[0] + ' '+ k[1]
    
    #print( key,v)
    
    freq[key] = v #create dictionary bigram and repeating frequency

5. Choose top five bi-grams that has been repeated most

#sort in reverse to find the most repeating bigram

slist = sorted(freq, key=freq.__getitem__, reverse=True)

#print top 5 most repeating bigrams

print("Most repeating bigrams : ")

for i in range(0,5):

 print(slist[i])

6. Go through the original text that you had in the file, Find all the sentences with those most repeated bi-grams, Extract those sentences and concatenate. summarization


sentences = sent_tokenize(text)

print("\nSummary of sentenses got most repeating bigrams \n ")


for i in range(0, len(sentences)):

    if (slist[0] in sentences[i].lower() or slist[1] in sentences[i].lower() 

        or slist[2] in sentences[i].lower() or
    
        slist[3] in sentences[i].lower() or slist[4] in sentences[i].lower()) :
        
        summary = summary + sentences[i]

print(summary)



# Explain about the deployment

Install NLTK, download all the dependencies 

# Limitation:

When reading the data direct from wiki content got period very minimal places. Multiple lines become has sentence.

# References 
online tutorials, NLTK in class slides



# Problem 4 :
Implement k nearest neighbour algorithm with 1,10,20,30,40,50  K values

# Features:  
Knn

# Configuration : 
Install sklearn package

# Input: 
admission.csv

https://github.com/rmuppala/PythonClass/blob/master/Lab3/data/admission.csv

# Output :   

Knn output with different k values  when k-20 giving little bit high accuracy


When K is small, we are restraining the region of a given prediction and forcing our classifier to be “more blind” to the overall distribution. A small value for K provides the most flexible fit, which will have low bias but high variance

A higher K averages more voters in each prediction and hence is more resilient to outliers. Larger values of K will have smoother decision boundaries which means lower variance but increased bias.

 
![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/knn_out.PNG)

# Explain the code

https://github.com/rmuppala/PythonClass/blob/master/Lab3/source/lab3_4knn.py

1.	Read admission.csv file which got GRE, GMAT , Classification (admin, notadmit,border)

dataset = pd.read_csv('admission.csv')

x = dataset.iloc[:, 0:2].values

y = dataset.iloc[:, 2].values

2.	Split the data 80, 20 training and test 

x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)

3.	Build knn for different k value 1,10,20,30,40,50 with training data, use test data predict classification and find the accuracy

k_range=[1,10,20,30,40,50]

scores=[]

for k in k_range:

    knn=KNeighborsClassifier(n_neighbors=k)
    
    knn.fit(x_train,y_train)
    
    y_pred=knn.predict(x_test)
    
    scores.append(metrics.accuracy_score(y_test,y_pred))


# Explain about the deployment

Install sklearn , run program 

 Limitation:

# References 
online tutorials, In class slides