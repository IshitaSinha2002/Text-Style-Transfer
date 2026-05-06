<h1>Text Style Transfer System</h1>

<h2>Overview</h2>
<p>
This project focuses on transforming text styles using Natural Language Processing (NLP) and Machine Learning techniques.
The goal is to convert text between different writing styles and tones such as:
</p>

<ul>
  <li>Formal to Informal</li>
  <li>Informal to Formal</li>
  <li>Positive to Negative Tone</li>
  <li>Negative to Positive Tone</li>
</ul>

<p>
The system analyzes textual patterns and performs style transformation while preserving the original meaning of the sentence.
</p>

<h2>Objective</h2>

<ul>
  <li>Convert text between formal and informal writing styles</li>
  <li>Perform positive and negative tone transformation</li>
  <li>Build a complete NLP-based style transfer pipeline</li>
  <li>Understand text similarity using TF-IDF Vectorization</li>
</ul>

<h2>Datasets</h2>

<h3>1. Formal ↔ Informal Dataset</h3>

<p>
The dataset contains paired informal and formal sentence transformations.
</p>

<p>
Each record includes:
</p>

<ul>
  <li>Informal sentence</li>
  <li>Formal rewritten sentence</li>
</ul>

<p>Link: https://www.kaggle.com/datasets/changwooyoo/informal-to-formal </p>

<h3>2. Sentiment Datasets</h3>

<p>
Additional sentiment datasets were used for positive and negative tone transfer.
</p>

<ul>
  <li>Amazon Reviews Dataset</li>
  <li>IMDb Reviews Dataset</li>
  <li>Yelp Reviews Dataset</li>
</ul>

<p>
Each dataset contains:
</p>

<ul>
  <li>Review text</li>
  <li>Sentiment label</li>
</ul>

<p>Link: https://www.kaggle.com/datasets/marklvl/sentiment-labelled-sentences-data-set</p>

<h2>Tech Stack</h2>

<ul>
  <li>Python</li>
  <li>Pandas</li>
  <li>Scikit-learn</li>
  <li>TF-IDF Vectorization</li>
  <li>Cosine Similarity</li>
  <li>Regular Expressions (Regex)</li>
  <li>Natural Language Processing (NLP)</li>
</ul>

<h2>Data Preprocessing</h2>

<p>
Text data was cleaned and prepared before transformation:
</p>

<ul>
  <li>Loaded JSON and CSV datasets</li>
  <li>Separated formal and informal sentence pairs</li>
  <li>Combined multiple sentiment datasets</li>
  <li>Converted text into TF-IDF feature vectors</li>
  <li>Prepared dictionaries for sentiment word replacement</li>
</ul>

<p>
These preprocessing steps improved text transformation quality and consistency.
</p>

<h2>Exploratory Data Analysis (EDA)</h2>

<p>
Initial analysis was performed to understand sentence patterns and writing styles.
</p>

<ul>
  <li>Inspection of formal and informal sentence pairs</li>
  <li>Analysis of positive and negative review samples</li>
  <li>Understanding slang and professional writing patterns</li>
  <li>Evaluation of sentiment-based vocabulary</li>
</ul>

<p>
This helped in understanding how textual style and tone differ across datasets.
</p>

<h2>Feature Engineering</h2>

<h3>TF-IDF Vectorization</h3>

<p>
TF-IDF Vectorization was used to convert textual data into numerical feature vectors.
</p>

<ul>
  <li>Captures important keywords and phrases</li>
  <li>Measures textual similarity between sentences</li>
  <li>Supports semantic matching for style transfer</li>
  <li>Reduces the influence of common words</li>
</ul>

<p>
This enables the system to find the most semantically similar sentence for style conversion.
</p>

<h2>Model Building</h2>

<h3>Approach Used: TF-IDF + Cosine Similarity</h3>

<ul>
  <li>TF-IDF converts text into numerical vectors</li>
  <li>Cosine Similarity measures similarity between sentences</li>
  <li>Most similar sentence pair is selected for transformation</li>
  <li>Provides lightweight and efficient style transfer</li>
</ul>

<p>
The system performs semantic style transformation rather than direct word-by-word replacement.
</p>

<h2>Rule-Based Tone Transfer</h2>

<p>
Positive and negative tone conversion was implemented using rule-based word replacement dictionaries.
</p>

<ul>
  <li>Positive words are replaced with negative alternatives</li>
  <li>Negative words are replaced with positive alternatives</li>
  <li>Simple and fast sentiment transformation</li>
</ul>

<p>
Examples:
</p>

<ul>
  <li>great → awful</li>
  <li>amazing → terrible</li>
  <li>bad → good</li>
</ul>

<h2>Key Insights</h2>

<ul>
  <li>Informal text frequently contains slang and conversational phrases</li>
  <li>Formal text uses professional and structured language</li>
  <li>TF-IDF effectively captures sentence similarity</li>
  <li>Cosine Similarity helps retrieve contextually similar transformations</li>
  <li>Rule-based sentiment replacement provides fast tone conversion</li>
</ul>

<h2>Prediction System</h2>

<p>
A menu-driven prediction system was implemented for interactive text transformation.
</p>

<p>
The system allows users to choose:
</p>

<ul>
  <li>Informal to Formal</li>
  <li>Formal to Informal</li>
  <li>Positive to Negative</li>
  <li>Negative to Positive</li>
</ul>

<p>
The process involves:
</p>

<ul>
  <li>Accepting user input text</li>
  <li>Applying TF-IDF similarity matching or rule-based replacement</li>
  <li>Generating transformed text</li>
  <li>Displaying the final output</li>
</ul>

<h3>Sample Input and Output</h3>

<p>
Input: Yo this concert is straight fire
</p>
<p>
Output: The aforementioned performance exhibited an exceptional level of quality, eliciting widespread admiration from its audience.
</p>
<br>
<p>
Input: This movie is so awesome.
</p>
<p>
Output: This movie is so horrible.
</p>

<h2>Conclusion</h2>

<p>
This project demonstrates how Natural Language Processing and Machine Learning techniques can be used for text style transfer and tone transformation.
It showcases a complete NLP workflow including preprocessing, feature extraction, semantic similarity matching, and interactive text transformation.
</p>
