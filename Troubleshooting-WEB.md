Nom : `Ciamala Kombe`
Prénom : `Mukendi Greg`
Classe : `2TL1`
Date : `03/01/2024`

# Situation 1
## Détection des symptômes
On va d'abord essayer de voir si le client peut communiquer avec le serveur web. On utilise un ping et un dig pour cela, le premier pour voir les possibles retours et le deuxième pour identifier si l'IP du serveur web est belle et bien correcte (192.168.0.4).
* ping www.formation.lab ou ping 192.168.0.4
* dig www.formation.lab

![Capture d'écran 2024-01-08 102346](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/c3668ebd-e459-4faf-9f36-470212bc312f)

![Capture d'écran 2024-01-08 102405](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/887dfd57-9dee-4480-a2b0-a4010560a7c8)

L'IP correspond bien et le client peut communiquer avec lui.

Essayons d'accéder au site interne. Il y a la commande _links http://www.formation.lab_ pour cela.

![Image1](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/432d7384-352a-4cce-9d88-debbab62624e)

On dirait que l'accès est refuser depuis le client, le problème a donc l'air de venir directement du serveur apache2, l'on peut d'ailleurs ressayez la commande tout en analysant avec **Wireshark** les échangent entre le SOA et le serveur WWW.

On se positionne entre le serveur Web et le switch et l'on allume la capture.

![Image2](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/4693edb0-9ef5-4441-a5e2-5bd75ad42a1f)

Les retours présent sont assez intéressant, le serveur apache reçoit bien les demandes du client (Flag ACK levé), mais ce dernier interrompt la connexion entre les deux (Flag RST); cela explique l'accès restreint pour le client.

Le problème provient du serveur apache dans ce cas-ci. Quelque chose a vérifier lorsque l'on configure un serveur apache est de respecter le port d'écoute, on peut voir par exemple sur l'image précédente que le serveur Web écoute sur le port 80. On peut vérifier le port sur le serveur Web avec la commande _netstate -nltpu_.

![Capture d'écran 2024-01-08 104238](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/466f8aa6-6b9e-42e8-9433-daee117a9c33)

On peut observer ici le port d'écoute du serveur web, et ce dernier ne correspond absolument pas à celui sur le quel il est sensé écouté les demandes. Le port ici est **8080**, différent du port **80** attendu.

## Détection du problème
Il y a donc un problème au niveau du port d'écoute. Ce dernier peut être modifier et analyser sur le fichier de configuration d'apache : 
1. cd /etc/apache2/
2. on utilise l'outil nano pour modifier le contenu d'un fichier, ici nano _apache2.conf_

![Image3](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/85949a6b-4153-4971-aafa-19236a3e2195)

La première ligne "Listen 8080" nous confirme bien que le port d'écoute est erroné. La commande Link en particulière fonctionne sans précision avec le port 80 (correspondant à l'http), cela pourra nous être utile dans le cadre de la résolution de ce problème.

## Résolution du problème
Nous devons changer le port d'écoute du serveur apache. Dans le fichier de configuration ouvert, remplacer "Listen 8080" part "Listen 80".

N'oubliez pas de sauvegarder avant de sortir du fichier. Nous pouvons maintenant éteindre le processus lancer, on utilise la commande _top_ pour le retrouver. Le processus recherché est l'apache2 (le premier de la liste). Ici, ce processus à l'id 934.

![Image4](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/75a0b836-83af-4813-8cc7-956509fa2c6b)

En utilisant la commande _kill <id>_, vous pouvez finir un processus actif. Pour relancer le service web, nous allons utilisé la commande _apache2ctl start_.

Si on ressaie de demander la page au serveur apache, nous recevons maintenant un retour.

![Image5](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/35921861-e0a2-4ba4-b7d9-8a37d4a1a900)

En utilisant Wireshark, on peut voir que les retours sont très différent.

![Capture d'écran 2024-01-08 105717](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/c13305ef-5cea-485a-8c94-ad1d49a14d20)

Nous avons ici un retour HTTP nous confirmant avec le code status 200 que la requête à bien été réussite.

![Capture d'écran 2024-01-08 105750](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/911e3e03-b37e-4e22-9842-9a1e35287ba3)

# Situation 2