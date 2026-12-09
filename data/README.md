# 🗃️ Course Data

Job postings for Data Analyst, Data Engineer and Data Scientist roles, July 2025 to June 2026, as a star schema.

| Table | Rows | One row is |
|---|---|---|
| `job_postings_fact` | 491,140 | a job posting |
| `company_dim` | 65,970 | a company |
| `skills_dim` | 960 | a skill |
| `skills_job_dim` | 3,159,600 | a skill listed on a posting |

## Option 1: Download the file

**[data_jobs.duckdb](https://github.com/lukebarousse/Claude_Data_Analytics_Course/releases/download/data-v1/data_jobs.duckdb)** (47.5 MB, DuckDB database), from the [`data-v1` release](https://github.com/lukebarousse/Claude_Data_Analytics_Course/releases/tag/data-v1) (short link: [lukeb.co/claude-data-files](https://lukeb.co/claude-data-files)).

> The file opens in DuckDB 1.0 or newer.

You can also ask Claude to download it. The short link points to the same file:

```
Download this database and list its tables with row counts: lukeb.co/claude-data-jobs
```

> Claude Code downloads it. In a Claude chat, Claude's network access can block the download. If it does, allow `lukeb.co`, `github.com` and `release-assets.githubusercontent.com` in your Claude settings, or use Option 2.

## Option 2: Query it in BigQuery

The same tables are in a public BigQuery dataset: **`datanerd-tech.course_claude`**. Any signed-in Google account can read it. Your queries run in your own project (a free BigQuery sandbox works), so you copy nothing.

```sql
SELECT COUNT(*) AS postings
FROM `datanerd-tech.course_claude.job_postings_fact`;
-- 491140
```

Every table and column has a description.

**Setup steps**

1. Open the [BigQuery console](https://console.cloud.google.com/bigquery) and sign in with your Google account.
2. Create a project when the console asks for one. Skip any billing step: a project without billing is a [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox). Copy its **project ID**.
3. Open the [course dataset](https://console.cloud.google.com/bigquery?p=datanerd-tech&d=course_claude&page=dataset), select your own project at the top, and run the query above.
4. In the Claude desktop app, add the **Google Cloud BigQuery** connector and sign in with the same Google account.
5. Start a new session and give Claude your project ID:

```
Use the BigQuery connector and run queries in my project your-project-id. Connect to the dataset datanerd-tech.course_claude and list its tables with row counts.
```

> "Access Denied in project datanerd-tech" means Claude ran the query in the course project. Tell it your own project ID again.

## Good to know

- `skills_dim`: Hugging Face, IBM Watson and Red Hat each have two `skill_id`s. To count jobs per skill, group by `skills` and use `COUNT(DISTINCT job_id)`.
- The data is a fixed snapshot. It does not update, so your numbers match the videos.
