# 🚀 Configuration et Déploiement - Assistant Juridique Monolithique

## 📋 Vue d'Ensemble

Ce document détaille toutes les étapes pour configurer et déployer l'assistant juridique monolithique n8n.

**Workflow:** `assistant-juridique-monolithique.json`
**Nodes:** 36 nodes répartis en 4 branches
**Services requis:** PostgreSQL, Redis, Telegram Bot, OpenAI API, Gmail API

---

## 1️⃣ Prérequis

### Services Externes

#### Telegram Bot
```bash
# 1. Créer un bot via @BotFather sur Telegram
# 2. Récupérer le token d'API
# 3. Configurer les commandes :
/start - Démarrer l'assistant
/help - Aide et documentation
/dashboard - Tableau de bord client
```

#### OpenAI API
```bash
# Obtenir une clé API sur https://platform.openai.com/
# Modèle recommandé: gpt-4-turbo
# Coût estimé: ~$0.50-2.00 par conversation complète
```

#### Gmail API
```bash
# 1. Créer un projet Google Cloud
# 2. Activer Gmail API
# 3. Créer des credentials OAuth 2.0
# 4. Autoriser les scopes: gmail.readonly, gmail.send
```

#### APIs Juridiques (Optionnelles)
```bash
# Legifrance API: https://api.gouv.fr/les-api/api-legifrance
# Doctrine API: https://www.doctrine.fr/api (nécessite compte premium)
```

---

## 2️⃣ Installation PostgreSQL

### Schema SQL Complet

