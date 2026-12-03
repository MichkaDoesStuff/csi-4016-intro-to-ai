# Movies Recommendation System

We explored how movie metadata and user ratings can be used to find similar films, group titles, and recommend movies. The notebook contains four studies, ending with a collaborative filter that recommends movies a user had not rated in the training data.

- Methods, plots, evaluation, and example recommendations. [Project notebook](movies-recommendation-system.ipynb)
- Movie titles, genres, runtimes, budgets, and revenues. [Movie metadata (ZIP)](movies_metadata%283%29.zip)
- 100,004 MovieLens ratings used for collaborative filtering. [User ratings](ratings_small.csv)
- MovieLens, IMDb, and TMDB IDs used to connect ratings with movie titles. [Movie ID links](links_small.csv)

## How we prepared and analysed the data

1. **Prepared the movie metadata.** We filtered records and treated zero budgets, revenues, and runtimes as missing. We estimated budgets with a random forest and revenues with linear regression. We filled missing runtimes using the median for the first listed genre, with the overall median as a fallback.
2. **Compared similarity measures.** We used Jaccard distance for genre sets, Levenshtein distance for titles, Euclidean distance for budgets, Manhattan distance for revenues, and a normalized difference for runtimes. The notebook uses *Titanic* to show how the choice of feature changes which movies appear at the top.
3. **Compared clustering algorithms.** We ran K-means and DBSCAN on two standardized feature pairs: log budget with log revenue, and runtime with log vote count. We compared scatterplots, cluster sizes, and the number of points DBSCAN marked as noise across parameter settings.
4. **Built content-based recommendations.** We compared two top-10 rankings. One weighted genre and runtime, and the other weighted budget, revenue, and genre. The two rankings for *Titanic* shared zero titles, which shows how strongly the weights shaped that example.
5. **Built a collaborative filter.** We set aside a sample of ratings per user, then built a user-by-movie matrix from the training ratings. We filled gaps with each user's mean rating and used truncated SVD to compare 10, 20, and 50 latent factors. We ranked movies outside each example user's training history by predicted rating and joined the ID mapping to display titles.

## Results

The 10-factor model had the lowest rating error in the saved run, with **0.9258 RMSE on 9,402 held-out ratings** whose users and movies were in the training matrix. The notebook also reports precision at 5 and 10 and mean reciprocal rank. Those ranking metrics compare only the movies in each user's holdout. Example top-10 recommendations appear in the notebook output.
