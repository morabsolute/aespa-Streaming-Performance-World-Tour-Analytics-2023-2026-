## aespa Streaming Performance World Tour Analytics 2023 - 2026
An end-to-end Exploratory Data Analysis (EDA) and Web Scraping project examining the commercial discography performance on Spotify, global concert tour attendance, and live setlist evolution of the K-pop group **aespa**.

##  Project Objectives
* **Streaming Performance:** Extract and rank aespa's top-performing songs and albums on Spotify.
* **Discography Evolution:** Compare streaming metrics chronologically across all six mini-albums (*1st* to *6th*) and evaluate full-length studio albums (*Armageddon* vs. *LEMONADE* and its member-specific special editions).
* **Live Touring & Setlist Analytics:** Analyze reported concert attendance and track song recurrence across four global tour cycles (*SYNK : HYPER LINE*, *SYNK : PARALLEL LINE*, *SYNK : AEXIS LINE*, and the ongoing *SYNK : COMPLæXITY*).

##  Tech Stack & Tools
* **Python 3** (Jupyter Notebook)
* **Requests & BeautifulSoup4:** HTML parsing, tag cleanup (`<sup>` footnotes), and web scraping from Kworb and Wikipedia.
* **Pandas:** Data cleaning, numeric type casting, handling merged HTML table cells (`rowspan`), and CSV export.
* **Matplotlib:** High-resolution (300 DPI) custom data visualizations.

##  Key Insights
1. **Top Tracks Dominance:** **Drama** (~524.5M), **Supernova** (~452.3M), and **Whiplash** (~445.2M) lead aespa's Spotify catalog, while Karina's solo track **UP** breaks into the overall Top 10 (~206.2M).
2. **Album Milestones:** **Armageddon - The 1st Album** surpasses **1,002.5M** total streams, followed closely by **Girls - The 2nd Mini Album** (~996.3M).
3. **Full Album Editions:** While *Armageddon* leads in cumulative streams, *LEMONADE - The 2nd Album* maintains consistent streaming volume (~295.1M–295.2M) across its standard edition and the four member special versions (Giselle, Karina, Winter, and Ningning).
4. **Global Tour Expansion:** Reported attendance peaked during **SYNK : PARALLEL LINE** (**486,000** attendees across 43 shows), with **SYNK : COMPLæXITY** already reaching **189,000** reported attendees while still in progress through 2027.
5. **Core Live Repertoire:** Comparing the North America reference setlists across all four tours highlights the staple tracks retained throughout every era of aespa's live performances.

---

## 📈 Visualizations

### 1. Top 10 Most Streamed Songs on Spotify
![Top 10 Songs](Top10Streamed_aespaSongs.png)

### 2. Top 10 Most Streamed Albums / EPs on Spotify
![Top 10 Albums](Top10Streamed_aespaAlbums.png)

### 3. Mini Albums Evolution (1st – 6th Mini Album)
![Mini Albums Comparison](ComparisonMiniAlbums_aespa.png)

### 4. Full Albums & Special Versions Comparison
![Full Albums Comparison](ComparisonAlbums_aespa.png)

### 5. World Tour Reported Attendance (2023–2026)
![Tour Attendance](TourAttendance_aespa.png)

### 6. Most Recurring Songs Across 4 World Tours
![Setlist Recurring Songs](Setlist_RecurringSongs_aespa.png)

---
## 🔗 Data Sources
* **Spotify Streaming Data:** [Kworb.net — aespa Spotify Artist Profile](https://kworb.net/spotify/artist/6YVMFz59CuY7ngCxTxjpxE_songs.html)
* **Tour Attendance & Setlist Data:** Official Wikipedia tour articles (*Synk: Hyper Line*, *Synk: Parallel Line*, *Synk: Aexis Line*, and *Synk: Complaexity*) — queried December 2026.
