# 3. Initial Setup (Provisioning)

This document outlines the "zero-touch" provisioning process for setting up a new Hyperion node. This process requires a prepared MicroSD card and a single command to bootstrap the automated provisioning engine.

## Prerequisites

1.  A Raspberry Pi 5.
2.  A MicroSD card flashed with the latest Raspberry Pi OS Lite (64-bit).
3.  A GitHub Account.
4.  A GitHub Personal Access Token (PAT) with `repo` scope.
5.  (Optional but Recommended) A registered domain name pointed to Cloudflare's nameservers.

## Procedure

### Step 1: Create Your Repositories

Before starting, you must have two repositories on GitHub:

1.  A **Public** repository named `Hyperion`, forked from the main project or created from scratch.
2.  A **Private** repository named `Hyperion-config` (or similar).

### Step 2: Create Your Private Configuration

In your private `Hyperion-config` repository, create a `config-prod.json` file. Copy the contents of the `config.example.json` from the public repo and fill it in with your own personal information (domain name, IP addresses, timezone, etc.). Commit and push this file.

### Step 3: Bootstrap the Pi

1.  Boot the fresh Raspberry Pi and ensure it is connected to the internet.
2.  Find the IP address of the Pi from your router and SSH into the device.
3.  Run the following single command. This will download and execute the bootstrap script.

    ```bash
    # Replace 'getXzooted' with the GitHub username that owns the public Hyperion repo.
    curl -sL [https://raw.githubusercontent.com/getXzooted/Hyperion/main/provisioner/bootstrap.sh](https://raw.githubusercontent.com/getXzooted/Hyperion/main/provisioner/bootstrap.sh) | sudo bash
    ```

4.  The script will prompt for your GitHub username and the Personal Access Token (PAT) you created. This is required to securely clone your private `Hyperion-config` repository.

5.  Once the bootstrap script completes, the automated provisioning engine takes over. You can disconnect your SSH session. The system may reboot one or more times as it configures itself.

### Step 4: Monitor Progress

To monitor the progress of the automated provisioning after the bootstrap is complete, you can SSH back into the device at any time and run the following command to view the live logs of the service:

```bash
journalctl -fu pi-provisioner.service