# Installer et exploiter le service Debian

Le paquet Debian installe AllWatch comme service systemd. Le service démarre au boot, lit sa configuration une seule fois et attend si aucune cible n'est déclarée. Ce chapitre donne les chemins, les fichiers et les commandes exactes du paquet.

## Ce que le paquet installe

```text
/usr/bin/allwatch                          le superviseur
/usr/bin/allwatch.sh                       lien de compatibilité
/usr/lib/systemd/system/allwatch.service   l'unité systemd
/etc/allwatch/allwatch.conf                la configuration
/usr/share/man/man1/allwatch.1.gz          page de manuel, anglais
/usr/share/man/fr/man1/allwatch.1.gz       page de manuel, français
/usr/share/man/de/man1/allwatch.1.gz       page de manuel, allemand
/usr/share/man/es/man1/allwatch.1.gz       page de manuel, espagnol
/usr/share/man/zh_CN/man1/allwatch.1.gz    page de manuel, chinois simplifié
/usr/share/doc/allwatch/README.Debian.gz   notes du paquet
/usr/share/doc/allwatch/examples/allwatch.conf.example
/usr/share/doc/allwatch/examples/allwatch.conf  configuration du dépôt de sources
/usr/share/doc/allwatch/examples/dummy-target.sh
```

Le paquet crée l'utilisateur et le groupe système `allwatch` (domicile `/var/lib/allwatch`, shell `/usr/sbin/nologin`). Le service tourne sous cette identité depuis `/var/lib/allwatch`.

## Installer

```bash
sudo apt install ./allwatch_0.2.0-1_all.deb
```

Le paquet installe le programme et l'unité. Quand systemd tourne, il active et démarre `allwatch.service`. La configuration livrée ne contient aucune cible active : le service démarre et attend.

Vérifiez l'état du paquet et la version du programme :

```bash
dpkg -s allwatch | grep -E '^(Status|Version):'
allwatch --version
```

`allwatch --version` affiche `allwatch 0.2.0` ; la version du paquet est `0.2.0-1`.

## Chemins et fichiers

- `/etc/allwatch/allwatch.conf` est un fichier de configuration (conffile) appartenant à root, non inscriptible par l'utilisateur du service. C'est la frontière de confiance : les commandes des cibles s'exécutent avec les privilèges de l'utilisateur du service.
- `/var/lib/allwatch` porte l'état et le journal, mode `0700`, propriétaire `allwatch:allwatch`, créé par systemd. Le journal plat est `/var/lib/allwatch/allwatch/allwatch.log`.
- `/run/allwatch` est le répertoire d'exécution, mode `0700`, créé à chaque démarrage du service et retiré à l'arrêt. Il porte `<id>.pid`, `<id>.fails` et `<id>.stop`.
- `/var/lib/allwatch` et `/run/allwatch` ne survivent pas à une purge ; `/run/allwatch` ne survit pas à un arrêt.

## Déclarer une cible

Éditez `/etc/allwatch/allwatch.conf` en root et ajoutez une ligne par cible :

```text
id port policy command...
```

Exemple réel avec le double de test installé par le paquet :

```bash
sudo apt install netcat-openbsd
sudo cp /usr/share/doc/allwatch/examples/allwatch.conf.example /etc/allwatch/allwatch.conf
sudo systemctl restart allwatch
```

L'exemple déclare :

```text
demo 9001 on-failure /usr/share/doc/allwatch/examples/dummy-target.sh 9001
```

Vérifiez le port :

```bash
bash -c ': > /dev/tcp/127.0.0.1/9001' && echo "le port 9001 répond"
```

L'utilisateur du service doit pouvoir exécuter la commande. Employez des chemins absolus : la commande est découpée aux espaces, sans guillemets, et n'est pas exécutée par un shell. Pour des arguments contenant des espaces ou de la syntaxe shell, écrivez un script d'enveloppe et appelez-le.

## Cible gelée : restart ou alert

