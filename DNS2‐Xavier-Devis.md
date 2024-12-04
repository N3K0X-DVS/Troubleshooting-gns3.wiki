
***
Xavier Devis \
2TM1 26-11-24 
# Rapport troubleshooting de vm GNS3

  ---  

# Premières observations
Après avoir lancé la simulation, j'ai démarré le serveur DHCP avec la commande `dhcpd`. Ensuite, j'ai démarré les serveurs résolveur et SOA avec la commande `named` (sans les logs pour commencer).

J'ai effectué un ping vers `8.8.8.8` depuis le poste du directeur, et cela a fonctionné. Le ping vers `www.google.com` a également fonctionné.
En revanche, le ping vers `www.woodytoys.lab` ne fonctionne pas. `Erreur : Name or service not known.`

J'ai également essayé avec `mail.woodytoys.lab`, et la même erreur est apparue.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/deux_1.png)

 ---

# Outils utilisés
## Logs des serveurs
J'ai relancé les commandes ping, mais cette fois en activant les logs des serveurs résolveur/SOA en utilisant `named -g`.

`ping www.google.com`: 
  
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/deux_2.png)
>Des erreurs sont apparues : network unreachable resolving 'www.woodytoys.lab'...

### Wireshark
Utilisation de Wireshark pour obtenir plus d'informations sur ce qui se passe sur le réseau.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/deux_3.png)

Analyse des logs et de la capture Wireshark
1. Requêtes DNS échouées:
    * Les clients DNS font des requêtes vers le serveur SOA pour résoudre les noms de domaine `mail.woodytoys.lab` et `www.woodytoys.lab`.
    * Les réponses contiennent l’erreur "No such name", indiquant que la zone `woodytoys.lab` n’est pas correctement configurée.
2. ICMP "Port unreachable":
    * Des messages ICMP montrent que le serveur SOA est accessible. Mais il ne parvient pas à répondre sur le port 53, ce qui demontre un problème de service DNS ou de configuration.
3. Logs DNS : erreurs "network unreachable:
    * Les logs du serveur DNS indiquent des échecs à résoudre la zone `woodytoys.lab`, ainsi que des erreurs "network unreachable" pour les requêtes externes. Cela veut dire qu'il y a un problème de configuration dans le fichier `named.conf` ou dans le fichier de zone.

 --- 
# Identification du problème
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/whireshark%20dns2.png)
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/capture_wireshark_dns2.png)
> la zone woodytoys.lab est n'est pas atteignable

 --- 

# Collecte des symptôme
commande `named-checkconf` sur le  resolver
```bash
root@resolver:/etc/bind# named-checkconf
/etc/bind/named.conf:25: inherited 'forward first;' for rfc1918 zone '0.168.192.in-addr.arpa' - did you want 'forward only;'?
```
> "forward only" manquant pour les zones "woodytoys.lab" et "0.168.192.in-addr.arpa" 

commande `cat` sur le fichier ´named.conf´ du SOA
```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { 127.0.0.1; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
	allow-query {127.0.0.1; 192.168.0.0/24;};
};
```
> listen-on { 127.0.0.1 }, le SOA ne reponds pas au requete du resolver et oublie du subnet dans le allow-query { 127.0.0.1 } 

  ---  

# Description du probléme
le resolver a un problem de definition des zone liée au domaine woodytoys.lab  
le SOA n'est pas configuré pour répondre au requete du resolver et la definition du `allow-query` est mauvaise  

  ---  

# Proposition de solution
ajout du `forward only`pour les 2 zone woodytots.lab  
changement des ip autoriser pour le SOA  
correction du `allow-query`  
```bash
root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.582 ms
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=2 ttl=64 time=0.270 ms
^C
--- mail.woodytoys.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.270/0.426/0.582/0.156 ms
root@direction:/# dig -x 192.168.0.2

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> -x 192.168.0.2
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6993
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 67f7a73b669471e8010000006741d18849a40a41106107bb (good)
;; QUESTION SECTION:
;2.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
2.0.168.192.in-addr.arpa. 86400	IN	PTR	resolver.woodytoys.lab.

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Sat Nov 23 12:58:48 UTC 2024
;; MSG SIZE  rcvd: 117
```
