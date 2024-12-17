### TH1-1 : **Explication des services rendus par la couche transport (fiabilité, multiplexage, etc.) et les protocoles TCP et UDP**

#### 1. **L'analyse identifie clairement une connexion TCP complète**  
Dans **Screen2**, la connexion TCP est identifiable via le **3-Way Handshake** :  
- **Trame 1** : `SYN` envoyé par **192.168.1.2** vers **174.143.213.184** (initialisation de la connexion).  
- **Trame 2** : `SYN-ACK` renvoyé par **174.143.213.184**.  
- **Trame 3** : `ACK` final par **192.168.1.2**, complétant le handshake.  

Ces trois étapes confirment la mise en place d'une connexion TCP.

---

#### 2. **Ouverture, transmission et fermeture de connexion avec numéros de trames**  
- **Ouverture** : Trames **1, 2, 3** pour le **3-Way Handshake**.  
- **Transmission de données** : Exemple avec la trame **4** où une requête HTTP est envoyée. Les **ACK** suivants (comme les trames **6, 8, 10, etc.**) indiquent l'accusé de réception des données.  
- **Fermeture de connexion** : Les trames de **FIN** ne sont pas visibles dans l'extrait donné, mais elles marquent habituellement la fin d'une connexion TCP.

---

#### 3. **Valeurs de fenêtre et options TCP**  
Exemples visibles dans les trames :  
- Trame **1** :  
  - **Win=5840** → Taille de fenêtre initiale.  
  - **MSS=1460** → Option **Maximum Segment Size**.  
  - **WS=128** → **Window Scaling** activé.  

---

#### 4. **Évolution des numéros de séquence et d'accusé de réception**  
L'évolution est observable dans les colonnes **Seq** et **Ack**.  
- **Trame 1** : `Seq=0`  
- **Trame 2** : `Ack=1`, **SYN-ACK**.  
- **Trame 4** : `Seq=1 Ack=1` pour la requête HTTP (progression des numéros de séquence).  
Chaque paquet **ACK** accuse réception des données précédentes.

---

#### 5. **Protocole applicatif utilisant TCP et justification de son usage**  
- Le protocole **HTTP** est utilisé, comme visible dans la **Trame 4** (`GET /images/layout/logo.png HTTP/1.1`).  
- **Justification** : HTTP utilise TCP pour garantir la fiabilité, la livraison ordonnée des données, et éviter les pertes grâce aux mécanismes de retransmission.

---

#### 6. **Identification d'un échange UDP et explication**  
Il n'y a pas de trame **UDP** dans l'exemple donné. Pour illustrer ce point, il serait nécessaire d'avoir une capture contenant un échange UDP.

---

#### 7. **Illustration des champs d'en-tête UDP**  
Sans trame UDP, il n'est pas possible d'illustrer les champs **Source Port**, **Destination Port**, **Length** et **Checksum**.

---

#### 8. **Protocole applicatif utilisant UDP et justification**  
À compléter si des trames UDP sont ajoutées.

---

Si tu souhaites des modifications ou des précisions supplémentaires, n'hésite pas à me le dire ! 😊