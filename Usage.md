# Utilisation du playbook:

## Le fichier hosts:
Pour utiliser le playbook vous devez remplir le fichier <code> hosts </code> en indiquant le hostname de votre serveur, son ip, le port ssh et le nom de l'administrateur.

<code>
[server]
gns3dev.local.lan ansible_host=192.168.122.246 ansible_port=22 ansible_user=devel

[clients]
workstation.local.lan ansible_host=192.168.122.181 ansible_port=22 ansible_user=utilisateur ansible_python_interpreter=/usr/bin/python3

</code>

## Les variables:
Le playbook propose plusieurs option pour s'adapter au configuration voulut.

En premier lieu, l'addresse du serveur GNS3 pour l'API ce qui donne <code> gns3_url: http://localhost </code>

On a ensuite la variable <code>clients</code> qui si elle est défini en <code>"true"</code> active l'installation de GNS3 Gui sur la/les machines indiqué dans le groupe <code>clients</code> du fichier <code>hosts</code>.


## Les Docker:
Ce playbook permet aussi d'installer docker pour l'utiliser sous GNS3 pour ce faire il faut remplir la variable <code>docker</code> avec <code>"true"</code>

## La commande:

Dans le dossier sources une fois le playbook et le fichier hosts modifier selon vos paramètres. Dans un terminal taper <code> ansible-playbook -i hosts playbook.yml --extra-vars "ansible_sudo_pass=linux" -v </code>  bien-sûr modifier la variable <code>ansible_sudo_pass</code> avec le mot de passe sudo de vos machines.
