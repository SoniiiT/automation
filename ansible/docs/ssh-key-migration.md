# SSH-Key-Migration: RSA → Ed25519 + Trennung nach Vertrauensdomänen

Ziel: Den heutigen **ungeschützten RSA-Catch-all-Key** (liegt unverschlüsselt auf
hermes-srv-01, autorisiert auf allen Homelab-Hosts) auflösen und durch getrennte,
mit Passphrase geschützte **Ed25519-Keys** ersetzen — verwaltet zentral über
Ansible (Semaphore), mit Panik-Button zum sofortigen Entzug.

## Konzept: Trennung nach Vertrauensgrenze (nicht pro Server)

Ein privater Key gehört einer **Person/Rolle**, nicht einem Ziel-Server. Die
Homelab-Hosts (pve-srv-01/02, hermes-srv-01, LXCs, docker-srv-*, jellyfin,
app-srv-*) sind **eine Sicherheitsdomäne** — dort arbeiten root, soniiit und
Sophia mit **je eigenem Key**. Die Cloud (cloud-srv-01/02/03, Hetzner) ist eine
**eigene Domäne** mit eigenem Key.

| Key | Zugriff | Widerruf |
|-----|---------|----------|
| `root` | Homelab-Hosts als root (Proxmox, LXC, VMs) | einzeln, Root-Key unberührt |
| `soniiit` | Homelab-VMs als soniiit | einzeln |
| `sophia` | Homelab-Hosts als root (Sophias Betriebs-Key) | **Panik-Button** |
| `cloud` | cloud-srv-01/02/03 | einzeln |

**Warum Sophia ein eigener Key?** Sophias Key liegt auf hermes-srv-01 und macht
automatisierte Verbindungen. Wird diese Maschine kompromittiert, verliert man
nur den Sophia-Homelab-Zugriff — Root & Cloud bleiben sauber. Ein einziger
Catch-all-Key wäre der Super-GAU.

## Sophia-Key-Absicherung (Richtung B: 1Password-verzahnt)

Der Sophia-Key wird mit **starker Passphrase** generiert. Die Passphrase liegt
in **1Password** (Item "Sophia SSH Key"). Beim Systemstart entsperrt ein
systemd-user-Service den Key einmalig und lädt ihn in den **ssh-agent** (RAM,
nicht Platte). Ansible/Scripts greifen über den Agent darauf zu.

**Entzug (doppelt abgesichert):**
1. 1Password: Passphrase aus dem Sophia-Item löschen → Key nach Reboot nicht
   mehr entsperrbar.
2. `revoke-key.yaml` ausführen → Key sofort aus allen `authorized_keys` entfernt.

## Ist-Zustand (erfasst 2026-12-18)

- **Ansible:** läuft auf hermes-srv-01 (Hermes-Python, core 2.21.5) UND als
  Runner auf **lxc-semaphore** (100.64.0.21), Repo `SoniiiT/automation` branch
  main, Inventory `ansible/inventory/inventory.yaml`.
- **Heutiger Catch-all-Key:** `/root/.ssh/id_rsa` (RSA 4096), **ohne
  Passphrase**, autorisiert auf pve-srv-01, ~7 LXCs, 2 github-runner,
  docker-srv-01/02/03, jellyfin-home-01.
- **VMs** (docker-srv-*, jellyfin) melden sich als `soniiit`, **LXCs/Proxmox**
  als `root`. `ansible_user` ist in der Inventory je Gruppe gesetzt.
- **Stale/offline (nicht migrieren):** lxc-harbor, lxc-teleport-proxy,
  lxc-pve-helper-scripts, lxc-cosmos, lxc-cockpit, app-srv-01/02/03,
  nas-srv-01 (IP .56 ≠ .10), cloud-srv-04 (off).
- **pve-srv-02 fehlt** in der Ansible-Inventory (Tailscale 100.64.0.36) →
  ergänzen, wenn Migration dorthin soll.
- **Cloud-Server (cloud-srv-01/02/03)** sind NICHT in der Inventory → für die
  Cloud-Domäne ggf. eigene Gruppe anlegen.

## Migrationsschritte (geplant)

1. **Neue Ed25519-Keys generieren** (auf lxc-semaphore, dem Runner):
   - `root`: `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_root`
   - `soniiit`: `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_soniiit`
   - `sophia`: `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_sophia` (mit Passphrase)
   - `cloud` (später, eigene Domäne)
2. **Public-Keys** in `group_vars/all/ssh_keys.yml` eintragen (root/soniiit →
   ihre User; sophia → root).
3. **`manage-ssh-keys.yaml`** mit `--check --diff` als Dry-Run testen.
4. **Echt ausführen** → neue Keys sind überall autorisiert, alte bleiben noch
   (exclusive: false).
5. **Verifizieren:** mit jedem neuen Key per SSH testen, dass er funktioniert.
6. **Sophia-Key absichern:** Passphrase in 1Password, systemd-user-Service +
   ssh-agent einrichten.
7. **Alten RSA-Catch-all-Key entfernen** über `revoke-key.yaml` (und lokal auf
   hermes-srv-01 `/root/.ssh/id_rsa` löschen).
8. **Cloud-Domäne** separat migrieren (Inventory-Gruppe + eigener Key).

## Playbooks (dieses Repo)

| Datei | Zweck |
|-------|-------|
| `group_vars/all/ssh_keys.yml` | **Source of Truth**: welche Keys welchem User |
| `playbooks/security/manage-ssh-keys.yaml` | Keys HINZUFÜGEN (idempotent, exclusive: false) |
| `playbooks/security/revoke-key.yaml` | **Panik-Button**: benannten Key überall ENTFERNEN |

## Sicherheits-Regeln

- Nur **Public-Keys** ins Repo. Private Keys liegen auf lxc-semaphore bzw. in
  1Password, niemals in git/chat.
- Vor jedem echten Lauf: `--check --diff` (Dry-Run).
- `revoke-key.yaml` erst nach Kenntnis des Key-Namens ausführen; Sophia-Entzug
  zusätzlich Passphrase aus 1P löschen.
- Keys pro Domäne einzeln widerrufbar — kein Catch-all mehr.