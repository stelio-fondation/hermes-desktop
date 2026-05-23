# Guide avancé Hermes Desktop

Version cible : v0.4.5+  
Repo : https://github.com/fathah/hermes-desktop

---

## 1. Multi-profils (Agents)

Hermes Desktop permet de créer plusieurs profils isolés (config, mémoire, sessions).

**Créer un profil :**
- Aller dans l'onglet **Agents** → **Create Agent**
- Chaque profil a sa propre config, son SOUL.md, sa mémoire, ses sessions

**Cas d'usage :**
- Profil "dev" → code, terminal, GitHub
- Profil "recherche" → web, browser, extraction
- Profil "prod" → gateway, cron, limited tools
- Profil "test" → modèle gratuit (Gemma, etc.)

**Basculer :** menu déroulant en haut → les sessions suivent le profil

**Stockage :** `~/.hermes/profiles/<nom>/`

---

## 2. Personnalisation avancée (Soul)

L'onglet **Soul** édite le fichier `SOUL.md` du profil actif. C'est le prompt
système principal — y mettre :

- Le ton de réponse (formel / décontracté / technique)
- Des règles métier récurrentes
- Le contexte du projet en cours
- Des contraintes de sécurité

**Exemple :**
```markdown
Tu es un assistant DevOps spécialisé en infrastructure Linux.
- Réponds en français
- Utilise systemctl, pas service
- Propose d'abord la solution la plus simple
- Vérifie toujours l'état avant d'agir
```

---

## 3. Gestion des modèles

Onglet **Models** → CRUD complet des configurations par provider.

**Configurer un provider :**
1. Cliquer **Add Provider**
2. Choisir le type (OpenRouter, OpenAI, Anthropic, Local...)
3. Remplir API key, endpoint, modèle par défaut
4. Sauvegarder

**Modèles locaux supportés :**
- LM Studio (`http://localhost:1234/v1`)
- Ollama (`http://localhost:11434/v1`)
- vLLM (`http://localhost:8000/v1`)
- llama.cpp (`http://localhost:8080/v1`)

**Astuce :** créer un profil "local" avec un modèle Ollama pour le
développement hors-ligne, et un profil "remote" avec OpenCode Go ou OpenRouter
pour la production.

---

## 4. Cron / Schedules avancé

Onglet **Schedules** → éditeur graphique de jobs cron.

