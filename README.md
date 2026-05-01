LAB 10 : Guide d'installation de Frida

Étape 1 — Installation du client Frida
1.1 Préparer Python et pip
C’est quoi Python ?
Langage de programmation utilisé par Frida.
C’est quoi pip ?
Outil pour installer des packages Python.
<img width="945" height="124" alt="image" src="https://github.com/user-attachments/assets/33346987-6c26-4764-9890-c2de02d211bd" />
 
1.2. Installer frida et frida-tools
Cette commande est utilisée pour installer Frida ainsi que ses outils en ligne de commande. On observe le téléchargement des packages et leur installation avec succès.
 
Puis commande 1
 
L’affichage d’un numéro de version confirme que l’installation s’est déroulée correctement et que l’outil est opérationnel.
Puis commande 2
 
Cette commande présente les différentes options disponibles pour interagir avec les processus, notamment sur un appareil Android.
Puis commande 3
 
Une commande Python est utilisée pour importer le module Frida et afficher sa version. Cela permet de vérifier que Frida fonctionne également dans l’environnement Python, confirmant ainsi que l’installation est complète et correctement configurée.
Étape 2 — Installation des outils Android (optionnel mais recommandé)
 
la commande adb version est exécutée afin de vérifier que les outils Android (Platform Tools) sont correctement installés.
 
la commande adb devices est utilisée pour vérifier que l’appareil Android (ou l’émulateur) est bien connecté à l’ordinateur.
Étape 3 — Récupérer et déployer frida-server (Android)
3.1. Identifier l’architecture CPU de l’appareil
Avant d’installer Frida Server, il faut vérifier l’architecture du processeur de l’appareil Android afin de télécharger la version compatible.
 
3.2. Télécharger frida-server compatible
 
3.3. Décompresser l’archive téléchargée
 
3.4. Copier frida-server vers l’appareil Android
Le binaire doit être transféré vers un répertoire accessible en écriture sur l’appareil, par exemple /data/local/tmp.
 
3.5. Rendre le fichier exécutable
 
3.6. Lancer frida-server
On lance frida-server par la commande
 
3.7. Vérifier que frida-server est bien actif
 
3.8. Configurer la redirection de ports ADB
 
Cette étape facilite la connexion entre les outils Frida sur le PC et le serveur exécuté sur l’appareil. 
Étape 4 — Test de connexion depuis le PC
Avec l’appareil connecté et frida-server lancé: 

 
la commande frida-ps -U est exécutée afin de lister les processus en cours d’exécution sur l’appareil Android connecté
 
la commande frida-ps -Uai est utilisée pour obtenir une liste plus détaillée des applications installées sur l’appareil.
Étape 5 — Injection minimale pour valider
Une fois frida-server démarré et la communication validée avec frida-ps -U, il est possible de réaliser un premier test d’injection afin de vérifier que Frida peut exécuter du code JavaScript dans le processus cible. 
5.1 Test simple avec l’API Java
Créer un fichier nommé hello.js contenant le code suivant :
 
Ce fichier JavaScript nommé hello.js est créé afin de tester l’injection avec Frida. Ce script contient la fonction Java.perform(...), qui permet d’exécuter du code dans le contexte Java de l’application Android. À l’intérieur, la commande console.log("[+] Frida Java.perform OK") est utilisée pour afficher un message dans la console Frida. Ce script constitue un test simple permettant de vérifier que Frida peut interagir avec la couche Java de l’application.
 
adb shell pidof ... est utilisée pour récupérer le PID (Process ID) de l’application cible.
 
Le résultat montre que Frida s’est correctement attaché au processus de l’application Android et que le script JavaScript a été chargé avec succès, ce qui confirme que l’injection fonctionne et que l’environnement est prêt pour l’analyse dynamique.
5.2 Test simple avec un hook natif
Un second test peut être réalisé sans utiliser l’API Java, en interceptant directement une fonction native. Créer un fichier nommé hello_native.js :
 
Pour injecter ce script dans une application déjà en cours d’exécution, utiliser : Liste les processus Android :
 
 

Dépannage
la commande utilisée pour arrêter frida-server (pkill)
 

 
une erreur indiquant que Frida ne peut pas se connecter à frida-server, ce qui signifie que le serveur n’est pas lancé ou inaccessible.
 montre le lancement manuel de frida-server avec les bonnes permissions (chmod 755) pour le rendre exécutable sur l’appareil.
 
le lancement de frida-server en arrière-plan avec nohup, permettant de maintenir le serveur actif pour que Frida puisse s’y connecter correctement
 
la commande frida-ps -U fonctionne correctement en affichant la liste des processus de l’appareil Android, ce qui confirme que la connexion est rétablie.
 
Frida s’attache avec succès au processus cible (PID 13606), indiquant que l’injection du script fonctionne correctement après correction du problème.
