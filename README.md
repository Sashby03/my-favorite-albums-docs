# My Favorite Albums Reference

Look up what the web app displays, which values belong in the album CSV, or what the R functions return.

[FAQ](#frequently-asked-questions) | [CSV field reference](#csv-field-reference) | [R function reference](#r-function-reference)

## Frequently asked questions

*For music fans using the web app*

### Using the app

#### Which tabs need Submit to show the first results?

Select **Submit** to display results on **Top Albums by Year**, **Artists’ Albums**, **Favorite Artists**, and **Vinyl**. **Number One Albums** and **Artist Comparison** display results as soon as the tab opens and follow your selections.

#### Why is an album or artist missing?

Searches cover the albums in the supplied rankings. On **Artists’ Albums**, look for the name as it appears in the dataset. On **Favorite Artists**, the minimum album count applies after any EP and live album exclusions. The table shows up to 15 qualifying artists, ordered by average rating.

### Interpreting results

#### What is the difference between rank and rating?

Rank is an album’s position within its year. Rating is its recorded score. For example, Radiohead’s *OK Computer* is ranked first for 1997 and has a rating of 10.

#### What does a point on Artist Comparison show?

Each point shows an album’s rating in its listed year. Hover over a point for the title, artist, year, and rating. Vampire Weekend’s 2013 point shows *Modern Vampires of the City* with a rating of 10.

#### Which albums appear under 9 and higher on Vinyl?

The app includes albums with scores of at least 9 and no vinyl ownership mark. For example, *When I Was Born for the Seventh Time* by Cornershop qualifies with a rating of 10.

### Reporting a problem

#### What should I include in a bug report?

Include the tab name, your selections, the result you expected, and what appeared. For a local copy, include any R Console error and whether you edited the CSV.

[Open the web app](https://cholstro.shinyapps.io/shiny-music/) | [Report an issue](https://github.com/UW-Example-Student/MyFavoriteAlbums/issues)

See the **Conceptual Overview** and **Task Guide** in the course documentation set for background and step-by-step instructions.

## CSV field reference

*For data contributors editing the rankings file*

In `data/album-rankings.csv`, each data row represents one album entry in a year’s ranking. Keep the eight column names and their order as shown below. The app reads this file when it starts.

### Required header and field values

| **Field** | **Format** | **What to enter** |
| --- | --- | --- |
| `Year` | Four-digit year | The year of the ranking, such as `1997`. The app uses it in the year menu and comparison chart. |
| `Ranking` | Positive integer | The album’s position for that year. Use `1` for a number-one entry. |
| `Album` | Text | The album title displayed in results. |
| `Artist` | Text | The displayed artist name. Use the same spelling and spacing across that artist’s rows. |
| `Rating` | Number | The recorded score. The supplied file uses whole numbers from `6` to `10`. |
| `Vinyl` | `v` or blank | Use lowercase `v` for a copy marked as owned. The Vinyl tab looks for blank values. |
| `EP` | `EP` or blank | Use uppercase `EP` for an extended play release. |
| `Live` | `Live` or blank | Use `Live` for a live recording. |

### Example rows

These sample records show a quoted title and how to keep empty fields. Keep the commas for blank fields, even at the end of a row.

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
2026,1,"Example Album, Vol. 1",Sample Artist,9,,,
2026,2,Short Set,Sample Artist,8,v,EP,
```

The first row qualifies for **9 and higher** on **Vinyl**. The second has a vinyl ownership mark and is omitted from **Favorite Artists** calculations when **Exclude EPs and Live Albums** is checked.

If an edited record is missing, check the spelling and delimiters, then restart the local app to reload the file.

[Source CSV](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/data/album-rankings.csv)

## R function reference

*For R developers working with the local app*

`app.R` loads `shiny`, `dplyr`, `ggplot2`, and `plotly` and sources the listed files. `app_ui.R` reads the CSV into `album_data`, which these functions use. `app_server.R` connects the functions to the app tabs.

### Album and artist functions

| **Function and source** | **Inputs** | **Return value** |
| --- | --- | --- |
| `number_one_album()`<br>[number\_one\_albums.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/number_one_albums.R) | Start and end years, inclusive. | Returns Year, Album, and Artist for rows ranked first. |
| `year_albums()`<br>[albums\_by\_year.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/albums_by_year.R) | One year. | Returns Ranking, Album, and Artist in rank order. |
| `albums_by_bands()`<br>`band_album_count()`<br>`band_mean_rating()`<br>[albums\_by\_band.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/albums_by_band.R) | One exact artist name for each function. | Returns Album, Year, and Rating in year order. The count and mean functions return formatted text. |
| `favorite_bands()`<br>[fav\_bands.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/fav_bands.R) | Minimum album count and a logical flag. `TRUE` excludes EPs and live albums. | Returns Artist, Rating (mean), and NumAlbums for up to 15 artists, ordered by mean rating. |
| `band_album_comparison_chart()`<br>[compare\_bands.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/compare_bands.R) | Two exact artist names. | Interactive Plotly chart of ratings by year. |
| `missing_vinyl()`<br>[vinyl.R](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/vinyl.R) | Minimum rating, inclusive. | Returns Album, Artist, and Rating for blank vinyl marks, ordered by descending rating. |

### Example calls

Run these calls from the repository root with the required R packages installed.

```r
source("app.R")
head(year_albums(1997), 1)
band_mean_rating("Vampire Weekend")
head(missing_vinyl(9), 1)
```

The examples show *OK Computer* at rank 1, an average of 9.20 for Vampire Weekend, and Cornershop’s album rated 10.

[Application entry point](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/eab9c05f29abdc005dc566db389ecd6bd3904af8/app.R)
