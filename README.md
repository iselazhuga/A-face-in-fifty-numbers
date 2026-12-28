# A Face in Fifty Numbers

> **Without names, the 400 photos group into near-identical shots, not people.**
> Every one of the 40 people is split into 2 to 6 groups.

| | |
|:---|:---|
| **Programme** | Holberton School Albania · Machine Learning Program |
| **Project** | Project 5 · *What is in here?* |
| **Team** | Group C |
| **Dataset** | Olivetti Faces: 400 grayscale photos of 40 people, 64 × 64 pixels |
| **Methods** | PCA · K-means · Ward hierarchical clustering · Gaussian mixture models |

![The first 16 principal components, shown as faces](figures/eigenfaces.png)

---

## Research question

*If we group face photographs without using identity labels, do the groups represent individual people, or photographs that simply look alike?*

The identity labels were never used to build anything. Every decision (columns, scaling, number of components, number of groups) was made and locked first; the labels were opened only at the end, as a grader.

## What we found

**PCA.** 50 components keep **87.4%** of the variance, so each photo goes from 4,096 numbers to 50 and the face can still be rebuilt. PC1 alone holds 23.8%; the first 16 hold 73.1%.

**Clustering.** The three criteria disagreed, so we did not trust any one of them alone:

| Criterion | Suggested k |
|---|---:|
| Elbow | 55 (no clear bend) |
| BIC (Gaussian mixture) | 2 |
| Silhouette, small k | 2 |
| Silhouette, refined | 135 (Ward) · 136 (K-means) |

At k = 2, K-means is stable (0.949) but it only separates darker from brighter photos, and K-means and the Gaussian mixture split the photos completely differently (agreement 0.002). At k ≈ 135, K-means and Ward agree strongly (ARI 0.865), so we chose **Ward, k = 135** (silhouette 0.326).

**Stability** (60 pairs of 80% subsamples, ARI between the two runs):

| k | Mean ARI ± SD |
|---:|---:|
| 134 | 0.895 ± 0.025 |
| **135** | **0.899 ± 0.026** |
| 136 | 0.900 ± 0.024 |

**Scaling.** We kept the raw pixels, which are all on the same 0–1 scale. Standardizing gave nearly the same result (stability 0.901 vs 0.899, silhouette 0.339 vs 0.326), so it was not worth changing what each pixel means.

**Checked against the people, only at the end:**

| Metric | Ward, k = 135 |
|---|---:|
| Purity | 97.25% (random: 36.5%) |
| Groups with a single person | 124 of 135 |
| People with all 10 photos in one group | **0 of 40** |
| Groups per person | 2 to 6 (mean 3.65) |
| Identity ARI | 0.413 |

**Answer:** the groups are almost always one person, but no person is whole. The method found photos that look alike, not people.

## What we would not claim

- **These groups are not identities.** They must not be used to identify, exclude or monitor anyone. This is an exploratory study, not a validated biometric system.
- **40 people is a small and narrow sample.** All were photographed under similar conditions, so nothing here says how the method behaves on other people or cameras.
- **Our descriptions are observations, not causes.** What seems to separate groups (lighting, head angle, glasses) comes from looking at the photos; we did not test it.
- **Our weakest group is C12**, with a mean silhouette of only 0.021. We would not defend it.
- **A high purity or stability score does not, on its own, show that a model recognises people.**

Face grouping can be used to organise photos, control access or watch people. People should give meaningful consent, know why their photos are used and for how long, and be able to contest decisions made about them.

## Repository

```
├── data/
│   ├── pixels.npy            the 400 photos, shuffled (400 × 4096)
│   └── identity_labels.npy   who is in each photo, opened only at grading
├── figures/
│   └── eigenfaces.png        the first 16 components
├── notebook.ipynb            the eight phases, each decision written before its code
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Run all cells on a fresh kernel. The notebook works **offline** from `data/`, takes about a minute, and writes every figure to `figures/` and every table to `results/`. Seeds are fixed; on another computer the last digits of a few numbers (K-means peak, stability) can differ slightly, while the chosen model and the grading stay the same.

## Data

AT&T Laboratories Cambridge / ORL Olivetti Faces, loaded with scikit-learn's [`fetch_olivetti_faces`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html).
