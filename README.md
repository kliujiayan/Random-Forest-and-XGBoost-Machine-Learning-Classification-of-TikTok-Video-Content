# Random-Forest-and-XGBoost-Machine-Learning-Classification-of-TikTok-Video-Content

### Introduction

In the rapidly growing landscape of short-form video content, TikTok has become one of the most influential platforms for information dissemination. With millions of videos uploaded daily, distinguishing between **factual claims** and **subjective opinions** has become increasingly important for content moderation, misinformation detection, and user trust.

This project  applies the **PACE framework** (Plan, Analyze, Construct, Execute) as a guiding methodology to systematically develop a machine learning model for classifying TikTok videos as containing a **Claim** (verifiable, objective statement) or an **Opinion** (subjective personal view). By leveraging both textual content from video transcriptions and metadata such as engagement metrics and author information, the model seeks to provide an accurate and scalable solution for this binary classification task.


### Project Overview

The primary objective of this project is to build and compare robust classification models — specifically **Random Forest** and **XGBoost** — to predict whether a TikTok video presents a **claim (1)** or an **opinion (0)**.

**Key Challenges Addressed:**
- Subtle linguistic differences between factual claims and subjective opinions in short, informal video transcriptions.
- Highly skewed engagement metrics (views, likes, shares, etc.).
- Limited author metadata while still extracting meaningful signals from available features.

**Data Utilized:**
The dataset includes video-level information such as:
- `video_transcription_text` – raw transcription of spoken content (primary text source)
- Engagement metrics: `video_view_count`, `video_like_count`, `video_share_count`, `video_comment_count`, `video_download_count`
- Video characteristics: `video_duration_sec`
- Author features: `verified_status`, `author_ban_status`

**Feature Engineering Highlights:**
- Text-based features: Objectivity score (inverted TextBlob subjectivity), opinion and claim phrase counts, phrase ratios
- Engagement features: Likes/views, shares/views, engagement rate, engagement per second, log-transformed counts
- Video metadata interactions and normalized features
- Text vectorization using CountVectorizer (Bag-of-Words with n-grams) to capture important keywords and phrases
- Categorical encoding of `verified_status` and `author_ban_status`

**Modeling Approach:**

Multiple models were developed and evaluated, with a focus on **Random Forest** and **XGBoost** classifiers. Emphasis was placed on model interpretability through feature importance analysis, allowing us to understand which linguistic and behavioral signals best differentiate claims from opinions.

This project demonstrates how combining traditional feature engineering with text vectorization can create a strong baseline for claim/opinion detection in social media content.

### Major Findings

This project successfully developed a highly accurate machine learning solution for classifying TikTok videos as either **factual claims** or **subjective opinions**. The Random Forest model achieved near-perfect performance on the test set with an accuracy of **99.97%** and only **one false negative**.

Engagement metrics emerged as the strongest predictors, with `log_video_view_count` being the most important feature by a significant margin, followed by `log_video_like_count` and `log_total_engagement`. These findings highlight that video popularity and engagement patterns, combined with linguistic features from transcriptions, provide powerful signals for distinguishing claims from opinions.

### Business Implication

This high-performing model offers significant value for TikTok and similar short-form video platforms:

- **Content Moderation Efficiency**: Automating claim vs. opinion detection can drastically reduce the manual review workload for content moderators, lowering operational costs while improving review speed.
- **Misinformation Control**: By accurately flagging factual claims, the platform can better prioritize videos for fact-checking, reducing the spread of potentially harmful misinformation.
- **Brand Safety & Regulatory Compliance**: Improved detection helps minimize regulatory risks and protects brand partnerships by ensuring advertisements and trending content are properly vetted.
- **User Trust**: Clearer distinction between subjective opinions and objective claims can enhance user experience and platform credibility.

Overall, deploying such a model supports a safer, more trustworthy content ecosystem at scale.
