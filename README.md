# Architecture Projet DevOps Web - Proxmox Orchestration

## 📁 Structure du Projet

```
devops-infra-web/
├── frontend/                    # React App
│   ├── src/
│   │   ├── components/
│   │   │   ├── VMCreator/
│   │   │   │   ├── OSSelector.jsx
│   │   │   │   ├── VMConfiguration.jsx
│   │   │   │   └── VMSummary.jsx
│   │   │   ├── AnsibleRunner/
│   │   │   │   ├── PlaybookSelector.jsx
│   │   │   │   ├── RoleSelector.jsx
│   │   │   │   └── ExecutionLogs.jsx
│   │   │   ├── Dashboard/
│   │   │   │   ├── VMList.jsx
│   │   │   │   ├── VMStatus.jsx
│   │   │   │   └── Statistics.jsx
│   │   │   └── Layout/
│   │   │       ├── Navbar.jsx
│   │   │       └── Sidebar.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── CreateVM.jsx
│   │   │   ├── ManageVMs.jsx
│   │   │   └── Ansible.jsx
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   └── websocket.js
│   │   ├── store/
│   │   │   └── index.js
│   │   └── App.jsx
│   └── package.json
│
├── backend/                     # Node.js API
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── vmController.js
│   │   │   ├── ansibleController.js
│   │   │   └── terraformController.js
│   │   ├── services/
│   │   │   ├── terraformService.js
│   │   │   ├── ansibleService.js
│   │   │   ├── sshService.js
│   │   │   └── proxmoxService.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   └── validation.js
│   │   ├── routes/
│   │   │   ├── vm.routes.js
│   │   │   ├── ansible.routes.js
│   │   │   └── terraform.routes.js
│   │   ├── models/
│   │   │   ├── VM.js
│   │   │   └── Deployment.js
│   │   ├── utils/
│   │   │   ├── cloudInit.js
│   │   │   ├── sshKeyGenerator.js
│   │   │   └── logger.js
│   │   ├── websocket/
│   │   │   └── deploymentSocket.js
│   │   └── server.js
│   ├── terraform/              # Vos fichiers Terraform existants
│   ├── ansible/                # Vos fichiers Ansible existants
│   └── package.json
│
└── docker-compose.yml          # Optionnel : PostgreSQL + Redis
```

## 🎯 Fonctionnalités Clés

### 1. Interface de Création de VM
- **Sélection OS** : Ubuntu, Debian, Arch
- **Configuration** : CPU, RAM, Disque, Réseau
- **Génération automatique** : Clés SSH, Cloud-init
- **Preview** : Aperçu de la configuration avant déploiement

### 2. Orchestration Ansible
- **Sélection de Playbooks** : base.yml, dev.yml, web.yml, etc.
- **Sélection de Rôles** : nginx, mongodb, jenkins, etc.
- **Inventaire dynamique** : Mise à jour automatique du hosts.yml
- **Logs en temps réel** : WebSocket pour suivre l'exécution

### 3. Dashboard de Gestion
- **Liste des VMs** : État, IP, OS, ressources
- **Actions** : Start, Stop, Restart, Delete
- **Statistiques** : Utilisation des ressources
- **Historique** : Déploiements récents

## 🔧 Technologies

### Frontend
- **React** 18+ avec Hooks
- **TailwindCSS** pour le styling
- **React Query** pour la gestion des requêtes
- **Zustand** ou Redux pour l'état global
- **Socket.io-client** pour les logs temps réel
- **React Router** pour la navigation

### Backend
- **Node.js** avec Express
- **Socket.io** pour WebSocket
- **node-ssh** pour exécution SSH
- **child_process** pour Terraform/Ansible
- **PostgreSQL** pour la persistance (optionnel)
- **Redis** pour les queues de jobs (optionnel)

## 🚀 Workflow de Déploiement

### Création de VM
1. **Frontend** : Utilisateur configure la VM
2. **API** : POST `/api/vms/create`
3. **Backend** :
   - Génère clés SSH
   - Crée fichiers cloud-init
   - Exécute Terraform apply
   - Parse les outputs Terraform
   - Met à jour le hosts.yml Ansible
4. **WebSocket** : Envoie les logs en temps réel
5. **Frontend** : Affiche le statut et les infos de connexion

