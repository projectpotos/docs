---
icon: custom/potos
---

# Add custom Specs Repository
There are three repositories in place that allow to manage the clients via git.

1. [The Ansible base collection](https://github.com/projectpotos/ansible-collection-potos.base) contains everything required for initial enrollment and the configuration of management triggers. The collection is publicly available on GitHub and can be used directly from the upstream repository, without requiring any modifications.
  
2. [The Ansible Potos roles collection](https://github.com/projectpotos/ansible-collection-potos.roles) provides a set of Ansible roles that simplify the management of Potos Linux clients. The collection is publicly available on GitHub and can be used directly from its upstream repository.

3. [The Specs repository](https://github.com/projectpotos/ansible-specs-fedora-test) contains the actual configuration and specifications for a particular Potos Linux client deployment. It is the configuration layer that connects the base collection management with the roles provided by the Potos roles collection. The specs repository can be private or public. Create and host your own copy of the example specs repository.

## Extend `input/config.yml`
Add the uri and branch for the base collection.

```yaml
collection_source: git+https://github.com/projectpotos/ansible-collection-potos.base,main
```

Modify the specs repository information by adding the uri and branch for your copy of the specs repository.

```yaml
specs:
  url: https://git.your-organisation.com/something/specs-repo
  branch: main
```

### Specs Access Token
In case your specs repository is not publicly available, additional configuration for an access token is needed.
First create an access token with Scope `read_repository` and Role `Reporter`.

```yaml
credentials:
  specs_token:
    backend: file
    name: specs_token
    path: /etc/potos/potos_specs_token.cred

firstboot:
  on_success: logout
  firstboot:
    steps:
      - id: set_hostname
        uses: hostname/change
        input:
          ask: true
      - id: enter_specs_token
        uses: prompt/ask
        input:
          text: "Enter you specs repo token"
          fields:
            - label: Token
          validations:
            - type: required
              field: Token
              error_message: Please enter the Token.
      - id: write_specs_token
        uses: file/write
        input:
          path: /etc/potos/potos_specs_token.cred
          mode: 0600
          content: "{{ steps.enter_specs_token.value }}"
          secret: true
```

Then build a new iso using this `input/config.yml` and install it in a VM as described in [Build Your First ISO](build_first_iso.md).
When you first login into the freshly installed client, a dialog will ask you the enter your access token for the specs repository.
The specs repository configuration is stored to `/etc/potos` in the client and can be modified at a later date.

### Modify `/etc/potos/config.yml` directly
To manually configure the specs repository in an allready running client update its configuration in the `/etc/potos/config.yml` file as follows:
```yaml
specs:
  url: https://git.your-organisation.com/something/specs-repo
  branch: main
```
#### Specs Access Token
In case your specs repository does not need an access token, make sure to remove
```yaml
credentials:
  specs_token:
```
from your `/etc/potos/config.yml`, otherwise set it the following configuration:
```yaml
credentials:
  specs_token:
    backend: file
    path: /etc/potos/potos_specs_token.cred
    name: specs_token
```
and write the token to the file `/etc/potos/potos_specs_token.cred`.

## Test the Ansible Pull
To test if everything is setup correctly, run the following Ansible pull command.

```bash
potos-ansible-pull -r daily -v
```

## How Potos Uses Your Specs Repository

- **Initial Bootstrapping:** To see how the ISO installer writes `/etc/potos/config.yml`, runs the first-boot dialogs to store your specs access token, and sets up the base system, see [the Potos Setup Flow](setup_flow.md).
- **Ongoing Management:** To see how `potos-ansible-pull` and its `systemd` timer use `/etc/potos/config.yml` and your token to clone the Specs Repository, install collections, and apply roles, see [the Potos Runtime Flow](runtime_flow.md).