**Types de déclenchement :**
- Minutes (`*/5 * * * *`)
- Horaire (`0 * * * *`)
- Quotidien (`0 9 * * *`)
- Hebdomadaire (`0 10 * * 0`)
- Personnalisé (n'importe quelle expression cron)

**Deliver targets (15+) :**
- La conversation en cours
- Telegram, Discord, Slack
- Email, SMS
- Webhooks
- Et tous les autres gateways configurés

**Use case avancé :** chaîner des jobs
- Job A (8h) : collecte les logs de la nuit
- Job B (8h05) : analyse et résume (dépend du contexte de A)

---

## 5. Gateway multi-plateforme

Onglet **Gateway** → configuration centralisée de 16 plateformes.

**Activation rapide :**
1. Cliquer **Enable** sur la plateforme désirée
2. Remplir les credentials (bot token, webhook URL, etc.)
3. **Save** → le gateway redémarre automatiquement

**Plateformes disponibles :**
Telegram, Discord, Slack, WhatsApp, Signal, Matrix/Element,
Mattermost, Email, Twilio (SMS), Vonage, iMessage (BlueBubbles),
DingTalk, Feishu/Lark, WeCom, WeChat, Webhooks, Home Assistant

**Astuce :** chaque plateforme peut avoir son propre prompt système via le
paramètre `system_prompt` dans la config avancée du canal.

---

## 6. Mémoire multi-provider

Onglet **Memory** → choisir et configurer le backend mémoire.

**Providers disponibles :**
| Provider | Type | Usage |
|---|---|---|
| Holographic | Local (SQLite) | Léger, intégré |
| Honcho | Cloud | Multi-utilisateur |
| Hindsight | Local | Résumé auto |
| Mem0 | Cloud | Recherche sémantique |
| RetainDB | Local | Simple |
| Supermemory | Cloud | Vectoriel |
| ByteRover | Local | Toutes données |

**Voir/modifier les entrées :**
- Chercher par mot-clé
- Modifier le contenu ou la confiance
- Supprimer des entrées obsolètes

---

## 7. Toolsets avancé

Onglet **Tools** → activer/désactiver chaque outil individuellement.

**Les 14 toolsets :**
1. Web — recherche + extraction
2. Browser — navigation interactive
3. Terminal — shell Linux
4. File — lecture/écriture fichiers
5. Code execution — Python sandbox
6. Vision — analyse d'images
7. Image generation — FAL.ai
8. TTS — synthèse vocale
9. Skills — skills chargées
10. Memory — mémoire persistante
11. Session search — recherche dans l'historique
12. Clarify — demande de clarification
13. Delegation — sous-agents
14. MoA — Mixture of Agents
15. Task planning — planification

**Astuce sécurité :** désactiver Terminal et Code execution sur les profils
destinés à des utilisateurs non-admin.

---

## 8. Sauvegarde, export et import

**Export Backup :** Settings → Data → Export Backup
- Inclut : config, sessions, skills, mémoire, cron jobs
- Fichier JSON à conserver précieusement

**Import Backup :** Restaure tout l'environnement sur une nouvelle machine

**Backup automatique :** couplé au backup.sh du VPS
- Les sessions sont dans `~/.hermes/state.db`
- La config dans `~/.hermes/config.yaml`
- Les profils dans `~/.hermes/profiles/`

---

## 9. Multi-session avancé

Hermes Desktop garde l'historique complet avec recherche plein texte.

**Bonnes pratiques :**
- Démarrer une nouvelle session par sujet (`/new`)
- Utiliser la recherche (FTS5) pour retrouver une info
- Les slash commands sont persistées par session
- Utiliser `/compress` pour résumer une session longue

**Recherche :** onglet **Sessions** → barre de recherche FTS5
- Recherche plein texte dans TOUS les messages
- Résultats groupés par date
- Cliquer pour reprendre une session

---

## 10. Dépannage avancé

### Logs
Settings → Logs Viewer ou `~/.hermes/logs/` sur le VPS

### Debug dump
Settings → Debug → Generate Debug Dump → copier dans une issue GitHub

### Problèmes courants

| Symptôme | Solution |
|---|---|
| Latence élevée | Vérifier le modèle : passer en flash (deepseek-v4-flash, qwen3.5-plus) |
| Erreur API | Settings → Providers → vérifier la clé API et le quota |
| Crash à l'ouverture | Supprimer `~/.hermes/state.db` (les sessions repartent à zéro) |
| Tunnel SSH lent | Vérifier le WiFi, essayer le mode Remote (API key) en secours |
| Plus d'espace disque | Vider les logs : `truncate -s 0 ~/.hermes/logs/*.log` |

---

## 11. Raccourcis et astuces

**Navigation rapide :**
- `Ctrl+K` / `Cmd+K` → palette de commandes
- `Ctrl+N` → nouvelle session
- `Ctrl+Shift+F` → recherche sessions
- `Ctrl+,` → Settings

**Slash commands essentielles :**
- `/fast` → mode réponse rapide (pas de raisonnement)
- `/web` → active/désactive le web search
- `/model` → change de modèle à la volée
- `/compact` → mode compact dans le chat
- `/status` → infos système et quota

**Pro tips :**
- Utiliser différents profils pour différents contextes de travail
- Les sessions ne sont pas partagées entre profils
- Le mode SSH tunnel est plus rapide que le mode API key (pas de TLS overhead)
- Configurer les cron jobs depuis le Desktop plutôt que le CLI pour l'UI
