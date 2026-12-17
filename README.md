# IPL 2022 Data Analysis (Capstone Project)

Exploratory data analysis of 74 matches from the 2022 Indian Premier League season, using Python.

## Questions explored

**Team and match trends**
- Which team won the most matches?
- What did teams choose after winning the toss?
- How often did the toss winner also win the match?
- Were more matches won by runs or by wickets?
- Which venues hosted the most matches?

**Player performance**
- Who won the most Player of the Match awards?
- Which players scored the most runs in match-top-scoring innings?
- Which bowlers took the most wickets in match-best bowling spells?

## Key findings

- The toss winner won the match 48.65% of the time.
- The biggest win by runs was by Chennai (91 runs).
- Quinton de Kock made the highest individual score.
- Jasprit Bumrah had the best bowling figure (5 wickets for 10 runs).

## Dataset

`IPL.csv` has one row per match and 20 columns, including date, venue, teams, toss result, innings scores, winner, margin, top scorer and best bowler. It has no missing values.

## Tools used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run

1. Clone or download this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Keep `IPL.csv` in the same folder as the notebook.
4. Run `jupyter notebook`, open `IPL capstone.ipynb` and run all cells.
