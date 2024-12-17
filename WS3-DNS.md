>Le serveur DNS possede l'IP `192.168.0.7` suite a une modification de config. lors de la presentation du TP7.

# Analyse d'une Trace DNS

Cette analyse montre un échange DNS et illustre les concepts du protocole DNS : fonctionnement, hiérarchie, rôle des serveurs, et enregistrements.

---

## 1. **Présentation de l’échange DNS**

La trace fournie illustre un échange DNS complet, incluant une résolution directe et une recherche inversée. Les interactions mettent en évidence :

- La communication entre un client (`192.168.0.11`) et un serveur DNS local récursif (`192.168.0.7`).
- Les requêtes itératives effectuées par le résolveur pour interroger les serveurs root, TLD, et autoritatifs.
- L’utilisation des enregistrements DNS pour obtenir une résolution.

Ces éléments montrent une mise en œuvre du protocole DNS avec une escalade hiérarchique vers Internet.

---

## 2. **Étapes de l'échange identifié**

L’échange se déroule en plusieurs étapes :

1. **Requête initiale (A)** :
    - Le client envoie une requête pour `www.google.com` (type `A`) au serveur récursif local (`192.168.0.7`).
2. **Résolution hiérarchique** :
    - Le résolveur envoie des requêtes itératives, progressant de :
        - **Serveurs root** : Redirigent vers les serveurs `.com`.
        - **Serveurs TLD** : Fournissent des pointeurs vers les serveurs autoritatifs de Google.
        - **Serveurs autoritatifs** : Retourne l’adresse IPv4 (`142.250.178.132`) et IPv6 associée.
3. **Requête inversée (PTR)** :
    - Une recherche inversée est effectuée pour déterminer le nom associé à l’adresse IP `132.178.250.142`.
4. **Résultat final** :
    - Le client reçoit les réponses consolidées du serveur local.

---

## 3. **Rôles des machines intervenantes**

- **Client DNS (`192.168.0.11`)** :
    - Génère les requêtes pour résoudre des noms de domaine ou des adresses IP.
    - Interagit uniquement avec le serveur DNS local.
- **Serveur DNS récursif (`192.168.0.7`)** :
    - Effectue des requêtes itératives en remontant la hiérarchie DNS.
    - Consolide les réponses et les renvoie au client.
- **Serveurs root, TLD, autoritatifs** :
    - **Serveurs root** : Pointent vers les serveurs TLD appropriés.
    - **Serveurs TLD (`.com`)** : Guident vers les serveurs autoritatifs du domaine concerné.
    - **Serveurs autoritatifs** : Fournissent les enregistrements finaux (`A`, `AAAA`, `PTR`).

---

## 4. **Explication des champs d’en-tête DNS**

Chaque trame DNS contient un en-tête structuree, comme le montre la trace :

- **Transaction ID** : Identifie la paire requête/réponse.
- **Flags** :
    - Query / Response : Indique si c’est une requête ou une réponse.
    - Recursion Desired / Available : Indique si la récursion est demandée/disponible.
- **Questions/Answers** :
    - Contient les noms de domaine interrogés et leurs réponses respectives.

### Exemple avec la trace :

- Trame 3 : Requête `A` pour `www.google.com`.
    - **Transaction ID** : `0x1a07`.
    - **Question** : `www.google.com` (type `A`).
- Trame 14 : Réponse contenant l’enregistrement `A` avec l’adresse IP `142.250.178.132`.

Ces en-têtes montrent clairement l’association entre requêtes et réponses.

![screen1](https://github.com/NicoHoed/Analyse-de-trace-DNS/blob/main/img/Pasted%20image%2020241210220657.png)

---

## 5. **Protocole de transport utilisé**

Comme explique dans la synthese, les protocoles de transports utilises sont **UDP** et **TCP** (port 53) en fonction de la taille des informations a transmettre.

---

## 6. **Hiérarchie DNS et résolution itérative**

La trace met en évidence la hiérarchie DNS :

1. **Serveurs root** : Premier niveau, redirigent vers les serveurs TLD.
2. **Serveurs TLD (`.com`)** : Indiquent les serveurs autoritatifs pour `google.com`.
3. **Serveurs autoritatifs** : Détiennent les enregistrements finaux (A, AAAA, NS, etc.).

Cette résolution itérative est essentielle pour garantir l’évolutivité du DNS.

---

## 7. **Différence entre zone et domaine**

- Un **domaine** regroupe tous les noms sous une hiérarchie (ex. `google.com`).
- Une **zone** est une portion administrée du domaine, souvent déléguée à un serveur DNS.
    - Exemple : `mail.google.com` peut être une zone séparée, déléguée à un autre serveur.

---

## 8. **Illustration des rôles DNS**

Trois types de serveurs sont identifiables :

1. **Serveurs root** : Points initiaux pour les requêtes.
2. **Serveurs TLD** : Fournissent des références aux autoritatifs.
3. **Serveurs autoritatifs** : Gèrent les enregistrements finaux.

Chaque rôle est illustré par les interactions dans la trace.

---

## 9. **Types de Resource Records observés**

La trace contient plusieurs types d’enregistrements DNS :

1. **A** : Résolution IPv4 (`142.250.178.132`).
2. **AAAA** : Résolution IPv6.
3. **PTR** : Résolution inversée (nom pour une adresse IP).
4. **NS** : Indique les serveurs DNS responsables.

Chaque enregistrement remplit un rôle spécifique pour la résolution et la gestion DNS.
