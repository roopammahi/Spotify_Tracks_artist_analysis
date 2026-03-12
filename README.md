# Spotify_Tracks_artist_analysis
Here's a quick overview of our session for this project:

We began by loading two datasets, artists.csv into df1 and tracks.csv into df2.

Next, we performed extensive data cleaning on both DataFrames:

For df1 (artists data), we handled missing values (filling with medians or placeholders) and crucially processed the genres column, converting string representations of lists into actual Python lists.
For df2 (tracks data), we handled missing values (filling 'name' with 'Unknown Track') and verified data types.
Then, we merged df1 and df2 into merged_df to enable combined analysis. This involved parsing and exploding the id_artists column in df2 and addressing any new missing values that arose from the merge.

Following that, we conducted graphical analysis:

For df1, we visualized the distributions of artist popularity and followers, and analyzed the top genres with bar and donut charts.
For df2, we explored the distributions of track popularity, duration, and various key audio features through histograms.
Finally, we performed a correlation analysis on merged_df, identifying numerical columns, computing a correlation matrix, and visualizing it with a heatmap. We also specifically examined the correlation between popularity_track and popularity_artist, and created a scatter plot to visualize the relationship between danceability and valence.

Overall, the session has covered data loading, comprehensive cleaning, merging, and detailed exploratory data analysis using various visualizations and statistical methods. Both datasets are now prepared and well-understood.
