# econ3916-lab22-clustering

# Clustering Economies with K-Means

## Objective
I grouped 209 economies by ten World Bank development indicators using K-Means, and checked how closely the groups match the World Bank's income groups.

## Methodology
- Loaded a saved copy of 10 World Bank development indicators (downloaded 4 October 2026), removed the 47 regional and income-group aggregates, and kept the 209 countries that had at least 6 of the 10 indicators.
- Filled each missing value with its column's median and kept a record of which values were filled. 18.2% of the Gini values were filled this way.
- Standardized all ten indicators so each has mean 0 and standard deviation 1.
- Fitted K-Means with K=4, using k-means++ starts, one start and a fixed seed. The clusters have 53, 11, 51 and 94 countries.
- Compared K from 2 to 10 with the elbow plot (within-cluster sum of squares) and the mean silhouette score.
- Drew the clusters on the first two principal components, which keep 54.8% of the variance.
- Cross-tabulated the clusters against the World Bank's four income groups.
- Wrote my own prompt asking an AI for a function that chooses K by silhouette. It took 1 round. I checked the function against my own Step 4 numbers.

## Key Findings
- The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. I still reported K=4 because it is a local peak and gives groups that are easier to interpret. Every silhouette is low, so the clusters overlap and I treat them as slices of a continuum, not sharp types.
- The 11-country cluster stands out on unemployment (22.4%) and the Gini index (47.7). It is small, so one extreme country moves its average more than it would in the 94-country cluster, and I trust its profile less.
- The clusters match the income groups closely at the two ends. One cluster holds 50 of the 51 economies that are High income by the World Bank's measure, and another holds 47 of its 53 countries from the Low and Lower-Middle groups.
- The 94-country cluster mixes 27 High-income economies with 50 Upper-Middle ones. Many of the 27 are small islands and territories, resource economies, or countries just over the income line. 15 of the 27 had at least one value filled with the median, which pulls them toward the middle of the data.
- For deciding who may borrow on concessional terms, I would use the World Bank income group, because it is a published rule that can be audited. A K-Means label depends on K, the seed, the feature list and the median fill.
- The AI's function matched my Step 4 table on every line: 0% apart on all nine silhouettes, K=2 chosen for K from 2 to 10, and K=4 chosen for K from 3 to 10.
