## **1. Connexion TCP complète (screenshot 3)**
- La connexion TCP suit le modèle **"3-way handshake"** :
   1. **SYN** : Frame **1** → de `192.168.1.2` à `174.143.213.184` (Seq=0, Len=0).
   2. **SYN-ACK** : Frame **2** ← réponse du serveur `174.143.213.184` (Seq=0, Ack=1).
   3. **ACK** : Frame **3** → confirmation par le client (Seq=1, Ack=1).
   
   Ces étapes confirment l’ouverture réussie de la connexion TCP.

---

## **2. Ouverture, transmission et fermeture de connexion TCP**
- **Ouverture de connexion** : Frames 1-3 (3-way handshake).
- **Transmission de données** : À partir de **Frame 4** où une requête **HTTP GET** est envoyée par le client (`/images/layout/logo.png`).
   - Plusieurs **ACK** (Frames 5-39) montrent l’échange de données.
   - On note la réassemblage des segments TCP (ex: Frame 6 mentionne "[TCP PDU reassembled in 36]").
- **Fermeture de connexion** : La fermeture n’est pas présente dans le screenshot 3. Cela indique que la capture s'est arrêtée avant le **4-way FIN-ACK** complet.

---

## **3. Valeurs de fenêtre et options TCP**
- Les valeurs de la **fenêtre TCP** évoluent au cours de la capture :
   - Exemple : 
      - **Frame 1** → `Win=5840`
      - **Frame 20** → `Win=29956`
      - La fenêtre augmente au fur et à mesure que des **ACK** confirment la réception des données.
- **Options TCP** (dans la première frame SYN) :
   - **MSS=1460** : Taille maximale du segment.
   - **SACK Permitted** : Support de la négociation **Selective Acknowledgment**.
   - **WS=128** : Facteur d’échelle de la fenêtre TCP.

---

## **4. Évolution des numéros de séquence et d’accusé de réception**
- Les numéros de **séquence** et **d'accusé de réception** évoluent progressivement dans les échanges :
   - Frame 1 : **Seq=0**
   - Frame 2 : **Ack=1**
   - Frame 5 : **Seq=2897**, **Ack=726**
   - Cela montre que les segments sont échangés correctement et confirmés par des **ACK**.

---

## **5. Protocole applicatif utilisant TCP**
- Le protocole applicatif est **HTTP** :
   - **Frame 4** : Requête **HTTP GET** pour récupérer une ressource `/images/layout/logo.png`.
   - Le choix de TCP est pertinent pour HTTP en raison de :
     - **Fiabilité** : Assurance de l’intégrité des données.
     - **Contrôle de congestion** : Meilleure gestion des transferts.

---

## **6. Analyse UDP (screenshot 2)**
- **Échange UDP identifié** :
   - **Exemple 1** : Frame **1, 2** → entre `192.168.129.2` et `224.0.0.7` (multicast).
   - **Exemple 2** : DNS avec UDP (Frames 28-111) :
      - Standard query pour résoudre des noms de domaine comme `push.services.mozilla.com`.
- **Particularité d’UDP** :
   - Contrairement à TCP, UDP n’a pas de connexion établie.
   - Les échanges DNS se font via UDP pour leur **rapidité** (pas de surcharge due à un handshake).

---

## **7. Champs d’en-tête UDP**
- **Source port** et **Destination port** :
   - Ex : Frame **1** → **8001 → 8001**.
- **Length** : Indique la taille totale du paquet UDP (ex : Frame 1, Length=200).
- **Checksum** : Présent dans les en-têtes mais rarement vérifié.

---

## **8. Protocole applicatif utilisant UDP**
- Le protocole **DNS** est clairement identifié dans les frames :
   - Exemple : Frame **28** → Requête pour `push.services.mozilla.com`.
   - Le choix de **UDP** est justifié pour DNS car :
     - La **rapidité** est prioritaire.
     - Les requêtes DNS sont généralement de petite taille, ce qui ne nécessite pas la fiabilité de TCP.

---

## **Conclusion générale**
1. **Connexion TCP** : Ouverture, transmission (HTTP), et évolution des numéros sont observées.
2. **Échange UDP** : Utilisé pour DNS avec explications sur la rapidité d’UDP.
3. Analyse complète des en-têtes, options, et choix des protocoles est réalisée selon la checklist.