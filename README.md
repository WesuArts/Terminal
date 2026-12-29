[README.md](https://github.com/user-attachments/files/36962616/README.md)
# Terminal XAUUSD + GC

Terminal de trading sur l'or. Il lit le CFD XAUUSD dans MetaTrader 5 et le flux du future GC dans Bookmap, puis affiche tout dans le navigateur.

```
MetaTrader 5  ──────────────►  server.py  ──►  navigateur : http://localhost:8766
Bookmap (GC) ── port 8777 ──►
```

## Lancement au quotidien

1. Ouvre **MetaTrader 5** et connecte-toi à ton compte.
2. Double-clique sur **`lancer_terminal.bat`**. Garde la fenêtre noire ouverte.
3. Ouvre **Bookmap** sur le graphique GC et vérifie que l'add-on **Terminal bridge** est activé.
4. La page s'ouvre seule. Sinon : http://localhost:8766

En haut de la page, « GC … » suivi d'un nombre qui monte veut dire que Bookmap envoie bien ses données.

**Arrêter :** ferme la fenêtre noire, ou fais Ctrl+C dedans. Si le serveur plante, il redémarre seul après 10 secondes.

## Première installation (Windows)

### 1. Python

Installe Python **3.11 ou 3.12, en 64 bits**, depuis python.org. Coche **« Add python.exe to PATH »** pendant l'installation.

Puis, dans une invite de commandes :

```
python -m pip install MetaTrader5 websockets numpy tzdata
```

### 2. MetaTrader 5

- Le symbole par défaut est **`XAUUSD+`** (Vantage). Il doit être visible dans la fenêtre « Observation du marché ».
- Dans Outils > Options > Graphiques, mets « Barres max. dans le graphique » à **50 000 ou plus**. La barre de volatilité a besoin d'au moins 3 000 minutes d'historique.
- Pour passer des ordres depuis le terminal, le bouton **« Algo Trading »** de MT5 doit être allumé.

Autre nom de symbole chez ton courtier ? Dans `lancer_terminal.bat`, remplace la ligne `python server.py…` par :

```
python server.py --host 0.0.0.0 --symbol XAUUSD
```

### 3. Bookmap

1. Bookmap > Settings > Add-ons > Add, puis choisis **`bookmap_java/terminal-bridge-mbo.jar`**.
2. Sur le graphique GC : Add-ons > **Terminal bridge** > activer.

Si Bookmap refuse ce fichier, utilise `terminal-bridge.jar` : tout marche, sauf la carte « carnet par ordre ».

Sans Bookmap, le terminal démarre quand même, mais sans bulles, delta, carnet ni profil delta.

### 4. Clés API (facultatif)

Dans la page, bouton ⚙ :

- **FRED** : pour l'indicateur MACRO.
- **Copilote IA** (OpenAI, Gemini, Groq ou Anthropic) : pour le bilan et la lecture des captures d'options.

Les clés sont enregistrées en clair dans `settings.json`. **N'envoie jamais ce fichier à quelqu'un.**

## Installer une nouvelle version

1. Arrête le serveur.
2. Copie les nouveaux fichiers par-dessus les anciens, dans le même dossier.
3. Relance `lancer_terminal.bat`, puis fais **Ctrl+F5** dans le navigateur.

**À ne jamais supprimer :**

| Fichier | Contenu |
|---|---|
| `settings.json`, `settings.bak.json` | réglages et clés |
| `autotrade.json` | réglages du robot |
| `data/` | flux GC enregistré, trades, HVN / LVN marqués, chaînes d'options |
| `gex_archive/`, `gvz_hist.json` | historique GEX et GVZ |

Le zip ne contient aucun de ces fichiers : le copier par-dessus ne les efface pas.

## Les onglets

| Touche | Onglet | Sert à |
|---|---|---|
| 1 | tout | vue complète |
| 2 | chart | graphique seul |
| 3 | barres | pression, volatilité, fiabilité, vue du marché |
| 4 | risque | statistiques de risque |
| 5 | macro | dollar, taux, COT, calendrier |
| 6 | niveaux | marquer HVN et LVN |
| 7 | options | murs d'options et mouvement attendu |
| 8 | gex | centres de gravité du gamma |

## Chaque matin : options et GEX

1. **Chaîne TradingView** : onglet options, bouton « 📋 chaîne (texte) », ou Ctrl+V dans l'onglet.
2. **GEX AurumGamma** : bouton « 📋 GEX Aurum », ou Ctrl+V. L'onglet reconnaît tout seul ce que tu colles.
3. Vérifie deux ou trois strikes par rapport à la source.

Une chaîne collée sert à la fois aux onglets options et gex, mais chacun calcule ses propres niveaux. Une chaîne dont l'échéance est passée ne vaut plus rien : recolles-en une chaque jour.

## Réglages conseillés pour les bulles

- Unité de temps : **M5**
- Minimum : **300 lots**
- On compte : **toute la mèche**
- Recharge minimum : **× 2**, à noter sans filtrer les trades avec

## Téléphone ou iPad

Au démarrage, la fenêtre noire affiche une adresse du type `http://192.168.x.x:8766`. Ouvre-la sur un appareil connecté au même Wi-Fi. Si Windows demande une autorisation, accepte pour les réseaux **privés** seulement.

⚠ **Il n'y a pas de mot de passe** : toute personne sur le même réseau peut ouvrir la page et passer des ordres. Sur un Wi-Fi public ou partagé, remplace `--host 0.0.0.0` par `--host localhost` dans `lancer_terminal.bat`. Le terminal ne sera alors accessible que depuis le PC.

## En cas de problème

| Message ou symptôme | Que faire |
|---|---|
| `python n'est pas reconnu` | Réinstalle Python en cochant « Add python.exe to PATH ». |
| `No module named …` | Relance la commande `python -m pip install …` ci-dessus. |
| `MT5 initialize a échoué` ou `IPC timeout` | Ouvre MT5, attends qu'il soit connecté, puis relance. Lance MT5 et le terminal avec les mêmes droits (pas l'un en administrateur et l'autre non). |
| `Symbole introuvable` | Affiche le symbole dans MT5, ou change son nom avec `--symbol`. |
| Adresse ou port déjà utilisé | Une autre fenêtre du terminal est encore ouverte : ferme-la. |
| GC reste à 0 | Bookmap ouvert sur GC ? Add-on activé ? Désactive-le puis réactive-le. |
| Alerte « flux GC horodaté avec X min de retard » | Synchronise l'heure de Windows : Paramètres > Heure et langue > Synchroniser. |
| Volatilité : « historique M1 trop court » | Augmente les barres max. dans MT5, ouvre un graphique M1 de l'or et remonte dans le temps. |
| Ordre refusé, code 10027 | Allume le bouton « Algo Trading » dans MT5. |
| « MT5 n'a pas répondu » après un ordre | **Vérifie tes positions dans MT5 avant de recliquer.** L'ordre est peut-être passé. |
| Page ancienne ou bizarre après une mise à jour | Ctrl+F5. |
| Message rouge « erreur serveur » | Note le nom du fichier et la ligne : ils indiquent où est le problème. |

## Avant d'utiliser de l'argent réel

- Teste d'abord en **compte démo** : un achat de 0,01 lot, un déplacement de SL, un BE, une fermeture.
- Vérifie que le robot est sur **off** ou **PAPER**.
- Garde MT5 ouvert à côté : si le terminal se coupe, tes SL et TP restent chez le courtier, mais tu ne peux plus gérer tes positions depuis la page.
- Les barres, murs et centres GEX décrivent le marché. Ce ne sont pas des signaux d'entrée prouvés.

## Ports utilisés

| Port | Rôle |
|---|---|
| 8765 | données en direct vers la page |
| 8766 | page web |
| 8777 | arrivée du flux Bookmap (PC seulement) |
