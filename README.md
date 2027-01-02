# 17NAS Global & China IPv6 Reachability Open Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Auto-Sync](https://github.com/AmigaMeow/17nas-ipv6-dataset/actions/workflows/sync-dataset.yml/badge.svg)](https://github.com/AmigaMeow/17nas-ipv6-dataset/actions/workflows/sync-dataset.yml)
[![Live Dashboard](https://img.shields.io/badge/Live%20Dashboard-17nas.com-2563eb.svg)](https://17nas.com/en/ipv6-statistics/global/)

Open, daily-synced, privacy-preserving IPv6 reachability dataset combining **17NAS voluntary browser measurements** (Chinese mainland provinces, major Chinese ISPs, and worldwide visitor samples) with **APNIC Labs 86-economy benchmarks** (kept strictly separate—never blended).

> **Interactive Web Dashboards on 17NAS:**
> - **Global 86-Country IPv6 Dashboard:** https://17nas.com/en/ipv6-statistics/global/ ([中文版](https://17nas.com/ipv6-statistics/global/))
> - **China ISP 30d/90d Comparison (Telecom / Mobile / Unicom / CERNET):** https://17nas.com/en/ipv6-statistics/china-isp/ ([中文版](https://17nas.com/ipv6-statistics/china-isp/))
> - **China Mainland Live Province Map (Rolling 30d):** https://17nas.com/ipv6-statistics.php?lang=en-US ([中文版](https://17nas.com/ipv6-statistics.php))
> - **Immutable Monthly Archive Reports:** https://17nas.com/en/ipv6-report/ ([中文版](https://17nas.com/ipv6-report/))
> - **Run a 5s IPv6 Test (Contribute Anonymously):** https://17nas.com/ipv6-test.php?lang=en-US

---

## Latest Snapshot

<!-- LIVE_STATS_START -->
**Latest rolling 30-day snapshot (2027-01-02 UTC):**
- **Chinese mainland reachability (access networks):** **75.4%** (95% Wilson CI 74.2–76.5%, n=5,556, daily per-network deduplicated)
- **IPv6 preferred when reachable:** **81%** (n=3,866)
- **China ISPs (30d / 90d):**
  - China Unicom: **77.3%** (30d, n=1,045) / **75.7%** (90d)
  - China Mobile: **77.1%** (30d, n=2,050) / **75.5%** (90d)
  - China Telecom: **73.9%** (30d, n=2,362) / **69.6%** (90d)
  - CERNET (Education): **65.6%** (30d, n=64) / **72.2%** (90d)
- **APNIC Labs benchmark (`30.capable_pc`, data date 2026-12-30, source updated 2027-01-02T06:00:44Z):** Worldwide **46.13%** · China **52.96%** · Japan **66.61%**
- **Cloud / proxy / VPN egress (listed separately & excluded):** 707 samples (10.9%)
<!-- LIVE_STATS_END -->

---

## Immutable Frozen Monthly Archives

Completed calendar months are frozen automatically on the 1st of each following month (UTC) and never overwritten:

<!-- MONTHLY_TABLE_START -->
| Report Month | CN Mainland | 95% CI | Samples | Mobile | Unicom | Telecom | Files |
| :--- | ---: | :---: | ---: | ---: | ---: | ---: | :--- |
| [2026-12](https://17nas.com/en/ipv6-report/2026-12/) | **74.7%** | 73.6–75.8% | 5,882 | 76.7% | 76.5% | 73% | [JSON](data/monthly/2026-12/ipv6-report-2026-12.json) · [CSV](data/monthly/2026-12/ipv6-report-2026-12.csv) |
| [2026-11](https://17nas.com/en/ipv6-report/2026-11/) | **73.8%** | 72.7–74.8% | 6,699 | 75.7% | 78.5% | 70.1% | [JSON](data/monthly/2026-11/ipv6-report-2026-11.json) · [CSV](data/monthly/2026-11/ipv6-report-2026-11.csv) |
| [2026-10](https://17nas.com/en/ipv6-report/2026-10/) | **70.8%** | 70–71.5% | 12,899 | 73.9% | 73.1% | 66.8% | [JSON](data/monthly/2026-10/ipv6-report-2026-10.json) · [CSV](data/monthly/2026-10/ipv6-report-2026-10.csv) |
| [2026-09](https://17nas.com/en/ipv6-report/2026-09/) | **70.7%** | 69.9–71.4% | 13,591 | 73.5% | 70.9% | 68.1% | [JSON](data/monthly/2026-09/ipv6-report-2026-09.json) · [CSV](data/monthly/2026-09/ipv6-report-2026-09.csv) |
<!-- MONTHLY_TABLE_END -->

---

## Repository Structure

```text
data/
├── latest/
│   ├── ipv6-statistics.json   # Full hourly snapshot (headline, provinces, 30d/90d carriers, 86 APNIC countries, 120d daily trend)
│   ├── ipv6-statistics.csv    # Flat UTF-8 CSV for spreadsheets, pandas, R, SQL
│   ├── summary-en.md          # Concise English LLM/AI-friendly Markdown summary
│   └── summary-zh.md          # Concise Chinese LLM/AI-friendly Markdown summary
└── monthly/
    └── YYYY-MM/
        ├── ipv6-report-YYYY-MM.json   # Immutable completed calendar-month snapshot
        └── ipv6-report-YYYY-MM.csv    # Immutable completed calendar-month CSV
```

---

## Quick Start (Python / curl)

```python
import pandas as pd

# Load latest rolling 30-day statistics directly
df = pd.read_csv("https://17nas.com/downloads/ipv6-statistics.csv")
print(df[df["section"] == "carrier"][["name_en", "samples", "rate_pct", "ci95_low", "ci95_high"]])
```

```bash
curl -sS https://17nas.com/downloads/ipv6-statistics.json | jq '.headline, .carriers | keys'
```

---

## Methodology & Data Boundaries

- **Reachability definition:** `IPv6 reachable / (reachable + unreachable)` measured by voluntary browser tests on [17NAS IPv6 Test](https://17nas.com/ipv6-test.php?lang=en-US). Measures outbound browser connectivity (distinct from inbound NAS port accessibility).
- **Deduplication:** Deduplicated to **1 latest observation per network per UTC day** so automated scripts or repeat testers cannot skew province or carrier rankings.
- **Cloud & VPN exclusion:** Samples exiting via cloud providers, datacenters, proxies, or VPNs are identified by ASN and excluded from every country, province, and carrier rate (reported separately).
- **Hong Kong, Macao, Taiwan:** Reported separately from Chinese mainland access networks.
- **Statistical thresholds & CIs:** Rates are published only for `n >= 30` with **Wilson 95% confidence intervals** (`30–99` limited, `>=100` sufficient, `>=300` ranked).
- **Visitor self-selection vs APNIC:** 17NAS visitors skew toward NAS and home-router enthusiasts; APNIC Labs samples the general web via ad impressions weighted by internet population. Both metrics are always shown side-by-side without mixing.
- **Zero PII:** All exports are aggregated statistics only; no raw IP addresses or personal identifiers exist in this repository.

---

## Citation (CC BY 4.0)

**APA:**
> 17NAS. (2026). *Global & China IPv6 Reachability Statistics (17NAS Visitor Samples & APNIC Benchmark)*. https://17nas.com/en/ipv6-statistics/global/

**BibTeX:**
```bibtex
@dataset{17nas_ipv6_dataset_2026,
  author    = {17NAS},
  title     = {17NAS Global and China IPv6 Reachability Open Dataset},
  year      = {2026},
  publisher = {17NAS Network Observatory},
  url       = {https://17nas.com/en/ipv6-statistics/global/},
  note      = {CC BY 4.0, daily synced mirror at https://github.com/AmigaMeow/17nas-ipv6-dataset}
}
```

---

## 中文简介

本仓库每日通过 GitHub Actions 自动同步 [17NAS IPv6 网络观测站](https://17nas.com/ipv6-statistics.php) 的公开脱敏统计数据（CC BY 4.0 协议，零个人信息），包含：
- **全球 86 国 APNIC 基准 + 17NAS 实测对照**：https://17nas.com/ipv6-statistics/global/
- **中国三大运营商 30/90 天 IPv6 对比**：https://17nas.com/ipv6-statistics/china-isp/
- **中国大陆各省实时地图（近 30 天滚动）**：https://17nas.com/ipv6-statistics.php
- **完整自然月不可变归档月报**：https://17nas.com/ipv6-report/