```sql
-- ============================================
-- SCHÉMA COMPLET BASE DE DONNÉES
-- Assistant Juridique Monolithique
-- ============================================

-- Extension pour UUID
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ============================================
-- TABLE: clients
-- ============================================
CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  telegram_id VARCHAR(255) UNIQUE NOT NULL,
  nom VARCHAR(255),
  prenom VARCHAR(255),
  email VARCHAR(255),
  telephone VARCHAR(50),
  type_client VARCHAR(50) DEFAULT 'particulier', -- particulier, entreprise, avocat
  status VARCHAR(50) DEFAULT 'new', -- new, active, dormant, requires_immediate_attention
  engagement_score INTEGER DEFAULT 0, -- 0-100
  urgency_level VARCHAR(50) DEFAULT 'low', -- low, medium, high, critical
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  last_interaction_at TIMESTAMP
);

CREATE INDEX idx_clients_telegram_id ON clients(telegram_id);
CREATE INDEX idx_clients_status ON clients(status);
CREATE INDEX idx_clients_urgency ON clients(urgency_level);

-- ============================================
-- TABLE: emails
-- ============================================
CREATE TABLE emails (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  gmail_id VARCHAR(255) UNIQUE NOT NULL,
  sender TEXT,
  recipient TEXT,
  subject TEXT,
  snippet TEXT,
  body TEXT,
  received_at TIMESTAMP,
  urgency VARCHAR(50), -- urgent, normal, low
  category VARCHAR(50), -- juridique, commercial, admin, autre
  needs_response BOOLEAN DEFAULT FALSE,
  summary TEXT,
  suggested_action TEXT,
  processed_at TIMESTAMP,
  responded_at TIMESTAMP,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_emails_client_id ON emails(client_id);
CREATE INDEX idx_emails_gmail_id ON emails(gmail_id);
CREATE INDEX idx_emails_urgency ON emails(urgency);
CREATE INDEX idx_emails_needs_response ON emails(needs_response) WHERE needs_response = TRUE;

-- ============================================
-- TABLE: interactions
-- ============================================
CREATE TABLE interactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL, -- telegram_message, email, document, phone_call
  description TEXT,
  source VARCHAR(50), -- telegram, gmail, manual
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_interactions_client_id ON interactions(client_id);
CREATE INDEX idx_interactions_created_at ON interactions(created_at DESC);
CREATE INDEX idx_interactions_type ON interactions(type);

-- ============================================
-- TABLE: conversation_history
-- ============================================
CREATE TABLE conversation_history (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL, -- user, assistant, system
  content TEXT NOT NULL,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_conversation_client_id ON conversation_history(client_id);
CREATE INDEX idx_conversation_created_at ON conversation_history(created_at DESC);

-- ============================================
-- TABLE: documents
-- ============================================
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  type VARCHAR(50), -- contract, letter, memo, brief
  title TEXT NOT NULL,
  content TEXT,
  template VARCHAR(100),
  status VARCHAR(50) DEFAULT 'draft', -- draft, reviewed, sent, signed
  file_path TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_documents_client_id ON documents(client_id);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_type ON documents(type);

-- ============================================
-- TABLE: pending_actions
-- ============================================
CREATE TABLE pending_actions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  action_type VARCHAR(50), -- respond_email, call_client, review_document, deadline
  description TEXT,
  due_date TIMESTAMP,
  priority VARCHAR(50) DEFAULT 'medium', -- low, medium, high, urgent
  status VARCHAR(50) DEFAULT 'pending', -- pending, in_progress, completed, cancelled
  completed_at TIMESTAMP,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_pending_actions_client_id ON pending_actions(client_id);
CREATE INDEX idx_pending_actions_status ON pending_actions(status) WHERE status = 'pending';
CREATE INDEX idx_pending_actions_due_date ON pending_actions(due_date);
CREATE INDEX idx_pending_actions_priority ON pending_actions(priority);

-- ============================================
-- TABLE: legal_research (Cache des recherches juridiques)
-- ============================================
CREATE TABLE legal_research (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  query TEXT NOT NULL,
  query_hash VARCHAR(64) UNIQUE, -- MD5 hash pour cache
  results JSONB NOT NULL,
  sources JSONB DEFAULT '[]',
  confidence_score DECIMAL(3,2), -- 0.00 to 1.00
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP DEFAULT NOW() + INTERVAL '7 days'
);

CREATE INDEX idx_legal_research_query_hash ON legal_research(query_hash);
CREATE INDEX idx_legal_research_expires_at ON legal_research(expires_at);

-- ============================================
-- TABLE: workflow_logs (Monitoring)
-- ============================================
CREATE TABLE workflow_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES clients(id),
  branch VARCHAR(50), -- email, legal, crm, writing
  execution_id VARCHAR(255),
  status VARCHAR(50), -- started, success, error
  duration_ms INTEGER,
  error_message TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_workflow_logs_client_id ON workflow_logs(client_id);
CREATE INDEX idx_workflow_logs_branch ON workflow_logs(branch);
CREATE INDEX idx_workflow_logs_status ON workflow_logs(status);
CREATE INDEX idx_workflow_logs_created_at ON workflow_logs(created_at DESC);

-- ============================================
-- FONCTIONS UTILITAIRES
-- ============================================

-- Fonction: Mise à jour automatique de updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Triggers pour updated_at
CREATE TRIGGER update_clients_updated_at
  BEFORE UPDATE ON clients
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_documents_updated_at
  BEFORE UPDATE ON documents
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

-- Fonction: Nettoyage automatique des recherches expirées
CREATE OR REPLACE FUNCTION cleanup_expired_research()
RETURNS void AS $$
BEGIN
  DELETE FROM legal_research WHERE expires_at < NOW();
END;
$$ LANGUAGE plpgsql;

-- Créer un job cron pour nettoyer quotidiennement (si pg_cron installé)
-- SELECT cron.schedule('cleanup-research', '0 3 * * *', $$SELECT cleanup_expired_research()$$);

-- ============================================
-- VUES UTILES
-- ============================================

-- Vue: Clients actifs avec statistiques
CREATE OR REPLACE VIEW v_active_clients AS
SELECT
  c.id,
  c.telegram_id,
  c.nom,
  c.prenom,
  c.status,
  c.engagement_score,
  c.urgency_level,
  COUNT(DISTINCT i.id) as interaction_count,
  COUNT(DISTINCT e.id) FILTER (WHERE e.needs_response = TRUE) as pending_emails,
  COUNT(DISTINCT pa.id) FILTER (WHERE pa.status = 'pending') as pending_actions,
  MAX(i.created_at) as last_interaction
FROM clients c
LEFT JOIN interactions i ON c.id = i.client_id
LEFT JOIN emails e ON c.id = e.client_id
LEFT JOIN pending_actions pa ON c.id = pa.client_id
WHERE c.status != 'dormant'
GROUP BY c.id;

-- Vue: Dashboard urgences
CREATE OR REPLACE VIEW v_urgent_dashboard AS
SELECT
  'email' as type,
  e.id::text as item_id,
  c.telegram_id,
  CONCAT(c.prenom, ' ', c.nom) as client_name,
  e.subject as title,
  e.urgency as level,
  e.received_at as created_at
FROM emails e
JOIN clients c ON e.client_id = c.id
WHERE e.urgency = 'urgent' AND e.needs_response = TRUE

UNION ALL

SELECT
  'action' as type,
  pa.id::text as item_id,
  c.telegram_id,
  CONCAT(c.prenom, ' ', c.nom) as client_name,
  pa.description as title,
  pa.priority as level,
  pa.due_date as created_at
FROM pending_actions pa
JOIN clients c ON pa.client_id = c.id
WHERE pa.status = 'pending' AND pa.priority IN ('urgent', 'high')

ORDER BY created_at DESC;

-- ============================================
-- DONNÉES DE TEST (OPTIONNEL)
-- ============================================

-- Insérer un client de test
INSERT INTO clients (
  telegram_id,
  nom,
  prenom,
  email,
  type_client
) VALUES (
  '123456789',
  'Dupont',
  'Jean',
  'jean.dupont@example.com',
  'particulier'
) ON CONFLICT (telegram_id) DO NOTHING;

-- ============================================
-- PERMISSIONS (À ADAPTER SELON VOS BESOINS)
-- ============================================

-- Créer un utilisateur dédié pour n8n
-- CREATE USER n8n_user WITH PASSWORD 'votre_mot_de_passe_securise';

-- Donner les permissions nécessaires
-- GRANT CONNECT ON DATABASE votre_database TO n8n_user;
-- GRANT USAGE ON SCHEMA public TO n8n_user;
-- GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO n8n_user;
-- GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO n8n_user;

-- ============================================
-- MONITORING ET MAINTENANCE
-- ============================================

-- Requête: Statistiques générales
CREATE OR REPLACE VIEW v_stats_overview AS
SELECT
  (SELECT COUNT(*) FROM clients WHERE status = 'active') as active_clients,
  (SELECT COUNT(*) FROM emails WHERE needs_response = TRUE) as pending_emails,
  (SELECT COUNT(*) FROM pending_actions WHERE status = 'pending') as pending_actions,
  (SELECT COUNT(*) FROM documents WHERE status = 'draft') as draft_documents,
  (SELECT COUNT(*) FROM workflow_logs WHERE created_at > NOW() - INTERVAL '24 hours') as executions_24h,
  (SELECT COUNT(*) FROM workflow_logs WHERE status = 'error' AND created_at > NOW() - INTERVAL '24 hours') as errors_24h;
```

