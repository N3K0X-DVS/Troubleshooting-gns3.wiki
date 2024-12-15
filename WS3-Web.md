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
       - URI : `/`
       - Longueur : 487 octets
       - En-têtes HTTP
     - Ce paquet correspond donc au message de demande de ressource.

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
       - Contenu : (text/html)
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
trace HTTP2:
![trace http2](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/wiresharkhttp2.png)

<html><body>
<!--StartFragment--><html><head></head><body><h3>Analyse de la communication HTTP/2 et comparaison avec HTTP/1.1</h3>
<p>La trace Wireshark ci-dessus montre un échange HTTP/2 entre un client (10.9.0.2) et un serveur (139.162.123.134).</p>
<hr>
<h3>Étapes d'une communication HTTP/2</h3>
<h4>1. <strong>Établissement de la connexion HTTP/1.1 avec mise à niveau vers HTTP/2</strong></h4>
<ul>
<li>
<p><strong>Paquet 1</strong> : Le client effectue une requête HTTP GET vers <code>/robots.txt</code> en HTTP/1.1.</p>
<ul>
<li><strong>Détails importants</strong> :
<ul>
<li>Méthode : <code>GET</code></li>
<li>Version : <code>HTTP/1.1</code></li>
<li>URI : <code>/robots.txt</code></li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Paquet 2</strong> : Le serveur répond avec un code <code>101 Switching Protocols</code>.</p>
<ul>
<li>Cela indique que la connexion a été mise à niveau vers HTTP/2 conformément au protocole prévu dans les en-têtes <code>Upgrade</code>.</li>
</ul>
</li>
</ul>
<hr>
<h4>2. <strong>Échanges HTTP/2 : Multiplexage et échanges de flux</strong></h4>
<ul>
<li>
<p><strong>Paquet 3-4-5-9</strong> : Les deux parties échangent des frames <code>SETTINGS</code> pour établir les paramètres de communication HTTP/2. Cela inclut :</p>
<ul>
<li><code>Magic</code> : Une séquence spécifique utilisée pour valider la mise à niveau vers HTTP/2.</li>
<li>Les frames <code>SETTINGS</code> contiennent des paramètres comme la taille maximale des frames et les fenêtres.</li>
</ul>
</li>
<li>
<p><strong>Paquet 6</strong> : Le serveur répond à la requête GET initiale avec un header HTTP/2 contenant :</p>
<ul>
<li>Code de statut : <code>200 OK</code></li>
<li>Type de contenu : <code>text/plain</code> (indique que <code>/robots.txt</code> a été trouvé).</li>
<li>Données associées : transmises dans une frame séparée.</li>
</ul>
</li>
<li>
<p><strong>Paquet 8</strong> : Le client effectue une seconde requête GET vers <code>/humans.txt</code>.</p>
<ul>
<li><strong>Paquet 10</strong> : Le serveur répond avec un code de statut <code>404 Not Found</code>, indiquant que la ressource demandée n’existe pas.</li>
</ul>
</li>
</ul>
<hr>
<h3>Comparaison entre HTTP/1.1 (Trace précédente) et HTTP/2 (Trace actuelle)</h3>
<h4>1. <strong>Différences Théoriques</strong></h4>

Aspect | HTTP/1.1 | HTTP/2
-- | -- | --
Connexion | Basé sur une connexion TCP unique. | Toujours sur TCP, mais avec multiplexage.
Requêtes | Une requête par connexion ou utilisation de keep-alive. | Multiples requêtes simultanées via multiplexage.
En-têtes | En-têtes textuels transmis à chaque requête. | Compression des en-têtes avec HPACK.
Performance | Les requêtes sont traitées séquentiellement. | Meilleures performances grâce au pipelining et au multiplexage.


<hr>
<h4>2. <strong>Différences Pratiques Observées dans les Traces</strong></h4>

Aspect | HTTP/1.1 | HTTP/2
-- | -- | --
Mise en œuvre| Communication initiale en HTTP/1.1 directement. | Début en HTTP/1.1 avec mise à niveau (<code>101</code>).
Frames spécifiques | Non applicable (échanges standards TCP) | Frames <code>SETTINGS</code>, <code>WINDOW_UPDATE</code>, etc.
Multiplexage | Les requêtes sont séquentielles. | Deux requêtes (<code>/robots.txt</code> et <code>/humans.txt</code>) simultanées.
En-têtes et compression | Les en-têtes sont envoyés en clair. | Compression observée dans les frames <code>HEADERS</code>.

<hr>
<h3>Avantages de HTTP/2 par rapport à HTTP/1.1</h3>
<ol>
<li><strong>Multiplexage</strong> : HTTP/2 permet de gérer plusieurs requêtes et réponses simultanément via une seule connexion TCP.</li>
<li><strong>Compression des en-têtes</strong> : L'utilisation de HPACK réduit la quantité de données transférées.</li>
<li><strong>Latence réduite</strong> : Grâce à la gestion efficace des requêtes simultanées.</li>
<li><strong>Performances</strong> : Amélioration notable sur les pages web riches en contenu (e.g., images, CSS).</li>
</ol>
<h3>Conclusion</h3>
<p>HTTP/2 représente une amélioration majeure par rapport à HTTP/1.1 en termes de performances et d'efficacité. Ces avantages sont particulièrement visibles dans les traces fournies :</p>
<ul>
<li>HTTP/1.1 montre des échanges séquentiels, alors qu'HTTP/2 utilise le multiplexage pour exécuter plusieurs requêtes en parallèle.</li>
<li>L’optimisation via les frames spécifiques (SETTINGS, HEADERS) et la compression des en-têtes dans HTTP/2 est absente dans HTTP/1.1.</li>
</ul>
<p>Si vous souhaitez une analyse plus approfondie ou une explication sur les frames spécifiques, faites-le moi savoir !</p></body></html><!--EndFragment-->
</body>
</html>