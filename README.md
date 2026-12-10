**[Read this in English](#esphome-firmware-for-the-eletechsup-es32d26-expansion-board)**

# Firmware ESPHome pour carte d'extension Eletechsup ES32D26

> Ce firmware ESPHome constitue une démonstration complète des possibilités offertes par cette carte. Il sera néanmoins nécessaire que l'utilisateur apporte des modifications pour son usage réel. Pour une liste des problèmes et limitations connus, voir la section [Problèmes connus et travaux en cours](#problèmes-connus--travaux-en-cours--à-tester).


<img width="1589" height="562" alt="image" src="https://github.com/user-attachments/assets/7f35dce3-5f30-4a95-bf0a-1eac4fda2eb0" />


## Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Prérequis matériel](#prérequis-matériel)
- [Installation et configuration ESPHome](#installation-et-configuration-esphome)
- [Architecture générale](#architecture-générale)
- [Relais (sorties numériques)](#relais-sorties-numériques)
- [Entrées numériques](#entrées-numériques)
- [Sorties analogiques](#sorties-analogiques)
- [Entrées analogiques](#entrées-analogiques)
- [RS485 / Modbus](#rs485--modbus)
- [Broches GPIO libres](#broches-gpio-libres)
- [Diagnostics WiFi](#diagnostics-wifi)
- [Sécurité et secrets](#sécurité-et-secrets)
- [Problèmes connus et travaux en cours](#problèmes-connus--travaux-en-cours--à-tester)

## Vue d'ensemble

Ce dépôt contient un firmware [ESPHome](https://esphome.io/) développé pour la carte d'extension industrielle **Eletechsup ES32D26**, intégrée à [Home Assistant](https://www.home-assistant.io/). La carte ES32D26 est un contrôleur d'entrées/sorties conçu autour d'un socket pour module ESP32, offrant :

- 8 sorties relais
- 8 entrées numériques
- 2 sorties analogiques (tension 0-10V ou courant 0-20mA, selon la position d'un DIP switch)
- 4 entrées analogiques en tension et 4 en courant
- Un port de communication RS485
- Plusieurs broches GPIO du module ESP32 amenées à un bornier libre, sans fonction prédéfinie, permettant d'ajouter des fonctions supplémentaires

Le firmware exposé ici pilote l'ensemble de ces fonctions via ESPHome, avec une attention particulière portée à ce que les réglages courants (modes de fonctionnement, calibration, comportement au démarrage) soient ajustables directement depuis l'interface Home Assistant, sans nécessiter de modification ou de re-flashage du firmware.

<img width="528" height="521" alt="image" src="https://github.com/user-attachments/assets/381d6600-2a03-4351-bc5d-812b034de6bc" />



## Prérequis matériel

Le socket de la ES32D26 est conçu pour recevoir un module ESP32 au format **DevKit à 38 broches**. Ceci est une exigence stricte :

- **Utiliser un module ESP32 à 38 broches uniquement.** Les modules à 30 broches ou 36 broches (variantes ESP32-S, certains modèles "NodeMCU-32S", etc.) ne sont **pas compatibles** avec ce socket : leur brochage ne correspond pas à celui attendu par la carte, ce qui peut entraîner un mauvais alignement des broches critiques (horloges, lignes de données) et potentiellement endommager le module ou la carte.
- La ES32D26 accepte deux espacements de broches entre les deux rangées : **0.9 pouce ou 1.0 pouce**, selon le modèle de module ESP32 DevKit utilisé — les deux sont pris en charge par le socket.
- Modules recommandés : **ESP32-WROOM-32D**, ou **ESP32-WROOM-32U** si une antenne externe est souhaitée (connecteur IPEX/U.FL déporté plutôt qu'antenne PCB intégrée).
- **Avant tout achat**, vérifier que l'ordre des broches du module correspond bien à celui identifié sur le socket de la ES32D26 (généralement indiqué par sérigraphie sur la carte). Les fabricants de modules ESP32 ne respectent pas toujours un brochage strictement identique d'un modèle à l'autre.

<img width="282" height="529" alt="image" src="https://github.com/user-attachments/assets/e8b6b069-94cc-49da-9fbf-7accd113ea2a" /><img width="302" height="502" alt="image" src="https://github.com/user-attachments/assets/c22f455e-66fc-411b-8256-c0e3beb18e2a" />




## Installation et configuration ESPHome

Le firmware est séparé en deux types de fichiers, sur le même modèle que mes autres projets ESPHome :

| Fichier | Rôle |
|---|---|
| [`ES32D26-francais.yaml`](ES32D26-francais.yaml) / [`ES32D26-english.yaml`](ES32D26-english.yaml) | **Package de l'appareil** (entités en français ou en anglais) : relais, entrées, sorties et entrées analogiques, calibration, RS485, diagnostics. Maintenu dans ce dépôt. **Ne pas le copier.** |
| [`ES32D26-francais-minimal.yaml`](ES32D26-francais-minimal.yaml) / [`ES32D26-english-minimal.yaml`](ES32D26-english-minimal.yaml) | **Votre configuration** : nom de l'appareil, WiFi et identifiants API/OTA. C'est ce fichier que vous copiez dans ESPHome. |

Votre YAML dans Home Assistant ne contient que le strict minimum et va chercher le package complet directement sur GitHub, sous forme de [package distant ESPHome](https://esphome.io/components/packages.html#remote-git-packages) :

```yaml
substitutions:
  name: es32d26-plc               # nom d'hôte (minuscules, chiffres, tirets)
  friendly_name: "ES32D26 PLC"    # nom affiché dans Home Assistant

packages:
  es32d26:
    url: https://github.com/alray31/ES32D26-ESPHome
    ref: main
    files: [ES32D26-francais.yaml]   # ou ES32D26-english.yaml pour les entités en anglais
    refresh: 0s   # toujours récupérer la dernière version à la compilation

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - id: !extend ota_esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    password: !secret ap_password
```

1. Dans le tableau de bord ESPHome de Home Assistant, créez un nouvel appareil (ou ouvrez celui existant) et remplacez son contenu par le YAML ci-dessus.
2. Ajustez `name` et `friendly_name` (le package s'en sert pour le bloc `esphome:`, inutile de le répéter), et vérifiez que les secrets (`api_encryption_key`, `ota_password`, `wifi_ssid`, `wifi_password`, `ap_password`) existent dans votre `secrets.yaml` d'ESPHome.
3. Cliquez sur **Installer**. ESPHome télécharge le package depuis ce dépôt, le compile avec vos réglages et flashe l'appareil (par câble la première fois, puis sans fil).

> **Note :** les `!secret` doivent rester dans votre propre YAML : ESPHome ne peut pas lire les secrets qui se trouvent dans un package distant.

### Mise à jour

Comme le package est récupéré sur GitHub à chaque compilation (`refresh: 0s`), toute modification publiée dans ce dépôt arrive sur votre carte à la prochaine installation : cliquez sur **Installer** → **Sans fil** (ou **Mettre à jour**) dans ESPHome. Aucun fichier à recopier. Pour figer votre appareil sur une version précise, remplacez `ref: main` par une étiquette (tag) ou un hash de commit.

> **Migration depuis l'ancien YAML complet :** remplacez le contenu du YAML de votre appareil par le fichier minimal, en gardant le même `name` (`es32d26-plc` par défaut), puis faites une installation sans fil. Les entités gardent les mêmes noms et identifiants, et les réglages sauvegardés (modes de démarrage, calibration) sont conservés.

### Personnalisation

Tout ce que vous ajoutez dans votre YAML est fusionné par-dessus le package. Vous pouvez donc ajouter des composants (capteurs I2C sur les broches libres, `web_server:`, etc.), renommer une entité avec `!extend`, ou retirer un élément avec `!remove`, sans copier le firmware complet. Exemple : renommer le relais 1 et remplacer le bloc Modbus de test par votre propre appareil :

```yaml
switch:
  - id: !extend relay_ch1
    name: "Pompe"

sensor:
  - id: !remove rs485_test_reg0

modbus_controller:
  - id: !remove rs485_test_slave
  - id: mon_appareil_modbus
    address: 0x02
    modbus_id: rs485_modbus
    update_interval: 10s
```

> Renommer une entité crée une nouvelle entité dans Home Assistant (l'ancienne devient indisponible et peut être supprimée).

### Autres modules ESP32 (révision de puce, `sram1_as_iram`)

Le package est réglé pour un module ESP32 récent (révision de puce **3.1**, cas de la plupart des ESP32-WROOM-32D/32U vendus aujourd'hui) avec deux optimisations : `minimum_chip_revision: "3.1"` (code plus compact, mais le firmware refuse de démarrer sur une puce plus ancienne) et `sram1_as_iram: true` (plus de mémoire IRAM, mais exige un bootloader ESP-IDF 5.1 ou plus récent, installé par un flash par câble : une mise à jour OTA ne change pas le bootloader).

Si votre module est plus ancien, ou si vous ne connaissez pas sa révision, désactivez-les dans les `substitutions` de votre YAML :

```yaml
substitutions:
  name: es32d26-plc
  friendly_name: "ES32D26 PLC"
  min_chip_revision: "0.0"   # compatible avec toutes les révisions de l'ESP32
  sram1_as_iram: "false"
```

La révision de votre puce est affichée par esptool au début de n'importe quelle commande (par exemple `esptool.py --port COMx chip_id`, qui indique « ESP32-D0WD-V3 (revision v3.1) »). Ces options ne s'appliquent qu'aux modules ESP32 classiques à 38 broches, les seuls compatibles avec le socket de la ES32D26.

### Adoption par le tableau de bord ESPHome

Le package déclare `dashboard_import` : une carte flashée avec ce firmware et détectée sur le réseau peut être **adoptée** depuis le tableau de bord ESPHome, qui génère alors automatiquement un petit YAML pointant vers ce package.

## Architecture générale

Le firmware utilise les composants natifs ESPHome suivants comme fondation :

- [`sn74hc595`](https://esphome.io/components/sn74hc595) pour piloter les 8 relais via le registre à décalage de sortie.
- [`sn74hc165`](https://esphome.io/components/sn74hc165) pour lire les 8 entrées numériques via le registre à décalage d'entrée.
- [`esp32_dac`](https://esphome.io/components/output/esp32_dac) pour les 2 canaux de sortie analogique.
- [`adc`](https://esphome.io/components/sensor/adc) pour les entrées analogiques.
- `uart` / [`modbus`](https://esphome.io/components/modbus/) pour l'infrastructure RS485.

Là où c'est pertinent, des composants `select`, `number` et `button` sont utilisés pour exposer des réglages ajustables (modes de fonctionnement, calibration, mesures ponctuelles) directement dans l'interface Home Assistant, avec persistance (`restore_value: true`) pour que ces réglages survivent à un redémarrage du module ESP32 ou de Home Assistant.

## Relais (sorties numériques)

Les 8 relais sont pilotés via un registre à décalage 74HC595 :

| Signal | GPIO |
|---|---|
| Data (SER) | GPIO12 |
| Clock (SRCLK) | GPIO22 |
| Latch (RCLK) | GPIO23 |
| Output Enable (OE) | GPIO13 |

Un interrupteur maître ("CH 1-8 - All Relays") permet d'activer ou désactiver les 8 relais simultanément, avec un état calculé reflétant si tous les relais sont dans le même état (ON, OFF, ou mixte).

Chaque relais dispose d'un sélecteur de **mode de démarrage**, choisissable depuis Home Assistant :

- **Toujours OFF** : le relais reste éteint après un redémarrage, peu importe son état précédent.
- **Toujours ON** : le relais s'active automatiquement au démarrage.
- **Dernier état** : le relais retrouve l'état dans lequel il se trouvait avant le redémarrage.

Ce choix persiste à travers les redémarrages du ESP32 et de Home Assistant.

### Comportement transitoire au démarrage

Un bref clignotement (activation puis désactivation immédiate) est observé sur tout les relais au moment de la mise sous tension initiale de la carte. Ce comportement est documenté et connu sur les circuits basés sur le 74HC595: avant que le microcontrôleur n'ait terminé son initialisation et n'impose un état défini sur les broches de contrôle du registre, ce dernier peut se retrouver brièvement dans un état électrique indéterminé (broches de contrôle flottantes, montée progressive de la tension d'alimentation), ce qui peut activer une sortie de façon transitoire avant que le firmware ne prenne le relais.

Une solution de modification matérielle existe (ajout d'une résistance de tirage sur la broche de reset du registre ou sur l'Output Enable) mais n'a pas été appliquée et le contournement logiciel s'avère innéfficace pour contourner ce problème.

## Entrées numériques

Les 8 entrées numériques sont lues via un registre à décalage 74HC165 :

| Signal | GPIO |
|---|---|
| Clock (CLK) | GPIO2 |
| Data (QH) | GPIO15 |
| Load (SH/LD) | GPIO0 |

Les entrées sont exposées comme capteurs binaires (`binary_sensor`) avec logique inversée (`inverted: true`), correspondant au comportement natif du registre observé sur cette carte.

**Note** : sur certains modules ESP32 (notamment certains modèles vendus sous l'appellation "NodeMCU-32S"), une LED bleue embarquée est câblée sur GPIO2. Puisque cette broche sert d'horloge au registre 74HC165, cette LED clignote/scintille en suivant les impulsions d'horloge à chaque lecture des entrées numériques plutôt que d'être contrôlable indépendamment comme LED de statut — il s'agit d'un effet secondaire normal, pas d'un dysfonctionnement.

## Sorties analogiques

La carte expose 2 canaux de sortie analogique, chacun pouvant fonctionner en tension (0-10V) ou en courant (0-20mA), sélectionné physiquement via le DIP switch SW1 de la carte :

| Canal | GPIO (DAC) |
|---|---|
| Vo1 / Io1 (mutuellement exclusifs) | GPIO25 |
| Vo2 / Io2 (mutuellement exclusifs) | GPIO26 |

Combinaisons possibles selon la position du DIP switch : Vo1+Vo2, Vo1+Io2, Io1+Vo2, Io1+Io2.

<img width="520" height="518" alt="image" src="https://github.com/user-attachments/assets/e50da869-166f-44dd-a047-5bfd15b9e384" />


Pour chaque canal, un sélecteur ("Sortie analogique 1/2 - mode d'opération") indique au firmware quelle position occupe réellement le DIP switch, afin d'appliquer la bonne calibration. Un seul contrôle numérique ("Sortie analogique 1/2 %") pilote la sortie de 0 à 100%, peu importe le mode choisi.

### Calibration

Chaque canal dispose d'une calibration à 3 points (0%, 50%, 100%), en tension et en courant séparément, ajustable via des curseurs numériques dans Home Assistant (persistants à travers les redémarrages). La valeur réelle calculée (en V ou en mA selon le mode actif) est affichée via un capteur texte dédié par canal.

**Comment calibrer** : contrairement aux entrées analogiques (voir plus bas), le ESP32 ne peut pas mesurer sa propre sortie DAC — il n'y a aucune rétroaction possible, donc pas de bouton de capture automatique ici. La calibration se fait au multimètre :

1. Régler le curseur "Sortie analogique 1/2 %" à 0%, mesurer la tension (ou le courant, selon le mode actif du canal) réellement en sortie au multimètre, puis entrer cette valeur mesurée dans "Calib Vo1/Vo2/Io1/Io2 - Valeur à 0%".
2. Répéter la mesure à 50%, puis entrer la valeur dans le curseur correspondant.
3. Répéter à 100%.

Le capteur texte "Sortie 1/2 valeur réelle" utilise ensuite ces 3 points pour estimer la valeur réelle en sortie à tout moment, par interpolation linéaire par segments (0-50% et 50-100% traités séparément).

## Entrées analogiques

La carte expose 4 entrées en tension (Vi1-4) et 4 entrées en courant (Ii1-4) :

| Entrée | GPIO | Bloc ADC du ESP32 |
|---|---|---|
| Vi1 | GPIO14 | ADC2 |
| Vi2 | GPIO33 | ADC1 |
| Vi3 | GPIO27 | ADC2 |
| Vi4 | GPIO32 | ADC1 |
| Ii1 | GPIO34 | ADC1 |
| Ii2 | GPIO39 | ADC1 |
| Ii3 | GPIO35 | ADC1 |
| Ii4 | GPIO36 | ADC1 |

### Limitation matérielle ADC2 / WiFi

Le ESP32 partage son bloc ADC2 avec le pilote WiFi au niveau du silicium : lorsque le WiFi est actif (nécessaire pour la connexion à Home Assistant), les lectures sur les broches ADC2 (Vi1 et Vi3 dans ce cas) échouent de façon systématique, pas seulement occasionnelle. C'est une limitation documentée du ESP32, pas un défaut de ce firmware.
https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/peripherals/adc.html#when-an-esp32-calling-adc2-get-raw-between-esp-wifi-start-and-esp-wifi-stop-the-read-operation-fails-what-is-the-reason

La solution retenue : Vi1 et Vi3 ne sont plus lus en continu. Un bouton dédié ("Vi1 et Vi3 - Mesure ponctuelle") coupe complètement le WiFi, effectue une lecture fiable sur les deux broches (plus aucun conflit possible), republie les valeurs, puis rétablit la connexion WiFi. L'appareil disparaît quelques secondes de Home Assistant pendant cette opération — c'est un comportement attendu, pas une erreur. Toute commande envoyée à un autre composant (par exemple un relais) pendant cette fenêtre serait perdue, sans réessai automatique.

Vi2 et Vi4, sur le bloc ADC1, ne sont pas affectés par cette limitation et sont lus en continu normalement.

### Calibration

Les 8 entrées analogiques (Vi1-4 et Ii1-4) partagent la même méthode de calibration à 2 points, pilotée entièrement par boutons depuis Home Assistant. Il n'y a **aucun curseur visible** pour ces valeurs — les points capturés sont stockés en interne dans le firmware (persistants à travers les redémarrages), pas exposés comme entités, pour garder le tableau de bord épuré.

**Points de calibration fixes** :

- **Entrées de tension (Vi1-4) : 1V et 10V.** Le point bas est fixé à 1V plutôt qu'à 0V pour éviter une zone où l'étage d'entrée ne peut pas représenter fidèlement le signal (limitation physique du circuit sous environ 0.4V, observée empiriquement — pas un manque de calibration). Choisir des points éloignés (1V/10V plutôt que, par exemple, 5V/10V) maximise aussi la précision du gain calculé : plus l'écart entre les deux points est grand, moins une imprécision de référence ou de lecture est amplifiée lors du calcul.
- **Entrées de courant (Ii1-4) : 4mA et 20mA**, conformes au standard industriel "live zero" 4-20mA. Un vrai capteur 4-20mA n'envoie jamais de courant sous 4mA en fonctionnement normal (cette plage indique généralement un défaut de câblage ou de capteur plutôt qu'une mesure valide), donc un point à 0mA n'apporterait rien de mesurable.

**Procédure de calibration (identique pour les 8 canaux)** :

1. Appliquer la référence basse sur l'entrée visée (1V pour un canal Vi, 4mA pour un canal Ii).
2. Presser le bouton **"[Canal] - Capturer point [valeur basse]"** correspondant dans Home Assistant (ex: "Vi2 - Capturer point 1V", "Ii1 - Capturer point 4mA").
3. Appliquer la référence haute (10V ou 20mA).
4. Presser le bouton **"[Canal] - Capturer point [valeur haute]"**.

Le firmware lit lui-même sa valeur brute à chaque capture et la stocke automatiquement — rien à recopier à la main. Pour Vi1 et Vi3 (sur ADC2), chaque capture effectue la même coupure WiFi temporaire que le bouton "Vi1 et Vi3 - Mesure ponctuelle" ci-dessus. Pour Vi2, Vi4 et Ii1-4 (sur ADC1), la capture est immédiate, sans coupure WiFi.

### Utilisation avec des capteurs externes

Ces entrées sont prévues pour des capteurs industriels standards à sortie 0-10V ou 4-20mA (capteurs de pression, de niveau, de température avec transmetteur, etc.). Un capteur 4-20mA à boucle de courant (2 fils) est alimenté par la même paire de fils qui transporte le signal — vérifier la documentation du capteur pour le sens du courant et le raccordement à la borne d'entrée correspondante de la ES32D26.

**Si le circuit d'entrée de votre carte diffère** de ce qui est supposé dans le code (diviseur de tension différent pour les entrées Vi, ou résistance de shunt différente de 91Ω pour les entrées Ii — voir les commentaires dans le YAML), deux approches sont possibles :

1. **Ajuster les constantes existantes.** Pour les entrées de tension, la ligne `return x / 10.0 * (10.0 + 43.0);` encode le ratio d'un diviseur résistif 10kΩ/43kΩ — remplacer ces valeurs par celles de votre diviseur réel. Pour les entrées de courant, `float min_v = 0.364; float max_v = 1.82;` encode la tension aux bornes du shunt à 4mA et 20mA (shunt de 91Ω) — recalculer avec `V = I × R` pour votre valeur de shunt.

2. **Remplacer par un bloc `adc` standard**, si l'usage prévu ne suit pas la convention 0-10V/4-20mA. Exemple minimal avec le composant natif [`adc`](https://esphome.io/components/sensor/adc/) d'ESPHome, à adapter au GPIO du canal visé :

   ```yaml
   sensor:
     - platform: adc
       pin:
         number: GPIO33  # remplacer par le GPIO du canal Vi/Ii visé
         mode:
           input: true
       name: "Mon capteur personnalisé"
       attenuation: auto
       update_interval: 5s
       unit_of_measurement: "V"  # ou l'unité de votre capteur
       filters:
         # Exemple: mise à l'échelle linéaire simple (ajuster selon votre capteur)
         - calibrate_linear:
             - 0.0 -> 0.0
             - 3.3 -> 100.0
   ```

   Le filtre natif [`calibrate_linear`](https://esphome.io/components/sensor/index.html#calibrate-linear-filter) d'ESPHome est une alternative plus simple à la méthode par boutons de ce dépôt si une calibration multi-points via l'interface Home Assistant n'est pas nécessaire pour votre usage — au prix de devoir éditer et reflasher le YAML pour changer les points de calibration.

## RS485 / Modbus

L'infrastructure de communication RS485 est en place :

| Signal | GPIO |
|---|---|
| TX (UART0) | GPIO1 |
| RX (UART0) | GPIO3 |
| DE/RE (contrôle direction) | GPIO21 |

Un indicateur de diagnostic ("RS485 Prêt") confirme que le port s'est initialisé correctement au démarrage — il ne détecte pas la présence d'un appareil réel sur le bus (Modbus n'offre pas de mécanisme générique pour ça), seulement que le port lui-même est opérationnel.

### Tests effectués

La chaîne complète (câblage RS485, protocole Modbus RTU) a été validée sur banc d'essai avant de connecter un appareil Modbus réel :

- **Matériel** : adaptateur USB RS485/RS232 (Waveshare), câblé en A/B sur le bornier RS485 de la ES32D26, terminaison 120Ω activée des deux côtés (bus à 2 points sur table de test).
- **Logiciel** : [Modbus Slave](https://www.modbustools.com/) (Witte Software) utilisé sur l'ordinateur pour simuler un esclave Modbus RTU (adresse 1, registre de maintien à l'adresse 0), avec édition en direct de la valeur du registre pour valider la lecture côté firmware. [diagslave](https://www.modbusdriver.com/diagslave.html) (outil en ligne de commande, sans interface graphique) fonctionne aussi pour le même usage.
- **Résultat : concluant.** Le firmware (rôle maître Modbus, via `modbus_controller`) interroge correctement l'esclave simulé et reçoit les valeurs attendues, confirmant que la couche physique (câblage, terminaison) et la couche protocole (trame Modbus RTU) fonctionnent correctement de bout en bout.

Le bloc `modbus_controller` / capteur "RS485 Test - Registre 0" resté dans le firmware sert uniquement de démonstration de ce test — il n'est **pas** destiné à un appareil réel. Il faudra le remplacer par la configuration propre à l'appareil Modbus effectivement connecté (adresse, registres, type de donnée, échelle) — chaque appareil ayant sa propre carte de registres, spécifique au fabricant, qu'il n'est pas possible de préparer génériquement à l'avance.

**Note technique** : GPIO1 et GPIO3 étant les broches UART matérielles par défaut du ESP32 (également utilisées pour la programmation/console série par USB), la sortie des journaux (logs) par UART matériel a été désactivée (`logger: baud_rate: 0`) afin d'éviter tout conflit. Les journaux restent disponibles via WiFi/API, comme c'est l'usage courant avec ESPHome.

## Broches GPIO libres

En plus des fonctions déjà câblées par la carte, plusieurs broches du module ESP32 sont amenées à un bornier libre sur la ES32D26, sans fonction prédéfinie : **GPIO4, GPIO5, GPIO16, GPIO17, GPIO18 et GPIO19**.

Particularités à connaître pour chacune :

| Broche | Particularité |
|---|---|
| GPIO4 | Seule broche du groupe capable de lecture analogique (ADC2, canal 0) — soumise à la même limitation WiFi/ADC2 que Vi1 et Vi3 (voir [Entrées analogiques](#entrées-analogiques)) si utilisée comme entrée analogique. |
| GPIO5, GPIO18, GPIO19 | Correspondent par défaut au bus SPI matériel (VSPI) du ESP32, mais peuvent être réaffectées à d'autres fonctions grâce à la matrice de broches flexible du ESP32. |
| GPIO16, GPIO17 | Broches généralistes, libres sur un module ESP32-WROOM standard — à éviter sur un module de variante WROVER, où elles sont réservées à la mémoire PSRAM embarquée. |

### Exemples d'utilisation possible

Ces broches n'ont aucune fonction prédéfinie par la carte ou par ce firmware — elles sont disponibles pour des ajouts futurs, par exemple :

- **Bus I2C** (2 fils, SDA/SCL) pour ajouter un capteur externe (température/humidité, luminosité, etc.), ou un convertisseur analogique-numérique externe (comme un module ADS1115) afin de contourner entièrement la limitation ADC2/WiFi mentionnée pour Vi1 et Vi3.
- **Sortie numérique additionnelle** : relais externe, indicateur lumineux, avertisseur sonore.
- **Entrée numérique additionnelle** : bouton, interrupteur, capteur de proximité.
- **Bus SPI** (via GPIO5/18/19) pour un périphérique externe, par exemple un écran ou un lecteur de carte SD.
- **Port UART supplémentaire** (UART1 ou UART2 logiciel) si une seconde liaison série est nécessaire en parallèle du RS485.

## Diagnostics WiFi

Deux capteurs de diagnostic exposent la qualité du signal WiFi : la puissance brute en dBm, et un pourcentage de qualité calculé (formule standard : 0% à -100dBm ou moins, 100% à -50dBm ou plus, linéaire entre les deux).

## Sécurité et secrets

Ce firmware utilise les composants standards `api:` (avec chiffrement) et `ota:` (avec mot de passe) d'ESPHome, ainsi qu'un point d'accès de secours WiFi protégé par mot de passe. **Les identifiants et clés ne doivent jamais être partagés.** Il est fortement recommandé d'utiliser le mécanisme `secrets.yaml` d'ESPHome pour toutes les valeurs sensibles (clé de chiffrement API, mot de passe OTA, identifiants WiFi, mot de passe du point d'accès de secours). Ces `!secret` se trouvent uniquement dans votre YAML minimal (voir [Installation et configuration ESPHome](#installation-et-configuration-esphome)) : le package publié dans ce dépôt ne contient aucun identifiant. Veuillez vous assurer de définir vos `!secret` dans ESPHome ou de remplacer ces lignes par vos propres informations.

## Problèmes connus / travaux en cours / à tester

- **Zone morte en bas d'échelle (Vi1-4, Ii1-4)** : les entrées analogiques ne peuvent pas représenter fidèlement les signaux sous environ 0.4V (tension) ou 0.7mA (courant) — limitation physique du circuit d'entrée, pas un défaut logiciel. La méthode de calibration (voir [Calibration](#calibration-1)) a été conçue pour éviter cette zone (points fixes à 1V/4mA minimum) plutôt que de tenter de la corriger.
- **Limitation ADC2/WiFi (Vi1, Vi3)** : non résolue de façon permanente par nature (limitation matérielle du ESP32) : contournée via la mesure ponctuelle par bouton, mais toute lecture continue automatique reste impossible tant que le WiFi est actif.
- **Clignotement des relais au démarrage** : tentative de contournement par une stratégie logicielle (pré-validation du firmware avant installation), sans correction à ce jour.
- **RS485/Modbus** : infrastructure et protocole validés sur banc d'essai (voir [Tests effectués](#tests-effectués)), mais aucun appareil Modbus réel n'a encore été connecté ou configuré — le bloc de test actuellement dans le firmware devra être remplacé une fois un appareil réel choisi.

---

# ESPHome Firmware for the Eletechsup ES32D26 Expansion Board

> This ESPHome firmware is a comprehensive demonstration of what this board can do. Users will nonetheless need to adapt it to their actual use case. For a list of known issues and limitations, see the [Known Issues and Work in Progress](#known-issues-and-work-in-progress) section.

🇫🇷 **[Lire en français](#firmware-esphome-pour-carte-dextension-eletechsup-es32d26)**

<img width="1589" height="562" alt="image" src="https://github.com/user-attachments/assets/7f35dce3-5f30-4a95-bf0a-1eac4fda2eb0" />

## Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [ESPHome Installation and Configuration](#esphome-installation-and-configuration)
- [General Architecture](#general-architecture)
- [Relays (Digital Outputs)](#relays-digital-outputs)
- [Digital Inputs](#digital-inputs)
- [Analog Outputs](#analog-outputs)
- [Analog Inputs](#analog-inputs)
- [RS485 / Modbus](#rs485--modbus-1)
- [Free GPIO Pins](#free-gpio-pins)
- [WiFi Diagnostics](#wifi-diagnostics)
- [Security and Secrets](#security-and-secrets)
- [Known Issues and Work in Progress](#known-issues-and-work-in-progress)

## Overview

This repository contains an [ESPHome](https://esphome.io/) firmware developed for the **Eletechsup ES32D26** industrial expansion board, integrated with [Home Assistant](https://www.home-assistant.io/). The ES32D26 is an I/O controller built around an ESP32 module socket, offering:

- 8 relay outputs
- 8 digital inputs
- 2 analog outputs (0-10V voltage or 0-20mA current, depending on a DIP switch position)
- 4 analog voltage inputs and 4 analog current inputs
- An RS485 communication port
- Several ESP32 module GPIO pins brought out to a free terminal block, with no predefined function, allowing additional functions to be added

The firmware exposed here drives all of these functions through ESPHome, with particular attention paid to making common settings (operating modes, calibration, boot behavior) adjustable directly from the Home Assistant interface, without requiring firmware modification or reflashing.

<img width="528" height="521" alt="image" src="https://github.com/user-attachments/assets/381d6600-2a03-4351-bc5d-812b034de6bc" />

## Hardware Requirements

The ES32D26 socket is designed to receive an ESP32 module in the **38-pin DevKit** format. This is a strict requirement:

- **Use a 38-pin ESP32 module only.** 30-pin or 36-pin modules (ESP32-S variants, some "NodeMCU-32S" models, etc.) are **not compatible** with this socket: their pinout does not match what the board expects, which can misalign critical pins (clocks, data lines) and potentially damage the module or the board.
- The ES32D26 accepts two pin spacings between the two rows: **0.9 inch or 1.0 inch**, depending on the ESP32 DevKit module model used — both are supported by the socket.
- Recommended modules: **ESP32-WROOM-32D**, or **ESP32-WROOM-32U** if an external antenna is desired (remote IPEX/U.FL connector rather than an integrated PCB antenna).
- **Before purchasing**, verify that the module's pin order matches what is identified on the ES32D26 socket (usually indicated by silkscreen on the board). ESP32 module manufacturers do not always follow a strictly identical pinout from one model to another.

<img width="282" height="529" alt="image" src="https://github.com/user-attachments/assets/e8b6b069-94cc-49da-9fbf-7accd113ea2a" /><img width="302" height="502" alt="image" src="https://github.com/user-attachments/assets/c22f455e-66fc-411b-8256-c0e3beb18e2a" />

## ESPHome Installation and Configuration

The firmware is split into two kinds of files, following the same layout as my other ESPHome projects:

| File | Role |
|---|---|
| [`ES32D26-english.yaml`](ES32D26-english.yaml) / [`ES32D26-francais.yaml`](ES32D26-francais.yaml) | **Device package** (entities in English or French): relays, inputs, analog outputs and inputs, calibration, RS485, diagnostics. Maintained in this repository. **Do not copy it.** |
| [`ES32D26-english-minimal.yaml`](ES32D26-english-minimal.yaml) / [`ES32D26-francais-minimal.yaml`](ES32D26-francais-minimal.yaml) | **Your configuration**: device name, WiFi and API/OTA credentials. Copy this one into ESPHome. |

Your YAML in Home Assistant only holds the bare minimum and pulls the full package straight from GitHub as an ESPHome [remote package](https://esphome.io/components/packages.html#remote-git-packages):

```yaml
substitutions:
  name: es32d26-plc               # hostname (lowercase, digits, dashes)
  friendly_name: "ES32D26 PLC"    # name shown in Home Assistant

packages:
  es32d26:
    url: https://github.com/alray31/ES32D26-ESPHome
    ref: main
    files: [ES32D26-english.yaml]   # or ES32D26-francais.yaml for French entity names
    refresh: 0s   # always fetch the latest version when compiling

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - id: !extend ota_esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    password: !secret ap_password
```

1. In the Home Assistant ESPHome dashboard, create a new device (or open the existing one) and replace its content with the YAML above.
2. Adjust `name` and `friendly_name` (the package uses them for the `esphome:` block, no need to repeat it), and make sure the secrets (`api_encryption_key`, `ota_password`, `wifi_ssid`, `wifi_password`, `ap_password`) exist in your ESPHome `secrets.yaml`.
3. Click **Install**. ESPHome downloads the package from this repository, compiles it with your own settings and flashes the device (wired the first time, wirelessly afterwards).

> **Note:** `!secret` entries must stay in your own YAML: ESPHome cannot resolve secrets that are inside a remote package.

### Updating

Because the package is fetched from GitHub at every compile (`refresh: 0s`), any change pushed to this repository reaches your board at its next install: click **Install** → **Wirelessly** (or **Update**) in ESPHome. No file to copy. To lock your device to a specific version, replace `ref: main` with a tag or commit hash.

> **Upgrading from the old full YAML:** replace the content of your device YAML with the minimal file, keep the same `name` (`es32d26-plc` by default), and do one wireless install. Entities keep the same names and ids, and saved settings (boot modes, calibration) are preserved.

### Customizing

Anything you add to your YAML is merged on top of the package, so you can add components (I2C sensors on the free pins, `web_server:`, etc.), rename an entity with `!extend`, or drop an item with `!remove`, without copying the whole firmware. Example: rename relay 1 and replace the Modbus test block with your own device:

```yaml
switch:
  - id: !extend relay_ch1
    name: "Pump"

sensor:
  - id: !remove rs485_test_reg0

modbus_controller:
  - id: !remove rs485_test_slave
  - id: my_modbus_device
    address: 0x02
    modbus_id: rs485_modbus
    update_interval: 10s
```

> Renaming an entity creates a new entity in Home Assistant (the old one becomes unavailable and can be deleted).

### Other ESP32 modules (chip revision, `sram1_as_iram`)

The package is tuned for a recent ESP32 module (chip revision **3.1**, which covers most ESP32-WROOM-32D/32U sold today) with two optimizations: `minimum_chip_revision: "3.1"` (smaller code, but the firmware refuses to boot on an older chip) and `sram1_as_iram: true` (more IRAM, but requires an ESP-IDF 5.1 or newer bootloader, installed by a wired flash: an OTA update does not change the bootloader).

If your module is older, or you don't know its revision, turn them off in the `substitutions` of your YAML:

```yaml
substitutions:
  name: es32d26-plc
  friendly_name: "ES32D26 PLC"
  min_chip_revision: "0.0"   # works with every ESP32 revision
  sram1_as_iram: "false"
```

Your chip revision is printed by esptool at the start of any command (for example `esptool.py --port COMx chip_id`, which shows "ESP32-D0WD-V3 (revision v3.1)"). These options only apply to classic 38-pin ESP32 modules, the only ones compatible with the ES32D26 socket.

### ESPHome dashboard adoption

The package declares `dashboard_import`, so a board flashed with this firmware and detected on the network can be **adopted** from the ESPHome dashboard: it will generate a small YAML that points to this package automatically.

## General Architecture

The firmware uses the following native ESPHome components as its foundation:

- [`sn74hc595`](https://esphome.io/components/sn74hc595) to drive the 8 relays via the output shift register.
- [`sn74hc165`](https://esphome.io/components/sn74hc165) to read the 8 digital inputs via the input shift register.
- [`esp32_dac`](https://esphome.io/components/output/esp32_dac) for the 2 analog output channels.
- [`adc`](https://esphome.io/components/sensor/adc) for the analog inputs.
- `uart` / [`modbus`](https://esphome.io/components/modbus/) for the RS485 infrastructure.

Where relevant, `select`, `number`, and `button` components are used to expose adjustable settings (operating modes, calibration, manual readings) directly in the Home Assistant interface, with persistence (`restore_value: true`) so these settings survive an ESP32 module or Home Assistant restart.

## Relays (Digital Outputs)

The 8 relays are driven via a 74HC595 shift register:

| Signal | GPIO |
|---|---|
| Data (SER) | GPIO12 |
| Clock (SRCLK) | GPIO22 |
| Latch (RCLK) | GPIO23 |
| Output Enable (OE) | GPIO13 |

A master switch ("CH 1-8 - All Relays") turns all 8 relays on or off simultaneously, with a computed state reflecting whether all relays are in the same state (ON, OFF, or mixed).

Each relay has a **boot mode** selector, adjustable from Home Assistant:

- **Always OFF**: the relay stays off after a restart, regardless of its previous state.
- **Always ON**: the relay turns on automatically at boot.
- **Last state**: the relay resumes the state it was in before the restart.

This choice persists across ESP32 and Home Assistant restarts.

### Transient Behavior at Boot

A brief flicker (turning on then immediately off) is observed on all relays at the moment the board is first powered on. This behavior is documented and known on 74HC595-based circuits: before the microcontroller has finished its initialization and enforces a defined state on the register's control pins, the register can briefly be in an indeterminate electrical state (floating control pins, ramping supply voltage), which can transiently activate an output before the firmware takes over.

A hardware modification exists (adding a pull-up resistor on the register's reset pin or on Output Enable) but has not been applied, and the software workaround attempted proved ineffective at working around this issue.

## Digital Inputs

The 8 digital inputs are read via a 74HC165 shift register:

| Signal | GPIO |
|---|---|
| Clock (CLK) | GPIO2 |
| Data (QH) | GPIO15 |
| Load (SH/LD) | GPIO0 |

The inputs are exposed as binary sensors (`binary_sensor`) with inverted logic (`inverted: true`), matching the register's native behavior observed on this board.

**Note**: on some ESP32 modules (notably some models sold under the "NodeMCU-32S" name), an onboard blue LED is wired to GPIO2. Since this pin is used as the clock for the 74HC165 register, this LED blinks/flickers in sync with the clock pulses on every digital input read, rather than being independently controllable as a status LED — this is a normal side effect, not a malfunction.

## Analog Outputs

The board exposes 2 analog output channels, each capable of operating in voltage (0-10V) or current (0-20mA), physically selected via the board's SW1 DIP switch:

| Channel | GPIO (DAC) |
|---|---|
| Vo1 / Io1 (mutually exclusive) | GPIO25 |
| Vo2 / Io2 (mutually exclusive) | GPIO26 |

Possible combinations depending on the DIP switch position: Vo1+Vo2, Vo1+Io2, Io1+Vo2, Io1+Io2.

<img width="520" height="518" alt="image" src="https://github.com/user-attachments/assets/e50da869-166f-44dd-a047-5bfd15b9e384" />

For each channel, a selector ("Analog Output 1/2 - Operating Mode") tells the firmware which position the DIP switch is actually in, so it can apply the correct calibration. A single numeric control ("Analog Output 1/2 %") drives the output from 0 to 100%, regardless of the mode chosen.

### Calibration

Each channel has a 3-point calibration (0%, 50%, 100%), separately for voltage and current, adjustable via numeric sliders in Home Assistant (persistent across restarts). The actual computed value (in V or mA depending on the active mode) is displayed via a dedicated text sensor per channel.

**How to calibrate**: unlike the analog inputs (see below), the ESP32 cannot measure its own DAC output — there is no feedback path, so there is no automatic capture button here. Calibration is done with a multimeter:

1. Set the "Analog Output 1/2 %" slider to 0%, measure the actual output voltage (or current, depending on the channel's active mode) with a multimeter, then enter that measured value into "Calib Vo1/Vo2/Io1/Io2 - Value at 0%".
2. Repeat the measurement at 50%, then enter the value in the corresponding slider.
3. Repeat at 100%.

The "Output 1/2 Actual Value" text sensor then uses these 3 points to estimate the actual output value at any time, via piecewise linear interpolation (0-50% and 50-100% handled separately).

## Analog Inputs

The board exposes 4 voltage inputs (Vi1-4) and 4 current inputs (Ii1-4):

| Input | GPIO | ESP32 ADC Block |
|---|---|---|
| Vi1 | GPIO14 | ADC2 |
| Vi2 | GPIO33 | ADC1 |
| Vi3 | GPIO27 | ADC2 |
| Vi4 | GPIO32 | ADC1 |
| Ii1 | GPIO34 | ADC1 |
| Ii2 | GPIO39 | ADC1 |
| Ii3 | GPIO35 | ADC1 |
| Ii4 | GPIO36 | ADC1 |

### ADC2 / WiFi Hardware Limitation

The ESP32 shares its ADC2 block with the WiFi driver at the silicon level: when WiFi is active (required for the Home Assistant connection), reads on ADC2 pins (Vi1 and Vi3 in this case) fail systematically, not just occasionally. This is a documented ESP32 limitation, not a defect in this firmware.
https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/peripherals/adc.html#when-an-esp32-calling-adc2-get-raw-between-esp-wifi-start-and-esp-wifi-stop-the-read-operation-fails-what-is-the-reason

The solution adopted: Vi1 and Vi3 are no longer read continuously. A dedicated button ("Vi1 and Vi3 - Manual Reading") completely disables WiFi, performs a reliable read on both pins (no conflict possible), republishes the values, then re-establishes the WiFi connection. The device disappears from Home Assistant for a few seconds during this operation — this is expected behavior, not an error. Any command sent to another component (a relay, for example) during this window would be lost, with no automatic retry.

Vi2 and Vi4, on the ADC1 block, are not affected by this limitation and are read continuously as normal.

### Calibration

The 8 analog inputs (Vi1-4 and Ii1-4) share the same 2-point calibration method, driven entirely by buttons from Home Assistant. There are **no visible sliders** for these values — the captured points are stored internally in the firmware (persistent across restarts), not exposed as entities, to keep the dashboard clean.

**Fixed calibration points**:

- **Voltage inputs (Vi1-4): 1V and 10V.** The low point is set to 1V rather than 0V to avoid a zone where the input stage cannot faithfully represent the signal (a physical circuit limitation below roughly 0.4V, observed empirically — not a lack of calibration). Choosing far-apart points (1V/10V rather than, say, 5V/10V) also maximizes the precision of the computed gain: the larger the gap between the two points, the less a reference or reading inaccuracy is amplified in the calculation.
- **Current inputs (Ii1-4): 4mA and 20mA**, matching the industry-standard 4-20mA "live zero" convention. A real 4-20mA sensor never sends a current below 4mA under normal operation (that range generally indicates a wiring or sensor fault rather than a valid reading), so a 0mA point would add nothing measurable.

**Calibration procedure (identical for all 8 channels)**:

1. Apply the low reference to the target input (1V for a Vi channel, 4mA for an Ii channel).
2. Press the corresponding **"[Channel] - Capture Point [low value]"** button in Home Assistant (e.g., "Vi2 - Capture Point 1V", "Ii1 - Capture Point 4mA").
3. Apply the high reference (10V or 20mA).
4. Press the **"[Channel] - Capture Point [high value]"** button.

The firmware reads its own raw value on each capture and stores it automatically — nothing to copy by hand. For Vi1 and Vi3 (on ADC2), each capture performs the same temporary WiFi disable as the "Vi1 and Vi3 - Manual Reading" button above. For Vi2, Vi4, and Ii1-4 (on ADC1), the capture is immediate, with no WiFi interruption.

### Using External Sensors

These inputs are designed for standard industrial sensors with 0-10V or 4-20mA output (pressure sensors, level sensors, temperature transmitters, etc.). A 2-wire 4-20mA current-loop sensor is powered by the same pair of wires that carries the signal — check the sensor's documentation for current direction and wiring to the corresponding ES32D26 input terminal.

**If your board's input circuit differs** from what the code assumes (a different voltage divider for the Vi inputs, or a shunt resistor other than 91Ω for the Ii inputs — see the comments in the YAML), two approaches are possible:

1. **Adjust the existing constants.** For voltage inputs, the line `return x / 10.0 * (10.0 + 43.0);` encodes a 10kΩ/43kΩ resistive divider ratio — replace these values with those of your actual divider. For current inputs, `float min_v = 0.364; float max_v = 1.82;` encodes the voltage across the shunt at 4mA and 20mA (91Ω shunt) — recalculate using `V = I × R` for your shunt value.

2. **Replace with a standard `adc` block**, if the intended use doesn't follow the 0-10V/4-20mA convention. Minimal example using ESPHome's native [`adc`](https://esphome.io/components/sensor/adc/) component, adapted to the target channel's GPIO:

   ```yaml
   sensor:
     - platform: adc
       pin:
         number: GPIO33  # replace with the GPIO of the target Vi/Ii channel
         mode:
           input: true
       name: "My Custom Sensor"
       attenuation: auto
       update_interval: 5s
       unit_of_measurement: "V"  # or your sensor's unit
       filters:
         # Example: simple linear scaling (adjust to your sensor)
         - calibrate_linear:
             - 0.0 -> 0.0
             - 3.3 -> 100.0
   ```

   ESPHome's native [`calibrate_linear`](https://esphome.io/components/sensor/index.html#calibrate-linear-filter) filter is a simpler alternative to this repo's button-based method if a multi-point calibration through the Home Assistant interface isn't needed for your use case — at the cost of having to edit and reflash the YAML to change calibration points.

## RS485 / Modbus

The RS485 communication infrastructure is in place:

| Signal | GPIO |
|---|---|
| TX (UART0) | GPIO1 |
| RX (UART0) | GPIO3 |
| DE/RE (direction control) | GPIO21 |

A diagnostic indicator ("RS485 Ready") confirms that the port initialized correctly at boot — it does not detect the presence of an actual device on the bus (Modbus has no generic mechanism for that), only that the port itself is operational.

### Tests Performed

The complete chain (RS485 wiring, Modbus RTU protocol) was validated on a test bench before connecting a real Modbus device:

- **Hardware**: USB RS485/RS232 adapter (Waveshare), wired A/B to the ES32D26's RS485 terminal block, 120Ω termination enabled on both ends (2-point bench-test bus).
- **Software**: [Modbus Slave](https://www.modbustools.com/) (Witte Software) used on the computer to simulate a Modbus RTU slave (address 1, holding register at address 0), with live editing of the register value to validate the read on the firmware side. [diagslave](https://www.modbusdriver.com/diagslave.html) (a command-line tool, no GUI) also works for the same purpose.
- **Result: conclusive.** The firmware (Modbus master role, via `modbus_controller`) correctly queries the simulated slave and receives the expected values, confirming that both the physical layer (wiring, termination) and the protocol layer (Modbus RTU frame) work correctly end to end.

The `modbus_controller` block / "RS485 Test - Register 0" sensor left in the firmware serves only as a demonstration of this test — it is **not** intended for a real device. It will need to be replaced with the configuration specific to whatever Modbus device is actually connected (address, registers, data type, scale) — each device has its own manufacturer-specific register map, which cannot be prepared generically in advance.

**Technical note**: since GPIO1 and GPIO3 are the ESP32's default hardware UART pins (also used for USB programming/serial console), hardware UART log output has been disabled (`logger: baud_rate: 0`) to avoid any conflict. Logs remain available via WiFi/API, as is common practice with ESPHome.

## Free GPIO Pins

In addition to the functions already wired by the board, several ESP32 module GPIO pins are brought out to a free terminal block on the ES32D26, with no predefined function: **GPIO4, GPIO5, GPIO16, GPIO17, GPIO18, and GPIO19**.

Particularities to know for each:

| Pin | Particularity |
|---|---|
| GPIO4 | The only pin in this group capable of analog reading (ADC2, channel 0) — subject to the same WiFi/ADC2 limitation as Vi1 and Vi3 (see [Analog Inputs](#analog-inputs)) if used as an analog input. |
| GPIO5, GPIO18, GPIO19 | Default to the ESP32's hardware SPI bus (VSPI), but can be reassigned to other functions thanks to the ESP32's flexible pin matrix. |
| GPIO16, GPIO17 | General-purpose pins, free on a standard ESP32-WROOM module — avoid on a WROVER-variant module, where they are reserved for onboard PSRAM memory. |

### Possible Usage Examples

These pins have no predefined function from the board or this firmware — they are available for future additions, for example:

- **I2C bus** (2 wires, SDA/SCL) to add an external sensor (temperature/humidity, light level, etc.), or an external analog-to-digital converter (such as an ADS1115 module) to fully work around the ADC2/WiFi limitation mentioned for Vi1 and Vi3.
- **Additional digital output**: external relay, indicator light, buzzer.
- **Additional digital input**: button, switch, proximity sensor.
- **SPI bus** (via GPIO5/18/19) for an external peripheral, such as a display or SD card reader.
- **Additional UART port** (software UART1 or UART2) if a second serial link is needed alongside RS485.

## WiFi Diagnostics

Two diagnostic sensors expose WiFi signal quality: raw signal strength in dBm, and a computed quality percentage (standard formula: 0% at -100dBm or lower, 100% at -50dBm or higher, linear in between).

## Security and Secrets

This firmware uses ESPHome's standard api: (with encryption) and ota: (with password) components, as well as a password-protected WiFi fallback access point. Credentials and keys must never be shared. It is strongly recommended to use ESPHome's secrets.yaml mechanism for all sensitive values (API encryption key, OTA password, WiFi credentials, fallback access point password). These `!secret` entries only live in your minimal YAML (see [ESPHome Installation and Configuration](#esphome-installation-and-configuration)): the package published in this repository contains no credentials. Please make sure to define your `!secret` entries in ESPHome, or replace those lines with your own information.

## Known Issues and Work in Progress

- **Dead zone at the low end of the scale (Vi1-4, Ii1-4)**: the analog inputs cannot faithfully represent signals below roughly 0.4V (voltage) or 0.7mA (current) — a physical limitation of the input circuit, not a software defect. The calibration method (see [Calibration](#calibration-3)) was designed to avoid this zone (fixed points starting at 1V/4mA) rather than attempting to correct for it.
- **ADC2/WiFi limitation (Vi1, Vi3)**: not permanently resolvable by nature (ESP32 hardware limitation): worked around via the manual button reading, but any automatic continuous reading remains impossible while WiFi is active.
- **Relay flicker at boot**: an attempted software workaround (pre-validating the firmware before installation) has not corrected this to date.
- **RS485/Modbus**: infrastructure and protocol validated on a test bench (see [Tests Performed](#tests-performed)), but no real Modbus device has been connected or configured yet — the test block currently in the firmware will need to be replaced once a real device is chosen.
