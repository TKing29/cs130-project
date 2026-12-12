# Data Source(s)

- The project uses the `video_games.csv` dataset.
- The dataset contains information about 1,212 video games and 36 columns.
- The information includes game titles, genres, gaming consoles, review scores, sales, prices, and release years.

# Data Preparation/Cleaning

- Loaded the CSV file into Python using the `csv` library.
- Converted the data into a pandas DataFrame for analysis.
- Replaced empty values with missing-value markers.
- Converted review scores, sales, used prices, and release years into numeric values.
- Checked the dataset for missing information. The publisher column had 264 missing values.
- Separated games with multiple genres so they could be included in each genre category.
- Created graphs comparing sales by console, review scores and sales, and sales by genre.

# Assumptions

- Each row in the dataset represents one video game.
- The sales values can be compared across games and consoles.
- Games with multiple genres can be included in each of their listed genres.
- Average sales can be used to compare the performance of different consoles and genres.

# Limitations

- The dataset only covers games released between 2004 and 2008.
- There are 264 missing publisher entries.
- Some games have much higher sales than others, which can affect average sales.
- The relationship between review scores and sales does not prove that higher review scores cause higher sales.
- The dataset does not clearly explain the units used for sales.
- The findings may not represent video games released in other years.
