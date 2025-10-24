# 🎯 Assistant Juridique Monolithique - n8n

Un workflow n8n complet pour automatiser la gestion juridique avec Telegram, Gmail, recherche juridique RAG, et génération de documents.

## 🌟 Caractéristiques

### Architecture Monolithique
- **36 nodes** organisés en un seul workflow
- **4 branches parallèles** activées conditionnellement
- **Flow unique** pour une visibilité totale
- **LangGraph orchestrator** comme cerveau central

### Fonctionnalités

#### 📧 Branche Email
- Lecture automatique des emails Gmail
- Classification intelligente (urgent/normal/low)
- Détection des emails nécessitant une réponse
- Résumé automatique par priorité

#### ⚖️ Branche Juridique
- RAG sur base de connaissances juridique locale
- Scraping Legifrance API
- Recherche Doctrine.fr
- Analyse par IA et extraction de citations
- Synthèse avec sources et recommandations

#### 👤 Branche CRM
- Timeline complète des interactions client
- Calcul automatique du score d'engagement
- Niveau d'urgence dynamique
- Suggestions d'actions prioritaires
- Logging de toutes les interactions

#### ✍️ Branche Rédaction
- Génération de documents juridiques
- Support contrats, lettres, mémos
- Formatage professionnel automatique
- Export Markdown pour Telegram

### Intelligence Centrale
- **LangGraph Router** : Décide quelles branches activer
- **Switch conditionnels** : Exécution sélective des branches
- **Merge intelligent** : Agrégation de tous les résultats
- **Synthèse finale IA** : Réponse cohérente et structurée

## 📁 Structure du Projet

```
.
├── assistant-juridique-monolithique.json  # Workflow n8n complet
├── CONFIGURATION.md                        # Guide détaillé de configuration
└── README.md                               # Ce fichier
```

## 🚀 Quick Start

### 1. Prérequis

```bash
# Services requis
- n8n (latest)
- PostgreSQL 15+
- Redis 7+
- Node.js 18+

# APIs externes
- Telegram Bot Token
- OpenAI API Key
- Gmail OAuth2 credentials
- Legifrance API (optionnel)
- Doctrine API (optionnel)
```

### 2. Installation Rapide (Docker)

```bash
# Cloner ou télécharger les fichiers
cd assistant-juridique

# Créer le fichier .env
cat > .env << EOF
POSTGRES_PASSWORD=votre_password_securise
N8N_USER=admin
N8N_PASSWORD=votre_password_n8n
N8N_HOST=localhost
WEBHOOK_URL=http://localhost:5678/
EOF

# Créer docker-compose.yml (voir CONFIGURATION.md)

# Démarrer les services
docker-compose up -d

# Vérifier que tout fonctionne
docker-compose ps
```

### 3. Initialiser la Base de Données

```bash
# Copier le schéma SQL
docker cp schema.sql assistant-postgres:/tmp/

# Exécuter le schéma
docker exec -it assistant-postgres psql -U n8n_assistant -d assistant_juridique -f /tmp/schema.sql

# Vérifier
docker exec -it assistant-postgres psql -U n8n_assistant -d assistant_juridique -c "SELECT COUNT(*) FROM clients;"
```

### 4. Importer le Workflow

```bash
# Accéder à n8n
open http://localhost:5678

# Aller dans Workflows → Import from File
# Sélectionner: assistant-juridique-monolithique.json

# Le workflow sera importé avec tous les 36 nodes
```

### 5. Configurer les Credentials

Dans n8n, créer les 7 credentials suivants (voir CONFIGURATION.md pour détails):

1. **Telegram API** - Token de @BotFather
2. **PostgreSQL Account** - Connexion BDD
3. **Redis Account** - Connexion cache
4. **OpenAI Account** - Clé API GPT-4
5. **Gmail OAuth2** - Credentials Google Cloud
6. **Legifrance API Key** (optionnel)
7. **Doctrine API Key** (optionnel)

### 6. Activer le Workflow

```bash
# Dans n8n, ouvrir le workflow
# Cliquer sur "Active" en haut à droite
# Le Telegram Trigger devient actif
```

### 7. Tester