### Configuration PostgreSQL pour n8n

```bash
# Installer PostgreSQL (Ubuntu/Debian)
sudo apt update
sudo apt install postgresql postgresql-contrib

# Se connecter
sudo -u postgres psql

# Créer la base de données
CREATE DATABASE assistant_juridique;

# Créer un utilisateur
CREATE USER n8n_assistant WITH PASSWORD 'votre_mot_de_passe_securise';

# Donner les permissions
GRANT ALL PRIVILEGES ON DATABASE assistant_juridique TO n8n_assistant;

# Se connecter à la base
\c assistant_juridique

# Exécuter le schéma complet ci-dessus
\i schema.sql
```

---

## 3️⃣ Installation Redis

### Installation et Configuration

```bash
# Installer Redis (Ubuntu/Debian)
sudo apt install redis-server

# Configurer Redis
sudo nano /etc/redis/redis.conf

# Modifier ces paramètres :
# bind 127.0.0.1
# maxmemory 256mb
# maxmemory-policy allkeys-lru

# Redémarrer Redis
sudo systemctl restart redis-server

# Tester
redis-cli ping
# Doit retourner: PONG
```

### Configuration dans n8n

```
Host: localhost
Port: 6379
Database: 0
Password: (laisser vide si pas de mot de passe)
```

