# Github Link : 
[Link to source Code](https://github.com/rmuppala/PythonClass/tree/master/Lab3/source)

# Author 
Name: Trinada Rajeswari Muppala, Class Id: 32

# Objective:
Problem 3 : Find most repeating top 5 bigrams in the text input file sentences and summarize

# Features
NLTK ,WordNetLennatizer, Word Tokenizer, Sentence Tokenizer, Bigrams, FreqDist, Dictionary, List, 


# Configuration
Install Python , pyCharm, install NLTK, download all related NLTK packages


# Input
Captured blood cancers, complications, diagnosis from below website to Cancer.txt

https://github.com/rmuppala/PythonClass/blob/master/Lab3/data/cancer.txt

https://www.themmrf.org/multiple-myeloma/what-is-multiple-myeloma/blood-cancers/

# Output 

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
