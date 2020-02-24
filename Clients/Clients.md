# Playbook Clients:


Le playbook <code>clients.yml</code> supporte actuellement:
- [Ubuntu-18.04](Ubuntu-18_04.md)
- [Centos-7](Centos-7.md)
- [Centos-8](Centos-8.md)
- [Fedora-31](Fedora-31.md)

Pour chaque système supporté, le playbook execute le role gns3-gui en l'adaptant selon les particuliarité du système, pour plus d'information référez vous au pages spécifique au système concerné.

## Option:

Avec le playbook <code>clients.yml</code> la possibilité d'installer le serveur GNS3 est disponible via la variable <code>srv_on_client:</code> pour l'utilisé il suffit de la définir en <code>True</code>.