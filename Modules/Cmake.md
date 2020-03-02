# Module CMake:


## Introduction:

Pour installer un serveur GNS3 complet sous centos, nous avons besoin de <code>dynamips</code> pour utiliser des images Cisco. Or Dynamips n'est pas disponible au sein des dépôt rpm, nous devons donc le compiler. Selon la documentation nous devons exécuter ces commande :

```
git clone git://github.com/GNS3/dynamips.git
cd dynamips
mkdir build
cd build
cmake ..
```
Nous devons donc utiliser CMake, or il n’existait aucun module ansible permettant son usage.

## Usage dans un role:

```
 - cmake:
     source_dir: 
     binary_dir: 
```
Remplacer <code>source_dir</code> par le répertoire contenant vos sources et <code>binary_dir</code> par votre répertoire bin dans lequel cmake sera exécuté.