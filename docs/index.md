---
layout: album-guide
title: My Favorite Albums
description: User guides, R setup instructions, and CSV and function references for the My Favorite
  Albums Shiny app.
summary: The My Favorite Albums web app displays annual album rankings, artist comparisons, and
  highly rated albums with no vinyl ownership mark.
---

## Album rankings and ratings
{: id="album-rankings" class="topic-heading" }

For music fans
{: class="audience" }

My Favorite Albums is an R Shiny app built around a collection of ranked albums. Each record represents one album in one year’s list. The app groups and filters those records so you can browse the same collection by year, artist, rating, or vinyl ownership.

### Rank and rating
{: id="rank-and-rating" }

**Rank** is an album’s place in its year’s ordered list. The first-place album has rank 1. **Rating** is the score recorded for the album on a scale of 1 to 10. Radiohead’s *OK Computer*, for example, ranked first in 1997 and received a rating of 10. The yearly views use rank. The Artist Comparison chart and Vinyl tab use rating.

The results reflect the albums, scores, and ownership marks in the collection. The artist average uses the records included in the selected view. Favorite Artists can exclude EPs and live recordings before calculating the count and the average.

### What each tab shows
{: id="app-tabs" }

| Tab | What you can see |
| --- | --- |
| Home | Album count, artist count, and the artist with the most ranked entries. |
| Number One Albums | Albums ranked first across a year range. |
| Top Albums by Year | All available entries for one year in ranking order. |
| Artists’ Albums | One artist’s album titles, years, ratings, count, and average. |
| Favorite Artists | Up to 15 artists with the highest average ratings who meet the minimum album count. |
| Artist Comparison | Two artists’ album ratings plotted by year. |
| Vinyl | Albums that meet a rating cutoff and have a blank vinyl ownership field. |
{: aria-label="Web app tabs" }

