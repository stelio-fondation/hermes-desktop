# Astuces Hermes Desktop

## Général

- **Tunnel SSH** : préférer cette méthode — pas de clé API à gérer, chiffré
- **Première connexion** : accepter le host key (`yes`)
- **Laisser le tunnel ouvert** : une fois connecté, minimiser la fenêtre

## Navigation

- Les conversations sont synchronisées avec le VPS
- Utiliser les **slash commands** : `/help` pour la liste
- Les **skills** sont chargées depuis la config du VPS

## Gestion des modèles

Les modèles sont configurés côté VPS dans `/root/.hermes/config.yaml`.
Hermes Desktop utilise ceux configurés sur le serveur.

Modèles disponibles (OpenCode Go) :
- qwen3.5-plus (défaut, vision)
- qwen3.6-plus (vision)
- minimax-m2.5 / m2.7 (vision)
- kimi-k2.5 / k2.6
- deepseek-v4-flash / deepseek-v4-pro (texte seulement)

## Performance

- Connexion WiFi suffisante — le tunnel SSH est léger
- Latence négligeable via le tunnel direct
- Hermes Desktop peut rester connecté des heures sans problème
