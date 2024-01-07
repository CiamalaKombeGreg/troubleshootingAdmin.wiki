# Situation 1
## Problème principale
Nous essayons de ping une adresse sur internet, l'on s'aperçoit qu'il y a un problème au niveau de la résolution du nom de domaine.

![pingS1](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/084f1298-778c-4674-9c91-eb703d0fcaf5)

En exécutant la commande _ip a_, l'on peut voir que le client a belle est bien une adresse en DHCP. Ce dernier est belle est bien connecté au réseau interne.

![Capture d'écran 2024-01-07 211253](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/54287397-5e3d-41bf-b709-32033526ff72)

## Détection des symptômes
L'on peut donc en déduire que le problème ne vient pas du client mais bien avec une des machines serveurs. Vu que le client n'a pas accès à internet depuis son ordinateur, allons voir ce que cela donne sur le résolveur charger de donné l'accès au web.

**Résolveur**

![Capture d'écran 2024-01-07 211754](https://github.com/CiamalaKombeGreg/troubleshootingAdmin/assets/92528653/5aadb6b4-ba96-4d2f-b3e5-9367b353a35c)

Oh ? Le résolveur arrive à accéder au site en question. Nous pouvons donc en déduire que le problème provient de la communication entre le résolveur et le client, bien sûr, des intermédiaire peuvent aussi être la cause du problème.