---

## 4️⃣ Configuration n8n

### Installation n8n

```bash
# Option 1: npm global
npm install n8n -g

# Option 2: Docker
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=admin \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n

# Option 3: Docker Compose (recommandé pour production)
# Voir section suivante
```

### Docker Compose Production

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: assistant_juridique
      POSTGRES_USER: n8n_assistant
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./schema.sql:/docker-entrypoint-initdb.d/schema.sql
    networks:
      - assistant_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n_assistant"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    networks:
      - assistant_network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  n8n:
    image: n8nio/n8n:latest
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - NODE_ENV=production
      - WEBHOOK_URL=${WEBHOOK_URL}
      - GENERIC_TIMEZONE=Europe/Paris
      - TZ=Europe/Paris
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - assistant_network
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
  n8n_data:

networks:
  assistant_network:
    driver: bridge
```

### Fichier .env

```bash
# .env
POSTGRES_PASSWORD=votre_mot_de_passe_postgres_securise
N8N_USER=admin
N8N_PASSWORD=votre_mot_de_passe_n8n_securise
N8N_HOST=votre-domaine.com
WEBHOOK_URL=https://votre-domaine.com/
```

---

## 5️⃣ Import du Workflow

### Méthode 1: Interface n8n

```bash
# 1. Démarrer n8n
n8n start

# 2. Ouvrir http://localhost:5678

# 3. Aller dans Workflows → Import from File

# 4. Sélectionner assistant-juridique-monolithique.json

# 5. Le workflow sera importé avec tous les nodes
```

### Méthode 2: CLI

```bash
# Import via CLI
n8n import:workflow --input=./assistant-juridique-monolithique.json

# Lister les workflows
n8n list:workflow

# Activer le workflow
n8n update:workflow --id=<workflow-id> --active=true
```

---

## 6️⃣ Configuration des Credentials

### Dans n8n, créer les credentials suivants :

#### 1. Telegram API

```
Nom: Telegram Account
Type: Telegram
Access Token: [Votre token de @BotFather]
```

#### 2. PostgreSQL

```
Nom: PostgreSQL Account
Type: Postgres
Host: localhost (ou nom du service Docker)
Database: assistant_juridique
User: n8n_assistant
Password: [Votre mot de passe]
Port: 5432
SSL: Disable (ou Enable en production)
```

#### 3. Redis

```
Nom: Redis Account
Type: Redis
Host: localhost
Port: 6379
Database: 0
Password: (vide si pas configuré)
```

#### 4. OpenAI API

```
Nom: OpenAI Account
Type: OpenAI
API Key: [Votre clé OpenAI]
Organization ID: (optionnel)
```

#### 5. Gmail OAuth2

```
Nom: Gmail OAuth2
Type: Gmail OAuth2 API
Client ID: [Google Cloud Client ID]
Client Secret: [Google Cloud Client Secret]
Authorization URL: https://accounts.google.com/o/oauth2/v2/auth
Access Token URL: https://oauth2.googleapis.com/token
Scope: https://www.googleapis.com/auth/gmail.readonly
Auth URI Query Parameters: access_type=offline&prompt=consent
```

#### 6. Legifrance API (Optionnel)

```
Nom: Legifrance API Key
Type: Header Auth
Name: Authorization
Value: Bearer [Votre token Legifrance]
```

#### 7. Doctrine API (Optionnel)

```
Nom: Doctrine API Key
Type: Header Auth
Name: X-API-Key
Value: [Votre clé Doctrine]
```

---

## 7️⃣ Configuration du RAG Juridique

### Option 1: Service RAG Local (FastAPI)

```python
# rag_service.py
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List, Optional
import chromadb
from sentence_transformers import SentenceTransformer

