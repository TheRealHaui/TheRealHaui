# Michael Hausegger

RL Environment & Eval Engineer (LLM post-training) · Solutions Architect — Graz, Austria. 20+ years across Java, Go, Python, Oracle, security (ISO 27001, pentesting), and cloud-native platforms (GCP, Kubernetes, OpenShift).

## RL environments for LLM post-training

Built **[sqlite-query-tuning](https://github.com/TheRealHaui/sqlite-query-tuning)**, an RL environment for SQL query optimization on Prime Intellect Verifiers (Apache-2.0).  
Reward from SQLite logical reads (pager hit+miss, cache-state invariant), gated by result-set equality; Docker-isolated rollouts.  
Also on the [Prime Intellect Environments Hub](<https://app.primeintellect.ai/dashboard/environments/therealhaui/sqlite-query-tuning>).

The public task demonstrates the harness; additional task sets are kept private as held-out evals.

## Chaos & resilience testing for OpenShift

Built **[DynaCov Safety Automation](https://www.safetyautomation.ai/)** ([source](https://github.com/TheRealHaui/Safety-Automation)), a chaos/resilience testing platform for regulated enterprises on OpenShift/Kubernetes. Go, Istio, namespace-scoped RBAC, DORA-aligned audit reporting. **[Helm chart](https://github.com/openshift-helm-charts/charts/pull/3125)** and **[container image](https://catalog.redhat.com/en/software/container-stacks/detail/69cd46f81b5d2953b1b5d7d4#overview)** certified by Red Hat.

## Selected open-source contributions

Merged contributions across major Java ecosystems — bug fixes, performance improvements, and test coverage:

-   **Google Guava** — [test coverage additions](https://github.com/google/guava/pull/2825)
-   **Apache Commons Lang** — [overload-resolution fix in NumberUtils tests](https://github.com/apache/commons-lang/pull/1506)
-   **Apache Commons Text** — [100% test coverage of the similarity package (Levenshtein implementations)](https://github.com/apache/commons-text/pull/728), [unreachable-code fix found in the process](https://github.com/apache/commons-text/pull/730) — credited in the [1.15.0 release notes](https://github.com/apache/commons-text/blob/rel/commons-text-1.15.0/RELEASE-NOTES.txt)
-   **Apache Commons Compress** — [COMPRESS-412 bug fix](https://github.com/apache/commons-compress/pull/35)
-   **Eclipse Jetty** — [performance improvements](https://github.com/jetty/jetty.project/pull/3657)
-   **Apache Maven** — [test coverage additions](https://github.com/apache/maven/pull/11470)
-   **Joda-Time** — [NPE fix in TestZoneInfoCompiler](https://github.com/JodaOrg/joda-time/pull/438)
-   **Oracle Helidon** — [performance improvements](https://github.com/helidon-io/helidon/pull/711)
-   **Oracle Tribuo** — [test coverage additions](https://github.com/oracle/tribuo/pull/415)

🏅 GitHub **Mars 2020 Helicopter Contributor** · **Arctic Code Vault Contributor** · **Pull Shark ×2**

## Contact

[LinkedIn](https://www.linkedin.com/in/michael-hausegger/) · michael.hausegger@hausegger.tech
