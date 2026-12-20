# velvet-bench

This repository runs benchmarks of Velvet, a coding agent, on GitHub Actions. It tests Velvet on [Harbor](https://github.com/harbor-framework/harbor) tasks such as [Terminal-Bench](https://www.tbench.ai/).

Velvet is closed source. This repository holds only the workflow and `pin.json`, which names the Velvet build that the runs use and its SHA-256 checksum. The run downloads that build with a private token. The results are kept in a private repository.

Runs start by hand, by the owner only.
