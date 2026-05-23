# Configuration Tunnel SSH

## Générer une clé SSH (si pas déjà fait)

```powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519"
```

(Entrée pour pas de passphrase)

## Copier la clé sur le VPS

```powershell
type "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh root@185.237.252.142 "cat >> ~/.ssh/authorized_keys"
```

## Configurer Hermes Desktop

1. Ouvrir Hermes Desktop
2. Aller dans **Settings** (⚙️)
3. Section **Network** → **SSH Tunnel**
4. Remplir :

| Champ | Valeur |
|-------|--------|
| SSH Host | `185.237.252.142` |
| SSH Port | `22` |
| Username | `root` |
| Private Key Path | `C:\Users\<user>\.ssh\id_ed25519` |
| Remote Hermes Port | `8642` |

5. Cliquer **Test SSH Connection** → doit être vert
6. Cliquer **Save**

## Vérification

Une fois connecté, le tunnel est actif. Hermes Desktop communique directement
avec l'agent Hermes tournant sur le VPS.

## Dépannage

- **Permission denied** → Vérifier que la clé publique est bien dans `authorized_keys`
- **Timeout** → Vérifier que le port 22 est ouvert sur le VPS
- **Connection refused on port 8642** → Vérifier que Hermes Agent tourne (`hermes gateway`)

## Avantages

- Pas besoin de clé API
- Chiffré de bout en bout (SSH)
- Pas de port exposé sur le VPS
- Hermes Desktop gère le tunnel automatiquement
