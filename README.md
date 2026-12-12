# Projet SFY - Module Retrofit 4G/LTE pour Alarme Somfy Protexiom

Ce projet est un firmware embarqué développé pour **ESP32-S3-WROOM-1U** sous **Visual Studio Code** avec le framework **ESP-IDF v6.0.2**. Il agit comme un **module de modernisation (*retrofit*)** conçu pour remplacer les anciens transmetteurs GSM (2G/3G) des centrales d'alarme **Somfy Protexiom**.

Le système intercepte et interprète les trames et commandes AT émises par la centrale d'alarme Somfy, puis les traduit et les adapte pour un modem cellulaire moderne **SIMCom A7672E / A7670E (4G LTE)**.

> 🌐 **Plus d'informations, schémas et ressources matérielles disponibles sur :** [https://dsp-home.fr/](https://dsp-home.fr/)

---

## 📋 Table des matières

1. [Architecture du projet](#architecture-du-projet)
2. [Architecture Matérielle](#architecture-matérielle)
3. [Fonctionnalités Supportées](#fonctionnalités-supportées)
4. [Commandes AT Supportées et Traduites](#commandes-at-supportées-et-traduites)
5. [Installation et Déploiement (VS Code & ESP-IDF 6.0.2)](#installation-et-déploiement-vs-code--esp-idf-602)
6. [Configuration logicielle](#configuration-logicielle)
7. [Licence](#licence)

---

## 🏗️ Architecture du projet

Le code source est structuré de manière modulaire afin d'assurer l'émulation transparente d'un modem compatible Somfy d'un côté, et le pilotage du module 4G SIMCom de l'autre :

* **`main.c` / `main.h`** : Point d'entrée de l'application (`app_main`). Initialise le système NVS, les interfaces UART (liaison Somfy et liaison modem 4G), les GPIO de contrôle et lance les tâches FreeRTOS.
* **`hw_config.h`** : Fichier centralisant le mapping matériel (broches UART vers centrale Somfy, UART vers modem SIMCom, signaux `PWRKEY`, `RESET`, `RI`, `DTR`, surveillance batterie).
* **`SFY_handler.c` / `SFY_handler.h`** : Cœur de l'émulation **Somfy Protexiom**. Écoute les commandes AT envoyées par la centrale d'alarme, gère les machines d'état (initialisation, SMS, appels vocaux/DTMF, codes erreurs) et renvoie les réponses attendues par la centrale.
* **`LTE_handler.c` / `LTE_handler.h`** : Pilote de bas niveau pour le modem cellulaire **SIMCom A7672E / A7670E**. Gère la séquence de démarrage matériel, l'enregistrement sur le réseau 4G LTE, la gestion de la carte SIM, la réception/envoi de SMS et les appels.
* **`CMakeLists.txt`** : Configuration de compilation du composant principal pour ESP-IDF.

---

## 🔌 Architecture Matérielle

La carte électronique est volontairement épurée (aucun capteur embarqué) et repose uniquement sur trois composants principaux :

1. **Microcontrôleur : ESP32-S3-WROOM-1U** (connecteur antenne externe U.FL)
   * **Modèle utilisé :** `N16R8` (16 Mo Flash / 8 Mo PSRAM).
   * **Compatibilité :** Une version **`N8`** (8 Mo Flash, sans PSRAM) est amplement suffisante pour faire tourner le firmware. Une version **`N16R2`** est également tout à fait compatible si l'on souhaite conserver de la mémoire RAM externe (PSRAM).
2. **Module Cellulaire : SIMCom A7672E / A7670E**
   * Modem 4G LTE Cat-1 (avec repli 2G selon la variante) assurant les communications SMS et vocales/DTMF nécessaires à la centrale Somfy.
3. **Gestion de l'alimentation : Microchip MCP73833**
   * Contrôleur de charge linéaire pour batterie Li-Ion / LiPo (1 cellule), permettant de maintenir le module actif en cas de coupure secteur (secours autonome couplé à la batterie de la centrale).

### Interfaces de communication
* **UART 1 (Interface Somfy)** : Communication série avec la carte mère de la centrale Somfy Protexiom (émulation du modem d'origine).
* **UART 2 (Interface Modem 4G)** : Communication série AT avec le module SIMCom A7672E / A7670E.
* **GPIO de contrôle** : Pilotage de l'alimentation du modem (`PWRKEY`, `RESET`), gestion des signaux de contrôle de flux / sonnerie (`RI` - *Ring Indicator*) et lecture de l'état de charge.

---

## 🚀 Fonctionnalités Supportées

* **Émulation transparente du modem Somfy :** La centrale Protexiom dialogue avec l'ESP32-S3 exactement comme avec son module GSM d'origine, sans nécessiter de modification du firmware de l'alarme.
* **Passerelle SMS bidirectionnelle :**
  * Transmission des alertes d'intrusion, défauts secteur, autoprotection et états de mise en marche/arrêt envoyés par la centrale vers les numéros enregistrés via le réseau 4G.
  * Réception des commandes SMS envoyées par l'utilisateur (activation/désactivation d'alarme, demande d'état, pilotage sorties) et retransmission immédiate à la centrale.
* **Gestion des appels vocaux et codes DTMF :** Prise en charge des appels d'alerte sortants et des appels entrants permettant le pilotage à distance via le clavier téléphonique (DTMF).
* **Supervision réseau & Auto-récupération :** Surveillance permanente de l'enregistrement réseau LTE (`CREG`/`CEREG`), du niveau de signal (`CSQ`) et redémarrage automatique du modem via `PWRKEY`/`RESET` en cas de blocage.
* **Continuité de service sur batterie :** Gestion intelligente de la charge et du maintien de tension via le circuit **MCP73833**.

---

## 📡 Commandes AT Supportées et Traduites

Le firmware implémente un parseur et un traducteur de commandes AT permettant d'assurer la compatibilité entre le jeu d'instructions attendu par la centrale **Somfy Protexiom** et celui du module **SIMCom A7672E / A7670E** :

### 1. Commandes Générales & Identification
| Commande AT | Description & Rôle dans le système |
| :--- | :--- |
| `AT` | Test de présence et synchronisation de l'interface série (réponse `OK`). |
| `ATE0` / `ATE1` | Activation / désactivation de l'écho local des commandes. |
| `ATZ` | Réinitialisation de la configuration du modem aux paramètres par défaut. |
| `ATI` / `AT+CGMI` / `AT+CGMM` | Identification du fabricant et du modèle de modem simulé/réel. |
| `AT+CGSN` | Lecture du numéro IMEI du module LTE. |
| `AT+CMEE` | Configuration du format des rapports d'erreurs (numérique ou textuel). |
| `AT&W` | Sauvegarde de la configuration courante. |

### 2. Gestion de la Carte SIM & Réseau Cellulaire
| Commande AT | Description & Rôle dans le système |
| :--- | :--- |
| `AT+CPIN?` / `AT+CPIN=` | Vérification de l'état de la carte SIM (`READY`, `SIM PIN`) et saisie automatique du code PIN si configuré. |
| `AT+CSQ` | Interrogation de la qualité du signal réseau (RSSI / BER) transmise à la centrale. |
| `AT+CREG?` / `AT+CEREG?` | Vérification de l'état d'enregistrement sur le réseau cellulaire (2G/4G LTE). |
| `AT+COPS?` | Lecture de l'opérateur réseau actuel (Orange, SFR, Bouygues, Free, etc.). |
| `AT+CCLK?` | Récupération de l'heure et de la date réseau (NITZ). |

### 3. Gestion des SMS (Envoi & Réception)
| Commande AT | Description & Rôle dans le système |
| :--- | :--- |
| `AT+CMGF=1` | Configuration du mode SMS en format Texte (*Text Mode*). |
| `AT+CSCS` | Sélection du jeu de caractères (ex: `"GSM"`, `"IRA"`). |
| `AT+CNMI` | Configuration des notifications d'arrivée de nouveaux SMS (`+CMTI`). |
| `AT+CMGS` | Envoi d'un SMS d'alerte ou de compte-rendu depuis la centrale Somfy vers le destinataire. |
| `AT+CMGR` | Lecture d'un SMS reçu en mémoire pour transmission à la centrale. |
| `AT+CMGL` | Listage des messages SMS stockés. |
| `AT+CMGD` | Suppression des SMS traités afin d'éviter la saturation de la mémoire SIM/modem. |

### 4. Gestion des Appels Vocaux & Audio / DTMF
| Commande AT | Description & Rôle dans le système |
| :--- | :--- |
| `ATD<num>;` | Émission d'un appel vocal d'alerte vers un numéro programmé. |
| `ATA` | Décrochage d'un appel entrant (interrogation à distance de l'alarme). |
| `ATH` / `AT+CHUP` | Raccrochage / fin de communication vocale. |
| `ATS0` | Configuration du décrochage automatique après *N* sonneries (`RING`). |
| `AT+CLIP` | Présentation du numéro de l'appelant lors d'un appel entrant. |
| `AT+VTS` / `+RXDTMF` | Génération et détection des tonalités DTMF pour le contrôle vocal de la centrale. |
| `AT+CLVL` / `AT+CMIC` | Réglage des gains audio (haut-parleur et microphone). |

---

## 🛠️ Installation et Déploiement (VS Code & ESP-IDF 6.0.2)

### Prérequis
* **Visual Studio Code** installé sur votre poste.
* Extension officielle **Espressif IDF** installée et configurée avec **ESP-IDF v6.0.2**.
* Un câble USB relié à l'interface de programmation de la carte (ou convertisseur USB-UART).

### Étapes de compilation et de flashage

1. **Ouvrir le projet :**
   Dans VS Code, allez dans `Fichier > Ouvrir le dossier...` et sélectionnez le répertoire racine du projet `SFY`.

2. **Sélectionner la cible matérielle :**
   Dans la barre d'état en bas de VS Code, cliquez sur la cible actuelle et sélectionnez **`esp32s3`** (commande `ESP-IDF: Set Espressif Device Target`).

3. **Vérifier la configuration (`menuconfig`) :**
   Ouvrez l'éditeur de configuration (`ESP-IDF: SDK Configuration Editor`) pour vous assurer que la taille de la Flash (8 Mo ou 16 Mo) et la gestion de la PSRAM correspondent à votre module (`N16R8`, `N16R2` ou `N8`).

4. **Compiler le firmware :**
   Cliquez sur l'icône de compilation (`ESP-IDF: Build Project`) ou lancez dans le terminal ESP-IDF :
   ```bash
   idf.py build
   ```

5. **⚠️ Passer la carte en mode Boot (Téléchargement) :**
   Avant de lancer le flashage sur une carte vierge ou si l'auto-reset n'est pas câblé sur l'interface USB :
   * Maintenez le bouton **`BOOT`** (GPIO0 à la masse) enfoncé.
   * Appuyez brièvement sur le bouton **`RESET` (`EN`)** (ou mettez la carte sous tension).
   * Relâchez le bouton **`BOOT`**. La carte est maintenant prête à recevoir le firmware.

6. **Flasher et ouvrir le moniteur série :**
   Sélectionnez le port COM associé à la carte dans VS Code, puis cliquez sur `ESP-IDF: Flash, Build and Monitor` ou exécutez :
   ```bash
   idf.py -p PORT_COM flash monitor
   ```
   *(Une fois le flashage terminé, appuyez sur le bouton `RESET` de la carte pour démarrer le programme).*

---

## ⚙️ Configuration logicielle

Avant de compiler pour votre installation, vérifiez les paramètres de configuration dans les fichiers d'en-tête (`main.h`, `SFY_handler.h`, `LTE_handler.h`) :
* **Code PIN de la carte SIM :** Renseignez le code PIN si celui-ci n'a pas été désactivé au préalable sur la carte SIM.
* **Brochage UART :** Vérifiez que les broches TX/RX attribuées à la centrale Somfy et au module A7672E/A7670E dans `hw_config.h` correspondent à votre révision de PCB.
* **Niveau de logs :** Ajustable via `esp_log_level_set` dans `main.c` pour le débogage série.

---

## 📄 Licence

Ce projet est distribué sous licence **GNU General Public License v3.0 (GPL-3.0)**.

Vous êtes libre d'utiliser, d'étudier, de modifier et de redistribuer ce logiciel sous les termes de la licence GPL-3.0 publiée par la Free Software Foundation. Tout travail dérivé distribué doit également être placé sous licence GPL-3.0 avec mise à disposition du code source.

Consultez le texte complet de la licence sur : [https://www.gnu.org/licenses/gpl-3.0.html](https://www.gnu.org/licenses/gpl-3.0.html)
