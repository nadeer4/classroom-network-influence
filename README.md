# Who Spreads the Word? Finding the Influencers in a Classroom Friendship Network

A publisher wants two students to promote a new textbook to their class. The obvious pick is the two most popular students, **but that turns out to be the wrong choice.** This project uses network analysis on a 25-student friendship network to find who is popular, who connects separate groups, how fast news travels, and who gets left out. It then tests the best pair of promoters under different assumptions about word of mouth.

**Tools:** Python · NetworkX · pandas · NumPy · SciPy · matplotlib

![Friendship network with three friend groups](images/network_communities.png)

## Key findings

**1. Popular isn't the same as well-placed.**
Nora and Yves have the most friends and rank first on every measure. Below them, popularity and influence come apart. David (7 friends) and Frank (6) bridge the class more than Chloe, Grace and Zelda (8 each), because their friendships reach into different groups. Mike and Emma have only 3 friends each, but they are the only links to the two most isolated students.

![Popularity vs bridging](images/popular_vs_bridge.png)

**2. The class splits into three friend groups.**
Louvain community detection finds two groups of 11 and a small group of 3 (modularity 0.40, identical across random seeds). 85% of friendships stay inside a group. Nora alone holds 4 of the 7 friendships between the two large groups.

**3. Who starts a rumour decides how fast it spreads.**
If news moves one friendship per hour, a rumour started by Nora reaches the whole class in 3 hours. One started by Ben takes 5. Ben and Leah each have a single friend, so they are the last to hear anything, and they miss it entirely if that friend doesn't pass it on.

![Rumour spread by starting student](images/rumour_spread.png)

**4. The best promoter pair depends on how word of mouth works, and Frank + Quinn hold up either way.**

| | Frank + Quinn | David + Quinn | Nora + Yves (most popular) |
|---|---|---|---|
| Hours to reach the whole class (everyone passes it on) | **2** | **2** | 3 |
| Shared friends (wasted overlap) | 1 | 0 | 4 |
| Share of all 300 pairs beaten when news is passed on 20% / 30% / 50% of the time | **92% / 92% / 59%** | 84% / 81% / 49% | 95% / 85% / 35% |

- An **exhaustive search over all 300 pairs** shows that only Frank + Quinn and David + Quinn reach every student within 2 hours. Nora and Yves are friends and share 4 friends, so much of their reach is duplicated.
- An **independent cascade simulation** (5,000 runs per scenario, with the same random draws for every pair) relaxes the "everyone passes it on" assumption. When news is rarely passed on, direct reach matters most and Nora + Yves come out slightly ahead. Frank + Quinn stay near the top in every scenario.

![Promoter pairs compared](images/promoter_pairs.png)

**5. Attendance tracks friendship, and gender doesn't.**
Students who attend more sessions have more friends (Spearman ρ = 0.65, p < 0.001) and bridge more (ρ = 0.54). Friendships don't cluster by gender: 33 of 66 are same-gender, close to the ~32 expected by chance (permutation test, p = 0.37).

## Recommendations

1. **Seed a message with two connectors in different friend groups, not the two most popular students.** Frank + Quinn reach the whole class in 2 hours and hold up when word of mouth is patchy.
2. **Watch the gatekeepers.** Ben and Leah depend on one friend each. Anything important should reach them directly.
3. **Use attendance as an early warning.** Low attendance goes with social isolation, so it's a cheap flag for students who may be missing out.

## Approach

| Stage | What was done |
|---|---|
| Network | Built an undirected graph from a 25 × 25 adjacency matrix and checked it was symmetric with no self-loops. Attached gender and attendance to each student. |
| Structure | Density, transitivity, average path length, diameter, center and periphery. |
| Centrality | Degree, betweenness, closeness and eigenvector centrality, with a comparison of where they disagree. |
| Communities | Louvain community detection, a stability check across 20 random seeds, and cross-group friendships. |
| Spread | Deterministic "one hop per hour" spread from every starting student, plus shortest routes to an isolated student. |
| Promoter choice | Exhaustive search over all 300 pairs, then an independent cascade simulation (live-edge form, common random numbers) at p = 0.2, 0.3 and 0.5. |
| Attributes | Permutation test and assortativity for gender clustering, and Spearman correlation between attendance and centrality. |

## Limitations

- **One snapshot of a small class.** Friendships change, and 25 students is a small sample for statistical tests.
- **Friendship is yes/no.** There's no measure of how strong a friendship is or who would actually pass news to whom.
- **Simple spreading models.** Both models treat every friendship as equally likely to carry news.
- **Correlation, not cause.** Attendance and friendship move together, but the data can't say which drives which.
- **Gender coding is inferred** from names, because the file labels it only as 0/1.

## How to run

```bash
git clone https://github.com/nadeer4/classroom-network-influence.git
cd classroom-network-influence
pip install -r requirements.txt
jupyter notebook classroom_network_influence.ipynb
```

Running the notebook regenerates every figure in `images/`.

## Repository structure

```
├── classroom_network_influence.ipynb   # Full analysis
├── data/
│   ├── friendships.csv                 # 25 × 25 adjacency matrix (1 = friends)
│   └── students.csv                    # Name, gender (0/1), sessions attended
├── images/                             # Figures used in this README
└── requirements.txt
```

## About this project

A personal project exploring how a student's position in a social network shapes their influence: who hears news first, who gets left out, and who is worth reaching when you can only reach a few. It goes beyond standard centrality rankings with community detection, an exhaustive search for the best promoter pair, cascade simulations under different word-of-mouth assumptions, and an analysis of how attendance and gender relate to network position.
