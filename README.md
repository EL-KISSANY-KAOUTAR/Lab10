LAB 10 : Guide d'installation de Frida

Étape 1 — Installation du client Frida

1.1 Préparer Python et pip

<img width="945" height="124" alt="image" src="https://github.com/user-attachments/assets/33346987-6c26-4764-9890-c2de02d211bd" />

C’est quoi Python ?
Langage de programmation utilisé par Frida.
C’est quoi pip ?
Outil pour installer des packages Python.
 
1.2. Installer frida et frida-tools

<img width="945" height="253" alt="image" src="https://github.com/user-attachments/assets/800c39f2-24be-40c5-ad99-eb9a668d7e4a" />

Cette commande est utilisée pour installer Frida ainsi que ses outils en ligne de commande. On observe le téléchargement des packages et leur installation avec succès.
 
Puis commande 1

 <img width="945" height="97" alt="image" src="https://github.com/user-attachments/assets/55c81f99-6732-4d82-9cdf-90f6ec5bb418" />

L’affichage d’un numéro de version confirme que l’installation s’est déroulée correctement et que l’outil est opérationnel.
Puis commande 2

<img width="945" height="353" alt="image" src="https://github.com/user-attachments/assets/8c801c9a-cc7d-4d41-b626-60e2933ebf83" />

Cette commande présente les différentes options disponibles pour interagir avec les processus, notamment sur un appareil Android.
Puis commande 3
<img width="945" height="71" alt="image" src="https://github.com/user-attachments/assets/60be2494-e39a-494b-a9aa-0714f9e93066" />

Une commande Python est utilisée pour importer le module Frida et afficher sa version. Cela permet de vérifier que Frida fonctionne également dans l’environnement Python, confirmant ainsi que l’installation est complète et correctement configurée.

Étape 2 — Installation des outils Android 

 <img width="945" height="132" alt="image" src="https://github.com/user-attachments/assets/0cae1d36-7506-4f78-b544-dd22c473c683" />

la commande adb version est exécutée afin de vérifier que les outils Android (Platform Tools) sont correctement installés.

<img width="945" height="94" alt="image" src="https://github.com/user-attachments/assets/7686f97c-411c-42bb-84aa-a72ab491cc10" />
 
la commande adb devices est utilisée pour vérifier que l’appareil Android (ou l’émulateur) est bien connecté à l’ordinateur.

Étape 3 — Récupérer et déployer frida-server (Android)

3.1. Identifier l’architecture CPU de l’appareil

<img width="945" height="59" alt="image" src="https://github.com/user-attachments/assets/9d4ddd01-384c-4799-bb1d-ecb929bf531e" />

Avant d’installer Frida Server, il faut vérifier l’architecture du processeur de l’appareil Android afin de télécharger la version compatible.
 
3.2. Télécharger frida-server compatible

<img width="945" height="576" alt="image" src="https://github.com/user-attachments/assets/a94d644c-24fa-4851-9bab-47e649ffaa1d" />

3.3. Décompresser l’archive téléchargée

<img width="945" height="47" alt="image" src="https://github.com/user-attachments/assets/653251e9-bfde-495e-9e1b-ec8989a27edb" />

3.4. Copier frida-server vers l’appareil Android

<img width="945" height="83" alt="image" src="https://github.com/user-attachments/assets/0c40ea71-9f93-4254-8943-cd612e158592" />

Le binaire doit être transféré vers un répertoire accessible en écriture sur l’appareil, par exemple /data/local/tmp.
 
3.5. Rendre le fichier exécutable

<img width="945" height="65" alt="image" src="https://github.com/user-attachments/assets/541a386e-a294-4e76-8701-52eb0a00c35b" />

3.6. Lancer frida-server
On lance frida-server par la commande

<img width="945" height="63" alt="image" src="https://github.com/user-attachments/assets/ff4a6951-07a1-42f8-870d-fe0a2c7dbf36" />

3.7. Vérifier que frida-server est bien actif

<img width="945" height="386" alt="image" src="https://github.com/user-attachments/assets/f259d85a-e065-48f0-9832-65edde5cc3fb" />

3.8. Configurer la redirection de ports ADB

<img width="945" height="130" alt="image" src="https://github.com/user-attachments/assets/2c89d6e3-1415-4c86-921d-01149f839112" />

Cette étape facilite la connexion entre les outils Frida sur le PC et le serveur exécuté sur l’appareil.

Étape 4 — Test de connexion depuis le PC
Avec l’appareil connecté et frida-server lancé: 

<img width="945" height="481" alt="image" src="https://github.com/user-attachments/assets/de55f25c-a10d-48c2-97b9-12c50e868c8d" />

