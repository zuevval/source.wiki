[Fluorescency labeled PLGA particles for visualization in vitro and in vivo ](https://www.researchgate.net/publication/353481507_Fluorescently_Labeled_PLGA_Nanoparticles_for_Visualization_In_Vitro_and_In_Vivo_The_Importance_of_Dye_Properties)

[Towards understanding Afghanistan pea symbiotic phenotype through the molecular modelling](https://www.researchgate.net/publication/351393623_Towards_Understanding_Afghanistan_Pea_Symbiotic_Phenotype_Through_the_Molecular_Modeling_of_the_Interaction_Between_LykX-Sym10_Receptor_Heterodimer_and_Nod_Factors) -- это про COSMO-поверхность

[Density-Based Clustering in Python (YouTube)](https://www.youtube.com/watch?v=5cOhL4B5waU)

Clustering can be used for de-duplication.

K-mean is the default method.
It scales very well (especially with some recent implementations: mini-batch...)
[5:20] **If you're doing K-means and you're using the original algorithm, you're probably doing it wrong**. I can't guarantee that but... follow along with me.

How to find K?
Elbow heuristic: try different K, find where the error stops decreasing rapidly.
In practice, it doesn't work that well (in my experience).

*Density-based clustering*.
Premise: data is drawn from a probability density function (PDF).
Estimating PDF -> thresholding it -> finding the connected components to get clusters.
- Pros: more complex cluster shapes; no need for choosing K; we can automatically find outliers.
- Contras: we need a pairwise distance function; not so scalable as K-means because we have to compute that pairwise distance function; it's computationally impossible to find connected components.

The most common density-based clustering method is DBSCAN (Density-Based Spatial Clustering of Applications with Noise).
Level Set trees: even more powerful.

DBSCAN (1996): 7500 citations (far more than a scikit-learn threshold).

Idea: assigning points to three groups: core group, boundary group, noise group.
- we start from a random point
- we expand the group in a breadth-first fashion.
Expanding only from core points, not boundary points.

Parameters:
- `eps`: the size of the neighborhood to search new points
- `min_samples`: a number of points in the neighborhood of the point to be considered a core point

If a neighborhood of a point has no core points, it's considered a noise point.

The complexity is `O(n log n)` (or, in the worst case, `O(n^2)`) if you already have a lookup table with distances.

The order matters, but very little (it affects the assignment of boundary points)

> DBScan in GraphLab Create: we implemented clustering for different distances, not only Euclidean (for example, a Jaccard measure for texts).
The caveat is that the original paper does not describe the necessary properties for the distance function, and if you feed a really weird distance function, the algorithm will yield a really weird answer.

Not open-source, but free for non-commercial use.

How do we choose `eps` in DBSCAN?
Nobody knows.
If we try a range of different `eps`, it means that we start from scratch each time.
> Valera's comment: with a small amount of data it's probably not a big problem

**Level Set Trees**:
- estimating the PDF density in each point: building the similarity graph using K nearest points (all points are the single component), `K` is a connectivity parameter of the method
- removing points, building a tree.

DeBaCl - a package which implements Level Set Tree.
https://github.com/coaxlab/debacl

DBSCAN is the place to start with density-based clustering.

---

[HDBSCAN, Fast Density-Based Clusteing (PyData 2018) (YouTube)](https://www.youtube.com/watch?v=dGsxd67IFiU)

Flat clustering algorithms VS hierarchical clustering algorithms // centroid-based algorithms (assuming a shape of each cluster to be ~ euclidean ball) VS density-based clustering.
- K-means / Gaussian mixture models: flat centroid-based clustering
- DBSCAN: flat density-based clustering
- HDBSCAN: 

We define the distance between two points not as Euclidean, but as a *mutual reachability distance*: d_{mut}(a,b) = Max(c_K(a), c_K(b), d_{eucl}(a, b)), where c_K(a) is the distance to the Kth nearest neighbour.
This pushes away the sparse points from our clusters; and it satisfies the Triangle inequality holding.

Building a tree, gradually increasing the radius.
The color of a cluster in the tree represents its density.
We are looking for clusters that exist for a long time in the hierarchy.

The original algorithm is O(n^2); to make it faster, we used a sort of algorithm for solving MST problem (not Prima's) + spacial indexing trees.
This makes it faster than DBSCAN (for some values of radius), although running HDBSCAN is equivalent to running DBSCAN for all radiuses.

... I suppose HDBSCAN is one of the first things someone should try on their data