app = FastAPI()

# Initialize ChromaDB
client = chromadb.Client()
collection = client.get_or_create_collection("legal_docs")

# Initialize embedding model
model = SentenceTransformer('intfloat/multilingual-e5-large')

class Query(BaseModel):
    query: str
    top_k: int = 5
    filters: Optional[dict] = None

@app.post("/rag/query")
async def query_rag(query: Query):
    # Embed query
    query_embedding = model.encode(query.query).tolist()

    # Search in ChromaDB
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=query.top_k,
        where=query.filters
    )

    return {
        "query": query.query,
        "results": results['documents'][0],
        "metadata": results['metadatas'][0],
        "distances": results['distances'][0]
    }

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

```bash
# Installer les dépendances
pip install fastapi uvicorn chromadb sentence-transformers

# Lancer le service
python rag_service.py
```

### Option 2: Utiliser un service cloud

- Pinecone
- Weaviate Cloud
- Qdrant Cloud

---

## 8️⃣ Tests et Validation

### Test 1: Connexion Telegram

```bash
# Envoyer un message à votre bot Telegram
/start

# Réponse attendue: Message d'accueil
```

### Test 2: Test complet des branches

```
Message: "Résume les emails urgents et trouve la jurisprudence sur clause résolutoire"

Branches activées:
✓ Email (recherche Gmail)
✓ Juridique (RAG + Legifrance)
✓ CRM (log interaction)
✗ Rédaction (inactive)

Réponse attendue: Synthèse complète des emails + analyse juridique
```

### Test 3: Vérification base de données

```sql
-- Vérifier les données créées
SELECT * FROM clients ORDER BY created_at DESC LIMIT 5;
SELECT * FROM interactions ORDER BY created_at DESC LIMIT 10;
SELECT * FROM conversation_history ORDER BY created_at DESC LIMIT 10;
```

---

## 9️⃣ Monitoring et Logs

### Dashboard PostgreSQL

```sql
-- Créer une vue pour monitoring
CREATE OR REPLACE VIEW v_workflow_performance AS
SELECT
  DATE(created_at) as date,
  branch,
  COUNT(*) as executions,
  AVG(duration_ms) as avg_duration_ms,
  MAX(duration_ms) as max_duration_ms,
  COUNT(*) FILTER (WHERE status = 'error') as errors
FROM workflow_logs
WHERE created_at > NOW() - INTERVAL '7 days'
GROUP BY DATE(created_at), branch
ORDER BY date DESC, branch;

-- Consulter
SELECT * FROM v_workflow_performance;
```

### Logs n8n

```bash
# Voir les logs en temps réel
docker-compose logs -f n8n

# Logs PostgreSQL
docker-compose logs -f postgres

# Logs Redis
docker-compose logs -f redis
```

---

## 🔟 Maintenance

### Backups Automatiques

```bash
# backup.sh
#!/bin/bash

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups"

# Backup PostgreSQL
docker exec assistant-postgres pg_dump -U n8n_assistant assistant_juridique | gzip > "$BACKUP_DIR/postgres_$DATE.sql.gz"

# Backup n8n workflows
docker exec assistant-n8n n8n export:workflow --all --output=/tmp/workflows.json
docker cp assistant-n8n:/tmp/workflows.json "$BACKUP_DIR/n8n_workflows_$DATE.json"

# Backup Redis (optionnel)
docker exec assistant-redis redis-cli SAVE
docker cp assistant-redis:/data/dump.rdb "$BACKUP_DIR/redis_$DATE.rdb"

# Nettoyer les anciens backups (> 30 jours)
find "$BACKUP_DIR" -name "*.gz" -mtime +30 -delete
find "$BACKUP_DIR" -name "*.json" -mtime +30 -delete
find "$BACKUP_DIR" -name "*.rdb" -mtime +30 -delete

echo "Backup completed: $DATE"
```

