Welcome to the Fake_News_Detection wiki!

1.Introduction

Fake news is untrue information presented as news. It often has the aim of
damaging the reputation of a person or entity or making money through advertising
revenue. Once common in print, the prevalence of fake news has increased with
the rise of social media, especially the Facebook News Feed. During the 2016 US
presidential election, various kinds of fake news about the candidates widely
spread on online social networks, which may have had a significant effect on the
election results. 

2. Problem Statement


In this day and age, it is extremely difficult to decide whether the news we come
across is real or not. There are very few options to check the authenticity and all of
them are sophisticated and not accessible to the average person. There is an acute
need for a web-based fact-checking platform that harnesses the power of Machine
Learning to provide us with that opportunity.

3. Feasibility Study

Passive-aggressive classifier, logistic regression, and LSTM can be used in fake news
detection. Bi-directional LSTM was used in [7] to detect fake news. It had
reasonably good accuracy but if the news was a bit more sophisticated, it would be
difficult to achieve good accuracy. Because this model picks up the
sensational/clickbaity words as part of fake news. For example, if a news title says,
‘Donald Trump is the greatest president ever, the model will pick it up as fake
news with reasonable accuracy. If the title is more nuanced and written in a
sophisticated way, it’d be difficult to do so. We believe that our LSTM model is not
enough by itself to detect fake news. That’s why we included a passive-aggressive
classifier with it and when we compared passive news with reputable news
sources, the scope of the work is so vast that we couldn’t do it with the
resources available to us. Our model can act as a first step in detecting fake news.
But more work is needed to call the model reliable enough.

![](https://github.com/ZuhRa-HashiMi/Fake_News_Detection/blob/main/wiki_Images/dataset.PNG)


Figure 1: Dataset

The dataset is simple. It contains the titles of the news, the body text, and a label
field, which, if the news is authentic, shows REAL and if inauthentic, shows
FAKE

The Machine Learning Model

There are two parts to the ML Model building. Machine Learning is a part of our
life that can help us in predicting. We are using two types of models in this case. For
the first part, we used passive-aggressive classifiers. And the steps include:

1. Data Loading: 
We are loading a CSV file for the data sorting and
training-testing part of the model. The CSV file is turned into an array for
easier work purposes.



2. Vectorization: 
Vectorization is needed for determining the frequency of the
words present in a passage. This is needed to determine which words are
used often.

3. Classifier: 
Passive-aggressive algorithms are a family of great learning
algorithms. They are similar to Perceptron because it does not require a
reading scale. However, unlike Perceptron, they include parameter
correction. Passive is used when the prediction is correct and there is no change in the model. But if there is any kind of change in the model, that is
if the prediction is not correct then the aggressive part is called, which
changes the model accordingly. The aggressive part of the model changes
the model according to its wish on the backend.

Figure 2 : Passive-aggressive model

4. Model Building: 
The model is built through the train and test of the dataset,
by ensuring that the training is done for 80% of the dataset and testing is
done in the rest of the 20% of the dataset.
In the second part, we used LSTM. 
Here are the steps :
1. Loading the data: For this step, it is the same as the passive-aggressive
one.
2. Scanning and parsing. 
Data is loaded from a CSV file. This consists of
the body of selected news articles. It then contains a label field that indicates
whether the news is real or fake. In this code block, we scan the CSV and
clean the titles to filter out stop words and punctuation.
3. Tokenization. 
The tokenizer is used to assign indices to words, and filter
out infrequent words. This allows us to generate sequences for our training
and testing data.
















