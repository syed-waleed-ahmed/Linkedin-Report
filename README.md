# LinkedIn Growth Report

[![CI](https://github.com/syed-waleed-ahmed/Linkedin-Report/actions/workflows/ci.yml/badge.svg)](https://github.com/syed-waleed-ahmed/Linkedin-Report/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/syed-waleed-ahmed/Linkedin-Report?sort=semver)](https://github.com/syed-waleed-ahmed/Linkedin-Report/releases/latest)
[![Python](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A small prototype that analyzes how a LinkedIn post performs and whether it reaches the right audience. It extracts features from the post, predicts a performance score, and scores the post's audience against an Ideal Customer Profile (ICP). The results come out as CSV files, charts, an HTML report and a Streamlit dashboard.

The sample data is a public Klarna post about its AI for Climate Resilience Program.

## What it computes

**Post features.** Text length and word count, hashtag count, sentiment (a lexicon of positive and negative words), and whether the post contains a link, an emoji, a question, an exclamation or a mention. Engagement rate and click-through rate come from the post's likes, comments, shares, clicks and impressions.

**Predicted performance score.** A transparent heuristic: positive sentiment, 2 to 5 hashtags, 30 to 80 words and a question all raise the score, and very long posts or too many hashtags lower it. With at least five posts, the score is then multiplied by lifts learned from engagement by hashtag bucket, hour of day and weekday.

**ICP relevance.** Each share in the audience breakdown (roles, seniority, industry, company size, as percentages) is divided by 100, multiplied by its ICP weight, for example C-level 0.45, Fintech 0.5 and companies of 201 to 1000 people 0.5, and the products are added up. The sum is not normalised to 0 to 1: with the default weights it can reach 1.75 (the largest weight in each group, 0.30 + 0.45 + 0.5 + 0.5, when each group's percentages add up to at most 100).

## Run it

```bash
pip install -r requirements.txt
python Linkedin_Report.py    # writes everything to out/
streamlit run app.py         # optional dashboard over out/
```

To analyze a different post, edit the constants at the top of [`Linkedin_Report.py`](Linkedin_Report.py): the post text, its metrics, the audience breakdown and the ICP weights. [`posts.csv`](posts.csv), [`audience.csv`](audience.csv) and [`icp_config.json`](icp_config.json) hold the same sample in file form, for reference.

To post the top results to Slack, set a webhook and run the alert script after the report:

```bash
export SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
python slack_alert.py
```

## Outputs

| File in `out/` | Contents |
| --- | --- |
| `post_features_and_predictions.csv` | Every extracted feature and the predicted performance score |
| `post_icp_relevance.csv` | The ICP relevance score for the post's audience |
| `summary_ranked.csv` | One row per post with engagement rate, CTR, predicted score and ICP relevance (the dashboard ranks them) |
| `*.png` | Engagement rate, predicted score and ICP relevance charts |
| `linkedin_growth_report.html` | A self-contained HTML report of the above |

The committed `out/` files come from the bundled sample, which has zero impressions and clicks and an all-zero audience breakdown, so its engagement rate (119.0, engagements over an impressions floor of 1), CTR and ICP relevance are placeholders, not measurements.

## Stack

Python · pandas · NumPy · Matplotlib · Streamlit · Requests

## License

Released under the [MIT License](LICENSE).
