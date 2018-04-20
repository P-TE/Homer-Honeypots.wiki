# Création d'une VM HomerAgent

_Cette VM à pour but d'accueillir un Agent Honeypot (ssh ou ftp)_

(Installation sur debian 8 netinstall)
* Prérequis :
    `apt install ansible openssh-server sudo`

* Création d'un utilisateur ansible :
    `adduser ansible`

* Ajout de l'utilisateur ansible au sudoers sans password :
    `sudo visudo` et ajouter à la fin : `ansible ALL=(ALL) NOPASSWD: ALL`

