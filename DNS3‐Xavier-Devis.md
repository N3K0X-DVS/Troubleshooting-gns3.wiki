Xavier Devis \
2TM1 27-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Premières observations
Après avoir lancé la simulation, j'ai démarré le serveur DHCP avec la commande dhcpd. Ensuite, j'ai démarré les serveurs résolveur et SOA avec la commande named (sans activer les logs pour commencer).

Comme dans le cas précédent,
j'ai effectué un ping vers `www.google.com`, et il a fonctionné.
En revanche, le ping vers `www.woodytoys.lab` ne fonctionne pas. `Erreur : Name or service not known.`
J'ai donc essayé avec `mail.woodytoys.lab`, et j'ai eu la même erreur.

![capture console direction](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_1.png)

 ---

# Outils utilisés
## Logs des serveurs
J'ai relancé les commandes ping, mais cette fois en activant les logs des serveurs résolveur/SOA en utilisant `named -g`.

`ping www.google.com`: 
  
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_2.png)
>Des erreurs sont apparues Erreur: network unreachable resolving...

### Wireshark
Utilisation de Wireshark pour obtenir plus d'informations sur ce qui se passe sur le réseau.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_3.png)

Analyse des logs et de la capture Wireshark
1. Requêtes DNS échouées:
    * Les clients DNS font des requêtes vers le serveur SOA pour résoudre les noms de domaine `mail.woodytoys.lab` et `www.woodytoys.lab`.
    * Les réponses contiennent l’erreur "No such name", indiquant que la zone `woodytoys.lab` n’est pas correctement configurée.
2. Absence de zones configurées:
    * Les logs confirment qu’aucune zone pour `woodytoys.lab` n’est définie dans le résolveur. Par conséquent, les requêtes pour ce domaine échouent a chaque fois, rendant les services `www` et `mail` inaccessibles.

### analyse des fichiers de configuration
Après avoir analyser les fichiers de configuration, j'ai remarquer que le fichier de config du résolveur étais presque "vide".

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_4.png)
>manque la partie zone de `woodytoys.lab`

 --- 

# Identification et description du problème  
Le problème réseau provient d'un manque de configuration dans le fichier named.conf du résolveur.

Les zones de woodytoys n'ont pas été configurées et les services www et mail ne sont donc pas accessibles. 

 ---  

# Proposition de solution
ajout des 2 zones pour woodytoys.lab  

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_5.png)

# Vérification
ping vers `www.woodytoys.lab` et `mail.woodytoys.lab` fonctionnent. 

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/trois_6.png)