### Déploiement Ansible
1. **Frontend** : Sélection de VMs + Playbook/Rôles
2. **API** : POST `/api/ansible/deploy`
3. **Backend** :
   - Valide l'inventaire
   - Construit la commande ansible-playbook
   - Exécute le playbook
   - Stream les logs via WebSocket
4. **Frontend** : Affiche progression et résultats

## 📊 Modèle de Données

### VM
```javascript
{
  id: UUID,
  name: string,
  hostname: string,
  os: 'ubuntu' | 'debian' | 'arch',
  status: 'creating' | 'running' | 'stopped' | 'error',
  ip: string,
  cpu: number,
  memory: number,
  disk: number,
  sshKey: string,
  sshUser: string,
  createdAt: Date,
  proxmoxVmId: number
}
```

### Deployment
```javascript
{
  id: UUID,
  type: 'terraform' | 'ansible',
  status: 'pending' | 'running' | 'success' | 'failed',
  vms: [VM],
  playbook: string,
  roles: [string],
  logs: string,
  startedAt: Date,
  completedAt: Date
}
```

## 🔐 Sécurité

- **Authentification** : JWT ou sessions
- **Validation** : Joi/Zod pour valider les inputs
- **CORS** : Configuration stricte
- **Rate Limiting** : Protection contre les abus
- **Clés SSH** : Stockage sécurisé, chiffrement
- **Logs** : Audit trail de toutes les actions

## 📡 API Endpoints

### VMs
- `GET /api/vms` - Liste toutes les VMs
- `GET /api/vms/:id` - Détails d'une VM
- `POST /api/vms/create` - Créer une ou plusieurs VMs
- `DELETE /api/vms/:id` - Détruire une VM
- `POST /api/vms/:id/start` - Démarrer une VM
- `POST /api/vms/:id/stop` - Arrêter une VM

### Ansible
- `GET /api/ansible/playbooks` - Liste les playbooks disponibles
- `GET /api/ansible/roles` - Liste les rôles disponibles
- `POST /api/ansible/deploy` - Exécuter un playbook
- `GET /api/ansible/deployments` - Historique des déploiements
- `GET /api/ansible/deployments/:id/logs` - Logs d'un déploiement

### Terraform
- `POST /api/terraform/plan` - Preview des changements
- `POST /api/terraform/apply` - Appliquer les changements
- `POST /api/terraform/destroy` - Détruire l'infrastructure

## 🎨 Interfaces Utilisateur

### Page Création VM
```
┌─────────────────────────────────────────┐
│  Créer des VMs                          │
├─────────────────────────────────────────┤
│  Système d'exploitation                 │
│  ☑ Ubuntu    Quantité: [3]            │
│  ☑ Debian    Quantité: [2]            │
│  ☐ Arch      Quantité: [1]            │
│                                         │
│  Configuration                          │
│  CPU: [2] cores                        │
│  RAM: [4] GB                           │
│  Disk: [20] GB                         │
│                                         │
│  [Prévisualiser] [Créer les VMs]       │
└─────────────────────────────────────────┘
```

### Page Ansible
```
┌─────────────────────────────────────────┐
│  Déployer avec Ansible                  │
├─────────────────────────────────────────┤
│  Sélectionner les VMs                   │
│  ☑ serveur-ubuntu1.local               │
│  ☑ serveur-ubuntu2.local               │
│  ☐ serveur-debian1.local               │
│                                         │
│  Playbook: [base.yml ▼]                │
│                                         │
│  Rôles additionnels:                    │
│  ☑ nginx                               │
│  ☑ nodejs                              │
│  ☐ mongodb                             │
│                                         │
│  [Lancer le déploiement]               │
│                                         │
│  📋 Logs d'exécution                   │
│  ┌───────────────────────────────────┐ │
│  │ PLAY [Apply base configuration]   │ │
│  │ TASK [Update apt cache]           │ │
│  │ ok: [serveur-ubuntu1.local]       │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

## 🔄 Intégration avec votre code existant

Le backend utilisera directement :
- Votre script `script.sh` (réécrit en Node.js)
- Vos modules Terraform existants
- Votre structure Ansible complète

Pas besoin de tout réécrire, juste d'orchestrer !