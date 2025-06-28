# 1. Guiding Principles

This project is built on a foundation of modern DevOps and Site Reliability Engineering (SRE) principles, adapted for a home environment.

* **Declarative Configuration:** The state of the system is defined in data files (`services.json`, `config.json`), not in scripts. The engine reads this configuration as its source of truth. This separates the *what* from the *how*.

* **Infrastructure as Code (IaC):** Every aspect of the system—the provisioning engine, the service definitions, the Kubernetes manifests, the user configuration—is a file stored in a Git repository. There are no manual "point-and-click" configurations.

* **Modularity & Separation of Concerns:**
    * **Public Engine vs. Private Config:** The core provisioning engine (`Hyperion` repo) is public, reusable, and contains no personal data. The user's specific settings (`Hyperion-config` repo) are kept entirely separate and private.
    * **Orchestrator & Tasks:** The main provisioning script acts as an orchestrator, calling small, single-purpose task scripts to perform specific actions.

* **Idempotency:** The provisioning engine is designed to be safely re-runnable. It uses a state machine to check what has already been completed, ensuring that running the process again doesn't break the system.

* **GitOps (The End Goal):** While the initial provisioning is handled by our engine, the final state of the applications running on Kubernetes will be managed by a true GitOps controller (FluxCD). The end goal is a system where a `git push` is the only action required to deploy a change.