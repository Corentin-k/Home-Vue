# Home-Vue — Domotique ESP32

Application web de domotique pour superviser un **ESP32** : lecture d'un capteur de température et d'humidité **DHT11** et pilotage d'un ruban LED RGB **WS2812B** (145 LED).

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white&style=for-the-badge)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white&style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32-000000?style=for-the-badge)

## Architecture

| Partie | Rôle | Technologies |
| --- | --- | --- |
| Interface web (`src/`) | Tableau de bord, graphiques, authentification, internationalisation | Vue 3, TypeScript, Vite, Pinia, Vue Router, Chart.js |
| Backend (`backends/`) | API, authentification JWT, accès base de données | Node.js, Express, MySQL |
| Firmware (`esp32.ino`) | Serveur HTTP embarqué : mesures DHT11 et commande des LED | ESP32, Arduino, DHT, WS2812B |

L'ESP32 expose notamment les routes de statut, de lecture du DHT11 et de réglage de la couleur du ruban LED.

## Installation

Prérequis : Node.js, npm, une base MySQL et un ESP32 avec un DHT11 et un ruban WS2812B.

```bash
git clone https://github.com/Corentin-k/Home-Vue.git
cd Home-Vue
npm install
cp .env.example .env
```

Renseigner ensuite `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` et `JWT` dans `.env`, sans jamais commiter ce fichier. Pour ce lancement, conserver l’API sur le port 3000 et définir `VITE_API_PORT=3000` : le backend lit `PORT` (3000 par défaut), mais plusieurs appels de l’interface utilisent directement `http://localhost:3000`.

## Lancement

Lancer le backend et l'interface de développement ensemble :

```bash
npm run dev
```

Commandes utiles :

```bash
npm run dev:vite   # interface seule (Vite)
npm run dev:node   # backend seul (Express)
npm run build      # vérification TypeScript puis build de production
npm run preview    # prévisualisation du build
```

## Firmware ESP32

Ouvrir `esp32.ino` dans l’IDE Arduino, renseigner les identifiants Wi-Fi, l’adresse IP statique, la passerelle et le masque adaptés au réseau local, puis téléverser sur l’ESP32. Mettre également à jour `ESP32_URL` dans `src/services/esp32Service.ts` pour utiliser cette même adresse : l’interface contacte directement l’ESP32, sans passer par le backend. Par défaut, le ruban LED est sur le GPIO 2 et le DHT11 sur le GPIO 4.

## État du projet

Projet personnel de découverte de Vue.js réalisé en 2024, conservé comme démonstration d'une chaîne complète interface web → backend → objet connecté.
