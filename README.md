# Awesome-CI-CD-Pipeline-Monitoring

## Top CI/CD Pipeline Monitoring Tools Ecosystem





<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring?style=social)](https://github.com/ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring?style=social)](https://github.com/ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

<br/><br/>

![Awesome CI/CD Pipeline Monitoring Banner](assets/banner.svg)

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



> The global CI/CD tools market is valued at approximately **$13.2 billion** in 2026 and is projected to exceed **$22.9 billion by 2033** (**8.2% CAGR**), alongside a rapidly expanding **Software Engineering Intelligence (SEI)** and CI observability segment. The sector is **moderately fragmented** rather than winner-take-all: observability leaders (**Datadog CI Visibility**) and native CI platforms (**GitHub Actions**, **GitLab CI**, **Harness**, **CircleCI**, **Buildkite**) provide deep execution flamegraphs and test analytics, SEI platforms (**Jellyfish**, **LinearB**, **Sleuth**, **BuildPulse**) connect pipeline health to business and DORA outcomes, and open-source stacks (**Apache DevLake**, **Middleware**, **OpenTelemetry**, **Grafana**) deliver vendor-neutral pipeline telemetry.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial CI/CD Pipeline Monitoring, CI Visibility, and Software Engineering Intelligence (SEI) platforms. Platforms are **sorted by size (market cap/valuation/scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Pipeline & Telemetry Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[GitHub Actions (Microsoft)](https://github.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🐙 Native workflow run telemetry, job timing breakdowns, usage metrics, and OTel trace export actions alongside GitHub repos. | Native GitHub repos, self-hosted & hosted runners, OpenTelemetry exporters | Team **$4/user/mo**; Enterprise **$21/user/mo**; Linux runners **$0.006–$0.008/min** | **Permanent Free Tier**: Unlimited minutes for public repos + **2,000 CI/CD minutes/mo** & 500 MB storage for private repos |

| **[Datadog CI Pipeline Visibility](https://www.datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Deep pipeline execution flamegraphs, runner queue alerts, commit-correlated regressions, flaky test detection, and Intelligent Test Runner. | GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite, Azure DevOps, Argo CD | **$8/committer/month** (CI Pipeline Visibility, annual); Test Optimization **$20/committer/mo** | **Permanent Free Tier** (limited core monitoring) + **14-day full-feature free trial** including CI Visibility |

| **[GitLab CI/CD Analytics](https://gitlab.com)** | **~$7B–$9B+ Market Cap** (NASDAQ: GTLB) | 🦊 Built-in pipeline success/duration dashboards, DORA4 metrics, Value Stream Analytics, and native OpenTelemetry trace export. | Native GitLab SCM, runners, Kubernetes clusters, Jira, Prometheus | **$29/user/month** (Premium tier; Ultimate is quote-based with full Value Stream & DORA dashboards) | **Permanent Free Tier**: **400 compute minutes/month**, 5 GB storage, and 5 users per namespace |

| **[Harness](https://harness.io)** | **$3.7B Valuation** ($425M+ raised, Series D unicorn) | 🚀 Enterprise CI/CD platform with Test Intelligence, build farm observability, DORA dashboards, and ML deployment verification. | GitHub, GitLab, Bitbucket, Jenkins, Prometheus, Datadog, Dynatrace | CI from **$50/dev/mo**; CD from **$100/service/mo**; SEI modules quoted | **Permanent Free Tier**: **2,000 Cloud Credits/month** + Harness Open Source self-hosted edition |

| **[CircleCI](https://circleci.com)** | **$1.7B Valuation** ($315M+ raised, Series F unicorn) | ⚡ Cloud and self-hosted CI/CD with **Insights** dashboards tracking credit burn, flaky tests, workflow duration, and OTel OTLP trace export. | GitHub, GitLab, Bitbucket, Datadog, Honeycomb, OpenTelemetry collectors | **$15/month** (Performance plan base + credit usage; Scale custom) | **Permanent Free Tier**: Up to **6,000 build minutes/month** (30,000 credits) & **5 active users** |

| **[Jellyfish](https://jellyfish.co)** | **$1B+ Valuation** ($114M+ raised, Series C unicorn) | 🪼 Engineering Management & SEI platform correlating CI/CD delivery velocity, AI coding tool impact, and R&D investment allocation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, Jenkins, Datadog | **~$57.5k/year** median contract (50–150 seats; seat + module pricing) | **No permanent free tier**; tailored executive demo & historical data benchmark |

| **[LinearB](https://linearb.io)** | **~$300M+ Est. Valuation** ($71M+ raised, Series B) | 📈 Software Delivery Management platform tracking PR cycle time, deploy frequency, CI bottlenecks, and `gitStream` workflow automation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, GitHub Actions, Slack | **$29/contributor/month** (Essentials, 50-user min; **$59/user/mo** Enterprise, 100-user min) | **No permanent free tier**; **45-day free trial** with full DORA and cycle-time diagnostics |

| **[Buildkite](https://buildkite.com)** | **~$200M+ Est. Valuation** ($28M+ raised, Series B) | 🏗️ Hybrid CI/CD platform featuring **Test Engine** for flaky test analytics, OTel build tracing, and real-time agent queue monitoring. | Self-hosted & hosted agents, OpenTelemetry, MCP server, GitHub, GitLab, Slack | **$30/active user/month** (Pro plan; includes 10 self-hosted agents; hosted compute metered) | **Permanent Free Tier**: Up to **5 users**, 10 concurrent jobs, & **2,000 hosted vCPU min/mo** |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Primary Focus & Capabilities | Supported CI/CD & Telemetry |
|:---|:---|:---|:---|
| **[apache/incubator-devlake](https://github.com/apache/incubator-devlake)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/incubator-devlake?style=social&color=white)](https://github.com/apache/incubator-devlake/stargazers) | 📊 **Apache DevLake** — Open-source dev data platform that ingests, analyzes, and visualizes DORA metrics, CI/CD pipeline health, and PR cycle time. | GitHub Actions, GitLab CI, Jenkins, ArgoCD, Jira, SonarQube |
| **[middlewarehq/middleware](https://github.com/middlewarehq/middleware)** | [![GitHub Repo stars](https://img.shields.io/github/stars/middlewarehq/middleware?style=social&color=white)](https://github.com/middlewarehq/middleware/stargazers) | 📈 **Middleware** — Open-source DORA metrics & engineering intelligence platform tracking deployment frequency, lead time, CFR, and MTTR. | GitHub, GitLab, Bitbucket, GitHub Actions, CircleCI |
| **[GoogleCloudPlatform/fourkeys](https://github.com/GoogleCloudPlatform/fourkeys)** | [![GitHub Repo stars](https://img.shields.io/github/stars/GoogleCloudPlatform/fourkeys?style=social&color=white)](https://github.com/GoogleCloudPlatform/fourkeys/stargazers) | 🔑 **Four Keys** — Google Cloud's open-source DORA metrics pipeline ingesting GitHub, GitLab, and Cloud Build webhooks into BigQuery & Grafana. | GitHub, GitLab, Cloud Build, Tekton, ArgoCD |
| **[kubeshop/testkube](https://github.com/kubeshop/testkube)** | [![GitHub Repo stars](https://img.shields.io/github/stars/kubeshop/testkube?style=social&color=white)](https://github.com/kubeshop/testkube/stargazers) | 🧪 **Testkube** — Kubernetes-native test orchestration and CI/CD test observability platform for flaky test tracking and artifact storage. | GitHub Actions, GitLab CI, Jenkins, ArgoCD, Prometheus |
| **[mvisonneau/gitlab-ci-pipelines-exporter](https://github.com/mvisonneau/gitlab-ci-pipelines-exporter)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mvisonneau/gitlab-ci-pipelines-exporter?style=social&color=white)](https://github.com/mvisonneau/gitlab-ci-pipelines-exporter/stargazers) | 🦊 **GitLab CI Pipelines Exporter** — Prometheus / OpenMetrics exporter for monitoring GitLab CI/CD pipeline durations, statuses, and runner queues. | GitLab CI, Prometheus, Grafana, Alertmanager |
| **[equinix-labs/otel-cli](https://github.com/equinix-labs/otel-cli)** | [![GitHub Repo stars](https://img.shields.io/github/stars/equinix-labs/otel-cli?style=social&color=white)](https://github.com/equinix-labs/otel-cli/stargazers) | 📡 **otel-cli** — Command-line tool for emitting OpenTelemetry traces and spans directly from shell scripts and CI/CD pipeline steps. | Any CI/CD runner, OpenTelemetry Collector, Jaeger, Honeycomb |
| **[inception-health/otel-export-trace-action](https://github.com/inception-health/otel-export-trace-action)** | [![GitHub Repo stars](https://img.shields.io/github/stars/inception-health/otel-export-trace-action?style=social&color=white)](https://github.com/inception-health/otel-export-trace-action/stargazers) | ⚡ **OTel Export Trace Action** — GitHub Action that exports workflow runs, jobs, and steps as OpenTelemetry traces for flamegraph analysis. | GitHub Actions, OTLP Collectors, Datadog, Grafana Tempo |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-CI-CD-Pipeline-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome CI/CD Pipeline Monitoring**! 🙏

If this curated directory helped you discover better CI/CD observability, DORA metrics, or flaky test tooling:
- ⭐ **Star** this repository on GitHub to help others find it
- 🍴 **Fork** and contribute your favorite CI/CD monitoring tools
- 📢 **Share** it with your DevOps, SRE, and Platform Engineering teams

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor ishandutta2007" /></a>

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request to add new SaaS platforms, open-source exporters, or updated pricing/star metrics.

---

## ⚖️ Disclaimer

All trademarks, product names, and company logos are the property of their respective owners. Pricing, free tier limits, valuations, and Stars_Counts are provided for informational purposes and may change over time.
