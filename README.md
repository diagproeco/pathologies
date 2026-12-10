# Pathologies audit

Appli de relevé des pathologies d'audit énergétique (Diag Pro Eco).
Adresse : https://diagproeco.github.io/pathologies/

Les visites et les photos sont gardées dans le téléphone. Une fois l'envoi direct activé sur le téléphone
(clé ou lien d'activation, collé une fois dans l'appli), elles partent toutes seules dans le Google Drive de Diagproeco,
dossier « Pathologies audit », par un script Google privé protégé par une clé. La clé n'est jamais stockée ici ;
l'adresse du script n'y figure que chiffrée avec la clé (AES-GCM), donc illisible sans elle.

Version 14 : un dossier par audit. « C'est terminé » range le dossier dans le téléphone, protégé (bouton « Rouvrir pour modifier »),
et on en commence un autre ; « Mes dossiers » (le nom du dossier, en haut) les liste, avec leur état dans le Drive et un bouton
« Supprimer du téléphone ». Chaque dossier garde son propre dossier dans le Drive, et l'envoi continue même quand un autre dossier est ouvert.
Dictée : une seule case par catégorie ; chaque photo s'y marque « [photo N] », N étant son numéro dans le relevé et dans le Drive.
La liste à cocher reste accessible en petit, en bas de l'accueil.

Version 15 : alertes rouges en haut tant que l'envoi au Drive n'est pas activé ou que la mémoire de l'appli n'est pas protégée par le téléphone ;
« Vérifier ce téléphone » (Mes dossiers) donne un rapport en lecture seule à copier pour Claude, et récupère les photos restées sans dossier ;
bouton « Nouvelle version prête » ; seule la page de l'appli devient sa copie hors réseau.

Version 16 : la clé de l'envoi au Drive est aussi gardée par le gestionnaire de mots de passe de Google (si la mémoire de l'appli est vidée, l'appli la reprend toute seule ou en un toucher) ;
sauvegarde zip dans Téléchargements (relevé, photos numérotées comme dans le Drive, dossier.json) toute seule toutes les 10 minutes sans réseau s'il y a du nouveau,
à « C'est terminé » si des photos ne sont pas au Drive, et avec le bouton « Sauvegarder dans le téléphone » ; « Reprendre une sauvegarde » dans Mes dossiers ;
alerte rouge quand le téléphone n'a presque plus de place.

Version 17 : trois onglets en haut de l'accueil, comme le tri de ses audits : Pathologies (comme avant), Travaux (une case par poste :
isolation des murs, plafonds et combles, plancher bas, fenêtres et portes, chauffage, eau chaude, ventilation, études et maîtrise d'œuvre, autres travaux ;
on y dicte les travaux, les métrés et les travaux induits) et Commentaires (une seule dictée). Dans le relevé et le Drive, sous « === TRAVAUX » et « === COMMENTAIRES », sans Conseil.
