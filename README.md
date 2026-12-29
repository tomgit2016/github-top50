# GitHub Top 50

Yearly reports on the most popular open-source projects on GitHub: what each project is, a link to it, and why people like it.

The site is plain HTML with no build step. Open `index.html` to browse it.

## Reports

### 2026

| Report | What it covers | Language |
| --- | --- | --- |
| [Fastest-rising repositories of 2026](github-top-50-2026-growth.html) | The 50 repositories that gained the most stars in 2026, and the 50 most forked among the year's 100 biggest star gainers | English |
| [50 most starred and 50 most forked](github-top-50-2026.html) | All-time leaders as of 29 December 2026 | English |
| [盘点 2026 年 GitHub 最火的 50 大开源项目](%E7%9B%98%E7%82%B9%202026%20%E5%B9%B4%20GitHub%20%E6%9C%80%E7%81%AB%E7%9A%84%2050%20%E5%A4%A7%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE.html) | Searchable index of 50 projects from a video by 技术爬爬虾 TechShrimp | Chinese |

On GitHub, these links show each file's source code. To see the reports as web pages, use the published site.

## Publish with GitHub Pages

1. Push these files to the `main` branch of a GitHub repository, with `index.html` at the top level.
2. In the repository, open **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then select **Save**.

The site usually appears within a few minutes at `https://<username>.github.io/<repository>/`. Later pushes to `main` update it automatically.

## Add a new year

1. Add the new report files to this folder with the year in each name, for example `github-top-50-2027.html` and `github-top-50-2027-growth.html`. Don't overwrite or rename older reports, because that breaks existing links.
2. In `index.html`, copy the 2026 `<section>`, paste it above the 2026 one, and update the year (including `y2026` in both places), links, titles and dates.
3. In this README, add a matching section above 2026.
4. Open `index.html` in a browser, check each link, then commit and push.

Use letters, numbers and hyphens in new file names. Names with spaces or Chinese characters work, but their links must be percent-encoded.

## Data sources

- **Fastest-rising report:** star gains come from [MostStarred](https://moststarred.com/trending/year). Fork totals come from GitHub, and fork counts for 1 January 2026 come from the [Github-Ranking](https://github.com/EvanLi/Github-Ranking) archive.
- **All-time report:** star and fork counts come from GitHub's search API.
- **Chinese report:** based on [this YouTube video](https://www.youtube.com/watch?v=9k1MED1xb6k) by 技术爬爬虾 TechShrimp.

Counts change daily, so each report is a snapshot. The English reports' reasons for popularity are an editorial reading, not data from GitHub. This project isn't affiliated with GitHub.
