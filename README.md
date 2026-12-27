# Indonesian sentiment analysis · World Cup discussion

[View notebook](source%20code%20-%20NLP%20Public%20Analysis%20Opinion.ipynb) · [Presentation (PDF)](presentation.pdf) · [Portfolio](https://github.com/frzkstudio/portofolio)

This notebook explores Indonesian-language tweets about the World Cup. It tests whether a classifier trained on one social platform can be applied to another.

## Two sources, two roles

| Source | Role |
|---|---|
| Labeled Instagram comments | Train and evaluate a binary sentiment classifier. |
| Tweets matching `piala dunia` | Apply the trained model to a sample of up to 500 tweets and plot the predicted labels. |

The notebook cleans text, removes stop words, applies stemming, and builds up to 2,500 TF-IDF features. It uses Gaussian Naive Bayes and an 80/20 split of the labeled comments.

## Interpreting the chart

The plotted split describes model predictions on the collected sample. The evaluation uses Instagram comments, so it does not establish accuracy on tweets. The search term also covers the World Cup more broadly than the hosting decision.

## Inputs

The training step expects `dataset_komentar_instagram_cyberbullying.csv`. The original collection step uses Tweepy and a local credentials file. Neither input is included. The notebook and slides can be reviewed without running the collection step.
