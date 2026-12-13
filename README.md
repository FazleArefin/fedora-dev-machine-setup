# fedora-dev-machine-setup | Fedora Workstation 45

## Description

This repo contains Ansible playbooks to configure your system as a development machine after a clean install.

The playbooks have been tested on:

- **Fedora Workstation 45**

---

## What gets installed and configured?

<details>
<summary>Show details</summary>

Summary of packages that get installed and configured based on roles:

- **role: harden_system**
  - Remove the `passim` package and stop the `passimd` service from listening on 0.0.0.0
  - Disable Link-Local Multicast Name Resolution (LLMNR) listening on 0.0.0.0
  - Create and activate a new `firewalld` zone `FedoraWsHardened`, which DROPS all incoming requests (SSH stays off unless `harden_system_firewall_allow_ssh` is set to `true`)
  - Enable automatic security updates via `dnf5-plugin-automatic`
  - Set fallback DNS resolvers (Cloudflare, Quad9) for when a network provides none

- **role: base**
  - Enable the `firewalld` firewall
  - Tune system swappiness to greatly reduce swapping
  - Upgrade all packages
  - Install archiving tools like zip, rar, etc.
  - Install LibreOffice
  - Install Foliate, an e-book reader
  - Install Obsidian markdown editor
  - Install Bitwarden password manager
  - Install power management tools like Powertop
  - Install development tools like android-tools, httpie, etc.
  - Install Podman as the container runtime (rootless, daemonless)
  - Install code formatters and linters like ruff, ansible-lint, etc.
  - Install download tools like axel, transmission, wget, aria2
  - Install image, audio, and video tools like VLC, Totem, GIMP, ImageMagick, etc.
  - Option to turn on Night Light for eye comfort (set `base_permanent_night_light.night_light_enabled` to `true` in `group_vars/all/base.yml`)
  - Enable `fzf` fuzzy finder in the Zsh terminal
  - Install terminal emulator Alacritty
  - Set GNOME color-scheme to dark mode

- **role: zsh**
  - Install the Zsh package and set the user shell to Zsh
  - Install zinit Zsh plugin manager
    - enable Zsh pure theme
    - enable Zsh syntax highlighting, autosuggestions, and completions
    - some other ohmyzsh plugins like git, python, clipboard utls, etc
    - Install ohmyzsh/ohmyzsh and enable bundled plugins
  - Copy and overwrite a sample `~/.zshrc` file (a timestamped backup of the existing file is created if its content differs)
    - Includes a function to stop `ssh-agent` from repeatedly asking for encrypted SSH key passwords in new terminals
    - Adds additional aliases, functions, and variables in `~/.shell_aliases.sh`,`~/.shell_functions.sh`, and `~/.shell_variables.sh` for use in interactive sessions

- **role: terminal_customizations**
  - Download and install Nerd Fonts from ryanoasis/nerd-fonts; ideal for terminal and programming editors
  - Copy and enable a sample Alacritty terminal config file
  - Copy and overwrite a sample `~/.tmux.conf` file (a timestamped backup of the existing file is created if its content differs)
  - Copy and enable `~/.tmux.conf` with [tmux plugin manager](https://github.com/tmux-plugins/tpm) and several plugins
    - Open Alacritty and run the `tmux` command, or enable a custom command option in Alacritty
    - Edit `~/.tmux.conf` as needed

- **role: vscode**
  - Add the Visual Studio Code DNF repo
  - Install Visual Studio Code
  - Work around a Fedora 45 issue where VS Code cannot verify extension signatures unless the OpenSSL 3 compat library (`libssl.so.3`) is installed (workaround, kept until upstream handles OpenSSL 4)
  - Install popular extensions

- **role: privacy**
  - Install Tor
  - Configure Tor to run at boot and avoid certain countries as exit nodes
    - Edit `/etc/tor/torrc` if needed
  - Install ProxyChains
  - Configure ProxyChains to use Tor. See [my Medium story](https://fazlearefin.medium.com/tunneling-traffic-over-tor-network-using-proxychains-34c77ec32c0f) for usage
    - Edit `/etc/proxychains.conf` if needed
  - Install a metadata anonymization toolkit

- **role: security**
  - Install ClamAV (antivirus) with an optional freshclam update unit; scan manually via CLI using `clamscan`; `clamd` is not installed due to high memory usage
  - Install bubblewrap for sandboxing applications

- **role: virtualization**
  - Install and configure QEMU and KVM with libvirt (only on bare metal, skipped if running in a VM)
    - add your user to the `libvirt` and `kvm` groups (note: `libvirt` group access is root-equivalent on the host)
    - set up an isolated network `virbr69` `10.69.69.0/24` in addition to the default NAT network
    - set up additional storage pools `isos` and `templates` with correct SELinux contexts

- **role: neovim** (optional)
  - Install Neovim packages
  - Install [LazyVim](https://www.lazyvim.org) Neovim distribution
    - Open `nvim` from terminal; plugins will install automatically on first launch

</details>

---

## Step 0 | Prerequisites for running the Ansible playbooks

On the system you are about to configure using Ansible, perform the following:

Install `ansible` and `git` first:

```bash
/usr/bin/sudo dnf update -y
/usr/bin/sudo dnf install ansible git -y
```

```bash
git clone https://github.com/FazleArefin/fedora-dev-machine-setup.git
cd fedora-dev-machine-setup
```

## Step 1 | Running the playbooks to configure your system

**Run the following as yourself (the primary user), not as `root`:**

```bash
ansible-playbook main.yml -vv --ask-become-pass
# Optional roles (e.g. neovim) are skipped by default. Append `--tags never` to install them.
```

Enter your sudo password when prompted for `BECOME password:`.

The `main.yml` playbook can take between 15 minutes to an hour to finish.

Once complete, reboot your laptop for all changes to take effect.

---

## Known Issues

- If the Ansible playbook stops mid-way, rerun it. Most tasks are idempotent, so re-execution is safe.
- If your terminal displays strange characters after installing a Zsh theme, change the font to a Nerd Font in the terminal's settings.
- If you dislike fuzzy finder completions, comment out the `#fzf` line in your `~/.zshrc` (this is a feature, not a bug).

---

## Pull Requests and Forks

Pull requests are welcome! However, this repo is tailored to my own development needs. For your own workflow, it's probably better to fork it and customize as you like.
