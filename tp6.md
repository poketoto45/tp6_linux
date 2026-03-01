TP -- Mise en place d'un serveur OpenVPN sur Ubuntu Server

À l'issue de ce TP, vous devrez être capables de :

- Installer et configurer OpenVPN sur Ubuntu Server
- Mettre en place une infrastructure de certificats (PKI)
- Comprendre le rôle du NAT et du routage IP
- Générer un profil client fonctionnel
- Diagnostiquer un service système en échec

Mise en place

Vous devez mettre en place :

- Une VM Ubuntu Server LTS
- Un réseau NAT

Maintenant qu'on sait faire des connexions SSH, ça serait dommage de se priver.

Préparation du système

- Mettre à jour le système
- Installer les paquets nécessaires : openvpn et easy-rsa

Partie 1 : Comprendre la PKI

Questions

À quoi sert une autorité de certification (CA) ?

Réponse :
Une CA valide l'identité des entités en émettant et signant des certificats, gère les révocations et sert de confiance racine.

Quelle différence entre clé privée et certificat ?

Réponse :
La clé privée est un secret utilisé pour signer et déchiffrer. Le certificat contient la clé publique et l'identité associée, signé par la CA.

Pourquoi un serveur VPN a-t-il besoin de certificats ?

Réponse :
Pour authentifier le serveur et les clients, établir des canaux TLS chiffrés et éviter les usurpations d'identité.

![Édition server.conf et activation ip_forward](image/Capture%20d%27%C3%A9cran%202026-02-27%20153833.png)
*Édition de `/etc/openvpn/server/server.conf` et activation de `net.ipv4.ip_forward`.*

Création de l'infrastructure Easy-RSA

Créer un environnement PKI

Générer :

- Une CA
- Un certificat serveur
- Un certificat client
- Les paramètres Diffie-Hellman
- Une clé TLS supplémentaire

Questions :

Où Easy-RSA crée-t-il ses fichiers ?

Réponse :
Dans le dossier `pki/` du répertoire Easy-RSA (par exemple `~/my-pki/pki/`) créé lors de l'initialisation.

Que contient le dossier pki/ ?

Réponse :
`pki/` contient `private/` (clés privées), `issued/` (certificats signés), `reqs/` (CSR), `ca.crt`, et d'autres métadonnées.

Quelle est la différence entre gen-req et sign-req ?

Réponse :
`gen-req` génère une clé privée et une CSR (demande de signature). `sign-req` fait signer la CSR par la CA pour produire le certificat.

Que se passe-t-il si vous oubliez de signer un certificat ?

Réponse :
Sans signature de la CA, le certificat n'existe pas officiellement et les connexions TLS utilisant ce certificat échoueront.

![Easy-RSA - génération CSR et clé privée](image/Capture%20d%27%C3%A9cran%202026-02-27%20154140.png)
*Génération de la CSR (`easyrsa gen-req`) et création de la clé privée (`pki/private`).*

![Easy-RSA - signature de la CSR et émission du certificat](image/Capture%20d%27%C3%A9cran%202026-02-27%20154157.png)
*Signature de la requête avec `easyrsa sign-req` et certificat émis (`pki/issued`).*

Partie 2 : Configuration du serveur OpenVPN

Créer un fichier de configuration serveur.
`/etc/openvpn/server/server.conf`

Éléments attendus

- Port d'écoute
- Protocole
- Interface virtuelle
- Réseau attribué aux clients
- Références aux certificats

Questions :

Que signifie `dev tun` ?

Réponse :
`dev tun` crée une interface virtuelle de niveau 3 (routage IP) pour le tunnel VPN.

Quelle est la différence entre UDP et TCP pour un VPN ?

Réponse :
UDP est plus rapide et à faible latence (pas de contrôle de flux), TCP est fiable mais induit un overhead et peut poser des problèmes de "TCP over TCP". On choisit généralement UDP.

Quelle plage IP choisir pour le VPN ? Pourquoi ?

Réponse :
Choisir une plage privée (ex. `10.8.0.0/24`) pour éviter les conflits avec le réseau local et faciliter le routage.

Routage et NAT

Activer le forwarding IP
Mettre en place une règle NAT pour avoir l'accès internet depuis le vpn

Questions :

Où se configure le paramètre `ip_forward` ?

Réponse :
Dans `/etc/sysctl.conf` (paramètre `net.ipv4.ip_forward=1`) ou dynamiquement via `sudo sysctl -w net.ipv4.ip_forward=1`.

Quelle commande permet d'afficher les règles NAT actuelles ?

Réponse :
`sudo iptables -t nat -L -n` (ou `sudo nft list table nat` si vous utilisez nftables).

Pourquoi faut-il "masquerader" le réseau VPN ?

Réponse :
Le masquerade (NAT) permet au trafic des clients VPN d'utiliser l'adresse IP publique du serveur pour accéder à Internet, évitant de dépendre d'itinéraires retour spécifiques aux clients.

![Règle NAT iptables pour masquerade](image/Capture%20d%27%C3%A9cran%202026-03-01%20000124.png)
*Commande `iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o <interface> -j MASQUERADE` exécutée sur le serveur.*

Démarrage et analyse du service

Démarrer le service OpenVPN
Vérifier son état

Si le service échoue :

Quelle commande permet d'afficher les logs système d'un service ?

Réponse :
`sudo journalctl -u openvpn-server@server` (remplacez `server` par le nom de l'instance si différent).

Quelle est la différence entre `status` et `journalctl` ?

Réponse :
`systemctl status` affiche l'état actuel plus quelques lignes de log récentes; `journalctl` fournit l'historique complet et filtrable des journaux.

Les chemins vers les certificats sont-ils corrects ?

Réponse :
Ils doivent pointer vers les fichiers générés (souvent sous `/etc/openvpn/server/` ou l'emplacement configuré). Vérifiez que les fichiers existent et les permissions.

![Avertissement backup micro / erreur d'ouverture](image/Capture%20d%27%C3%A9cran%202026-03-01%20000154.png)
*Message lors de l'ouverture de `ca.crt` avec `micro` ; attention aux chemins et aux fichiers ouverts.*

Partie 3 : Création du profil client

Créer un fichier `.ovpn` fonctionnel.

Éléments à inclure

- Adresse publique du serveur
- Certificat CA
- Certificat client
- Clé privée client
- Paramètres de chiffrement
- Authentification TLS (clé TLS si utilisée)

Questions :

Comment intégrer un certificat directement dans un fichier `.ovpn` ?

Réponse :
Inclure les blocs PEM entre des balises :

- `<ca>...</ca>` pour le certificat de la CA
- `<cert>...</cert>` pour le certificat client
- `<key>...</key>` pour la clé privée client

Copiez le texte brut entre les balises (par exemple entre `<cert>` et `</cert>`) sans les modifier.

Pourquoi la clé privée ne doit-elle jamais être partagée publiquement ?

Réponse :
Parce que toute personne la possédant peut usurper l'identité du client, se connecter au VPN à sa place et, selon les usages, déchiffrer du trafic qui lui était destiné.

Fin du TP — les réponses sont ajoutées directement sous chaque question.