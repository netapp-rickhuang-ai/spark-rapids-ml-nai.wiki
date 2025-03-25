Welcome to the spark-rapids-ml-nai wiki!

Check the following prerequisites: 
* `pipenv`
* `pyspark`
* The latest `rapids-spark` from NVIDIA

After environment configuration, run the following:
* `python python/benchmark/benchmark_runner.py <algorithm> [<args>]` with the algorithms you'd like to compare, including: `kmeans`, `knn`, `linear_regression`, `pca`, `random_forest_classifier`, and `random_forest_regressor`
