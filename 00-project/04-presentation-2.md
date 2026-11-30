---
project_outline: "[[00-project/01-project-outline]]"
---

# League of Legends Match Data Warehouse

**Author:** Le Dinh Trung Tin  
**Neptun:** L94273  
**Supervisor:** Anett Lenart  
**Project ID:** 2026-LA-02

*Presentation 2 — Specification and Technical Proposal*

---

## Specification summary

- Collect match data from the Riot Games API and preserve raw JSON.
- Build an incremental ETL/ELT pipeline and a dimensional data warehouse.
- Support several hundred thousand matches and several million fact records.
- Develop **at least 10 analytical SQL queries** and optimize **at least 5**.
- Compare star and snowflake schemas and at least two historization approaches.

**Out of scope:** Website, dashboard, real-time analysis and complete match coverage.

---

## Main user journeys and requirements

| User journey | Expected result |
|---|---|
| Champion comparison across patches | Win rate, match count |
| Champion analysis by patch and role | High-performing champions |
| Player performance over time | Win rate, average KDA |
| Match data collection and loading | Valid, duplicate-free data |

---

## Main requirements

### Functional

- Fetch match data and store the original API responses.
- Validate, transform and load new matches into the warehouse.
- Support SQL analysis by champion, player, role, patch and time.

### Non-functional

- Preserve data integrity and prevent duplicate records.
- Protect API credentials and support recovery after failures.
- Scale to large datasets and measure query performance.

<!-- @note -->
> Preliminary prototype targets: collect and load 50 matches within 10 minutes, and aim for key analytical queries within 5 seconds under documented test conditions. These are targets, not measured results. Final benchmark conditions and data volume must be defined.

---

## Initial technical proposal

```mermaid
flowchart LR
    A["Riot API"] --> B["Python"]
    B --> C[("JSON Staging")]
    C --> D["ETL / ELT"]
    D --> E[("Data Warehouse")]
    E --> F["SQL Analysis"]
```

### Technology stack

- **Python:** API requests and data collection.
- **Oracle Database:** Staging and data warehouse.
- **SQL / PL/SQL:** Transformation and analytics.
- **Git & .env:** Version control and API key security.

<!-- @note -->
> Oracle is the proposed DBMS, subject to supervisor confirmation. The architecture represents the planned implementation.
---

## Data collection and staging

```mermaid
flowchart LR
    A["Selected Players"] --> B["Retrieve Match IDs"]
    B --> C["Check Existing IDs"]
    C --> D["Fetch New Matches"]
    D --> E[("Raw JSON")]
```

- Start with a small sample of players and matches.
- Expand collection gradually within a defined data scope.
- Store match ID, raw JSON, collection time and processing status.
- Handle API rate limits, retries and failed requests.

<!-- @note -->
> Proposed extraction approach: use player PUUIDs to discover match IDs and retrieve match details through Match-V5. Validate endpoint access and available fields with real responses before expanding. Store credentials outside source code. Keep the collection scope, game modes and sampling limitations documented.

---

## Proposed dimensional model

```mermaid
flowchart TD
    P["DIM_PLAYER"] --> F[("FACT_PLAYER_MATCH")]
    C["DIM_CHAMPION"] --> F
    T["DIM_TIME"] --> F
    V["DIM_PATCH"] --> F
    R["DIM_ROLE"] --> F
    M["DIM_MATCH_TYPE"] --> F
```

**Grain:** One participant in one match.

- **Business key:** Match ID + player PUUID.
- **Measures:** Kills, deaths, assists, gold, damage and win flag.
- **Scale:** A standard 10-player match generates 10 fact records.

<!-- @note -->
> Use surrogate dimension keys and foreign-key constraints. Keep match ID in the fact table for traceability. The unique participant business key prevents duplicate fact rows; confirm its suitability for the selected match types. Role and patch values must be validated, with unknown values handled explicitly.

---

