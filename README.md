# Dora (Ziyi) Zhuang

Applied machine learning for consumer and forensic analytics, with careful evaluation of where models hold up and where they don't.  
MMA candidate, McGill University · BSc Mathematics, University of British Columbia  
**Open to data science, machine learning and analytics roles.**

[Portfolio](https://doraaadorable.github.io/) · [LinkedIn](https://www.linkedin.com/in/dora-zhuang) · [Email](mailto:ziyi.zhuang@mail.mcgill.ca)

### Selected work

**[ReMatch: ALDO Return-to-Resale](https://github.com/Doraaadorable/aldo-rematch)**  
**2nd of 10 finalist teams** at McGill's Bensadoun Retail Gen AI Hackathon with ALDO Group. As the team's modeller I wrote the agent that matches inspected returns to opted-in resale buyers under Python business rules, then added a model of when resale beats liquidation or donation. [Live demo](https://rematch-demo.streamlit.app/) · [Case study](https://doraaadorable.github.io/aldo-case-study.html)

**[Loan Default Prediction: Balancing Approval and Risk](https://github.com/Doraaadorable/lending_club_default_prediction)**  
In a retrospective replay of 2016 Lending Club loans, selecting the lowest-risk 80% with gradient boosting gave a default rate among approved loans of **19.5%, vs. 21.6%** when ranking by FICO alone. Its ranking held up out of time, but its probabilities ran nearly 5 percentage points too low, a gap that only outcome monitoring caught.

**[When Can Monthly Crime Forecasts Be Trusted?](https://github.com/Doraaadorable/montreal-crime-forecast)**  
Replayed six years of forecasts on 365,000 police-recorded incidents in Montréal. Citywide ETS **reduced forecast error by 19%** versus "same month last year", but no method caught the 2021 vehicle-theft surge, and 80% intervals covered only 50–61% of outcomes in 2020–21. [Interactive summary](https://doraaadorable.github.io/montreal-crime-forecast/)

**[Footwear Impression Classification Under Occlusion](https://github.com/Doraaadorable/footwear-occlusion-robustness)**  
With 80% of each impression masked by white rectangles, occlusion augmentation raised balanced accuracy **from 54% to 95%** on 16 held-out shoe pairs. The gain did not carry over to irregular occluders and reversed under heavy noise.

**[From Social Buzz to Box Office](https://github.com/Doraaadorable/social-buzz-to-box-office)**  
Do social signals add information for cinema programming? Across 3,367 releases, pre-release models reached **0.71 ROC-AUC** in predicting which films earn 2.5× their budget; a retrospective 2026 Letterboxd snapshot raised this to 0.84, while time-stamped pre-release Reddit buzz added little.

**[Texas Last Statements: Measuring Language](https://github.com/Doraaadorable/death-row-last-statements-nlp)**  
Built a reproducible corpus of **480 last statements** and froze a protocol testing whether keyword, topic-model and LLM measures of apology and innocence claims match blind two-coder human coding. Next: the human coding, and a BERT classifier on expert codes from a published study (under faculty review).

**Tools & methods:** Python · SQL · scikit-learn · LightGBM · PyTorch · Hugging Face Transformers · NetworkX · Git — classification, NLP, computer vision, network analysis, time-series forecasting, model evaluation
