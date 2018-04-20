# Création d'une VM HomerAgent

_Cette VM à pour but d'accueillir un Agent Honeypot (ssh ou ftp)_

(Installation sur debian 8 netinstall)
* Prérequis :
    `apt install ansible openssh-server sudo`

* Création d'un utilisateur ansible :
    `adduser ansible`

* Ajout de l'utilisateur ansible au sudoers sans password :
    `sudo visudo` et ajouter à la fin : `ansible ALL=(ALL) NOPASSWD: ALL`

# Déploiement de HomerServer

* Prérequis : docker 

* Build du docker : `docker build . -t homer/server:0.1`

* Lancement du docker : `docker run -d -p 5000:5000 --name homerserver homer/server:0.1`

* Ajout de la clé ssh du HomerAgent :

    `docker exec -it homerserver /bin/sh`

     `ssh-copy-id ansible@ipagent`