[Web app instructions](#use-the-app)
{: class="related" }

## Explore albums and artists
{: id="use-the-app" class="topic-heading" }

For music fans
{: class="audience" }

Open My Favorite Albums in a web browser. When the **Home** tab and welcome message appear, choose a tab below the app title. [Open the web app](https://cholstro.shinyapps.io/shiny-music/).

- [Number-one albums](#number-one)
- [Yearly rankings](#year-rankings)
- [Artist lookup](#artist-lookup)
- [Artist comparison](#artist-comparison)
- [Favorite artists](#favorite-artists)
- [Vinyl search](#vinyl-search)
{: class="jump-list" aria-label="Web app tasks" }

### Find number-one albums across years
{: id="number-one" class="task-heading" }

1. Open **Number One Albums**.
1. Move the handles under **Choose the Years** to set the first and last years. Try **1993** through **1997**.
1. Read the updated table below the slider. The example gives five entries, ending with Radiohead’s *OK Computer*.

{% include album-screenshot.html image="years" %}

**1.** Set both year handles. **2.** The matching albums appear automatically.
{: class="figure-caption" }

### View the full rankings for a year
{: id="year-rankings" class="task-heading" }

1. Open **Top Albums by Year**.
1. In **Choose a year**, select **1997**.
1. Select **Submit**. Find *OK Computer* at the top, then read down the table for the rest of the year’s rankings.

### Look up an artist’s albums and average rating
{: id="artist-lookup" class="task-heading" }

1. Open **Artists’ Albums**.
1. In **Choose a band or artist**, select **Vampire Weekend**.
1. Select **Submit**. The table lists release titles, years, and ratings. Below it, the app shows five ranked albums and an average rating of 9.20 for this artist.

{% include album-screenshot.html image="artist" %}

**1.** The total and average appear below the album table.
{: class="figure-caption" }

### Compare two artists’ ratings over time
{: id="artist-comparison" class="task-heading" }

1. Open **Artist Comparison**.
1. Set **First band or artist** to **Vampire Weekend** and **Second band or artist** to **Fleet Foxes**.
1. Read years on the horizontal axis and ratings on the vertical axis. Match each artist to the color in the legend.
1. Hover over the Vampire Weekend point at **2013**. Its label shows *Modern Vampires of the City* and a rating of **10**.

{% include album-screenshot.html image="comparison" %}

**1.** The tooltip identifies the release behind a plotted point.
{: class="figure-caption" }

### Find artists with high average ratings
{: id="favorite-artists" class="task-heading" }

1. Open **Favorite Artists**.
1. Set **Minimum number of albums** to **5**.
1. Keep **Exclude EPs and Live Albums** checked. Clear the checkbox to count those releases in the calculation.
1. Select **Submit**. Read **Rating** for the average and **NumAlbums** for the qualifying album count. Vampire Weekend appears with five albums and a rating of 9.20.

### Find highly rated albums with no vinyl ownership mark
{: id="vinyl-search" class="task-heading" }

1. Open **Vinyl**.
1. In **Select which albums to display**, choose **9 and higher**.
1. Select **Submit**. The table includes albums with ratings of 9 or 10 and a blank vinyl ownership field. The example includes Cornershop’s *When I Was Born for the Seventh Time*, rated 10.

{% include album-screenshot.html image="vinyl" %}

**1.** Choose the rating cutoff. **2.** Select Submit to show the matching albums.
{: class="figure-caption" }

If a result is missing, see [FAQ and glossary](#faq).
{: class="related" }

## How the Shiny app works
{: id="app-structure" class="topic-heading" }

For R developers and data contributors
{: class="audience" }

`app.R` loads the packages and sources the project files. At startup, `app_ui.R` reads the `data/album-rankings.csv` file into an R data frame called `album_data`. The dataset supplies the artist and year choices in the interface as well as the records available to the analysis functions.

When someone changes an input, `app_server.R` connects the selection to an R function. For example, the **Vinyl** menu supplies a rating cutoff, and `missing_vinyl()` returns the matching album rows for the table. Number One Albums and Artist Comparison follow input changes directly. The other analysis views run from their **Submit** controls.

The app looks up artists by their exact names in the dataset. Consistent spelling and spacing keep an artist’s entries together across tables and charts. The data frame is populated at startup, so edits appear after the CSV is saved and the local app restarts.

### Source file map
{: id="file-map" }

| Area | Source |
| --- | --- |
| Package and source file loading | [`app.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app.R) |
| Menus, labels, sliders, and table layout | [`app_ui.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app_ui.R) |
| Connections between app inputs and outputs | [`app_server.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app_server.R) |
| Filters, calculations, and plots | [Feature files in the R function reference](#r-reference) |
| Album records and their flags | [`data/album-rankings.csv`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/data/album-rankings.csv) |
{: aria-label="App source file map" }

[Local setup instructions](#local-setup)
{: class="related" }

## Run and maintain the app
{: id="maintain-the-app" class="topic-heading" }

For R developers and data contributors
{: class="audience" }

- [Local setup](#local-setup)
- [Edit an album record](#edit-data)
- [Add a Vinyl cutoff](#add-vinyl-cutoff)
- [Check a change](#check-changes)
{: class="jump-list" aria-label="Contributor tasks" }

### Run the app locally
{: id="local-setup" class="task-heading" }

Install Git and R. Run the R commands in the RStudio Console or another R session.

1. Open a terminal where you keep your projects and clone the app.

   ```bash
   git clone https://github.com/UW-Example-Student/MyFavoriteAlbums.git
   ```

1. In R, replace the sample path with the path to the cloned folder. Confirm that the file check returns `TRUE TRUE`.

   ```r
   setwd("/path/to/MyFavoriteAlbums")
   file.exists("app.R", "data/album-rankings.csv")
   ```

1. Install the packages if they are missing. If R asks for a CRAN mirror, choose one to download the packages.

   ```r
   install.packages(c("shiny", "dplyr", "ggplot2", "plotly"))
   ```

1. Start the app from the same R session. When R prints **Listening on**, the app should open in your browser. You can also open the displayed address directly.

   ```r
   shiny::runApp(launch.browser = TRUE)
   ```

### Add or edit an album record
{: id="edit-data" class="task-heading" }

1. Open `data/album-rankings.csv` in a text editor or an editor that can save CSV. Keep the existing header.

1. Add one row or edit the existing row for the album. To try the sample record, use a year that has no rankings in your copy. In the example dataset, 2026 is available.

   ```csv
   2026,1,"Example Album, Vol. 1",Sample Artist,9,,,
   ```

1. Save the CSV. Stop the running app and run `shiny::runApp(launch.browser = TRUE)` again to reload the file.

1. Open **Top Albums by Year**, select the record’s year, and select **Submit**. Confirm the title, artist, and ranking. If you used the sample record, remove it and restart the app.

Check the [CSV field reference](#csv-reference) for valid flags and examples of blank fields.
{: class="related" }

### Add a rating option to the Vinyl tab
{: id="add-vinyl-cutoff" class="task-heading" }

The `vinyl_rating` menu sends its selected value to `missing_vinyl()`. The function already accepts a minimum rating, so you can add **6 and higher** through the menu choices.

1. Open `app_ui.R` and find the `selectInput()` call with `"vinyl_rating"` as its first argument.

1. Replace its choices vector with the one below. Keep the input ID and label so the server still receives the selection.

   ```r
   c(
     "Only 10 ratings" = 10,
     "9 and higher" = 9,
     "8 and higher" = 8,
     "7 and higher" = 7,
     "6 and higher" = 6
   )
   ```

1. Save `app_ui.R` and restart the app. Open **Vinyl**, choose **6 and higher**, and select **Submit**. Verify that the table includes eligible albums rated 6 and that every result meets the cutoff.

### Check the app after a change
{: id="check-changes" class="task-heading" }

1. Exercise the part you changed. For a data edit, look up the updated album by year and artist. For the Vinyl change, compare **6 and higher** with **9 and higher**. Only the broader cutoff includes eligible ratings of 6, 7, and 8.
1. Open a tab you did not change, such as **Artists’ Albums**. Choose an artist and select **Submit** to confirm the results still appear.
1. Check the R Console for errors. If a file is missing, run `getwd()` and verify the path from [local setup](#local-setup). If an entry is missing, review its year, exact artist spelling, and CSV field count, then save and restart.

For a data edit, compare the **Home** album count with `nrow(read.csv("data/album-rankings.csv"))` from the project folder after stopping the local app.
{: class="inline-note" }

Look up [CSV fields](#csv-reference) or [R function inputs and outputs](#r-reference).
{: class="related" }

## CSV field reference
{: id="csv-reference" class="topic-heading" }

For data contributors
{: class="audience" }

`data/album-rankings.csv` contains one album entry per row. The header below shows the eight columns in file order.

### Required header and fields
{: id="csv-fields" }

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
```

| Column | Format | Meaning |
| --- | --- | --- |
| `Year` | Four-digit integer | The year covered by the rankings, such as `1997` |
| `Ranking` | Positive integer | The album’s place in that year’s ordered list, with `1` for the first-place album |
| `Album` | Text | The album title shown in results |
| `Artist` | Text | The displayed artist name, with the same spelling and spacing across that artist’s rows |
| `Rating` | Number | The recorded score on a scale of 1 to 10, with whole numbers from `6` to `10` in the supplied data |
| `Vinyl` | `v` or blank | A lowercase `v` for an owned copy or a blank value for an album without an ownership mark |
| `EP` | `EP` or blank | An uppercase `EP` for an extended play release |
| `Live` | `Live` or blank | A `Live` flag for a live recording |
{: aria-label="Fields in album-rankings.csv" }

### Example rows
{: id="csv-examples" }

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
2026,1,"Example Album, Vol. 1",Sample Artist,9,,,
2026,2,Short Set,"Example Artist, Jr.",8,v,EP,
```

Values in `Album` and `Artist` are enclosed in double quotes when they contain a comma. Within a quoted field, two double quotes represent one literal double quote. Delimiters are required for blank fields, including any at the end of a row.

The first example matches the Vinyl tab’s **9 and higher** filter because its rating is 9 and its `Vinyl` field is blank. The second example has an ownership mark. Its `EP` flag excludes it from Favorite Artists when **Exclude EPs and Live Albums** is selected.

CSV edits appear after the file is saved and the local app is restarted.

[Data editing instructions](#edit-data) and [source CSV](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/data/album-rankings.csv)
{: class="related" }

## R function reference
{: id="r-reference" class="topic-heading" }

For R developers
{: class="audience" }

These functions use `album_data`, the R data frame that `app_ui.R` loads from the project CSV file. The examples assume that R’s working directory is the app repository and that the `shiny`, `dplyr`, `ggplot2`, and `plotly` packages are installed.

### Analysis functions
{: id="analysis-functions" }

| Function | Arguments | Result | Source |
| --- | --- | --- | --- |
| `number_one_album()` | `var.startyear`, `var.endyear`<br>First and last years, inclusive | `Year`, `Album`, and `Artist` for albums ranked first in the selected years | [`number_one_albums.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/number_one_albums.R) |
| `year_albums()` | `year.var`<br>One year | `Ranking`, `Album`, and `Artist` in rank order | [`albums_by_year.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_year.R) |
| `albums_by_bands()` | `band.var`<br>One exact artist name | `Album`, `Year`, and `Rating` in year order | [`albums_by_band.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_band.R) |
| `band_album_count()`<br>`band_mean_rating()` | `band.var`<br>One exact artist name for each function | Formatted text with the album count or the mean rating to two decimal places | [`albums_by_band.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_band.R) |
| `favorite_bands()` | `min_albums.var`, `live_ep.var`<br>Minimum album count and a logical flag that excludes EPs and live albums when `TRUE` | `Artist`, mean `Rating`, and `NumAlbums` for up to 15 artists in descending mean-rating order | [`fav_bands.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/fav_bands.R) |
| `band_album_comparison_chart()` | `var.artist1`, `var.artist2`<br>Two exact artist names | An interactive Plotly chart of album ratings by year | [`compare_bands.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/compare_bands.R) |
| `missing_vinyl()` | `missing_vinyl_rating.var`<br>Inclusive minimum rating | `Album`, `Artist`, and `Rating` for albums with a blank vinyl ownership field, in descending rating order | [`vinyl.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/vinyl.R) |
{: class="functions" aria-label="R function arguments and results" }

### Example calls
{: id="r-examples" }

```r
source("app.R")

rankings_1997 <- year_albums(1997)
head(rankings_1997, n = 1)

band_mean_rating("Vampire Weekend")

vinyl_candidates <- missing_vinyl(9)
head(vinyl_candidates, n = 1)
```

`year_albums(1997)` takes a year, and `missing_vinyl(9)` takes a minimum rating. Each function returns a table. In each `head()` call, `n = 1` limits the preview to the first row of the returned table.

The examples show *OK Computer* at rank 1, Vampire Weekend’s average rating of 9.20, and Cornershop’s *When I Was Born for the Seventh Time* with a rating of 10.

[Source file map](#file-map) and [application entry point](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app.R).
{: class="related" }

## FAQ and glossary
{: id="faq" class="topic-heading" }

For users and developers
{: class="audience" }

### Frequently asked questions

#### Which tabs require Submit before showing results for the first time?
{: id="submit" }

The first results in **Top Albums by Year**, **Artists’ Albums**, **Favorite Artists**, and **Vinyl** appear after you select **Submit**. **Number One Albums** and **Artist Comparison** update automatically when you change a selection.

#### Why is an album or artist missing?
{: id="missing-results" }

Every tab draws from the rankings dataset. An album appears only if it has a ranked entry, and an artist appears only if they have at least one ranked release. The year and artist menus use the years and exact names recorded in the file. **Favorite Artists** applies the minimum album count after any EP and live-album exclusions, then displays up to 15 qualifying artists.

#### What does a point on the Artist Comparison chart show?
{: id="chart-points" }

Each point represents one album’s recorded year and rating. Hovering over a point shows the album title, artist, year, and rating. The lines connect each artist’s recorded releases.

#### Which albums appear with the 9 and higher filter on the Vinyl tab?
{: id="vinyl-meaning" }

The **9 and higher** filter shows albums rated 9 or higher with a blank `Vinyl` field. A blank field means the album has no vinyl ownership mark in the dataset.

#### Why don’t my CSV edits appear?
{: id="csv-edits" }

The local app reads `data/album-rankings.csv` at startup. Changes appear after you save the file and restart the app. A year mismatch, inconsistent artist name, or incorrect field format can also keep a row out of the expected result. [CSV fields](#csv-reference).

#### Why does the app fail to start locally?
{: id="local-startup" }

The local setup uses the app repository as R’s working directory and requires the four packages listed in the setup instructions. `getwd()` shows the current working directory, and the R Console identifies missing packages. [Local setup instructions](#local-setup).

#### What should I include in a bug report?
{: id="report-a-problem" }

A bug report includes the tab name, your selections, the expected result, and what the app displayed. For a local copy, useful details include any R Console error and whether the CSV was edited. [Report an app issue](https://github.com/UW-Example-Student/MyFavoriteAlbums/issues).

### Glossary
{: id="glossary" }

- **Rank.** An album’s position in its year’s list. Rank 1 is the top entry.
- **Rating.** The score recorded for an album on a scale of 1 to 10. The supplied dataset uses whole numbers from 6 to 10.
- **Average rating.** The arithmetic mean of the ratings for an artist’s included album entries.
- **EP.** An extended play release. The CSV flags it with `EP`.
- **Live album.** A live recording flagged with `Live` in the CSV.
- **Vinyl ownership mark.** The lowercase `v` that marks an album as owned on vinyl in the collection.

[Tab guide](#app-tabs), [web app instructions](#use-the-app), and [local setup instructions](#local-setup)
{: class="related" }
