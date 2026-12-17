# Prawal Pokharel

**Cloud and ML systems engineer.** I work on making large compute (cloud clusters, GPU fleets) cheaper, safer to change, and harder to break. M.S. in Artificial Intelligence. Dallas–Fort Worth, Texas.

Email: [prawal.pokharel7@gmail.com](mailto:prawal.pokharel7@gmail.com) 
LinkedIn: [linkedin.com/in/prawal-pokharel-1053a0234](https://www.linkedin.com/in/prawal-pokharel-1053a0234) 
ORCID: [0009-0009-6997-6160](https://orcid.org/0009-0009-6997-6160)

## About

I started in cloud infrastructure. At Radian I led an Azure redesign that is still saving about $6k a month three years later. That job taught me the question I keep coming back to: when you change one part of a system, what else breaks, and what does it cost?

Now I answer that question in research and in open source. I build dependency-aware tools for scheduling and placement, measure real power instead of estimating it, and test my own methods against simple baselines, including the cases where the simple baseline wins.

## Research

- **Energy and reliability in GPU scheduling.** Self-tuning scheduler on the Microsoft Philly trace and real ERCOT grid data (IEEE IEMCON 2026). [code](https://github.com/prawalpokharel/self-tuning-cei-scheduler)
- **Identity risk in cloud-native systems.** Ranking identities by what breaks if they're compromised, not by how many permissions they hold (IEEE IEMCON 2026). [code](https://github.com/prawalpokharel/CEI-Cloud-Identity-IEEE)
- **Centrality-Entropy Index (CEI).** A dependency-aware criticality score, with three papers at FTC 2026 (Springer) and a pending U.S. patent. I've tested it against public benchmarks with pre-registered plans and reported the null results too ([RCAEval](https://github.com/prawalpokharel/rcaeval-cei-study), [DeathStarBench](https://github.com/prawalpokharel/dsb-criticality)).

## Selected open source

Four contributions I'm proud of:

- **[Harvard MLSys·im](https://github.com/harvard-edge/cs249r_book)**: carbon-aware time-shifting model and measured GPU energy benchmarks for Prof. Vijay Janapa Reddi's ML systems simulator.
- **[Prowler](https://github.com/prowler-cloud/prowler)**: two cloud security checks (Azure Databricks private endpoints, GCP Cloud SQL deletion protection), shipped in v5.52.0.
- **[CloudSim Plus](https://github.com/prawalpokharel/cloudsimplus-cei)**: dependency- and rack-aware VM placement that breaks 15–19% fewer services per rack failure.
- **[pypdf](https://github.com/py-pdf/pypdf)**: features and fixes in the Python PDF library.

## Building

- **[Iverson Cloud](https://iversoncloud.com)**: dependency graph and blast radius for Kubernetes estates.
- **[Iverson GPU](https://gpu.iversoncloud.com)**: GPU energy and cost tooling.
- **[CloudOptimizer](https://github.com/prawalpokharel/CEI-Cloud-Governance-Framework)**: open-source prototype of the CEI resource allocator.

## Writing

I'm under contract with **Taylor & Francis** for *Bugs, Benchmarks, and Breakthroughs: Real-World Lessons from Open-Source Engineering*. The book covers what I've learned shipping fixes and features into real open-source projects.

## Published Python Packages

I maintain seven MIT-licensed Python packages for cloud infrastructure,
AI benchmark reliability, research reproducibility, and DevOps automation.

| Package | Description | Links |
| :--- | :--- | :--- |
| **cheatsuite** | Audits AI benchmark tasks for reward-hacking vulnerabilities. | [GitHub](https://github.com/prawalpokharel/cheatsuite) · [PyPI](https://pypi.org/project/cheatsuite/) |
| **stalenum** | Detects outdated numerical claims in Jupyter notebooks by comparing prose with computed results. | [GitHub](https://github.com/prawalpokharel/stalenum) · [PyPI](https://pypi.org/project/stalenum/) |
| **envdelta** | Compares environment configurations across local files, AWS and Kubernetes without exposing secrets by default. | [GitHub](https://github.com/prawalpokharel/envdiff) · [PyPI](https://pypi.org/project/envdelta/) |
| **awhat** | Identifies AWS resources from IP addresses, hostnames, ARNs and resource IDs. | [GitHub](https://github.com/prawalpokharel/awhat) · [PyPI](https://pypi.org/project/awhat/) |
| **whodid** | Git blame for cloud infrastructure: identifies who changed a resource, when and how across AWS, Azure and GCP. | [GitHub](https://github.com/prawalpokharel/whodid) · [PyPI](https://pypi.org/project/whodid/) |
| **expiring** | Proactively monitors certificate, domain, access key and Kubernetes TLS secret expiration. | [GitHub](https://github.com/prawalpokharel/expiring) · [PyPI](https://pypi.org/project/expiring/) |
| **logboil** | Reduces large log files into distinct message patterns, prioritizing rare events. Zero third-party dependencies. | [GitHub](https://github.com/prawalpokharel/logboil) · [PyPI](https://pypi.org/project/logboil/) |


### Install All Packages

Requires Python 3.11 or newer. An activated virtual environment is recommended.

```bash
python -m pip install cheatsuite "stalenum[exec]" "envdelta[aws]" awhat "whodid[aws]" "expiring[aws]" logboil
```

All seven projects are open source under the MIT license.
Contributions, bug reports, and feature requests are welcome.

## Tools

**Languages:** Python, Java, TypeScript, SQL
**Infrastructure:** Azure, AWS, GCP, Kubernetes, Terraform, Modal
**ML and data:** PyTorch, NumPy, NetworkX, pandas
