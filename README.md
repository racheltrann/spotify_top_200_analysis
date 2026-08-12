# Spotify Top 200 Charts: What Makes a Song a Megahit?

This project is an end-to-end exploratory data analysis of Spotify's weekly Top 200 charts across the US, Canada, and Mexico (Feb 2021 – Jul 2022). I used it to practice the full data analysis workflow: cleaning messy real-world data, deduplicating and merging DataFrames, building visualizations, engineering features, and defining custom business logic (like what actually counts as a "megahit").

**Tools:** Python, `pandas`/`babypandas`, `NumPy`, `Matplotlib`

**What I explore:**
- How to define a "song" in a messy dataset where the same track can have multiple IDs, versions, and artist credits
- How audio features (danceability, energy, tempo, etc.) relate to a song's tempo and title
- How the "age" of chart-topping songs has changed over time
- What separates a genuine megahit from an average chart entry, based on chart performance and audio characteristics

## Repo Structure

```
├── Midterm_Project_Portfolio.ipynb   # main analysis notebook
├── data/
│   ├── weekly_charts.csv             # raw weekly top-200 chart data
│   └── songs.csv                     # cleaned, deduplicated song-level data
└── images/
    ├── banner.jpg
    └── pitch-class.png
```

## Running This Notebook

1. Clone this repo (or download it as a ZIP)
2. Make sure `data/` and `images/` stay in the same folder as the notebook
3. Open `Midterm_Project_Portfolio.ipynb` in Jupyter and run all cells top to bottom

**Note:** the interactive song-explorer widget in Section 4 uses `ipywidgets` and only renders in a live Jupyter session — it won't display on GitHub's static notebook viewer.
