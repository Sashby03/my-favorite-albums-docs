---
layout: album-guide
title: My Favorite Albums
description: User guides, R setup instructions, and CSV and function references for the My Favorite
  Albums Shiny app.
summary: Explore annual album rankings, compare artists’ ratings, and find highly rated albums with
  no vinyl ownership mark.
---

## Understand the album rankings
{: id="album-rankings" class="topic-heading" }

For music fans
{: class="audience" }

My Favorite Albums is an R Shiny app built around a collection of ranked albums. Each record represents one album in one year’s list. The app groups and filters those records so you can browse the same collection by year, artist, rating, or vinyl ownership.

### Rank and rating
{: id="rank-and-rating" }

**Rank** is an album’s position within its year. Rank 1 is the top entry. **Rating** is the score recorded for the album. Radiohead’s *OK Computer*, for example, has a rank of 1 in 1997 and a rating of 10. The yearly views use rank. The artist comparison and Vinyl views use rating.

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

Try a search in [Explore albums and artists](#use-the-app).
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

`app.R` loads the packages and sources the project files. At startup, `app_ui.R` reads `data/album-rankings.csv` into `album_data`. The dataset supplies the artist and year choices in the interface as well as the records available to the analysis functions.

When someone changes an input, `app_server.R` connects the selection to an R function. For example, the **Vinyl** menu supplies a rating cutoff, and `missing_vinyl()` returns the matching album rows for the table. Number One Albums and Artist Comparison follow input changes directly. The other analysis views run from their **Submit** controls.

The app looks up artists by their exact names in the dataset. Consistent spelling and spacing keep an artist’s entries together across tables and charts. Edit the CSV in a local copy and restart the app to load the revised records.

### Find the right file
{: id="file-map" }

| If you need to | Open |
| --- | --- |
| Check which packages and files the app loads | [`app.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app.R) |
| Change a menu, label, slider, or table location | [`app_ui.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app_ui.R) |
| Connect an input to a table, chart, or text output | [`app_server.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app_server.R) |
| Change a filter, calculation, or plot | [Feature files in the R function reference](#r-reference) |
| Update an album record or flag | [`data/album-rankings.csv`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/data/album-rankings.csv) |
{: aria-label="App source file map" }

Set up a working copy in [Run the app locally](#local-setup).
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

`data/album-rankings.csv` has one album entry per row. Keep the eight column names in the order below. The app loads the file on startup.

### Required header and fields
{: id="csv-fields" }

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
```

| Column | Format | What to enter |
| --- | --- | --- |
| `Year` | Four-digit integer | The year of the ranking, such as `1997`. |
| `Ranking` | Positive integer | The album’s position in the year’s list. Use `1` for the top album. |
| `Album` | Text | The title to display in results. |
| `Artist` | Text | The displayed artist name. Match spelling and spacing across the artist’s rows. |
| `Rating` | Number | The recorded score. The supplied data uses whole numbers from `6` to `10`. |
| `Vinyl` | `v` or blank | Use lowercase `v` for an owned copy. The Vinyl lookup selects blank values. |
| `EP` | `EP` or blank | Use uppercase `EP` for an extended play release. |
| `Live` | `Live` or blank | Use `Live` for a live recording. |
{: aria-label="Fields in album-rankings.csv" }

### Example rows
{: id="csv-examples" }

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
2026,1,"Example Album, Vol. 1",Sample Artist,9,,,
2026,2,Short Set,Sample Artist,8,v,EP,
```

Quote a title or artist name that contains a comma. Write a literal double quote inside a quoted field as two double quotes. Keep the delimiters for empty fields, including trailing commas.

The first example row qualifies for **9 and higher** on Vinyl. The second has an ownership mark, and the EP flag excludes it from Favorite Artists when **Exclude EPs and Live Albums** is checked.

[Follow the data editing steps](#edit-data) or [open the source CSV](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/data/album-rankings.csv).
{: class="related" }

## R function reference
{: id="r-reference" class="topic-heading" }

For R developers
{: class="audience" }

These functions use `album_data`, which `app_ui.R` reads from the project CSV. Run examples from the app repository folder with `shiny`, `dplyr`, `ggplot2`, and `plotly` installed.

### Analysis functions
{: id="analysis-functions" }

| Function | Arguments | Result | Source |
| --- | --- | --- | --- |
| `number_one_album()` | `var.startyear`, `var.endyear`<br>Inclusive year bounds. | `Year`, `Album`, and `Artist` for rows ranked first. | [`number_one_albums.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/number_one_albums.R) |
| `year_albums()` | `year.var`<br>One year. | `Ranking`, `Album`, and `Artist` in rank order. | [`albums_by_year.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_year.R) |
| `albums_by_bands()` | `band.var`<br>One exact artist name. | `Album`, `Year`, and `Rating` in year order. | [`albums_by_band.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_band.R) |
| `band_album_count()`<br>`band_mean_rating()` | `band.var`<br>One exact artist name for each function. | Formatted text with the album count or the average rating. The mean displays two decimal places. | [`albums_by_band.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/albums_by_band.R) |
| `favorite_bands()` | `min_albums.var`, `live_ep.var`<br>Minimum count and a logical flag. `TRUE` excludes EPs and live albums. | `Artist`, `Rating` (mean), and `NumAlbums` for up to 15 artists, ordered by descending mean. | [`fav_bands.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/fav_bands.R) |
| `band_album_comparison_chart()` | `var.artist1`, `var.artist2`<br>Two exact artist names. | An interactive Plotly chart of album ratings by year. | [`compare_bands.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/compare_bands.R) |
| `missing_vinyl()` | `missing_vinyl_rating.var`<br>Inclusive minimum rating. | `Album`, `Artist`, and `Rating` for blank vinyl marks, ordered by descending rating. | [`vinyl.R`](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/vinyl.R) |
{: class="functions" aria-label="R function arguments and results" }

### Example calls
{: id="r-examples" }

```r
source("app.R")
head(year_albums(1997), 1)
band_mean_rating("Vampire Weekend")
subset(missing_vinyl(9), Artist == "Cornershop")
```

The calls show *OK Computer* at rank 1, Vampire Weekend’s average of 9.20, and Cornershop’s *When I Was Born for the Seventh Time* with a rating of 10.

See [the source file map](#file-map) or open [the application entry point](https://github.com/UW-Example-Student/MyFavoriteAlbums/blob/76010ab5aa8d8e8c25cc00f87a753466dc413d03/app.R).
{: class="related" }

## FAQ and glossary
{: id="faq" class="topic-heading" }

For users and developers
{: class="audience" }

### Frequently asked questions

#### Which tabs need Submit to show the first results?
{: id="submit" }

Select **Submit** in **Top Albums by Year**, **Artists’ Albums**, **Favorite Artists**, and **Vinyl**. **Number One Albums** and **Artist Comparison** follow your selections automatically.

#### Why is an album or artist missing?
{: id="missing-results" }

Searches cover the records in the supplied rankings. Check the year or look up the artist by the name used in the collection. In **Favorite Artists**, lower the minimum album count or clear the EP and live-album exclusion. The app applies the minimum to qualifying releases and displays up to 15 artists.

#### What does a point on Artist Comparison show?
{: id="chart-points" }

Each point represents one album’s recorded year and rating. Hover over a point to read the album title and artist as well. The lines join recorded releases for each artist.

#### What qualifies for 9 and higher on Vinyl?
{: id="vinyl-meaning" }

A rating of at least 9 and a blank `Vinyl` field. The field reflects the ownership marks in the collection.

#### Why don’t my CSV edits appear?
{: id="csv-edits" }

Save `data/album-rankings.csv`, then stop and restart the local app. It reads the CSV at startup. If a row is still missing, check the year, the artist name, and the column format. [CSV fields](#csv-reference).

#### Why does the app fail to start locally?
{: id="local-startup" }

Run `getwd()` to confirm R is in the project folder. If the Console reports a missing package, install the required packages and run the app again. [Run the app locally](#local-setup).

#### What should I include in a bug report?
{: id="report-a-problem" }

Include the tab, your selections, what you expected, and what appeared. For a local copy, include the R Console error and say whether you edited the CSV. [Report an app issue](https://github.com/UW-Example-Student/MyFavoriteAlbums/issues).

### Glossary
{: id="glossary" }

- **Rank.** An album’s position in its year’s list. Rank 1 is the top entry.
- **Rating.** The numerical score recorded for an album. The supplied data uses whole numbers from 6 to 10.
- **Average rating.** The arithmetic mean of the ratings for an artist’s included album entries.
- **EP.** An extended play release. The CSV flags it with `EP`.
- **Live album.** A live recording flagged with `Live` in the CSV.
- **Vinyl ownership mark.** The lowercase `v` that marks an album as owned on vinyl in the collection.

Return to [the tab guide](#app-tabs) or go to [the web app instructions](#use-the-app).
{: class="related" }
