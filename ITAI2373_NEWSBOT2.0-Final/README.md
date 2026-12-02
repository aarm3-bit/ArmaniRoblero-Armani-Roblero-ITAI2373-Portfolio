# NewsBot Intelligence System 1.0 & 2.0

### ITAI 2373 – NLP Midterm and Final Project
**Team MAEL**

---

## Project Overview

Throughout this semester, our team worked on a project called NewsBot, which uses Natural Language Processing (NLP) and machine learning to analyze news articles.

The idea behind this project was to take everything we learned in class and see how we could put it together into an actual working system. We first started with NewsBot 1.0 during our midterm, where we focused on classifying news articles, analyzing sentiment, and identifying named entities.

When it came time for our final project, we decided to stick with NewsBot and improve what we already had rather than start a completely new project. This led us to creating NewsBot 2.0.

## Dataset

For our dataset, we used the BBC News Classification dataset from Kaggle. During our midterm, we worked with 1,490 news articles, and for our final, we worked with 1,440 prepared articles.

The articles were separated into five categories:

- Business
- Entertainment
- Politics
- Sport
- Technology

We used 80% of our data to train our models and the other 20% to test them. This helped us see how well our models could predict articles they had never seen before.

**Dataset:** [BBC News Classification – Kaggle](https://www.kaggle.com/competitions/learn-ai-bbc/data)

---

## NewsBot 1.0 – Midterm Project

During our midterm, we worked on the eight modules we learned in class. We started by cleaning our data through text preprocessing, which included removing unnecessary words, tokenization, and lemmatization.

We then used TF-IDF to convert our text into numbers so our machine learning models could work with it. We also worked with POS tagging and syntax parsing to get a better understanding of how words are used and connected in sentences.

For sentiment analysis, we used VADER to determine whether an article was positive, negative, or neutral. We also used spaCy to identify things such as people's names, locations, organizations, and dates.

### Machine Learning Results

One of the main parts of our midterm was comparing different machine learning models to see which performed better with our dataset.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.31% |
| Multinomial Naive Bayes | 97.65% |
| Random Forest | 93.96% |

Even though Naive Bayes had the highest accuracy, we ended up using our tuned Logistic Regression model for the demonstration. We tested it with three new articles, and it was able to correctly classify all three.

---

## NewsBot 2.0 – Final Project

For our final project, we wanted to add more to NewsBot and see what else we could do with NLP. We focused on four main areas.

### Content Analysis

We kept some of the things we already worked on during our midterm but added confidence scores and topic modeling. We used LDA and NMF to find common topics within our news articles.

We also worked with BBC RSS feeds to see how news topics changed over time. However, we did not have enough data to really determine any long-term trends.

### Language Understanding

Another feature we added was summarization. Instead of having to read an entire article, users could get a shorter version of it.

We also added semantic searching, which allows NewsBot to look for articles based on the meaning of words instead of just matching them. For example, if someone searches for the word "car," NewsBot can also search for related words like "vehicle" or "automobile."

### Multilingual Intelligence

We wanted NewsBot to work with different languages, so we added language detection and translation.

We tested Spanish and French examples and translated them into English so our system could analyze them.

### Conversational Interface

Another big addition was making NewsBot more interactive. Users could now:

- Search for news articles.
- Filter articles by category or sentiment.
- Ask NewsBot to summarize articles.
- Ask follow-up questions.
- Export their results into CSV and HTML files.

### Final Project Results

| Evaluation | Result |
|---|---:|
| Classification Accuracy | 96.18% |
| Macro F1 Score | 96.06% |
| Correct Predictions | 277/288 |
| Automated Tests Passed | 22/22 |

By the end of our final project, we ran 22 automated tests to make sure the different parts of our system were working, and all 22 passed.

---

## Tools and Libraries

We developed both versions of NewsBot using Python and Google Colab.

Some of the libraries we worked with were:

- Pandas
- NumPy
- Scikit-learn
- spaCy
- NLTK
- VADER
- Matplotlib
- Plotly
- Transformers
- Sentence Transformers
- Langdetect
- Feedparser

## How to Run the Project

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Download and upload the BBC News dataset.
4. Run the notebook cells in order.
5. Test the different NewsBot features.
6. Run the automated tests for NewsBot 2.0.
7. Review the results and exported files.

Using a GPU can also help with the parts that take longer to process, such as summarization and translation.

## Team Contributions

- **Matt Choo:** Dataset preparation and TF-IDF analysis.
- **Armani:** Sentiment analysis and text classification.
- **Elham:** Notebook organization, testing, and GitHub preparation.
- **Laura:** Reflective journal and project documentation.

Throughout the project, everyone in our group contributed in different ways. Whenever we ran into problems, we worked together to figure out what was going wrong and how we could fix it.

## Challenges and Future Improvements

Of course, not everything worked perfectly. There were times when our sentiment analysis was incorrect, named entities were mislabeled, or summaries were missing important information.

If we continue working on NewsBot, some things we would like to improve are:

- Using a bigger and more diverse dataset.
- Improving sentiment analysis and summarization.
- Adding more languages.
- Improving named entity recognition.
- Collecting more data to analyze news trends.
- Creating an interface that makes NewsBot easier to use.

## Conclusion

Overall, this project gave us a chance to actually apply what we learned throughout the semester. Going from NewsBot 1.0 to 2.0 showed us how much we could build on a single project as we learned more about NLP.

We still have a lot to learn, but working on this project helped us gain more experience with machine learning, programming, troubleshooting, and working together as a team.
