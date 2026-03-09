# Replace-Devops Test Repos

A collection of git submodules used by the **Replace-Devops** project to analyse application repositories and generate Terraform infrastructure blueprints. Each submodule represents a different kind of application with distinct infrastructure needs.

---

## Submodules

### lh_race_planner

| Property | Value |
|----------|--------|
| **Path** | `lh_race_planner` |
| **Source** | [sherhan/lh_race_planner](https://github.com/sherhan/lh_race_planner) |

**Description:** A Rails 8 web application for local school race days. Teachers can set up races (up to 8 lanes), assign students, record finishing places, and view results with support for ties and medal indicators. It includes student management and a race lifecycle (Pending → Ready → Finished).

**Stack:** Ruby 3.3.1, Rails 8.0, PostgreSQL, Tailwind CSS.

**Infrastructure required:**

- **Compute:** Web application server (e.g. Puma behind a reverse proxy; container-friendly via included Dockerfile).
- **Database:** PostgreSQL (single instance; connection via `DATABASE_URL` or `database.yml`).
- **Storage:** Optional object storage (S3/GCS/Azure) for Active Storage; defaults to local disk.
- **Build:** Asset pipeline (Tailwind CSS) at build/deploy time; no separate frontend server at runtime.

---

### rubygems.org

| Property | Value |
|----------|--------|
| **Path** | `rubygems.org` |
| **Source** | [rubygems/rubygems.org](https://github.com/rubygems/rubygems.org) |

**Description:** The Ruby community’s gem host (RubyGems.org). It provides the API and web UI for publishing, searching, and serving Ruby gems. The app consists of a Rails web app for users and gem browsing, and a gem processor that accepts uploads and stores gems (e.g. in S3 in production).

**Stack:** Rails, PostgreSQL, Memcached, OpenSearch/Elasticsearch, AWS S3, Shoryuken (AWS SQS).

**Infrastructure required:**

- **Compute:** Web application servers (Rails/Puma) and worker processes (Shoryuken for SQS).
- **Database:** PostgreSQL (primary app database; can use connection pooling e.g. PgBouncer).
- **Cache:** Memcached (session/cache store; `MEMCACHED_ENDPOINT`).
- **Search:** OpenSearch or Elasticsearch (`ELASTICSEARCH_URL`); used for gem search.
- **Object storage:** S3 (or compatible) for gem files and metadata in production; separate buckets for gems and “contents” where used.
- **Message queue:** AWS SQS for async jobs (gem processing, indexing, etc.) consumed by Shoryuken workers.
- **Optional:** OpenSearch Dashboards for search admin; Toxiproxy only for resilience testing in dev.

---

## Usage

Clone this repo with submodules:

```bash
git clone --recurse-submodules <repo-url>
```

Or, if already cloned:

```bash
git submodule update --init --recursive
```

The Replace-Devops project can point at this repo and use each submodule to derive Terraform blueprints for the infrastructure listed above.
