In the results below, Steam banners are matched based on features from a neural net.
The features can be either concatenated, or merged via a pooling process (average or maximum pooling).
The similarity between features can be assessed with either cosine similarity or Minkowski distance.

## Commentary

An in-depth commentary is provided [here](Commentary).
Overall, I would suggest to match features with:
-   cosine similarity, to avoid having to deal with weird matches of feature vectors with a norm close to zero,
-   either concatenation or average pooling of features: with concatenation, the banner layout greatly constrains the matching.

## Results

Caveat: the following pages contain a lot of images and might be slow to load depending on your Internet bandwith.

### Based on the concatenation of raw features

Results based on the concatenation of raw features from a neural net are shown with:
-   [cosine similarity](top_100_cosine_similarity),
-   [Minkowski distance](top_100_minkowski_distance).

### Based on the average pooling of features

Results based on the average pooling of features are shown with:
-   [cosine similarity](top_100_cosine_similarity_with_average_pooling),
-   [Minkowski distance](top_100_minkowski_distance_with_average_pooling).

### Based on the maximum pooling of features

Results based on the maximum pooling of features are shown with:
-   [cosine similarity](top_100_cosine_similarity_with_max_pooling),
-   [Minkowski distance](top_100_minkowski_distance_with_max_pooling).
