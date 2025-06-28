# 2. System Architecture

The Hyperion project uses a two-repository model to separate the public engine from private user configuration, all orchestrated by a `systemd` service on the target Raspberry Pi.

### Repository Structure

1.  **`Hyperion` (Public):** Contains the stateless, reusable provisioning engine.
    * `/provisioner`: Holds the `bootstrap.sh` entrypoint, the `master-provisioner.sh` engine, the `pi-provisioner.service` file, and the `/tasks` subdirectory.
    * `/configs`: Holds the `services.json` "menu" and the `config.example.json` template for users.
    * `/kubernetes`: Holds all generic Kubernetes manifests and Helm chart configurations.

2.  **`Hyperion-config` (Private):** Contains the user's personalized variables.
    * `/`: The root of this repo contains the user's `config-prod.json` and/or `config-dev.json` files. It will also hold encrypted secrets later in the project.

### The Provisioning Flow

The process is designed to be "zero-touch" after the initial bootstrap.

1.  **Bootstrap (`bootstrap.sh`):** A user runs this single script on a fresh Pi. It installs Git, authenticates to GitHub, clones both the public and private repos to the correct locations on the Pi, and enables the `systemd` service.

2.  **Systemd Service (`pi-provisioner.service`):** On every boot (until disabled), this service automatically runs the master engine script after the network is online.

3.  **Master Provisioner Engine (`master-provisioner.sh`):** This is the brain. It reads the `services.json` and `config.json` files, checks its state machine to see which task to run next, executes the task, updates its state, and reboots if necessary.

4.  **GitOps Hand-off (`FluxCD`):** The final task of the provisioner is to install FluxCD. At this point, the provisioner disables itself, and FluxCD takes over the continuous management of the applications on the cluster, ensuring they always match the state defined in the Git repository.