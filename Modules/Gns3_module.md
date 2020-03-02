# GNS3 module:


## Introduction:
Depuis la version 2.2 de GNS3 server, une nouvelle API Rest est disponnible, ce qui nous permet d'intéragir avec le serveur via le protocole http. Utilisant plusieurs machines sous des systèmes différent j'ai souvent des soucis de compatibilité entre mon serveur gns3 dédié et mon clients dû a des versions différentes entre les deux. Le module a donc pour but d'intérroger le serveur gns3 via son API pour connaitre ça version.

## Fonctionnement:
<img src="../images/Module_GNS3.png">

Pour interroger le serveur GNS3, nous utilisons son API Rest en python via la librairie <code>requests</code>.

## Usage dans un playbook:

```
    - name: Get the server facts
      gns3_module:
        url: "{{ gns3_url }}"
        port: 3080
        page: "version"
      register: gns3_version

    - debug: var=gns3_version
```
Lorsque votre système utilise python2 par défault, centos 7.7 par exemple, utilisé:
```
    - set_fact:
        ansible_python_interpreter: /usr/bin/python3
```
Pour définir python3 pour l'éxécusion du module gns3

## Retour console:

<img src="../images/GNS3-server-facts.png">
