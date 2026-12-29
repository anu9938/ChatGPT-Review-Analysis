# ChatGPT Review Analysis

## Project Overview

This project analyzes customer reviews of ChatGPT using
Python and Natural Language Processing (NLP) to understand
customer satisfaction, sentiment patterns, frequently
mentioned features, and areas for improvement.

## Project Objectives

- Analyze customer ratings and satisfaction levels.
- Perform data cleaning and preprocessing.
- Calculate sentiment polarity and subjectivity.
- Identify positive, negative, and neutral reviews.
- Extract frequently mentioned keywords and phrases.
- Generate meaningful business insights.

## Dataset Information

- Original records: 196,727
- Cleaned unique reviews: 193,154
- Reviews used for sentiment analysis: 193,148
- Review period: July 2023 to August 2024

The dataset contains four original columns:
Review ID, Review, Ratings, and Review Date.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- Scikit-learn
- WordCloud

## Project Workflow

1. Importing Python libraries
2. Data loading and exploration
3. Data cleaning and preprocessing
4. Exploratory Data Analysis (EDA)
5. Sentiment and subjectivity analysis
6. Keyword extraction
7. Data visualization
8. Business insights and recommendations
9. Validation

## Key Findings

| Metric | Result |
|---|---:|
| Average customer rating | 4.51/5 |
| Five-star ratings | 76.52% |
| Four- and five-star ratings | 88.13% |
| Positive sentiment | 76.40% |
| Neutral sentiment | 19.52% |
| Negative sentiment | 4.08% |
| Repeated review IDs removed | 3,573 |

## Business Insights

- The majority of reviewers expressed satisfaction.
- Usefulness is frequently mentioned in high-rated reviews.
- Critical feedback highlights potential issues involving
  application reliability, account access and answer quality.
- Ratings and written sentiment do not always align.

## Recommendations

- Investigate recurring customer concerns.
- Improve application reliability and user experience.
- Monitor customer sentiment through regular dashboards.
- Validate automated sentiment results using manual reviews.

## Limitations

TextBlob may not accurately interpret sarcasm, complex
expressions or multilingual reviews. Keyword frequency
does not independently establish customer intent.

## How to Run the Project

1. Download the Python notebook from this repository.
2. Open it using Google Colab.
3. Obtain the chatgpt_reviews.csv dataset provided
   with the course and upload it to Colab.
4. Select Runtime > Run all.
5. Review the visualizations, findings and validation output.

## Conclusion

This project demonstrates how Python, NLP and data
visualization can transform unstructured customer feedback
into meaningful and actionable business insights.

## Author

Anu Kumari