```
# Envoyer un message à votre bot Telegram:
"Résume les emails urgents et trouve la jurisprudence sur clause résolutoire"

# Résultat attendu dans 10-15 secondes:
✅ Résumé des emails urgents
✅ Analyse juridique complète avec sources
✅ Mise à jour du profil client
✅ Réponse structurée avec boutons interactifs
```

## 🏗️ Architecture du Workflow

```
[Telegram] → [Extract] → [Load Context] → [LangGraph Router]
                                              ↓
                    ┌─────────────────────────┼─────────────────────────┐
                    ↓                         ↓                         ↓
              [BRANCHE EMAIL]          [BRANCHE JURIDIQUE]      [BRANCHE CRM]
              Gmail → Classify         RAG → Scrape → AI        Timeline → Metrics
                    ↓                         ↓                         ↓
                    └─────────────────────────┴─────────────────────────┘
                                              ↓
                                        [Merge Results]
                                              ↓
                                      [AI Final Synthesis]
                                              ↓
                                      [Telegram Response]
                                              ↓
                                      [Save & Cache]
```

## 📊 Métriques

- **Nodes totaux**: 36
- **Branches**: 4 (conditionnelles)
- **Latence moyenne**: 10-15 secondes
- **Services externes**: 7
- **Base de données**: 10 tables PostgreSQL

## 🔧 Configuration Avancée

### Personnalisation du Router

Le node **LangGraph Orchestrator** (node 5) contrôle la logique de routing. Modifiez le code JavaScript pour adapter les critères d'activation:

```javascript
// Exemple: Activer automatiquement le CRM pour tous les messages
const needsCRM = true; // Au lieu de la détection conditionnelle

// Exemple: Forcer la branche juridique si le client est "entreprise"
if (clientProfile.type_client === 'entreprise') {
  needsLegal = true;
}
```

### Ajuster les Prompts IA

Chaque branche a des nodes **AI Agent** avec des prompts personnalisables:

- **AI Classify Email** (node 9)
- **AI Legal Analysis** (node 17)
- **AI Draft Document** (node 28)
- **AI Final Synthesis** (node 32)

### Ajouter une Nouvelle Branche

1. Créer un **Switch Node** après le LangGraph Orchestrator
2. Ajouter la logique de branche (3-8 nodes typiquement)
3. Terminer par un **Set Node** pour les résultats
4. Connecter au **Merge Node**
5. Modifier le LangGraph Orchestrator pour activer la branche

## 📈 Monitoring

### Tableaux de Bord SQL

```sql
-- Performance globale
SELECT * FROM v_workflow_performance;

-- Clients actifs
SELECT * FROM v_active_clients;

-- Dashboard urgences
SELECT * FROM v_urgent_dashboard;

-- Stats générales
SELECT * FROM v_stats_overview;
```

### Logs en Temps Réel

```bash
# Logs n8n
docker-compose logs -f n8n

# Logs PostgreSQL
docker-compose logs -f postgres

# Logs Redis
docker-compose logs -f redis
```

## 🛠️ Maintenance

### Backups Quotidiens

```bash
# Script automatique (voir CONFIGURATION.md)
./backup.sh

# Cron quotidien à 3h du matin
0 3 * * * /path/to/backup.sh
```

### Nettoyage Base de Données

```sql
-- Conversations > 90 jours
DELETE FROM conversation_history WHERE created_at < NOW() - INTERVAL '90 days';

-- Recherches juridiques expirées
SELECT cleanup_expired_research();

-- Logs workflow > 30 jours
DELETE FROM workflow_logs WHERE created_at < NOW() - INTERVAL '30 days';
```

## 🔐 Sécurité

### Recommandations Production

```bash
# 1. SSL/HTTPS obligatoire
# Utiliser un reverse proxy (Nginx, Traefik, Caddy)

# 2. Variables d'environnement sécurisées
# Ne jamais committer les .env

# 3. Authentification n8n forte
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=mot_de_passe_complexe_32_chars

# 4. PostgreSQL avec SSL
# Activer SSL dans la config Postgres

# 5. Rate limiting Telegram
# Limiter à 10 requêtes/minute par utilisateur

# 6. Backup chiffrés
# Chiffrer les backups avec GPG ou similaire
```

## 📚 Documentation

