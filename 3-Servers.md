# Serveur:

Le playbook <code>servers.yml</code> supporte actuellement:
- [Ubuntu-18.04](../Ubuntu-18_04.md)
- [Centos-7](../Centos-7.md)
- [Centos-8](../Centos-8)

Pour plus d'information, spécifique au système se référer au page cité plus haut.


## Option:

Docker : Si vous souhaitez pouvoir utiliser docker au sein de votre infrastructure GNS3 il vous suffit de définir la variable <code>docker:</code> en <code>True</code> ce qui aura pour effet de déclencher l'installation et le paramétrage de docker-ce sur votre serveur.

Kali Linux: Le playbook offre aussi la possibilité d'installer Kali linux via Docker pour un usage au sein de votre infrastructure GNS3. Pour ce faire définissez la variable <code>kali_img:</code> en <code>True</code>.