## Schema and historical data

### Schema comparison

- **Star schema:** Simpler structure, fewer joins.
- **Snowflake schema:** Normalized dimensions, less redundancy.

### Historization approaches

- **SCD Type 1:** Overwrite existing values.
- **SCD Type 2:** Preserve historical versions.

**Initial preference:** Star schema with SCD Type 2 where needed.

<!-- @note -->
> Both schemas will be evaluated using equivalent analytical queries.
> SCD Type 1 and Type 2 will be compared based on historical accuracy,
> storage requirements and implementation complexity.

---

## Incremental loading and data quality

```mermaid
flowchart LR
    A["Pending Matches"] --> B["Validate JSON"]
    B --> C["Resolve Dimensions"]
    C --> D["Load Facts"]
    D --> E["Mark as Processed"]
    E --> F["Commit"]
```

- Process only new or unfinished matches.
- Standardize data types and handle missing values.
- Prevent duplicates using match and participant identifiers.
- Roll back failed warehouse loads and record errors.

**Validation:** Re-running the same batch must not create additional fact records.

<!-- @note -->
> Preserve the original staged response if transformation fails.
> Load dimensions, facts and update the processing status within
> the same transaction when using the same database.
> Commit only after successful processing.
> Roll back failed transactions and retry safely.
> Check referential integrity and reconcile staged participants
> with loaded records.

---

## Analytical SQL queries

**10 planned queries across 5 analysis areas**

- **Champion:** Win rate by role, pick frequency by patch.
- **Player:** Average KDA, win-rate trends.
- **Patch:** Changes in win rate and average damage.
- **Match type:** Average duration and gold earned.
- **Time:** Match volume and champion performance trends.

<!-- @note -->
> Win rates should be reported together with sample sizes.
> Match counts must use distinct match IDs to avoid counting
> the same match multiple times at participant-level grain.
> The final queries will be refined based on available data.

---

## Performance evaluation

### Optimization candidates

1. Champion win rate by role.
2. Player win-rate trend over time.
3. Champion win-rate changes between patches.
4. Match volume trends.
5. Champion performance trends over time.

**Method:** Measure baseline performance, test indexes and consider partitioning if needed.

Compare execution time, execution plans and logical reads using the same dataset.

<!-- @note -->
> Keep query results equivalent before and after each optimization. Benchmark with increasing data volumes. Evaluate suitable indexes on dimension keys and filtering columns. Partitioning depends on the Oracle version, available features and measured need. No performance improvements are claimed before testing.

---

## Semester-2 implementation plan

<!-- @columns 2 2 -->

### Weeks 1–6

**Weeks 1–2**
- API testing and staging.

**Weeks 3–4**
- Prototype and star schema.

**Weeks 5–6**
- Incremental loading and validation.

<!-- @col-break -->

### Weeks 7–14

**Weeks 7–9**
- Data scaling and schema evaluation.

**Weeks 10–12**
- 10 queries and 5 optimizations.

**Weeks 13–14**
- Final testing and documentation.

<!-- @columns -->

<!-- @note -->
> The first milestone is a working end-to-end prototype
> using real match data.
> The schedule is subject to API access and the semester calendar.
> Data collection can continue in parallel with development.

---

## Open risks and next steps

<!-- lg -->
| Risk | Proposed mitigation |
|---|---|
| API rate limits | Rate control and retry logic |
| Biased match samples | Document selection criteria |
| Duplicate or incomplete data | Unique keys and validation |
| Insufficient data volume | Gradual scaling |
| Slow queries | Benchmarking and indexing |

---

### Immediate next steps

- Confirm database environment and scope.
- Retrieve and inspect real match data.
- Build a small end-to-end prototype.

<!-- @note -->
> The technical proposal represents planned implementation.
> API availability, throughput and storage must be verified.
> Review Riot API usage requirements before large-scale collection
> and discuss feasibility with the supervisor.

---