- **CONFIGURATION.md** - Guide complet de configuration (schéma SQL, credentials, troubleshooting)
- **README.md** - Ce fichier (vue d'ensemble et quick start)
- **assistant-juridique-monolithique.json** - Le workflow n8n

## 🤝 Support

### Problèmes Courants

#### Bot Telegram ne répond pas
```bash
# Vérifier le webhook
curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo

# Vérifier les logs
docker-compose logs n8n | grep telegram
```

#### Erreur PostgreSQL
```bash
# Tester la connexion
docker exec -it assistant-postgres psql -U n8n_assistant -d assistant_juridique

# Vérifier les tables
\dt
```

#### Timeout OpenAI
```javascript
// Augmenter le timeout dans les nodes AI
"timeout": 60000
```

### Ressources

- [Documentation n8n](https://docs.n8n.io/)
- [Communauté n8n](https://community.n8n.io/)
- [LangChain Docs](https://python.langchain.com/)
- [Telegram Bot API](https://core.telegram.org/bots/api)

## 📝 Licence

Ce projet est fourni à titre d'exemple et de démonstration. Adaptez-le à vos besoins spécifiques.

## 🎯 Roadmap

### Version Actuelle (v1.0)
- ✅ Architecture monolithique complète
- ✅ 4 branches fonctionnelles
- ✅ Integration Telegram, Gmail, OpenAI
- ✅ PostgreSQL + Redis
- ✅ Documentation complète

### Améliorations Futures
- [ ] Migration vers architecture modulaire (micro-services)
- [ ] Interface web de gestion
- [ ] Support multi-langue
- [ ] Analytics avancés
- [ ] Integration Microsoft 365
- [ ] Support vocale (Telegram Voice)
- [ ] OCR pour documents scannés
- [ ] Recherche sémantique avancée

## 🌟 Cas d'Usage

### Exemple 1: Avocat Solo
*"Résume mes emails urgents de cette semaine"*

→ Active: Email + CRM
→ Résultat: Liste des emails urgents avec suggestions d'action

### Exemple 2: Cabinet Juridique
*"Trouve la jurisprudence récente sur clause de non-concurrence dans le secteur tech"*

→ Active: Juridique + CRM
→ Résultat: Analyse complète avec 5-10 jurisprudences pertinentes

### Exemple 3: Service Juridique Entreprise
*"Rédige une lettre de mise en demeure pour retard de paiement"*

→ Active: Rédaction + CRM
→ Résultat: Document complet formaté et prêt à envoyer

### Exemple 4: Requête Complexe
*"J'ai reçu des emails urgents, je dois répondre au client Dupont avec une analyse sur la rupture conventionnelle et rédiger un contrat de prestation"*

→ Active: Email + Juridique + Rédaction + CRM
→ Résultat: Synthèse complète multi-agents en une seule réponse

## 💡 Conseils d'Utilisation

### Optimiser les Performances

1. **Cache Redis**: Réduire les requêtes répétées
2. **Indexes PostgreSQL**: Accélérer les queries
3. **Rate limiting**: Éviter les abus
4. **Batch processing**: Grouper les emails

### Améliorer les Résultats IA

1. **Few-shot examples**: Ajouter des exemples dans les prompts
2. **Temperature**: Ajuster entre 0.3 (précis) et 0.7 (créatif)
3. **Max tokens**: Augmenter pour réponses détaillées
4. **System messages**: Bien définir le rôle de l'IA

### Scaling

- **Vertical**: Augmenter RAM/CPU du serveur n8n
- **Horizontal**: Migrer vers architecture modulaire
- **Queue**: Ajouter un système de queue (Bull, RabbitMQ)
- **Load balancing**: Distribuer les webhooks Telegram

## 🎉 Conclusion

Vous disposez maintenant d'un **assistant juridique intelligent complet** intégré dans un workflow n8n monolithique.

**Temps de mise en place**: 2-4 heures
**Temps de latence moyen**: 10-15 secondes
**Complexité**: Intermédiaire
**Scalabilité**: Petites/moyennes équipes (< 100 requêtes/jour)

Pour toute question, consultez **CONFIGURATION.md** ou la documentation n8n officielle.

**Bon déploiement ! 🚀⚖️**