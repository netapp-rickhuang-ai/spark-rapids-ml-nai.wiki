Welcome to the spark-rapids-ml-nai wiki!

Check the following prerequisites: 
* `pipenv`
* `pyspark`
* The latest `rapids-spark` from NVIDIA, including but not limited to:
** libcudf-25.02.02
** libcuml-25.02.01

After environment configuration, run the following:
* `python python/benchmark/benchmark_runner.py <algorithm> [<args>]` with the algorithms you'd like to compare, including: `kmeans`, `knn`, `linear_regression`, `pca`, `random_forest_classifier`, and `random_forest_regressor`
