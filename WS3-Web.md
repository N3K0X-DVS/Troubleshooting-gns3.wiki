# HTTP1.1
trace HTTP 1.1:
![trace http 1.1](https://github.com/N3K0X-DVS/Troubleshooting-gns3/blob/main/img/webhttp1.png)

 ---
## Analyse des étapes de l'échange HTTP 1.1 (classique)
La trace montre une interaction réseau typique entre un client (192.168.0.36) et un serveur (192.168.0.101).
1. Établissement de la connexion TCP (Three-Way Handshake)
    * Paquet 1 : Le client (192.168.0.36) envoie un paquet SYN au serveur (192.168.0.101) pour initier une connexion sur le port 5001 (port de destination)

# HTTP 2