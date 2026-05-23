# Hermes Desktop — Gestion et Configuration

**Repo :** https://github.com/fathah/hermes-desktop  
**VPS hôte :** 185.237.252.142  
**Version actuelle :** à définir

Gère la configuration, le setup et le suivi d'utilisation de Hermes Desktop,
l'interface graphique pour interagir avec Hermes Agent.

---

## Connexion au VPS

### Tunnel SSH (recommandé)

Configurer dans Hermes Desktop → Network → SSH Tunnel :

| Champ | Valeur |
|-------|--------|
| SSH Host | `185.237.252.142` |
| SSH Port | `22` |
| Username | `root` |
| Private Key Path | `~/.ssh/id_ed25519` (Windows) |
| Remote Hermes Port | `8642` |

### Alternative : API Key

Utiliser une clé API configurée dans `/root/.hermes/config.yaml` sur le VPS,
section `api_server.key`.

---

## Structure du projet

```
hermes-desktop/
├── README.md             # Ce fichier
├── setup/                # Guides d'installation et configuration
│   ├── ssh-tunnel.md
│   └── api-key.md
├── config/               # Templates et configurations
│   └── config.yaml
├── usage/                # Astuces et troubleshooting
│   ├── tips.md
│   └── troubleshooting.md
└── updates.md            # Suivi des versions
```

## Prérequis

- Windows avec PowerShell
- Clé SSH (ed25519 recommandée) configurée sur le VPS
- Hermes Desktop installé (https://github.com/fathah/hermes-desktop)
