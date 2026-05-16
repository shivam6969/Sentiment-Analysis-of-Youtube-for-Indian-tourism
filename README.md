# India Tourism Perception Analysis via YouTube Comments

## Overview
This project presents an NLP-based study analyzing the public perception of Indian tourism, specifically comparing Destination Management Organization (DMO) content against Influencer content across five Indian states. The analysis is built upon over 50,000 real YouTube comments to uncover how audiences perceive different travel destinations and what aspects they care about the most.

## States Covered
- Rajasthan
- Maharashtra
- Jammu & Kashmir
- Gujarat
- Kerala

## Methodology
The pipeline uses a combination of rule-based and deep learning approaches:
- **VADER**: Initial rule-based sentiment scoring.
- **XLM-RoBERTa**: State-of-the-art transformer model (multilingual, fine-tuned on social media) for robust sentiment analysis. It easily handles conversational code-switching (e.g., Hinglish) compared to traditional dictionary-based methods.
- **Aspect-Based Sentiment Analysis (ABSA)**: A keyword-based technique classifying feedback across 13 tourism dimensions (e.g., Natural Beauty, Weather, Hospitality, Safety).
- **Language Detection**: Out-of-the-box classification identifying the multilingual nature of the dataset (spanning ~50 detected languages).

## Project Structure
- **`India_Tourism_YouTube_Analysis.ipynb`**  
  The primary sentiment analysis notebook. It houses the data ingestion, preprocessing (spam/bot removal, deduplication), and inference pipeline leveraging VADER, XLM-RoBERTa, and ABSA.
  
- **`Validation.ipynb`**  
  The validation notebook dedicated to evaluating the performance and reliability of the sentiment analysis models and rule-based pipelines deployed in the main analysis.

- **`Research_Inferences_India_Tourism_YouTube.md`**  
  A comprehensively structured report of the project's key findings. It includes comment volume statistics, sentiment distribution, state-by-state breakdowns, and aspect discussions.

## Key Findings & Inferences
- **The Influencer Advantage**: Influencer content generated dramatically more comment volume (~8x more per video) and higher positive sentiment (**58.4%**) compared to DMO content (**49.3%**).
- **Dominant Aspects**: "Natural Beauty & Scenery" was by far the most discussed tourism aspect, garnering nearly 3x more mentions than "Weather & Climate".
- **Top Destination**: Maharashtra led the positive sentiment ranking (61.2%), showcasing visitor satisfaction heavily derived from diverse offerings like the coastline, hill stations, and heritage sites. 
- **Safety Concerns**: While largely a small segment, safety/cost queries were flagged as strong qualitative negative signals that directly impact travel decisions.
- **Sentiment Overview**: 57.2% Positive, 24.3% Neutral, and 18.5% Negative highlighting a generally favorable yet critical discussion landscape online.

For a full breakdown of the inferences, review the `Research_Inferences_India_Tourism_YouTube.md` file.

## Getting Started
To replicate this study or run the pipelines, clone the repository and execute the Jupyter Notebooks.
1. Run `India_Tourism_YouTube_Analysis.ipynb` for the end-to-end data processing and sentiment computation pipeline.
2. Run `Validation.ipynb` for model performance evaluation. 

*Note: The transformer models operate best sequentially on a GPU (e.g., Google Colab with T4 runtime or local CUDA equivalents).*