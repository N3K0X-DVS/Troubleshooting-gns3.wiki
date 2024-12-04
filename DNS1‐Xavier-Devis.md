Xavier Devis \
2TM1 26-11-24 
# Rapport troubleshooting de vm GNS3

## Premières observations
Après avoir lancé la simulation, j'ai démarré le serveur DHCP avec la commande `dhcpd`. Ensuite, j'ai démarré les serveurs résolveur et SOA avec la commande `named` (sans les logs pour commencer).

J'ai effectué un ping vers 8.8.8.8 depuis la direction, et cela a fonctionné. En revanche, pour `www.google.com`, le ping n'est pas passé (`erreur : Temporary failure in name resolution`).

 ![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/1.png)
 ---  
## Outils utilisés
### Logs des serveurs
J'ai relancé les commandes ping, mais cette fois en activant les logs des serveurs résolveur/SOA en utilisant named -g.

`ping www.google.com`: 
  
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/2.png)
>Une erreur est apparue : `allow-query-cache did not match`.

### Wireshark
Utilisation de Wireshark pour obtenir plus d'informations sur ce qui se passe sur le réseau.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/390509418-b4780d22-9745-4457-89ee-60262a00b11b.png)
>Les requêtes sont refusées (`Refused`).

 --- 

# Collecte des symptôme et interprétation
Une erreur de configuration dans les fichier de configuration du resolveur est très probablement la cause du problème

Une plage d'IP mal configurée pourrait exclure les adresses des utilisateurs ou serveurs internes. Ces derniers ne pourraient alors plus effectuer de requêtes récursives, entraînant des interruptions de service.

Dans notre cas, le resolver refuse les requetes.  
 
 ---

# Identification du problème
### lecture des fichiers de config
j'ai examiner le fichier de config du resolveur.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/5.png)

> la range d'ip du allow-recursion n'est pas bonne. Ce qui résulte en une erreur.

 --- 

# Proposition de solution
corriger la range d'ip du resolver

## Vérification de la solution
apres modification, les ping vers `www.google.com` et `www.woodytoys.lab` fonctionnent convenablement

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/8.png)