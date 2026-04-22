# Workflow Monitoring Dashboard

> **Internship project** — built during a software engineering internship at a legal tech company. No proprietary code is shared here; this is a case study of the problem, solution, and impact.

---

Built a production-connected real-time monitoring system that reduced engineering debugging time by 60% and gave teams instant visibility into tens of thousands of daily workflow executions.

## The Problem

Engineering teams had zero visibility into their automated document generation pipeline. When workflows failed, engineers spent hours manually querying databases to diagnose issues. The lack of real-time monitoring meant problems went undetected until customers reported them.

## The Solution

Designed and built a full-stack monitoring dashboard from scratch with four core capabilities:

### Queue Health Monitoring
- Real-time tracking of queued, running, completed, and errored workflows
- Top-3 workflow hotspots surfaced immediately
- Environment toggle (Prod/Dev) with smart cache invalidation

### Error Intelligence
- Auto-extracting error messages from nested JSON metadata
- Grouped errors by similarity with occurrence counts
- Case-linked debugging — click straight to the problem source

### Trend Analysis
- 24-hour activity graphs (jobs entered vs. completed)
- Workflow-specific drill-downs with date filtering
- Trends revealing system degradation before it impacts users

### Performance Optimization
- Implemented intelligent caching (10x improvement over previous interval)
- Reduced dashboard load times by 40%
- Force-refresh option for real-time critical incidents

## Impact

| Metric | Result |
|---|---|
| Time-to-diagnosis for failures | **60% reduction** |
| Engineering team adoption | **100% within 2 weeks** |
| Customer-reported incidents post-launch | **Zero** |
| Status | **Still in active daily use** |

## Technical Highlights

- **Direct production database integration** with timezone normalization and complex JSON parsing
- **Regex-based error extraction** from unstructured metadata columns
- **Smart caching strategy** balancing data freshness vs. database load
- **Environment-aware architecture** preventing dev/prod data contamination

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

**Role:** Primary developer — 10-week internship capstone project
**Process:** Built iteratively with weekly stakeholder check-ins
**Outcome:** System remains in active daily use by the engineering team
