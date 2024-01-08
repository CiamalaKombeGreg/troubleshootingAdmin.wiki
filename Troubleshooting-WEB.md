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
## Détection des symptômes
Le client n'a ici plus accès à la page www.formation.lab en utilisant la commande _link_. De ce qu'il nous est dit, ce dernier arrive toutefois à accéder à la page en précisant le chemin vers le fichier.

Résultat après avoir fait la commande _links http://www.formation.lab_.

![Capture d'écran 2024-01-08 181747](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/7b99563b-3a3f-4463-a60d-762e0ae1111f)

Résultat après avoir fait la commande _links http://www.formation.lab/index.html_.

![Capture d'écran 2024-01-08 181716](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/affd6046-5e4c-4d94-923e-285db3083500)

Le client arrive a communiqué avec le serveur apache, mais ce dernier n'a pas l'air de renvoyer la page demandé si aucun chemin n'est mentionné. Si nous essayons de regarder la liaison entre le serveur web et le switch, utilisons Wireshark pour capturer ce qu'il ci passe. Nous essayons ici d'identifier les retours du premier screenshot (celui sans retour).

![Capture d'écran 2024-01-08 105717](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/26e1757d-3ebf-4176-ab6c-3f0fc95f8bd9)

On peut voir ici que le client (192.168.0.17) arrive à communiquer avec le serveur apache, les demandes du client sont bien pris en compte par le serveur web, mais en regardant de plus près, on se rend compte qu'il y a un problème avec le retour du serveur web.

![Capture d'écran 2024-01-08 182549](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/791ab59c-484a-4675-969a-5059e8e82e24)

La première trame nous montre que le client utilise un "GET" pour demandé des ressource au serveur, ce dernier le lui répond en utilisant le Flag **ACK** ce qui signifie qu'il a accepté la demande du client. La dernière trame nous montre que le problème provient de la ressource elle même, elle n'existe tout simplement pas pour le serveur apache.

## Description du problème
On le sait, le fichier est belle est bien accessible si le chemin vers ce dernier est précisé. On peut essayer d'analyser le fichier log d'error du serveur apache pour y trouver plus de détail, depuis la directory par défaut : 
1. cd /var/log/apache2
2. On utilise la commande cat pour afficher le contenu du fichier error.log (_cat error.log_)

![Capture d'écran 2024-01-08 183713](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/d1f89d8c-b8d8-48d3-b714-cee491271bb2)

On observe les dernières lignes, le serveur essaie de renvoyé un fichier qui n'a pas d'indication. Lorsque le client demande une ressource sans préciser le chemin, ce dernier demande en quelque sorte l'index du répertoire, le serveur est sensé avoir une liste de fichier qui doivent être renvoyé dans ce cas précis, mais on dirait que cette liste n'existe pas.

## Résolution du problème
Nous allons devoir rajouté cette liste, où plutôt le fichier à renvoyer. On se rend donc dans le fichier de configuration du serveur apache.
1. Vous pouvez utilisez _cd /_ pour revenir au point de départ (_cd .._ en cas problème)
2. cd /etc/apache2/
3. _nano apache2.conf_ pour rentrer dans le fichier

![Capture d'écran 2024-01-08 184646](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/196cdfbe-aa21-47a2-b196-20a5d625a757)

L'option `DirectoryIndex` permet de spécifier un fichier à aller cherché lorsque le serveur reçoit une demande d'index de la part d'une source externe.
Nous allons donc rajoutez la ligne DirectoryIndex index.html au fichier de configuration, pourquoi index.html; le répertoire par défaut est déjà actif sur la directory **/var/www/html** (qui était le chemin que nous avions observer dans le fichier d'erreur).

![Capture d'écran 2024-01-08 184738](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/1a479fc4-c6d3-4184-b797-7b2f70e3aca2)

N'oubliez pas de sauvegarder vos modifications avec la combinaison _ctrl + s_. Nous allons maintenant redémarrer notre service pour voir le résultat.
1. Utilisez _ps -A_ ou _top_ pour retrouver l'id du processus à stopper. Ici en l'occurrence, l'id 866.
2. la commande kill permet de finir un processus actif, faites la commande _kill <processus>_ (ici _kill 866_)
3. Relancer le service via à la commande _apache2ctl start_

![Capture d'écran 2024-01-08 185416](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/4eb6b043-472d-40b3-8b73-7bfbcc7599d9)

Nous pouvons maintenant ressayer de demander nos ressource depuis le client.

![Capture d'écran 2024-01-08 185513](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/6324a98d-8fa0-4266-8116-4c6696dd1dad)

Voici donc le retour de links **http://www.formation.lab**.