```bash
# Rendre exécutable
chmod +x backup.sh

# Ajouter au cron quotidien
crontab -e
# Ajouter: 0 3 * * * /path/to/backup.sh
```

### Nettoyage Base de Données

```sql
-- Nettoyer les anciennes conversations (> 90 jours)
DELETE FROM conversation_history
WHERE created_at < NOW() - INTERVAL '90 days';

-- Nettoyer les recherches juridiques expirées
SELECT cleanup_expired_research();

-- Nettoyer les logs de workflow (> 30 jours)
DELETE FROM workflow_logs
WHERE created_at < NOW() - INTERVAL '30 days';
```

---

## 📊 Métriques de Performance

### Objectifs

- **Latence moyenne**: < 15 secondes
- **Taux de succès**: > 95%
- **Disponibilité**: > 99%

### Queries de Monitoring

```sql
-- Performance par branche
SELECT
  branch,
  COUNT(*) as executions,
  AVG(duration_ms) / 1000.0 as avg_seconds,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY duration_ms) / 1000.0 as p95_seconds
FROM workflow_logs
WHERE created_at > NOW() - INTERVAL '24 hours'
GROUP BY branch;

-- Taux d'erreur
SELECT
  DATE(created_at) as date,
  COUNT(*) as total,
  COUNT(*) FILTER (WHERE status = 'error') as errors,
  (COUNT(*) FILTER (WHERE status = 'error')::float / COUNT(*) * 100) as error_rate
FROM workflow_logs
WHERE created_at > NOW() - INTERVAL '7 days'
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

---

## 🆘 Troubleshooting

### Problème: Le bot Telegram ne répond pas

```bash
# Vérifier le webhook Telegram
curl https://api.telegram.org/bot<YOUR_TOKEN>/getWebhookInfo

# Vérifier les logs n8n
docker-compose logs -f n8n | grep -i telegram

# Retester le webhook
curl -X POST https://votre-domaine.com/webhook-test/<webhook-id>
```

### Problème: Erreur PostgreSQL connection

```bash
# Vérifier la connexion
docker exec -it assistant-postgres psql -U n8n_assistant -d assistant_juridique

# Vérifier les permissions
\du
\l

# Tester une requête
SELECT COUNT(*) FROM clients;
```

### Problème: OpenAI API timeout

```javascript
// Dans les nodes AI, augmenter le timeout
{
  "timeout": 60000, // 60 secondes au lieu de 30
  "max_tokens": 2000
}
```

### Problème: Merge Node ne reçoit pas toutes les branches

```
Cause: Une branche s'exécute mais ne renvoie pas de données au Merge

Solution:
1. Ajouter des nodes "No Op" à la fin de chaque branche inactive
2. S'assurer que les Switch nodes ont un fallback configuré
3. Vérifier que le Merge node attend bien 4 inputs
```

---

## 📚 Ressources Additionnelles

- [Documentation n8n](https://docs.n8n.io/)
- [Communauté n8n](https://community.n8n.io/)
- [API Legifrance](https://api.gouv.fr/documentation/api-legifrance)
- [LangChain Documentation](https://python.langchain.com/)

---

## ✅ Checklist Déploiement Production

- [ ] PostgreSQL installé et schema créé
- [ ] Redis installé et configuré
- [ ] Telegram Bot créé et token obtenu
- [ ] OpenAI API key configurée
- [ ] Gmail OAuth configuré
- [ ] n8n installé (Docker recommandé)
- [ ] Workflow importé
- [ ] Tous les credentials configurés
- [ ] RAG service déployé (si local)
- [ ] Tests complets effectués
- [ ] Backups automatiques configurés
- [ ] Monitoring mis en place
- [ ] SSL/HTTPS configuré (production)
- [ ] Logs configurés
- [ ] Documentation à jour

---

**Résultat**: Un assistant juridique monolithique n8n complètement configuré et prêt à l'emploi ! 🎉
