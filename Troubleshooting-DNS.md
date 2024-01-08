# Situation 1
## Problème principale
Nous essayons de ping une adresse sur internet, l'on s'aperçoit qu'il y a un problème au niveau de la résolution du nom de domaine.

![pingS1](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/084f1298-778c-4674-9c91-eb703d0fcaf5)

En exécutant la commande _ip a_, l'on peut voir que le client a belle est bien une adresse en DHCP. Ce dernier est belle est bien connecté au réseau interne.

![Capture d'écran 2024-01-07 211253](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/54287397-5e3d-41bf-b709-32033526ff72)

## Détection des symptômes
L'on peut donc en déduire que le problème ne vient pas du client mais bien avec une des machines serveurs. Vu que le client n'a pas accès à internet depuis son ordinateur, allons voir ce que cela donne avec un ping sur le résolveur charger de donné l'accès au web.

**Résolveur**

![Capture d'écran 2024-01-07 211754](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/5aadb6b4-ba96-4d2f-b3e5-9367b353a35c)

Oh ? Le résolveur arrive à accéder au site en question. Nous pouvons donc en déduire que le problème provient de la communication entre le résolveur et le client, bien sûr, des intermédiaire peuvent aussi être la cause du problème.

Essayons de prendre une capture via à l'outil **Wireshark** des requêtes envoyé par le client, l'on se positionne entre le switch et le client et on va interroger le résolveur avec une adresse internet. On fait _dig @192.168.0.1 www.google.com_, regardons le résultat.

![Capture d'écran 2024-01-07 213213](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/b1c0dcc5-e274-4510-bedc-16486d6ad351)

Et au niveau du Wireshark ?

![Capture d'écran 2024-01-07 213254](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/d56e7bf6-03f4-4750-8de7-42572b59bdfe)

## Description du problème
Lorsque l'IP du résolveur est spécifié dans l'interrogation d'un nom de domaine, ce dernier arrive à le trouver. Le problème provient donc bien de la communication entre le résolveur et le client, la seul différence cette fois-ci et que nous savons que le problème provient d'un intermédiaire des deux machines.

Le switch ne fait que relayer les informations, le SOA n'est pas utilisé dans le cas d'un nom de domaine externe, le seul suspect ne peut être que le serveur DHCP, d'ailleurs chargé d'affilié des informations sur le résolveur au client.

Nous allons donc se rendre dans la configuration du serveur DHCP et se servir de l'outil nano pour pouvoir la modifier si nécessaire : 
1. cd /etc/dhcp
2. nano dhcpd.conf

Le DHCP est chargé de donnée les informations concernant le résolveur. Une ligne dans cette configuration est manquante, il n'y a aucun serveur chargé des noms des domaines qui a été signalé part le DHCP.

![Capture d'écran 2024-01-07 214251](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/f5553c5b-4b53-421c-8180-2224515b0959)

## Résolution du problème
Pour résoudre ce problème, nous aurons besoin de rajouté la ligne manquante à cette configuration, ici l'adresse IP du serveur de nom de domaines.
N'oubliez pas de sauvegarder le changement du fichier (_ctrl + s_).

![Capture d'écran 2024-01-07 214617](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/a45f78cf-2462-4ecf-9c00-010a831a1134)

Nous devons maintenant redémarrer le DHCP pour mettre à jour les informations, puis faire de même en redemandant une adresse IP depuis le client.
Faites la commande _top_ pour trouver le numéro du processus qu'il faudra donc éteindre en utilisant la commande _kill_.

![Capture d'écran 2024-01-07 214959](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/c2cf2495-1a5e-4305-acdd-d533970154aa)

Le processus recherché ici est **dhcpd** et le numéro de ce dernier est donc **484**, nous faisons donc un _kill 484_. Sortez du top avec la combinaison _ctrl + c_.

Refaites la commande _top_ et vérifier que le processus dhcpd n'est plus présent sur la liste.

Une fois les explications intérieur faites, relancer le processus **dhcpd** avec la commande _dhcpd -cf /etc/dhcp/dhcpd.conf_.

![Capture d'écran 2024-01-07 215355](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/69794213-3534-49d3-a375-20f0b61eb1e1)

Maintenant sur le client, on relâche l'adresse IP précédente avec la commande _dhclient -r_ puis l'on en redemande une nouvelle avec la commande _dhclient_.

![Capture d'écran 2024-01-07 215831](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/84ffb9c6-4024-4c35-8130-a115120e6848)

Si nous essayons de ping une nouvelle fois le nom de domaine (par exemple ici www.google.com), l'on peut voir que maintenant la liaison entre le résolveur et le client a été rétablie.

![Capture d'écran 2024-01-07 220139](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/e7650b9a-6c53-4946-900b-31770c6eb46d)

# Situation 2
## Detection des symptômes
Testons une approche différente, ici, le client n'arrive pas à accéder à l'intranet du réseau dans lequel il ce trouve. Le SOA est chargé de donnée cette accès au client, donc nous allons ici tester si ce dernier arrive à accéder au serveur WEB interne.

L'on se rend sur le serveur SOA et on va _ping_ l'adresse de domaine www.formation.lab (domaine interne du réseau).

![Capture d'écran 2024-01-07 222908](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/7f428873-96f1-426f-9ad8-cf3d26963788)

Le SOA arrive à trouver le serveur et le nom de domaine en question. Le problème ne vient donc pas d'une communication avec le serveur web internet.
On va maintenant essayer d'accéder au site depuis le client en utilisant deux commande particulière : 
* ping www.formation.lab va nous permettre de voir une communication direct sans préciser le serveur SOA
* dig @192.168.0.2 www.formation.lab qui va nous permettre de directement questionné le SOA

![Capture d'écran 2024-01-07 223443](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/3c6a74c7-6125-4052-b6d9-7504b0cae122)

![Capture d'écran 2024-01-07 223500](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/241e65e2-6596-47d7-b06b-1222bd1922f8)

Sur la première capture, le client n'a donc pas ne reçois pas de retour du serveur en question, mais la seconde nous démontre bien qu'il y a accès depuis le SOA en lui précisant. Il y a des retours pour le SOA mais aucuns pour le client.

Nous pouvons essayé d'aller observer la liaison avec le SOA depuis le résolveur, ce dernier arrive à donner l'accès à internet pour le client.
1. Nous allons sur le terminal du résolveur
2. cd /etc/bind
3. nano named.conf

En analysant le fichier, peut-être trouverons nous la solution ?

## Description du problème
En observant le fichier de configuration du résolveur, l'on s'aperçoit qu'il n'y a aucune configuration concernant la zone "formation.lab", tous cela explique que le client qui arrive pourtant à trouver le site depuis le SOA n'y arrive plus une fois que ce dernier dois passer par le résolveur qui était sensé le renvoyé vers le SOA.

![Capture d'écran 2024-01-07 225007](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/acd3efd8-f1e8-48f6-a424-5f5820a7feca)

## Résolution du problème
Pour résoudre ce problème, il nous faudra rajouter ces configurations manquante. En suivant la même structure que les autres zones déjà inclus, nous allons rajouter une zone "formation.lab".

![Capture d'écran 2024-01-07 225158](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/ceec6a60-cf7c-4ae6-ba97-2c5f559c5653)

Dans cette zone, nous allons y inclure les options nécessaires pour que le résolveur puisse renvoyé le client au SOA, notamment : 
* Type en mode forward pour gérer les requêtes reçus par les clients et les renvoyé au forwardes
* Les forwarders qui est l'IP de la machine chargé de gérer ces requêtes
* Mode forward only pour ne faire que recevoir des requêtes à envoyé au forwarders

N'oubliez pas de sauvegardé avec _ctrl + s_.

Nous allons maintenant redémarrés le service du résolveur, tout d'abord en fermant le processus actuel, tapez la commande _ps -A_ pour repérer l'id d'un processus avec écrit **named**, son processus est ici en l'occurrence le 514.

![Capture d'écran 2024-01-07 230329](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/2bc2f905-fd08-4013-b801-54da59ddedcc)

Nous pouvons donc le finir avec la commande _kill 514_. Par la suite, nous le relançons avec la commande _named -g_.

![Capture d'écran 2024-01-07 230538](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/6ab9b3e3-a9b7-4c3a-84ab-91083009ad50)

![Capture d'écran 2024-01-07 230649](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/f760d2cb-ce3f-4b3a-9c2b-4203f73412a7)

Quelque chose de similaire devrait vous être renvoyer après avoir fait la commande _named -g_.

Vous pouvez ping l'adresse "www.formation.lab" avec l'outil ping et observer son retour.

![Capture d'écran 2024-01-07 230804](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/42858d14-bee3-4620-84be-252f1cfa9db8)

# Situation 3
##Détection des symptômes
Nous allons d'abord tester les résolutions vers internet puis vers intranet. Depuis le client, on fait un _ping www.google.com_ puis _ping www.formation.lab_.

![Capture d'écran 2024-01-08 091713](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/53a43981-5ef4-4d28-bdd8-c3799ef2e815)

On peut voir ici que la résolution vers l'Internet fonctionne.

![Capture d'écran 2024-01-08 091651](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/57774514-d702-4082-ad94-a8ab3ec01466)

Néanmoins, la résolution du domaine interne ne fonctionne pas.

Nous pouvons donc essayer de ping le nom de domaine "www.formation.lab" et utiliser l'outil Wireshark pour identifier les trames d'envoie et de retours du résolveur, nous trouverons ici peut-être une explication sur ce qu'il ce passe.

On se positionne sur la liaison entre le switch et le client et on allume Wireshark en lançant une capture.

![Capture d'écran 2024-01-08 092317](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/028a2041-fb1c-485b-bdf2-44fb0b7f5fa6)

D'après les infos des trames de retours, le résolveur ne reçoit aucun retour de la part du serveur chargé de l'intranet de l'entreprise.
Si on regarde plus en profondeur dans la trame.

