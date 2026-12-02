NewsBot Intelligence System 1.0 & 2.0
--------------------------------------
ITAI 2373 – NLP Midterm and Final Project
-----------------------------------------
Team MAEL
---------
Throughout this semester, our team worked on a project called NewsBot, which uses Natural Language Processing (NLP) and machine learning to analyze news articles. The idea behind this project was to take everything we learned in class and see how we could put it together into an actual working system. We first started with NewsBot 1.0 during our midterm, where we focused on classifying news articles, analyzing sentiment, and identifying named entities. When it came time for our final project, we decided to stick with NewsBot and improve what we already had rather than start a completely new project. This led us to creating NewsBot 2.0.

For our dataset, we used the BBC News Classification dataset from Kaggle. During our midterm, we worked with 1,490 news articles, and for our final, we worked with 1,440 prepared articles. The articles were separated into five categories, which were Business, Entertainment, Politics, Sport, and Technology. We used 80% of our data to train our models and the other 20% to test them. This helped us see how well our models could predict articles they had never seen before.

During our midterm, we worked on the eight modules we learned in class. We started by cleaning our data through text preprocessing, which included removing unnecessary words, tokenization, and lemmatization. We then used TF-IDF to convert our text into numbers so our machine learning models could work with it. We also worked with POS tagging and syntax parsing to get a better understanding of how words are used and connected in sentences. For sentiment analysis, we used VADER to determine whether an article was positive, negative, or neutral. We also used spaCy to identify things such as people's names, locations, organizations, and dates.

One of the main parts of our midterm was comparing different machine learning models. We used Logistic Regression, Multinomial Naive Bayes, and Random Forest to see which model performed better with our dataset. Logistic Regression had an accuracy of 96.31%, Naive Bayes had 97.65%, and Random Forest had 93.96%. Even though Naive Bayes had the highest accuracy, we ended up using our tuned Logistic Regression model for the demonstration. We tested it with three new articles, and it was able to correctly classify all three.

For our final project, we wanted to add more to NewsBot and see what else we could do with NLP. We focused on four main areas, which were Content Analysis, Language Understanding, Multilingual Intelligence, and Conversational Interface and Outputs.

For content analysis, we kept some of the things we already worked on during our midterm but added confidence scores and topic modeling. We used LDA and NMF to find common topics within our news articles. We also worked with BBC RSS feeds to see how news topics changed over time. However, we did not have enough data to really determine any long-term trends.

Another feature we added was summarization. Instead of having to read an entire article, users could get a shorter version of it. We also added semantic searching, which allows NewsBot to look for articles based on the meaning of words instead of just matching them. For example, if someone searches for the word "car," NewsBot can also search for related words like "vehicle" or "automobile."

We also wanted NewsBot to work with different languages, so we added language detection and translation. We tested Spanish and French examples and translated them into English so our system could analyze them. Another big addition was making NewsBot more interactive. Users could now search for articles, filter them by category or sentiment, ask for summaries, ask follow-up questions, and export their results.

By the end of our final project, NewsBot 2.0 had a classification accuracy of 96.18% and a macro F1 score of 96.06%. Our model correctly classified 277 out of 288 testing articles. We also ran 22 automated tests to make sure the different parts of our system were working, and all 22 passed.

We developed our project using Python and Google Colab. Some of the libraries we worked with were Pandas, NumPy, Scikit-learn, spaCy, NLTK, VADER, Matplotlib, Plotly, and Transformers. To run our project, users can open the notebook in Google Colab, install the required libraries, upload the dataset, and run the cells in order. Using a GPU can also help with the parts that take longer to process.

Throughout the project, everyone in our group contributed in different ways. We worked on preparing the dataset, training models, analyzing results, organizing the notebook, and documenting our progress. Whenever we ran into problems, we worked together to figure out what was going wrong and how we could fix it.

Of course, not everything worked perfectly. There were times when our sentiment analysis was incorrect, named entities were mislabeled, or summaries were missing important information. If we continue working on NewsBot, we would like to improve these areas, use a bigger dataset, add more languages, and eventually create an interface that makes it easier for anyone to use.

Overall, this project gave us a chance to actually apply what we learned throughout the semester. Going from NewsBot 1.0 to 2.0 showed us how much we could build on a single project as we learned more about NLP. We still have a lot to learn, but working on this project helped us gain more experience with machine learning, programming, troubleshooting, and working together as a team.