la commande frida-ps -U est exécutée afin de lister les processus en cours d’exécution sur l’appareil Android connecté

<img width="945" height="474" alt="image" src="https://github.com/user-attachments/assets/f909fbec-41ba-449e-a12a-139ca01c769e" />

la commande frida-ps -Uai est utilisée pour obtenir une liste plus détaillée des applications installées sur l’appareil.

Étape 5 — Injection minimale pour valider
Une fois frida-server démarré et la communication validée avec frida-ps -U, il est possible de réaliser un premier test d’injection afin de vérifier que Frida peut exécuter du code JavaScript dans le processus cible. 

5.1 Test simple avec l’API Java
Créer un fichier nommé hello.js contenant le code suivant :

<img width="945" height="349" alt="image" src="https://github.com/user-attachments/assets/83e5ef06-ebac-4da9-b3b6-1d2bdd29bbf4" />

Ce fichier JavaScript nommé hello.js est créé afin de tester l’injection avec Frida. Ce script contient la fonction Java.perform(...), qui permet d’exécuter du code dans le contexte Java de l’application Android. À l’intérieur, la commande console.log("[+] Frida Java.perform OK") est utilisée pour afficher un message dans la console Frida. Ce script constitue un test simple permettant de vérifier que Frida peut interagir avec la couche Java de l’application.

<img width="945" height="58" alt="image" src="https://github.com/user-attachments/assets/bbc300f6-b04a-4032-ad49-9f9947bda82d" />

adb shell pidof ... est utilisée pour récupérer le PID (Process ID) de l’application cible.

 <img width="945" height="292" alt="image" src="https://github.com/user-attachments/assets/52f39573-c8b9-4218-96ce-e325120aaa19" />

Le résultat montre que Frida s’est correctement attaché au processus de l’application Android et que le script JavaScript a été chargé avec succès, ce qui confirme que l’injection fonctionne et que l’environnement est prêt pour l’analyse dynamique.

5.2 Test simple avec un hook natif
Un second test peut être réalisé sans utiliser l’API Java, en interceptant directement une fonction native. Créer un fichier nommé hello_native.js :
 <img width="945" height="607" alt="image" src="https://github.com/user-attachments/assets/0ca04e19-969d-4dca-8ec4-3208bfc13544" />

Pour injecter ce script dans une application déjà en cours d’exécution, utiliser : Liste les processus Android :
<img width="945" height="370" alt="image" src="https://github.com/user-attachments/assets/ad8646f0-7b65-467b-8745-dc65e9e3da1b" />
<img width="945" height="303" alt="image" src="https://github.com/user-attachments/assets/3fc99bb4-cd07-49ad-a11a-5b34450fa663" />
Frida s’attache avec succès au processus cible et que le script natif est exécuté, avec l’affichage d’informations comme l’adresse de libc.so et de la fonction recv
 

Dépannage:

<img width="945" height="48" alt="image" src="https://github.com/user-attachments/assets/2f81ce82-1e78-45d0-bb6c-7fe864b971ef" />
la commande utilisée pour arrêter frida-server (pkill)
 
<img width="945" height="280" alt="image" src="https://github.com/user-attachments/assets/9864372b-0c9f-4ea8-9c7c-09709d34f113" /> 
une erreur indiquant que Frida ne peut pas se connecter à frida-server, ce qui signifie que le serveur n’est pas lancé ou inaccessible.

<img width="945" height="104" alt="image" src="https://github.com/user-attachments/assets/1860dc3c-d8c5-46c1-8a4c-d4190e0c1f78" />
montre le lancement manuel de frida-server avec les bonnes permissions (chmod 755) pour le rendre exécutable sur l’appareil.

<img width="945" height="63" alt="image" src="https://github.com/user-attachments/assets/b289b070-eb41-43e8-b2d1-f391999f8f21" />
le lancement de frida-server en arrière-plan avec nohup, permettant de maintenir le serveur actif pour que Frida puisse s’y connecter correctement

<img width="945" height="248" alt="image" src="https://github.com/user-attachments/assets/f5ef2269-8c95-4469-8bd2-54c21e08b3d6" />
la commande frida-ps -U fonctionne correctement en affichant la liste des processus de l’appareil Android, ce qui confirme que la connexion est rétablie.

<img width="945" height="309" alt="image" src="https://github.com/user-attachments/assets/f5684b97-bbf3-49c6-9cc8-4263bc3f38d0" />
Frida s’attache avec succès au processus cible (PID 13606), indiquant que l’injection du script fonctionne correctement après correction du problème.
