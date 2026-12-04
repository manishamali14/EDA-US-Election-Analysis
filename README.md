# US Election Analysis (1976 to 2020)

## Project Overview

This is my exploratory data analysis project on U.S. Presidential and Senate elections from 1976 to 2020. I picked this topic because I was curious to see how voting in the U.S. has changed over the years and whether elections are really getting more divided.

I wanted to answer four questions:

* How did the vote share of each party change in presidential elections?
* How often did a state vote for one party for President and a different party for Senate?
* Are presidential races in states getting closer or more one sided?
* How did Senate seats change between Democrats and Republicans?

The data is from the MIT Election Data and Science Lab and has state level results for every candidate. The repo has:

* `EDA US election analysis` with all my code, analysis and charts
* `1976-2020-president.csv` (4,287 rows) and `1976-2020-senate.csv` (3,629 rows)
* `images/` with the charts used in this README

## Requirements

* Python 3
* Pandas and Matplotlib (`pip install pandas matplotlib notebook`)
* Jupyter Notebook or Kaggle

To run it, clone this repo, change the file path in the first code cell to where the CSV files are, and run all cells.

## Tools and Technologies

* Python
* Pandas for cleaning and analysis
* Matplotlib for charts
* Jupyter Notebook and Kaggle to run the code
* GitHub to share the project

## Process

### Step 1: Looking at the data
First I checked the size of both files, the missing values in each column and if there were any duplicate rows.

### Step 2: Cleaning the data
This part took the most time. Here is what I did:

* Made the column names lowercase and removed extra spaces from the text
* Dropped the notes column since it was completely empty
* Changed writein to True/False
* Filled the missing party_detailed values using party_simplified, and set the 3 missing writein values to False
* Kept the rows with no candidate name because they are just grouped "other" votes, but I flagged them so they never get picked as a winner
* Kept only general elections and runoffs in the Senate data
* Removed 32 Georgia first round rows from 1992, 2008 and 2020, because those races were decided by a runoff
* Counted the January 2021 Georgia runoffs as 2020
* Fixed the Wyoming 2020 Senate race where the party labels were swapped
* Checked for duplicates, negative votes and vote totals that did not match (I did not find any)

I did not drop any rows just because of missing values.

### Step 3: Analysis
After cleaning, I looked at presidential vote share by party, split ticket voting, the median winning margin in presidential races, and Senate seat share by party.

## Insights

### Presidential vote share
Republicans had their best year in 1984 with 58.5% of the vote, and Democrats had theirs in 2008 with 52.8%. Third parties only really mattered in 1980, 1992 and 1996. In 1992 they got almost 20% of the vote.

![Presidential Vote Share](images/presidential_vote_share.png)

### Split ticket voting
This was the most interesting part for me. In 1984, 54.5% of Senate races were won by a different party than the one that won the state for President. By 2016 this dropped to 0%, and in 2020 the only case was Maine. So people now mostly vote for the same party for both.

![Split Ticket Voting](images/split_ticket_voting.png)

### Winning margins
The median winning margin in a state went up from 8.2% in 1992 to 17.1% in 2016. That means most states are not close anymore. The closest race in the data was Florida in 2000, which was decided by less than 0.01%.

![Median Winning Margin](images/median_winning_margin.png)

### Senate races and seats
Each election had between 33 and 37 Senate races, with more in years that had special elections like 2010 and 2014. Senate results change a lot between elections because only about a third of the seats are up each time. Democrats won 23 of 33 races in 2012, and just two years later Republicans won 24 of 36.

![Senate Seat Share Difference](images/senate_seat_share_difference.png)

### Overall
Voters in the U.S. have become more loyal to one party, and there are fewer states that are actually competitive.

## Recommendations

* Campaigns should focus their time and money on the few close states, since most states are now won by big margins.
* Since split ticket voting has almost disappeared, a state's presidential result is a good starting point for predicting its Senate race.
* Third parties rarely change the result, so they matter mostly in unusual years like 1992.
* For Senate control, it is important to look at which seats are up in that cycle, because results swing a lot from one election to the next.

## Future Improvements

* Add the 2022 and 2024 elections
* Use county level data to compare cities and rural areas
* Use electoral votes along with the popular vote
* Make interactive maps with Plotly or Tableau

## Author

**Manisha Mali**

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
