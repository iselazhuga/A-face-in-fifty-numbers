# A Face in Fifty Numbers

**Project 5 · What is in here? · Group C · Olivetti faces** · Holberton School Albania, Machine Learning Program

**What we found.** We took the Olivetti faces (400 grayscale photographs of 40 people, 64 × 64 pixels) and asked, without using the identity labels, what structure is in them. PCA keeps 87.4% of the variance with 50 components, so each photograph goes from 4,096 numbers to 50 and can still be rebuilt recognisably. In those 50 numbers we compared K-means, Ward and a Gaussian mixture. The elbow, BIC and silhouette disagreed (55, 2 and about 135), and the small-k split only separated darker from brighter photos, so we kept Ward with k = 135, whose stability over 60 pairs of 80% subsamples is 0.899 ± 0.026 (0.895 at 134, 0.900 at 136). Only after locking that choice did we open the labels: 97.25% purity and 124 of 135 groups hold a single person, but none of the 40 people has all ten photos in one group; each person is split into 2 to 6 groups (identity ARI 0.413). The method found photographs that look alike, in light and pose, not people.

**What we would not claim.** These groups are not identities, and they must not be used to identify, exclude or monitor anyone; this is an exploratory study, not a validated biometric system. The data has only 40 people photographed under similar conditions, so nothing here says how the method behaves on other people or cameras. Our descriptions of what separates groups (lighting, head angle, glasses) are observations from the contact sheets, not tested causes, and the weakest group, C12, has a mean silhouette of only 0.021. A high purity or stability score does not by itself show that a model recognises people.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Run all cells on a fresh kernel. The notebook works offline from `data/` (`pixels.npy` holds the shuffled photographs and `identity_labels.npy` the people, opened only at the grading step). It takes about a minute and writes the figures to `figures/` and the tables to `results/`. Seeds are fixed; on a different computer the last digits of a few numbers (K-means peak, stability) can differ slightly, while the chosen model and the grading stay the same.

Data: AT&T/ORL Olivetti Faces via scikit-learn, `fetch_olivetti_faces`.
