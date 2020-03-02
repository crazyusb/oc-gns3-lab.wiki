# Playbook Clients:


Le playbook <code>clients.yml</code> supporte actuellement:
- [Ubuntu-18.04](../Ubuntu-18_04)
- [Centos-7](../Centos-7)
- [Centos-8](../Centos-8)
- [Fedora-31](../Fedora-31)

Pour chaque système supporté, le playbook exécute le role gns3-gui en l'adaptant selon les particularité du système, pour plus d'information référez vous au pages spécifique au système concerné.

## Option:

Avec le playbook <code>clients.yml</code> la possibilité d'installer le serveur GNS3 est disponible via la variable <code>srv_on_client:</code> pour l'utilisé il suffit de la définir en <code>True</code>.