`ON_FREEZE` décide du sort d'une cible encore vivante dont le port TCP ne répond plus après le délai de grâce. `ON_FREEZE=restart` (le défaut livré) envoie `SIGTERM`, attend environ cinq secondes, envoie `SIGKILL` si nécessaire, puis relance la cible selon sa politique. `ON_FREEZE=alert` n'envoie aucun signal : il journalise `ALERTE GEL` une fois, laisse la cible vivante et journalise `RETABLI` quand le port répond de nouveau. Un crash suit la politique de la cible dans les deux cas. Toute autre valeur est refusée au démarrage avec le code 1.

## Notifications

Avec `NOTIFY=ntfy` ou `NOTIFY=gotify` et `NOTIFY_URL` (l'adresse du sujet ntfy, ou du serveur Gotify), AllWatch prévient l'opérateur de chaque incident, un message par événement et par cible. `NOTIFY_TOKEN` est le jeton d'accès, quand le serveur en demande un. Remplacez les valeurs d'exemple par les vôtres :

```text
NOTIFY=ntfy
NOTIFY_URL=https://ntfy.example.org/allwatch
NOTIFY_TOKEN=tk_example
```

Les événements notifiés sont `CRASHE`, `NEUTRALISE SIGTERM`, `ALERTE GEL`, `RETABLI` et `ALERTE VERROU_CRITIQUE`. Le titre dit « cible sur machine : incident » dans la langue du système ; le corps est la ligne du journal.

`curl` envoie le message en arrière-plan, dix secondes au plus ; les paquets le recommandent. Un envoi qui échoue, ou l'absence de `curl`, écrit `NOTIFICATION ECHEC` au journal une seule fois par cause, et la surveillance continue. Les paquets posent `/etc/allwatch/allwatch.conf` en `0640`, propriétaire `root:allwatch` : le jeton n'est lu que par root et le service. Sans `NOTIFY`, rien n'est envoyé. Une autre valeur de `NOTIFY`, ou `NOTIFY` sans `NOTIFY_URL`, est refusée au démarrage avec le code `1`.

## Commandes du service

```bash
sudo systemctl status allwatch
sudo systemctl start allwatch
sudo systemctl stop allwatch
sudo systemctl restart allwatch
sudo systemctl enable allwatch
sudo systemctl disable allwatch
sudo journalctl -u allwatch -f
sudo tail -f /var/lib/allwatch/allwatch/allwatch.log
```

La configuration est lue une fois au démarrage ; une modification exige `sudo systemctl restart allwatch`. Il n'y a pas de rechargement à chaud.

## Contrôler la configuration sans lancer de cible

Lancez `--diagnose` avec l'environnement du service et sous l'utilisateur du service :

```bash
sudo -u allwatch env ALLWATCH_RUNTIME=/run/allwatch \
  XDG_STATE_HOME=/var/lib/allwatch \
  allwatch --diagnose /etc/allwatch/allwatch.conf
```

Il affiche la version, le chemin de la configuration, le chemin d'exécution, le chemin du journal, la conduite sur gel et, pour chaque cible, son identifiant, son port et sa politique. Il renvoie `0` quand la configuration est lisible, qu'un répertoire d'exécution existant appartient à l'utilisateur courant et qu'un répertoire de journal existant est inscriptible. Il renvoie `1` pour une configuration illisible, un `ON_FREEZE` invalide, un `POLL_SECONDS` non numérique, un répertoire d'exécution existant qui n'appartient pas à l'utilisateur courant, ou un répertoire de journal existant qui n'est pas inscriptible. Il ne lance aucune cible et ne sonde aucun port.

## Arrêter une cible sans arrêter le service

Créez le fichier d'arrêt sous l'utilisateur du service :

```bash
sudo -u allwatch touch /run/allwatch/demo.stop
```

AllWatch retire le fichier quand la cible se termine et ne la relance pas. Le fichier n'arrête pas à lui seul une cible en cours : envoyez `SIGTERM` à la cible ou laissez-la se terminer.

## Faire tourner le service sous un autre utilisateur

Le service tourne sous `allwatch`. Si les cibles ont besoin de root ou d'un autre compte, créez un fichier de dépassement (drop-in) :

```bash
sudo systemctl edit allwatch
```

Ajoutez :

```ini
[Service]
User=www-data
Group=www-data
```

L'unité garde le groupe supplémentaire `allwatch` : ce compte lit toujours la configuration.

Puis redémarrez :

```bash
sudo systemctl restart allwatch
```

Les commandes des cibles héritent de cette identité. Le fichier de configuration reste la propriété de root.

## Mettre à jour

```bash
sudo apt install ./allwatch_0.2.0-1_all.deb
```

`/etc/allwatch/allwatch.conf` est conservé ; si la version du paquet le modifie, dpkg demande quelle version garder. Le service est redémarré après la mise à jour s'il était actif. `/var/lib/allwatch` et son journal restent.

## Retirer et purger

```bash
sudo apt remove allwatch
sudo apt purge allwatch
```

`apt remove` arrête le service, retire le programme, l'unité, les pages de manuel et la documentation du paquet. Il conserve `/etc/allwatch/allwatch.conf`, `/var/lib/allwatch` et l'utilisateur et le groupe `allwatch`. Il ne désactive pas l'unité ; l'état d'activation de deb-systemd-helper reste jusqu'à la purge.

`apt purge` retire aussi le conffile, `/var/lib/allwatch`, `/etc/allwatch` quand il est vide, l'utilisateur et le groupe `allwatch` quand ils peuvent l'être, et l'état d'activation. Si un processus utilise encore le compte, `userdel` ou `groupdel` peut échouer ; vérifiez avec :

```bash
getent passwd allwatch
getent group allwatch
```

## Autres familles : Fedora, openSUSE Leap et Arch Linux

Le `.rpm` de Fedora et d'openSUSE Leap et le `.pkg.tar.zst` d'Arch Linux installent les mêmes fichiers aux mêmes chemins que le paquet Debian : `/usr/bin/allwatch`, `/usr/lib/systemd/system/allwatch.service`, `/etc/allwatch/allwatch.conf`, les pages de manuel et `/usr/share/doc/allwatch`. Installez le fichier de votre famille (Fedora, openSUSE Leap, Arch Linux, dans cet ordre) ; la même ligne met à jour une version installée :

```bash
sudo dnf install ./allwatch-0.2.0-1.fc44.noarch.rpm
sudo zypper install --allow-unsigned-rpm ./allwatch-0.2.0-1.leap160.noarch.rpm
sudo pacman -U ./allwatch-0.2.0-1-any.pkg.tar.zst
```

Différences avec le paquet Debian : le service est installé mais pas démarré, lancez donc `sudo systemctl enable --now allwatch` une fois vos cibles déclarées ; `/etc/allwatch/allwatch.conf` est conservé si vous l'avez modifié, sauvegardé en `allwatch.conf.rpmsave` (Fedora, openSUSE) ou `allwatch.conf.pacsave` (Arch) au retrait du paquet ; il n'y a pas de purge, donc le retrait garde l'utilisateur `allwatch` et `/var/lib/allwatch`, et le paquet affiche les deux commandes qui les effacent :

```bash
sudo userdel allwatch
sudo rm -rf /etc/allwatch /var/lib/allwatch
```

## Limites connues du paquet

- La validation en conteneur installe le paquet, contrôle `--version`, `--help` et `--diagnose`, puis le retire. Elle ne démarre pas systemd : le service est installé et documenté, mais non validé sous systemd dans le conteneur.
- `--diagnose` est statique : il ne sonde aucune cible.
- `/run/allwatch` ne survit pas à un arrêt du service. Après un plantage du superviseur, des cibles peuvent survivre sans fichier PID ; le superviseur redémarré peut en lancer des doublons. Un drop-in avec `RuntimeDirectoryPreserve=restart` conserve le répertoire à travers un redémarrage du service.
