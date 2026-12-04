# Predicting Movie Ratings with Low-Rank Matrices

![Model comparison](figures/hero.png)

**Our baseline plus SVD model had a test RMSE of 0.9250 stars,
about 3.1% lower than the user + movie baseline. Subtracting
the baseline before using SVD worked better than filling the
missing ratings with movie averages.**

## The question

Can we use other people's ratings to predict whether someone
will like a movie? We started with simple averages, then used
SVD to see whether patterns in people's ratings could improve
the predictions.

## The idea

We put the ratings into a matrix where each row is a user and
each column is a movie. About 93.7% of the entries are missing.

The baseline accounts for the average rating, how generously
each user rates, and how highly each movie is rated. We then
use SVD to find patterns in what the baseline misses.

We saved 9,968 ratings for testing. We split the remaining
ratings into fitting and validation sets so we could choose
the ranks without using the test ratings.

## Results

### Subtracting the baseline helped

Baseline plus SVD at k = 15 had a test RMSE of 0.9250,
compared with 0.9545 for the baseline.

Filling the missing entries with movie averages before using
SVD gave a test RMSE of 0.9742. This was worse than the
baseline, so using SVD by itself was not enough.

![Validation error against rank](figures/rmse_vs_k.png)

### The validation winner was slightly different

Validation selected iterative SVD at k = 2. Its test RMSE
was 0.9286. Baseline plus SVD ended up slightly better on
the test set, but iterative SVD was our validation-based choice.

### The factors showed patterns in movie preferences

Factor 1 separated darker movies from crowd favorites,
even though the model was not given genre information.

With the 10 example ratings in notebook 04, the SVD model
and baseline shared 6 of their top 10 recommendations.
The personal part still made a difference by moving several
science-fiction movies up.

## Limitations

- Most of the matrix is missing, so there is limited information
  about each person's preferences.
- With only a few ratings, the recommendations still include
  many movies that are popular with everyone.
- The dataset contains older movies.
- Movies with no ratings have no information for SVD to learn from.
- The results could change with a different train/test split.

## How to run it

Open a notebook in `notebooks/`, click "Open in Colab",
and choose Runtime → Run all.

Notebooks 01–04 download the dataset when needed.
Notebook 05 makes the comparison figure using the recorded
test scores. Iterative SVD may take a few minutes to run.

Our shared functions are in `src/evaluate.py` and
`src/models.py`. Package versions are in `requirements.txt`.

## Data and references

- [MovieLens 100K, GroupLens Research](https://grouplens.org/datasets/movielens/100k/).
  The data is downloaded by the notebooks and is not included
  in this repository.
- F. M. Harper and J. A. Konstan (2015). The MovieLens Datasets:
  History and Context. ACM TiiS, 5(4).
- C. Eckart and G. Young (1936). The approximation of one matrix
  by another of lower rank. Psychometrika, 1, 211–218.

## Use of AI tools

We used AI to help check the requirements, organize the
repository, troubleshoot the dataset download, and suggest
code debugging, figure formatting, and README formatting.

## About

Nikhil Krishna, Connor Wiggins
MATH 344L, University of South Carolina, Fall 2026.
