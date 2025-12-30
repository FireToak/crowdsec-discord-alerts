# 🛡️ CrowdSec Discord Alerts - Surveillance Infrastructure

Ce dépôt contient les fichiers de configuration nécessaires pour interfacer **CrowdSec** avec **Discord**. L'objectif est de recevoir des alertes en temps réel via Webhook lorsqu'une menace est détectée et bannie sur le VPS (Reverse Proxy).

Le système utilise des **Embeds riches** pour afficher le contexte de l'attaque (IP, Pays, Scénario) ainsi que les preuves techniques (logs) extraites automatiquement.

## 🏗️ Architecture Technique

Le module de notification s'intègre dans la stack de sécurité suivante :

* **Moteur de détection :** CrowdSec (Analyse comportementale des logs)
* **Notification :** Webhook Discord (Canal dédié SecOps)
* **Formatage :** Template Go personnalisé (Support universel SSH, HTTP, etc.)
* **Infrastructure Cible :** VPS agissant comme Reverse Proxy / WAF en amont du réseau On-Premise.

## 📂 Structure du dépôt

* `discord.yaml` : Le modèle de notification (Template) configuré pour générer des Embeds JSON avec extraction dynamique des métadonnées (Log lines).
* `profiles.yaml` : Configuration du profil de remédiation pour activer le plugin `discord_alert` lors d'un bannissement.

## 🚀 Prérequis

* CrowdSec installé et fonctionnel sur le serveur (Linux).
* Un serveur Discord avec les droits "Gérer les Webhooks".
* Accès root/sudo sur le serveur pour modifier `/etc/crowdsec/`.

## 🛠️ Installation

1. **Cloner le dépôt :**
```bash
git clone https://github.com/ton-user/crowdsec-discord-alerts.git
cd crowdsec-discord-alerts
```

2. **Mise en place des configurations :**
Copiez les fichiers dans le répertoire de configuration de CrowdSec.
```bash
# Copie du template de notification
sudo cp discord.yaml /etc/crowdsec/notifications/

# Copie du profil (Attention : écrase la config existante, vérifiez avant)
sudo cp profiles.yaml /etc/crowdsec/

```

3. **Configuration du Webhook :**
Éditez le fichier pour y insérer votre URL Webhook Discord secrète.
```bash
sudo nano /etc/crowdsec/notifications/discord.yaml
# Remplacez "URL_WEBHOOK_ICI" par votre lien Discord
```

4. **Activation et Redémarrage :**
Assurez-vous que le fichier est déclaré dans `config.yaml` puis redémarrez le service.
```bash
# Vérifiez la section 'notifications' dans /etc/crowdsec/config.yaml
sudo systemctl restart crowdsec
```

5. **Test de fonctionnement :**
Simulez un ban manuel pour valider la réception de l'alerte.
```bash
sudo cscli decisions add --ip 1.2.3.4 --duration 30s --reason "Test Infra"
```

## 👤 Auteur

**Louis MEDO** - Étudiant BTS SIO (SISR)
*Projet réalisé dans le cadre de la sécurisation d'une infrastructure hybride (VPS & On-Premise).*