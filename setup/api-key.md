# Configuration API Key

Alternative au tunnel SSH — expose Hermes Agent via une clé API.

## Configurer le serveur (VPS)

Dans `/root/.hermes/config.yaml` :

```yaml
gateway:
  platforms:
    api_server:
      enabled: true
      host: 0.0.0.0
      port: 8642
      key: "VOTRE_CLE_API_ICI"
```

Redémarrer le gateway :

```bash
hermes gateway restart
```

## Configurer Hermes Desktop

1. Ouvrir Hermes Desktop → Settings → Network
2. Mode : **Local** ou **Remote**
3. URL : `http://185.237.252.142:8642`
4. API Key : la clé configurée ci-dessus
5. **Save**

## Sécurité

⚠️ L'API key seule expose le port 8642. Pour sécuriser :

- Utiliser un tunnel Cloudflare (Access)
- Ou firewall (ufw) limiter à des IP spécifiques
- **Recommandé** : préférer le tunnel SSH (plus simple et plus sûr)
