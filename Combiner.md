# Code

```
job.setCombinerClass(KMeansReducer.class);

```

# Explanation

The task of the combiner is exactly the same of the Reducer, namely iterate all the points associated to a cluster id and emit a point with the components and count sum of all the others.
The difference is on what the two components works.
