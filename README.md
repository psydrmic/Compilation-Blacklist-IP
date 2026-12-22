# 🛡️ Compilation-Blacklist-IP

Liste noire d'adresses IP (IPv4 et IPv6) compilée automatiquement chaque jour à partir de 5 listes issues de mes serveurs : robots qui scannent les sites web, tentatives d'intrusion SSH et autres comportements malveillants.

Un pirate repéré sur un serveur est ainsi bloqué sur tous les autres dès le lendemain.

## 📄 Fichier à utiliser

| Fichier | Contenu |
|---|---|
| `blacklist-compilee.csv` | Une adresse IP par ligne (IPv4 et IPv6), sans doublons, sans en-tête |

Adresse directe (brut) :

```
https://raw.githubusercontent.com/psydrmic/Compilation-Blacklist-IP/main/blacklist-compilee.csv
```

## 🧩 Sources compilées

La compilation fusionne 5 listes, chacune alimentée automatiquement par un serveur :

| Liste | Origine |
|---|---|
| [BLACKLIST-APACHE2](https://github.com/psydrmic/BLACKLIST-APACHE2) | IP détectées dans les journaux Apache (scans de `.env`, phpMyAdmin, `phpinfo`, `cgi-bin`, etc.) |
| [BLACKLIST-NGINX](https://github.com/psydrmic/BLACKLIST-NGINX) | Même détection sur un serveur Nginx |
| [BLACKLIST-MIDDLEWARE](https://github.com/psydrmic/BLACKLIST-MIDDLEWARE) | IP bannies par un service intermédiaire |
| [BLACKLIST-SSH](https://github.com/psydrmic/BLACKLIST-SSH) | Tentatives d'intrusion SSH |
| [BLACKLIST-SSH-2](https://github.com/psydrmic/BLACKLIST-SSH-2) | Tentatives d'intrusion SSH (second serveur) |
| [Blacklist-IP-Joomla](https://github.com/psydrmic/Blacklist-IP-Joomla) | IP bannies par l'extension Joomla |

## ⚙️ Fonctionnement

1. Chaque serveur analyse ses journaux chaque nuit et publie sa liste d'IP sur son dépôt GitHub.
2. Un script (`compiler.py`) télécharge les 5 listes, ne garde que les adresses IP valides, retire les doublons et publie le résultat dans `blacklist-compilee.csv`.
3. Chaque serveur télécharge la liste compilée et la charge dans son pare-feu.

Les mises à jour se font tous les jours. La date du dernier commit indique la dernière compilation.

## 🚀 Utilisation sur un serveur Linux

Exemple avec `ipset` et `iptables`. Il bloque les IPv4 et les IPv6 de façon efficace, même avec plusieurs milliers d'adresses.

```bash
sudo apt install -y ipset
sudo nano /usr/local/sbin/block-ips.sh
```

```bash
#!/bin/bash
set -euo pipefail

URL="https://raw.githubusercontent.com/psydrmic/Compilation-Blacklist-IP/main/blacklist-compilee.csv"
MON_IP="TON_IP_PUBLIC"          # cette adresse ne sera jamais bloquée

tmp=$(mktemp)
trap 'rm -f "$tmp" "$tmp.v4" "$tmp.v6"' EXIT

curl -fsS --max-time 60 "$URL" | tr -d '\r ' | grep -vxF "$MON_IP" > "$tmp"
grep -E '^([0-9]{1,3}\.){3}[0-9]{1,3}$' "$tmp" | sort -u > "$tmp.v4" || true
grep -E '^[0-9a-fA-F:]*:[0-9a-fA-F:]+$' "$tmp" | sort -u > "$tmp.v6" || true

# Sécurité : ne rien changer si la liste est anormalement petite
if [ "$(wc -l < "$tmp.v4")" -lt 10 ]; then
  echo "Liste trop petite, abandon" >&2; exit 1
fi

load() {   # $1 = nom du set, $2 = famille, $3 = fichier
  ipset destroy "$1_new" 2>/dev/null || true
  ipset create "$1_new" hash:ip family "$2" maxelem 200000
  sed "s/^/add $1_new /" "$3" | ipset restore -exist
  ipset create "$1" hash:ip family "$2" maxelem 200000 -exist
  ipset swap "$1_new" "$1"
  ipset destroy "$1_new"
}

load bl4 inet  "$tmp.v4"
load bl6 inet6 "$tmp.v6"

iptables  -C INPUT -m set --match-set bl4 src -j DROP 2>/dev/null || iptables  -I INPUT 1 -m set --match-set bl4 src -j DROP
ip6tables -C INPUT -m set --match-set bl6 src -j DROP 2>/dev/null || ip6tables -I INPUT 1 -m set --match-set bl6 src -j DROP

echo "Bloquées : $(wc -l < "$tmp.v4") IPv4 et $(wc -l < "$tmp.v6") IPv6"
```

Remplace `TON_IP_PUBLIC` par ton adresse (`curl ifconfig.me`), puis :

```bash
sudo chmod +x /usr/local/sbin/block-ips.sh
sudo /usr/local/sbin/block-ips.sh
```

### Mise à jour automatique

Les ensembles `ipset` disparaissent au redémarrage. Ajoute ces lignes au cron de root (`sudo crontab -e`) :

```
@reboot sleep 30 && /usr/local/sbin/block-ips.sh >> /var/log/block-ips.log 2>&1
15 5 * * * /usr/local/sbin/block-ips.sh >> /var/log/block-ips.log 2>&1
```

### Vérifier et annuler

```bash
sudo ipset list bl4 | head -8                  # nombre d'entrées
sudo iptables -L INPUT -n -v | head -4         # paquets bloqués

# Tout annuler :
sudo iptables  -D INPUT -m set --match-set bl4 src -j DROP
sudo ip6tables -D INPUT -m set --match-set bl6 src -j DROP
sudo ipset destroy bl4; sudo ipset destroy bl6
```

## ⚠️ À savoir avant de l'utiliser

- **Faux positifs possibles.** Les listes viennent de détections automatiques. Une adresse partagée (réseau d'entreprise, VPN, hébergeur) peut s'y retrouver alors qu'une seule personne y était malveillante. Exclus toujours ta propre adresse dans le script (`MON_IP`).
- **Tu bloques à tes risques.** La liste est fournie telle quelle, sans garantie. Teste-la d'abord sur un serveur non critique et garde une deuxième fenêtre SSH ouverte quand tu appliques les règles.
- **Les adresses changent.** Une IP malveillante aujourd'hui peut être attribuée à un autre utilisateur demain. La liste est donc reconstruite chaque jour à partir des sources, plutôt que de s'accumuler indéfiniment.
- **Ce n'est pas une protection suffisante à elle seule.** Garde ton système à jour, utilise des mots de passe solides ou des clés SSH, et ne laisse pas d'outils d'administration (phpMyAdmin, etc.) exposés publiquement.

## 🙋 Une adresse t'a été bloquée par erreur ?

Ouvre une *issue* avec l'adresse concernée et, si possible, un contexte (réseau, fournisseur). Elle sera retirée de la source d'origine, ce qui la fera disparaître de la compilation à la prochaine mise à jour.

## 🤝 Contribuer

Les suggestions, corrections et nouvelles sources de listes sont les bienvenues, via une *issue* ou une *pull request*.

## 📜 Licence

Ce projet est distribué sous licence [MIT](LICENSE) : tu peux l'utiliser, le copier, le modifier et le redistribuer librement, y compris dans un cadre commercial, à condition de conserver la mention de copyright. Il est fourni sans aucune garantie.
