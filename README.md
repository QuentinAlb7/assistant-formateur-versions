# Assistant Formateur : versions

Ce dépôt ne contient que les installateurs de l'app, Windows et Android (ni code, ni données).

**Installer** : télécharge `AssistantFormateur-Setup-x.y.z.exe` ci-dessus (bouton « Download raw file »), puis lance-le.
Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires › Exécuter quand même**.

Ensuite, l'app se met à jour toute seule : un bouton **Mettre à jour** apparaît en bas à gauche quand une version sort.
`latest.json` indique la dernière version et l'empreinte SHA-256 de son installateur.

**Android** : sur le téléphone, ouvre `AssistantFormateur-x.y.z.apk` ci-dessus, télécharge-le (« Download raw file ») et ouvre-le ;
autorise l'installation depuis cette source si Android le demande. Une nouvelle version s'installe par-dessus l'ancienne.

**QCM** : le dossier `qcm/` contient la page web ouverte par les apprenants quand ils scannent le QR code d'une séance
(servie par GitHub Pages). Elle ne contient aucune donnée : les réponses passent par la base Firebase du formateur.
