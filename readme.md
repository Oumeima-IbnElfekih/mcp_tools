# Corporate Tools Server (MCP)

Ce dépôt contient un serveur de micro-outils d'entreprise basé sur le protocole **MCP (Model Context Protocol)** utilisant le framework **FastMCP**. Il expose des outils permettant à un agent d'intelligence artificielle de consulter les politiques RH, de créer des tickets de support informatique et d'envoyer des e-mails externes de manière sécurisée.

Le serveur intègre une politique de sécurité stricte (`TOOLS_SECURITY`) pour classifier les risques liés à l'exécution de chaque outil (notamment la validation humaine requise pour les actions critiques).

---

## 📋 Fonctionnalités et Matrice de Sécurité

Les outils sont configurés selon le niveau de risque suivant :

| Outil | Description | Type | Risque | Confirmation Requise |
| :--- | :--- | :--- | :--- | :--- |
| `search_policy` | Consulter les procédures internes RH | `READ` | **LOW** | ❌ Non |
| `create_ticket` | Créer un ticket support informatique | `WRITE` | **MEDIUM** | ❌ Non |
| `send_email` | Envoyer un e-mail externe | `SEND` | **HIGH** |  Oui (Human-in-the-loop) |

> ⚠️ **Sécurité :** Les métadonnées de sécurité sont injectées directement dans les descriptions des outils (`docstrings`) afin que l'agent IA ou le client MCP puisse intercepter et valider l'action avant son exécution.

---

## 🛠️ Prérequis

Avant de commencer, assurez-vous d'avoir installé :
- **Python 3.10 ou supérieur**
- **pip** (gestionnaire de paquets Python)

---

##  Installation

**Python Version**

Recommended:

    Python >= 3.10

Check your version:

``` bash
python --version
```

------------------------------------------------------------------------

# ⚙️ Create Virtual Environment

## Windows

Create the environment:

``` bash
python -m venv venv
```

Activate:

``` bash
venv\\Scripts\\activate
```

You should see:

    (venv)

------------------------------------------------------------------------

## Linux / macOS

Create:

``` bash
python3 -m venv venv
```

Activate:

``` bash
source venv/bin/activate
```

------------------------------------------------------------------------

# 📦 Install Dependencies

Upgrade pip:

``` bash
python -m pip install --upgrade pip
```

Install packages:

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

# 🔑 Configure Groq API Key

Create a file:

    .env

at the project root.

Add:

``` env
GROQ_API_KEY=your_groq_api_key_here
```

Example:

``` env
GROQ_API_KEY=gsk_xxxxxxxxxxxxx
```

Never commit this file to GitHub.

------------------------------------------------------------------------

