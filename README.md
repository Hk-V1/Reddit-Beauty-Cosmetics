# Reddit Beauty & Cosmetics Analysis

A research project analyzing Reddit discussions from SkincareAddiction, MakeupAddiction, and Beauty to study how sentiment, topics, and content characteristics affect user engagement.

---

## Objectives
- Analyze impact of sentiment on engagement  
- Identify high-performing discussion topics  
- Study effect of content length  
- Compare engagement across post types  

---

## Dataset
- Source: Reddit (API or synthetic demo data)  
- Communities: SkincareAddiction, MakeupAddiction, Beauty  
- Engagement Metric: `score + num_comments`  

---

## Tech Stack
- Language: R  
- Tools: R Markdown, RStudio  
- Libraries: tidyverse, tidytext, ggplot2, topicmodels, tm  

---

## Methodology
1. Data Collection (API / Demo data)  
2. Text Preprocessing  
3. Sentiment Analysis (AFINN lexicon)  
4. Topic Modeling (LDA – 5 topics)  
5. Post Classification (rule-based)  
6. Regression Analysis (engagement prediction)  

---

## How to Run
Open the `.Rmd` file in RStudio and click **Knit**, or run:

```r
rmarkdown::render("reddit_beauty_analysis.Rmd")
