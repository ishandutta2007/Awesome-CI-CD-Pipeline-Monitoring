# Awesome-CI-CD-Pipeline-Monitoring

# Top CI/CD Pipeline Monitoring Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome CI/CD Pipeline Monitoring

> 🌟 A curated directory of leading CI/CD Pipeline Visibility platforms, Software Engineering Intelligence (SEI) suites, flaky test detectors, and open-source OpenTelemetry pipeline exporters, DORA metrics dashboards, and build health monitors.

---

## 📌 Overview

As engineering velocity accelerates with AI-generated pull requests and parallelized cloud runners, slow builds, runner queue bottlenecks, and flaky tests silently erode developer productivity. Modern **CI/CD Pipeline Monitoring** instruments every stage of the software delivery lifecycle—exposing execution latency, failure rates, flaky test quarantine, runner utilization, and **DORA metrics** across distributed repositories.

This repository tracks the modern CI/CD pipeline monitoring and engineering intelligence stack across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise CI/CD visibility suites, cloud CI platforms with native build analytics, and Software Engineering Intelligence (SEI) platforms (e.g., Datadog Pipeline Visibility, GitHub Actions, GitLab CI, Harness, CircleCI, Buildkite, Jellyfish, LinearB, Sleuth, BuildPulse).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted OpenTelemetry CI/CD trace exporters, DORA metrics aggregators (`Apache DevLake`, `Middleware`, `Four Keys`), CI/CD Prometheus exporters, build radiators, and test observability tools.

---

## 📑 Table of Contents

- [💡 Core CI/CD Pipeline Monitoring Concepts](#-core-cicd-pipeline-monitoring-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core CI/CD Pipeline Monitoring Concepts

| Concept / Standard | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **CI Visibility & Pipeline Tracing** | `cicd.*` OpenTelemetry Spans & Flamegraphs | 📡 Breaking down pipeline runs into job and step spans to isolate queue wait times, cache misses, and slow build steps. |
| **Flaky Test Detection & Quarantine** | Deterministic vs. Non-Deterministic Failure Tracking | 🧪 Identifying tests that pass and fail on identical commits, automatically quarantining them, and skipping unaffected tests. |
| **DORA & Delivery Flow Metrics** | Deployment Frequency, Lead Time, CFR & MTTR | 📊 Measuring end-to-end delivery throughput, PR cycle time, and release stability across teams and repositories. |

---

## 📊 Sector Overview & Market Dynamics

> The global CI/CD tools market is valued at approximately **$13.2 billion** in 2026 and is projected to exceed **$22.9 billion by 2033** (**8.2% CAGR**), alongside a rapidly expanding **Software Engineering Intelligence (SEI)** and CI observability segment. Observability leaders (**Datadog CI Visibility**) and native CI platforms (**GitHub Actions**, **GitLab CI**, **Harness**, **CircleCI**, **Buildkite**) provide deep execution flamegraphs and test analytics, SEI platforms (**Jellyfish**, **LinearB**, **Sleuth**, **BuildPulse**) connect pipeline health to business and DORA outcomes, and open-source stacks (**Apache DevLake**, **Middleware**, **OpenTelemetry**, **Grafana**) deliver vendor-neutral pipeline telemetry.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial CI/CD Pipeline Monitoring, CI Visibility, and Software Engineering Intelligence (SEI) platforms. Platforms are **sorted by size (market cap/valuation/scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Pipeline & Telemetry Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[GitHub Actions (Microsoft)](https://github.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🐙 Native workflow run telemetry, job timing breakdowns, usage metrics, and OTel trace export actions alongside GitHub repos. | Native GitHub repos, self-hosted & hosted runners, OpenTelemetry exporters | **Usage-based** (Team **$4/user/mo**; Enterprise **$21/user/mo**; Linux runners **$0.006–$0.008/min**) | **Permanent Free Tier**: Unlimited minutes for public repos + **2,000 CI/CD minutes/mo** & 500 MB storage for private repos |
| **[Datadog CI Pipeline Visibility](https://www.datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Deep pipeline execution flamegraphs, runner queue alerts, commit-correlated regressions, flaky test detection, and Intelligent Test Runner. | GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite, Azure DevOps, Argo CD | **Per-committer / host** (Part of Datadog CI Visibility & Test Optimization SKUs) | **Permanent Free Tier** (limited core monitoring) + **14-day full-feature free trial** including CI Visibility |
| **[GitLab CI/CD Analytics](https://gitlab.com)** | **~$7B–$9B+ Market Cap** (NASDAQ: GTLB) | 🦊 Built-in pipeline success/duration dashboards, DORA4 metrics, Value Stream Analytics, and native OpenTelemetry trace export. | Native GitLab SCM, runners, Kubernetes clusters, Jira, Prometheus | **$29/user/month** (Premium tier; Ultimate is quote-based with full Value Stream & DORA dashboards) | **Permanent Free Tier**: **400 compute minutes/month**, 5 GB storage, and 5 users per namespace |
| **[Harness](https://harness.io)** | **$3.7B Valuation** ($425M+ raised, Series D unicorn) | 🚀 Enterprise CI/CD platform with Test Intelligence, build farm observability, DORA dashboards, and ML deployment verification. | GitHub, GitLab, Bitbucket, Jenkins, Prometheus, Datadog, Dynatrace | **Usage-based** (CI from **$50/dev/mo**; CD from **$100/service/mo**; SEI modules quoted) | **Permanent Free Tier**: **2,000 Cloud Credits/month** + Harness Open Source self-hosted edition |
| **[CircleCI](https://circleci.com)** | **$1.7B Valuation** ($315M+ raised, Series F unicorn) | ⚡ Cloud and self-hosted CI/CD with **Insights** dashboards tracking credit burn, flaky tests, workflow duration, and OTel OTLP trace export. | GitHub, GitLab, Bitbucket, Datadog, Honeycomb, OpenTelemetry collectors | **$15/month** (Performance plan base + credit usage; Scale custom) | **Permanent Free Tier**: Up to **6,000 build minutes/month** (30,000 credits) & **5 active users** |
| **[Jellyfish](https://jellyfish.co)** | **$1B+ Valuation** ($114M+ raised, Series C unicorn) | 🪼 Engineering Management & SEI platform correlating CI/CD delivery velocity, AI coding tool impact, and R&D investment allocation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, Jenkins, Datadog | **Quote-based** (Seat + module pricing; ~$57.5k median annual contract for 50–150 seats) | **No permanent free tier**; tailored executive demo and historical data benchmark |
| **[LinearB](https://linearb.io)** | **~$300M+ Est. Valuation** ($71M+ raised, Series B) | 📈 Software Delivery Management platform tracking PR cycle time, deploy frequency, CI bottlenecks, and `gitStream` workflow automation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, GitHub Actions, Slack | **$29/contributor/month** (Essentials, 50-user min; **$59/user/mo** Enterprise, 100-user min) | **No permanent free tier**; **45-day free trial** with full DORA and cycle-time diagnostics |
| **[Buildkite](https://buildkite.com)** | **~$200M+ Est. Valuation** ($28M+ raised, Series B) | 🏗️ Hybrid CI/CD platform featuring **Test Engine** for flaky test analytics, OTel build tracing, and real-time agent queue monitoring. | Self-hosted & hosted agents, OpenTelemetry, MCP server, GitHub, GitLab, Slack | **$30/active user/month** (Pro plan; includes 10 self-hosted agents; hosted compute metered) | **Permanent Free Tier**: Up to **5 users**, 10 concurrent jobs, & **2,000 hosted vCPU min/mo** |
