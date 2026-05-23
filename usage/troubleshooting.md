# Problèmes connus et solutions

## Tunnel SSH

### "Could not reach server"
- Vérifier que le VPS est allumé
- Vérifier que Hermes Agent tourne : `ssh root@185.237.252.142 "hermes gateway status"`
- Vérifier que le port 8642 écoute : `ssh root@185.237.252.142 "ss -tlnp | grep 8642"`

### "Permission denied (publickey)"
- Vérifier que la clé publique est dans `~/.ssh/authorized_keys` sur le VPS
- Vérifier le chemin de la clé privée dans Hermes Desktop
- Le fichier doit être au format OpenSSH (pas .ppk)

### "Host key changed"
- Si le VPS a été réinstallé, supprimer l'ancienne clé :
  ```powershell
  ssh-keygen -R 185.237.252.142
  ```

## API Key

### "401 Unauthorized"
- Vérifier la clé API dans `/root/.hermes/config.yaml`
- Redémarrer le gateway après changement : `hermes gateway restart`

### "Connection refused"
- Vérifier que le service écoute : `systemctl status hermes-gateway`
- Redémarrer si besoin : `systemctl restart hermes-gateway`

## Général

### Ralentissements
- Vérifier la connexion internet
- Le modèle choisi (ex: deepseek-v4-flash est plus rapide que deepseek-v4-pro)

### Perte de session
- Les sessions sont persistées sur le VPS (SQLite)
- Un redémarrage de Hermes Desktop conserve l'historique
