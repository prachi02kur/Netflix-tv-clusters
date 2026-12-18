# Netflix-tv-clusters
# Can five plain numbers sort a TV catalogue?

A small curiosity project: if you ignore titles, descriptions and genre labels, and look at only **five numbers** per TV show, do the shows still fall into natural groups?

Short answer: **yes, five usable groups, but they overlap rather than sit in clean islands.** The notebook walks through how I got there, where the data fought back, and how far the result can be trusted.

![What makes each group different](images/03_group_profiles.png)

## The idea

Streaming catalogues are huge, and tagging every title by hand ("Comedy", "Kids' TV") is slow work. I wanted to see how much structure is hiding in a few plain numbers, with no human labels at all.

The five numbers per TV show (2,408 shows):

| Number | Meaning |
|---|---|
| `seasons` | how many seasons it has |
| `release_year` | the year it came out |
| `maturity` | age level: 0 kids, 1 parental guidance, 2 teens, 3 adults |
| `n_genres` | how many genres it is listed under (the *count* only, never the names) |
| `n_countries` | how many countries made it |

Genre tags are never used to build the groups. One tag, "Kids' TV", is used *afterwards* as an answer key.

## What I found

### 1. Raw numbers mislead; scaling matters
Clustering on the raw columns just sorts shows by release year, because year has a far bigger spread than the others (about 5.7 vs about 0.5 for number of countries). The groups say more about units than about shows. Standardising every column fixes it.

![Spread of raw columns](images/01_why_scaling.png)

### 2. There is no obvious "right" number of groups
The elbow plot has no sharp corner, so choosing k is a judgement. I went with **5**: at 4, two different kinds of adult show get merged; at 6, the extra group is only 43 shows.

![Elbow plot](images/02_elbow.png)

### 3. The five groups

| Group | Shows | What stands out | My name for it |
|---|---|---|---|
| 0 | 1,060 | most genres (3.0), teen/adult, about one season | Multi-genre one-season shows |
| 1 | 603 | only 1.7 genres, teen/adult, about one season | Single-genre one-season shows |
| 2 | 530 | lowest maturity (0.3); 66.4% carry the "Kids' TV" tag | Kids' shows |
| 3 | 149 | 6.5 seasons on average, older releases | Long-running series |
| 4 | 66 | 3.5 countries on average | International co-productions |

The "Kids' TV" tag was never given to the algorithm, yet 66.4% of group 2 has it, against 0.0% to 8.7% in most other groups (group 4 is the other exception at 51.5%, since many co-productions are kids' shows too).

### 4. A second method mostly agrees
I re-grouped the shows with hierarchical (Ward) clustering, which builds a tree by repeatedly merging the two closest groups, and compared the two methods.

![Dendrogram](images/04_dendrogram.png)

| K-Means group | Shows landing in the matching Ward group |
|---|---|
| 0 Multi-genre | 98.3% |
| 1 Single-genre | 86.1% |
| 2 Kids' shows | 78.1% |
| 3 Long-running | 90.6% |
| 4 Co-productions | 98.5% |

![Where the two methods put each show](images/05_methods_agree.png)

The **co-production** group is the most solid. The **kids' group is the blurriest**: roughly one in five of its shows is pulled into other groups by the second method. The silhouette score is 0.33, which fits the picture of overlapping regions rather than separate islands.

### 5. `n_countries` earns its place, but only in one spot
Re-running without it barely moves the big groups (sizes 1,080 / 602 / 536 / 133 / 57 instead of 1,060 / 603 / 530 / 149 / 66). Its real job is to carve out the small co-production group.

## What the groups are good for, and what they are not

**Good for:** browsing rows (for example a kids' shelf with no manual tagging), placing a brand-new show into a group before anyone has watched it, and describing how the catalogue is made up.

**Not good for:** judging quality or popularity (none of the numbers measure it), real genre labels, firm decisions about borderline shows, or any claim about how a streaming service really organises its catalogue. This is an experiment on a public dataset, nothing more.

## Run it yourself

**On Colab:** open `netflix_tv_clusters.ipynb` from GitHub (File, Open notebook, GitHub tab), run all cells and upload `netflix_titles.csv` when asked.

**Locally:**
```bash
git clone https://github.com/<your-username>/netflix-tv-clusters.git
cd netflix-tv-clusters
pip install -r requirements.txt
# put netflix_titles.csv in the data/ folder (see data/README.md)
jupyter notebook netflix_tv_clusters.ipynb
```

Everything uses a fixed seed (`42`), so the numbers above should reproduce exactly.

## Project layout

```
netflix-tv-clusters/
├── README.md
├── netflix_tv_clusters.ipynb   # the full walkthrough, with code and charts
├── requirements.txt
├── data/                       # put netflix_titles.csv here
└── images/                     # charts used in this README
```

## Tools

Python, pandas, NumPy, scikit-learn (K-Means, Ward clustering, silhouette), SciPy (dendrogram) and Matplotlib.

## What I would try next

- Add viewing data (watch time, completion) so groups can say something about engagement.
- Try soft clustering, where each show gets a probability for every group instead of one hard label.
- Cluster the text descriptions and compare with the number-only groups.
