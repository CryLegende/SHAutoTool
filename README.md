<div align="center">

<img src="assets/logo.png" alt="SkyHand" width="140">

# SHAutoTool

*Change automatiquement d'outil pour le plus adapté dans la hotbar.*

<img src="https://img.shields.io/badge/Paper-26.3-f2a900?style=for-the-badge" alt="Paper 26.3"> <img src="https://img.shields.io/badge/Java-25-e76f00?style=for-the-badge" alt="Java 25"> <img src="https://img.shields.io/badge/SkyHand-Opale-3aa655?style=for-the-badge" alt="SkyHand Opale">

</div>

---

## Présentation

Change automatiquement d'outil pour le plus adapté dans la hotbar.

Utilisé sur : **Opale**.

## Dépendances

- Optionnelle : `PlaceholderAPI`

## Commandes

| Commande | Alias | Description | Permission |
|---|---|---|---|
| `/autotool` | `/shautotooltoggle`, `/autotooltoggle`, `/shatt` | Active ou désactive l'AutoTool pour vous. | — |
| `/shautotool reload` | `/shat` | Recharge `config.yml` et `messages.yml`. Un fichier illisible ne change rien : le message donne le fichier et l'erreur. | `shautotool.admin.reload` |

`/shautotool` marche aussi depuis la console. Sans argument, il rappelle les sous-commandes que l'on a le droit d'utiliser.

## Permissions

| Permission | Description | Par défaut |
|---|---|---|
| `shautotool.admin` | Toute l'administration (parent de la permission suivante). | `op` |
| `shautotool.admin.reload` | `/shautotool reload`. | `op` |

## Configuration

Fichiers par défaut, avec des valeurs d'exemple. Cliquez sur un fichier pour l'ouvrir :

<pre>
plugins/SHAutoTool/
├── <a href="src/main/resources/config.yml">config.yml</a>
└── <a href="src/main/resources/messages.yml">messages.yml</a>   messages du plugin
</pre>

Si `messages.yml` n'existe pas au démarrage, il est créé à partir de la section `messages` de `config.yml` quand elle existe, puis complété par les valeurs du jar. Cette section n'est pas lue ensuite.

## Compilation

Java 25 et Maven :

```bash
mvn clean package
```

Le jar est généré dans `target/`.

---

<div align="center">

<sub>Développé par <b>Cry_Legende</b> pour le serveur <b>SkyHand</b> · Tous droits réservés</sub>

</div>
