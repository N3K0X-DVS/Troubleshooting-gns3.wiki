## capture TCP et UDP:
TCP:
trace 1(complete)
![capture TCP](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/image(3).png)
trace 2(avec protocole)
![capture TCP](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/image(2).png)

UDP:
![capture avec UDP](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/image(1).png)

---

## **1. Connexion TCP complète (trace 1)**
La connexion TCP suit le modèle **"3-way handshake"** et **4-way FIN-ACK** pour la fermeture.

- **Ouverture de connexion** :
   1. **SYN** : Frame **9** → `192.168.200.135 → 192.168.200.21` (Seq=0, Win=64240).
   2. **SYN-ACK** : Frame **10** ← réponse de `192.168.200.21` (Seq=0, Ack=1, Win=64240).
   3. **ACK** : Frame **11** → confirmation par `192.168.200.135` (Seq=1, Ack=1).

   ✅ **Connexion TCP établie.**

- **Transmission de données** :
   - À partir de la **Frame 13**, les échanges de données commencent.
   - Les numéros de séquence évoluent de manière incrémentielle :
      - **Frame 13** : Seq=1461, Ack=1.
      - **Frame 17** : Seq=5841, Ack=1.
   - Les données sont confirmées par des **ACK** réguliers :
      - Exemple : **Frame 15** → Seq=2921, Ack=1.

- **Fermeture de connexion** :
   1. **FIN** : Frame **32** → `192.168.200.135` demande la fermeture (Seq=9520, Ack=64128).
   2. **FIN-ACK** : Frame **33** ← `192.168.200.21` répond avec FIN et ACK (Seq=64128, Ack=9521).
   3. **ACK** : Frame **35** → confirmation finale (Ack=64129).

   ✅ **Connexion TCP fermée proprement.**

---

## **2. Valeurs de fenêtre et options TCP**
- **Valeurs de fenêtre** :
   - **Frame 9** : Win=64240 (initial).
   - **Frame 10** : Win=64240.
   - **Frame 25** : Win=262656.
- **Options TCP** (observées dans la Frame 9 SYN) :
   - **MSS=1460** : Taille maximale des segments.
   - **WS=256** : Facteur d’échelle pour augmenter la taille de la fenêtre.
   - **SACK_PERM** : Indique la prise en charge des SACK (Selective Acknowledgment).

---

## **3. Évolution des numéros de séquence et d’accusé de réception**
Les numéros de **séquence** et d’**accusé de réception** progressent :
   - **Frame 9** : Seq=0, Ack=0.
   - **Frame 11** : Seq=1, Ack=1 (connexion établie).
   - **Frame 12** : Seq=1, Ack=1, Len=1460.
   - **Frame 13** : Seq=1, Ack=1461, Len=0.
   - **Frame 14** : Seq=1461, Ack=1, Len=1460.
   - **Frame 15** : Seq=1, Ack=2921, Len=0.
   - **Frame 16** : Seq=2921, Ack=1, Len=1460.
   - **Frame 17** : Seq=1, Ack=4381, Len=0.
   - **Frame ...** : ...
   - **Frame 25** : Seq=8761, Ack=64128.

Cela montre un échange de données cohérent, avec des **ACK** réguliers pour confirmer la réception.

---

## **4. Protocole applicatif utilisant TCP(trace 2)**
- Le protocole applicatif est **HTTP** :
   - **Frame 4** : Requête **HTTP GET** pour récupérer une ressource `/images/layout/logo.png`.
   - Le choix de TCP est pertinent pour HTTP en raison de :
     - **Fiabilité** : Assurance de l’intégrité des données.
     - **Contrôle de congestion** : Meilleure gestion des transferts.

---

## **5. Analyse UDP**
- **Échange UDP identifié** :
   - **Exemple 1** : Frame **1, 2** → entre `192.168.129.2` et `224.0.0.7` (multicast).
   - **Exemple 2** : DNS avec UDP (Frames 28-111) :
      - Standard query pour résoudre des noms de domaine comme `push.services.mozilla.com`.
- **Particularité d’UDP** :
   - Contrairement à TCP, UDP n’a pas de connexion établie.
   - Les échanges DNS se font via UDP pour leur **rapidité** (pas de surcharge due à un handshake).

---

## **6. Champs d’en-tête UDP**
- **Source port** et **Destination port** :
   - Ex : Frame **1** → **8001 → 8001**.
- **Length** : Indique la taille totale du paquet UDP (ex : Frame 1, Length=200).
- **Checksum** : Présent dans les en-tête.

---

## **7. Protocole applicatif utilisant UDP**
- Le protocole **DNS** est clairement identifié dans les frames :
   - Exemple : Frame **28** → Requête pour `push.services.mozilla.com`.
   - Le choix de **UDP** est justifié pour DNS car :
     - La **rapidité** est prioritaire.
     - Les requêtes DNS sont généralement de petite taille, ce qui ne nécessite pas la fiabilité de TCP.