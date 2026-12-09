---
icon: custom/potos
---

![](assets/logo-head.png){ width="400" style="display: block; margin: 0 auto;" }

# Project Potos

**Project Potos** is an open-source framework for building tailor-made, enterprise-ready Linux desktop clients for developers, engineers, and scientists.

Rather than leaving desktop administration to individual end users, Potos unifies common enterprise configuration and security baselines while allowing each organization to customize policies and software stacks with Ansible.

## Architecture & Building Blocks

Potos is built around four modular building blocks that separate **image creation**, **core client bootstrapping**, **client configuration**, and **reusable automation**.

### 1. ISO Builder

A containerized build tool (`ghcr.io/projectpotos/potos-iso-builder`) driven by a local `input/` directory (primarily `input/config.yml`).

* **Purpose:** Generates the bootable Linux installation ISO.
* **Configuration:** Defines minimal bootstrap parameters such as the partitioning, inital passwords, localisation settings, initial installed packages, the firstboot configuration and the Git pointer to your Specs Repository and the Potos Base Collection.
* **Execution:** The ISO-Build is run in Docker via go-task.

For setup instructions, see the [Build Your First ISO](build_first_iso.md) Guide.

### 2. Potos Base Collection & Base Roles

The foundational Ansible collection containing everything Potos needs to bootstrap and manage a fleet of Linux clients.

- **Purpose:** Handles the core client lifecycle, first-boot setup, and underlying `ansible-pull` management.
- **Key components:**
  - **`potos.base.potos_firstboot`:** Runs the interactive first-boot setup (YAD GUI dialogs, initial user/password and credential prompts, and writing `/etc/potos/specs_token`). For the full execution sequence, see [the Potos Setup Flow](setup_flow.md).
  - **`potos.base.base`:** Applies the core base system configuration immediately after first boot and creates the scheduled triggers that regularly apply the client configuration. For details on how these periodic runs execute, see [the Potos Runtime Flow](runtime_flow.md).
  - **Core Base Modules & Filters:** Provides low-level system plugins including `projectpotos.base.luks` (disk encryption), `projectpotos.base.uki_cmdline` (Unified Kernel Image command-line configuration), and `projectpotos.base.resolve_step_refs`.

### 3. Specs Repository

A dedicated Git repository that serves as the single source of truth for your organization's Linux client.

* **Purpose:** Defines *what* the client looks like—specifying which Ansible roles to apply, which variables and parameters to pass to them, and how frequently they run.
* **Lifecycle:** Because clients pull the Specs Repository dynamically, administrators can update or extend client functionality even after machines are deployed.

To get started, see [Add a Custom Specs Repository](add_custom_spec.md) and the [Specs Repository Overview](spec_repo_overview.md).

### 4. Additional & Custom Ansible Roles

Standardized, reusable Ansible roles from the official Potos collection, as well as your own organization-specific roles.

* **Purpose:** Implements modular system and application changes—such as installing packages, configuring security tools, deploying files and templates, or enforcing desktop settings.
* **Reusability:** Roles remain generic so they can be shared across fleets, with client-specific values injected through the Specs Repository.

Learn how to include the official collection in the [Specs Repository Overview](spec_repo_overview.md), or follow the [Custom Role Example](custom_role_example.md) to integrate a custom role collection.

## Next Steps

| Goal | Guide |
| :--- | :--- |
| Build and boot your first Potos ISO | [Build Your First ISO](build_first_iso.md) |
| Connect your own Specs Repository | [Add a Custom Specs Repository](add_custom_spec.md) |
| Understand Specs layout and official roles | [Specs Repository Overview](spec_repo_overview.md) |
| Create and include custom Ansible roles | [Custom Role Example](custom_role_example.md) |
