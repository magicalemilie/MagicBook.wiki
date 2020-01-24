# JavaFx 8

JavaFX n'étant pas fournis dans l'OpenJDK, voici la commande pour l'installer :

```bash
sudo apt install openjfx libopenjfx-jni libopenjfx-java
```

Cependant, ces paquets ne fournissent plus JavaFX pour les OpenJDK en dessous de la version 11. De ce fait il faudra installer d'anciennes versions et demander au gestionnaire de paquet de ne pas les mettre à jour.

La commande devient alors la suivante : 

```bash
sudo apt install openjfx=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2 libopenjfx-java=8u161-b12-1ubuntu2
sudo apt-mark hold openjfx libopenjfx-jni libopenjfx-java
```

cf : https://stackoverflow.com/questions/56166267/how-do-i-get-java-fx-running-with-openjdk-8-on-ubuntu-18-04-2-lts

# Gestion du projet

- Trello : https://trello.com/b/KI4te1YC/magic-book
- La communication du groupe se fait sur un Discord privé