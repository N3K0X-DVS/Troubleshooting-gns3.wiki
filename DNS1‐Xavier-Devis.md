Xavier Devis \
2TM1 26-11-24 
# Rapport troubleshooting de vm GNS3

## Premières observations
Après avoir lancé la simulation, j'ai démarré le serveur DHCP avec la commande `dhcpd`. Ensuite, j'ai démarré les serveurs résolveur et SOA avec la commande `named` (sans les logs pour commencer).

J'ai effectué un ping vers 8.8.8.8 depuis la direction, et cela a fonctionné. En revanche, pour `www.google.com`, le ping n'est pas passé (`erreur : Temporary failure in name resolution`).

 ![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/1.png)
 ---  
## Outils utilisés
### Logs des serveurs
J'ai relancé les commandes ping, mais cette fois en activant les logs des serveurs résolveur/SOA en utilisant named -g.

`ping www.google.com`: 
  
![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/2.png)
>Une erreur est apparue : `allow-query-cache did not match`.

### Wireshark
Utilisation de Wireshark pour obtenir plus d'informations sur ce qui se passe sur le réseau.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/390509418-b4780d22-9745-4457-89ee-60262a00b11b.png)
>Les requêtes sont refusées (`Refused`).

### lecture des fichiers de config
j'ai examiner le fichier de config du resolveur.

![capture wireshark](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/5.png)

 --- 

# Collecte des symptôme et interprétation
Le problème réseau provient d'une mauvaise configuration dans le fichier named.conf du résolveur.

Une plage d'IP mal configurée pourrait exclure les adresses des utilisateurs ou serveurs internes. Ces derniers ne pourraient alors plus effectuer de requêtes récursives, entraînant des interruptions de service.

Dans notre cas, le resolver refuse les requetes.  
 
 ---

# Identification du problème
Ping impossible: `ping: google.com: Temporary failure in name resolution`
le resolveur ne repond pas au requête.

comande `cat`sur le fichier `named.conf` du resolver
 
```bash
root@resolver:/etc/bind# cat named.conf
options {
    directory "/var/cache/bind";
    allow-recursion {
            192.168.1.0/24;     → range d’ip incorrecte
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

zone "woodytoys.lab" IN {
    type forward;
    forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};
```

> la range d'ip du allow-recursion n'est pas bonne

 --- 

# Description du probléme
l'erreur se trouve dans le fichier 'named.conf' du resolver, la range d'ip n'étant pas bonne il refuse les requête

 --- 

# Proposition de solution
corriger la range d'ip du resolver

```bash
root@direction:/# ping google.com
PING google.com (142.251.36.14) 56(84) bytes of data.
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=1 ttl=127 time=14.0 ms
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=2 ttl=127 time=12.8 ms
64 bytes from ams15s44-in-f14.1e100.net (142.251.36.14): icmp_seq=3 ttl=127 time=12.8 ms
^C
--- google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 12.799/13.197/13.985/0.556 ms
```