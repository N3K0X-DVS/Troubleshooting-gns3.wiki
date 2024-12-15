# HTTP1.1
trace HTTP 1.1:
![trace http 1.1](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/wiresharkhttp1.png)

 ---

### Analyse des étapes de l'échange HTTP 1.1 (classique)
La trace montre une interaction réseau typique entre un client (192.168.0.36) et un serveur (192.168.0.101).

---

#### 1. **Établissement de la connexion TCP (Three-Way Handshake)**
   - **Paquet 1** : Le client (192.168.0.36) envoie un paquet SYN au serveur (192.168.0.101) pour initier une connexion sur le port 5001 (port de destination).
     - **Détails importants** :
       - Flag : SYN
       - Sequence Number (Seq) : 0
       - Window Size : 64240
   - **Paquet 2** : Le serveur répond avec un SYN-ACK, indiquant qu'il est prêt à établir la connexion.
     - **Détails importants** :
       - Flags : SYN, ACK
       - Ack Number : 1
       - MSS (Maximum Segment Size) : 1460
   - **Paquet 3** : Le client termine le handshake avec un ACK, confirmant la connexion.
     - **Détails importants** :
       - Flags : ACK
       - Sequence Number : 1
       - Ack Number : 1

---

#### 2. **Requête HTTP du client vers le serveur**
   - **Paquet 4** : Le client envoie une requête HTTP GET vers le serveur.
     - **Détails importants** :
       - Méthode HTTP : `GET`
       - Version du protocole : HTTP/1.1
       - URI : `/` (probablement la page d'accueil)
       - Longueur : 487 octets
       - En-têtes HTTP : incluent probablement `Host`, `User-Agent`, etc.
     - Ce paquet correspond au message de demande de ressource.

---

#### 3. **Accusé de réception du serveur**
   - **Paquet 5** : Le serveur répond immédiatement avec un ACK pour confirmer qu'il a reçu la requête HTTP.
     - **Détails importants** :
       - Flags : ACK
       - Ack Number : correspond à la fin du segment précédent.

---

#### 4. **Réponse HTTP du serveur vers le client**
   - **Paquet 8** : Le serveur répond à la requête avec un message HTTP 1.1 contenant un code de statut `200 OK` et des données.
     - **Détails importants** :
       - Code HTTP : `200 OK` (indique que la ressource demandée a été trouvée et transmise).
       - Contenu : (text/html) - probablement le contenu de la page demandée.
       - Longueur : 733 octets (la taille totale de la réponse).

---

#### 5. **Fermeture de la connexion TCP**
   - **Paquets 9-12** :
     - **Paquet 9** : Le serveur initie la fermeture en envoyant un segment `FIN, ACK`.
     - **Paquet 10** : Le client envoie un ACK pour accuser réception de la demande de fin.
     - **Paquet 11** : Le client termine la connexion avec un segment `FIN, ACK`.
     - **Paquet 12** : Le serveur confirme la fermeture avec un ACK final.

---

### Éléments du protocole HTTP identifiés dans la trace
1. **Méthode HTTP** : `GET` - utilisée pour demander une ressource.
2. **Version du protocole** : HTTP/1.1.
3. **Code de statut** : `200 OK` - indique une réponse réussie.
4. **Type de contenu** : `text/html` - suggère que le serveur renvoie une page web.
5. **Structure TCP** :
   - Communication sur le port 5001.
   - Fiabilité assurée via les accusés de réception (ACK).

---

### Conclusion
La trace montre un échange HTTP 1.1 classique, comprenant les étapes suivantes :
1. Établissement de la connexion (Three-Way Handshake).
2. Requête HTTP GET du client.
3. Réponse HTTP 200 OK du serveur.
4. Fermeture propre de la connexion TCP.

---

# HTTP 2