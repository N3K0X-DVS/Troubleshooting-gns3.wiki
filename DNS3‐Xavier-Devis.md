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
### analyse des fichiers de configuration
Après avoir analyser les fichiers de configuration, j'ai remarquer une erreur dans le fichier `named.conf` du SOA

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/deux_4.png)
>problème au niveau de listen-on et allow-query.

 --- 

# Identification du problème  
![capture console direction](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/wireshark%20dns3.png)
![capture console direction](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/capture_console_dns3.png)
> la zone woodytoys.lab est inatteignable  

  ---  

# Collecte des symptôme
commande `cat` sur le fichier `named.conf` du resolver
```bash
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.0.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

root@resolver:/etc/bind# 

```
> Définition des zones woodytoys.lab absente 

commande `cat`sur le fichier `named.conf` du SOA
```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
	allow-query {127.0.0.1; 192.168.0.0/24;};
};
zone "woodytoys.lab" IN {
    type master;
    file "/etc/bind/woodytoys.lab";
};

zone "0.168.192.in-addr.arpa" IN {
	type master;
	file "/etc/bind/woodytoys-reverse.lab";
};
```
> Subnet dans le allow-query pour 127.0.0.1 manquant


  ---  

# Desription du probléme
oublie des définition des zones woodytoys.lab  
option allow-query incomplete

 ---  

# Proposition de solution
ajout des 2 zones pour woodytoys.lab  
correction du allow-query du SOA  

```bash
root@direction:/# ping mail.woodytoys.lab
PING mail.woodytoys.lab (192.168.0.5) 56(84) bytes of data.
64 bytes from mail.woodytoys.lab (192.168.0.5): icmp_seq=1 ttl=64 time=0.906 ms
^C
--- mail.woodytoys.lab ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.906/0.906/0.906/0.000 ms
root@direction:/# dig -x 192.168.0.2

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> -x 192.168.0.2
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 38815
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 4557059c1b1df848010000006741d52b92961ff77ebbe4e0 (good)
;; QUESTION SECTION:
;2.0.168.192.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
2.0.168.192.in-addr.arpa. 86400	IN	PTR	resolver.woodytoys.lab.

;; Query time: 1 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Sat Nov 23 13:14:19 UTC 2024
;; MSG SIZE  rcvd: 117
```