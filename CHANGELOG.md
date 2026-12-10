# Changelog

Une ligne par publication : quel canal, quand, et une description courte.
Sert à savoir, pour un numéro de version donné, s'il est passé par une
phase beta avant d'être promu stable — l'entier de version seul (voir
`version.txt`) ne le dit pas.

Format : `vN — canal — date — description`. Une version promue de beta
vers stable sans changement de code garde le même numéro : elle apparaît
deux fois (une ligne `beta` puis une ligne `stable` à la date de
promotion).

Aucune version antérieure à v68 n'a de canal — le mécanisme stable/beta
n'existe pas avant (une seule diffusion possible, implicitement
"stable"). Pas d'historique rétroactif pour ces versions-là.

## 105.3.17 — beta — 2026-12-10 — beta/ uniquement, COMPRESSÉ (gzip)

Boost réservé aux transitions spéciales + anniversaire prioritaire
(source 36ab383, md5 gzip b17ca1e4d82a2b49321128248a21a799). Stable/racine inchangés (105.3.15).
- Le boost de luminosité (x2, plafonné) de la 105.3.16 ne s'applique plus
  qu'aux transitions de Noël (11-18). L'animation d'anniversaire était
  déjà jouée à luminosité maximale.
- Anniversaire : déclenché une fois par heure dans les 5 premières minutes
  (avant : seulement si la boucle passait pile sur hh:00:00, même défaut
  que les transitions corrigé en 105.3.15).
- Anniversaire prioritaire : l'heure s'affiche ensuite sans transition ;
  en période de Noël, une transition de Noël jouée juste après masquait
  l'anniversaire.

## 105.3.16 — beta — 2026-12-10 — beta/ uniquement, COMPRESSÉ (gzip)

Transitions plus lumineuses (source 43fe0ca, md5 gzip 83ce8e020ca54d2c1889f1d9bc4f3420).
Stable/racine inchangés (105.3.15).
- Pendant une transition, la luminosité est doublée (plafonnée au
  maximum), puis redescend progressivement (~0,3 s) à la luminosité
  normale. S'applique aux transitions des 5 minutes et à l'aperçu du
  portail, pas au Fondu (qui module déjà la luminosité).
- Pas de limite de consommation (choix utilisateur) : surveiller les
  redémarrages (led_ma_peak, reboot_events) sur le tableau de bord.

## 105.3.15 — STABLE — 2026-12-10 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur, binaire
identique à la beta (md5 26c871feb35c4c79a90690f27ad3f913, source aab3272).
Comprend la 105.3.14 (2 réseaux WiFi mémorisés, EEPROM 280 -> 377, ajout
pur) et le correctif des transitions perdues. Double WiFi validé par
l'utilisateur sur les horloges beta ; f59d5a en ligne en 105.3.15.
Canal stable : vérification OTA + check-in toutes les 3 h (le cycle de
15 min reste réservé au canal beta), vérifié dans le source avant promotion.

## 105.3.15 — beta — 2026-12-10 — beta/ uniquement, COMPRESSÉ (gzip)

Transitions parfois perdues (source aab3272, md5 gzip 26c871feb35c4c79a90690f27ad3f913).
Stable/racine inchangés (105.3.13). Contient aussi la 105.3.14 (2 WiFi).
- La boucle ne lançait la transition que si elle passait pile sur la
  seconde :00 d'une minute multiple de 5 ; un tour de boucle de plus d'une
  seconde (synchro NTP, check-in, mise à jour) la sautait parfois et la
  nouvelle heure s'affichait sans transition (défaut ancien, vu sur
  f59d5a : rien à 6 h 20, neige à 6 h 25). Déclenchement maintenant sur le
  changement de créneau de 5 minutes.
- Effet de bord voulu : en sortie de mode nuit, la première heure
  affichée arrive avec une transition.

## 105.3.14 — beta — 2026-12-10 — beta/ uniquement, COMPRESSÉ (gzip)

2 réseaux WiFi mémorisés (source 747f15b, md5 gzip cd72e47066123a40cf6d683455cca45c).
Stable/racine inchangés (105.3.13). Publiée en beta SANS test USB
préalable, à la demande de l'utilisateur (horloges beta accessibles).
- Au démarrage : avec 2 réseaux mémorisés, scan puis connexion au réseau
  mémorisé visible le plus fort (aucun visible -> le dernier qui a marché
  d'abord, puis l'autre). Avec un seul réseau : comportement inchangé
  (pas de scan).
- Portail : un réseau saisi va dans l'emplacement du même nom, sinon dans
  un emplacement vide, sinon remplace celui qui N'A PAS servi à la
  dernière connexion réussie. Pas d'interface de gestion.
- EEPROM 280 -> 377 octets, ajout pur : 280-311 SSID 2, 312-375 mot de
  passe 2, 376 dernier emplacement utilisé. Horloges existantes : leur
  réseau reste dans l'emplacement 1.
- Retour à une version antérieure : l'emplacement 1 est conservé, le
  2e réseau est perdu (le firmware plus ancien ne réécrit que 280 octets).

## 105.3.13 — STABLE — 2026-12-10 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur, binaire
identique à la beta (md5 6aafd4cdf7a02111f82220ba06e808f2, source bae557f).
Validée sur les 2 horloges beta (e0ffa réglée sur « aucune » -- le cas du
bug -- et f59d5a) : en ligne, tas libre ~20 Ko, aucun plantage.
- Correctif : la période de Noël s'applique aussi aux horloges réglées
  sur « aucune animation ».
Canal stable : vérification OTA + check-in toutes les 3 h (le cycle de
15 min reste réservé au canal beta), vérifié dans le source avant promotion.

## 105.3.13 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Correctif de la période de Noël (source bae557f, md5 gzip 6aafd4cdf7a02111f82220ba06e808f2).
Stable/racine inchangés (105.3.12).
- Les horloges réglées sur « aucune animation » ne jouaient pas les
  transitions de Noël : la boucle principale testait encore le réglage
  (configAnimMode) au lieu du mode du jour (transitionModeNow()).
  Constaté sur e0ffa (stable, 105.3.12, mode 0).

## 105.3.12 — STABLE — 2026-12-08 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur, binaire
identique à la beta (md5 5ce99f87bbf7f4f22d56fd5f3b27bd54, source 5989e0d).
Vérifiée sur l'horloge beta f59d5a (OTA 105.3.12 propre, tas libre ~20 Ko),
après une courte période seulement : version qui ne touche qu'aux
transitions (aucun changement EEPROM, check-in ou OTA).
- 8 transitions de Noël (11 neige, 12 sapin, 13 boule, 14 guirlande,
  15 bonhomme de neige, 16 flocon géant, 17 feu de cheminée, 18 Père Noël).
- Période de Noël automatique : du 1er décembre au 5 janvier, une
  transition de Noël différente chaque jour, puis retour au mode choisi.
Canal stable : vérification OTA + check-in toutes les 3 h (le cycle de
15 min reste réservé au canal beta), vérifié dans le source avant promotion.

## 105.3.12 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Période de Noël automatique (source 5989e0d, md5 gzip 5ce99f87bbf7f4f22d56fd5f3b27bd54).
Stable/racine inchangés (105.3.6).
- Du 1er décembre au 5 janvier inclus, chaque horloge joue une transition
  de Noël différente chaque jour (cycle des 8 effets 11-18 ; le 24 = feu
  de cheminée, le 25 = Père Noël), quel que soit le réglage, y compris
  « aucune ». Ensuite, retour automatique au mode choisi.
- Rien n'est écrit en EEPROM ; nécessite une heure NTP valide.
- Mention de la période de Noël sous le choix de transition du portail
  (FR/EN/IT).

## 105.3.11 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Sucre d'orge supprimé, feu de cheminée remis à sa place (source d7962b8,
md5 gzip 24d655553d90bf1ca557dcb379b4186a). Stable/racine inchangés (105.3.6).
- Modes de Noël : 11 neige, 12 sapin, 13 boule, 14 guirlande,
  15 bonhomme de neige, 16 flocon géant, 17 feu de cheminée,
  18 Père Noël. Toujours hors tirage aléatoire.

## 105.3.10 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Tête du Père Noël à l'essai (source 0f767b0, md5 gzip 9e76aaef2b7c6b0d77f60e669625c840).
Stable/racine inchangés (105.3.6).
- Gardés : 15 bonhomme de neige, 16 flocon géant, 17 sucre d'orge.
- Feu de cheminée supprimé ; la valeur 18 devient la tête du Père Noël
  (se dessine, clin d'oeil, « ho ho ho », descend par la cheminée en
  laissant l'heure au-dessus de lui).
- Modes de Noël : 11-18. Toujours hors tirage aléatoire.

## 105.3.9 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

4 transitions de Noël de plus à l'essai (source f6ea593, md5 gzip 881cf952d5144da5bd0afad8ea4618e8).
Stable/racine inchangés (105.3.6).
- 15 bonhomme de neige (se construit puis fond), 16 flocon géant (pousse
  puis éclate), 17 sucre d'orge (bande de rayures diagonales qui balaie
  la grille), 18 feu de cheminée (flammes, puis l'heure en braises).
- 11-14 (neige, sapin, boule, guirlande) gardées. Toujours hors tirage
  aléatoire. Aucun changement EEPROM (plage du mode 0-18).

## 105.3.8 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Retours sur les transitions de Noël (source 4958f0b, md5 gzip d1f8ea73fdd694f08c4d553646aac187).
Stable/racine inchangés (105.3.6).
- Neige : flocons 2x plus lents.
- Sapin : affiché 1 s de plus.
- Traîneau et paquet cadeau supprimés.
- Nouvelle « boule de Noël » (mode 13, ancienne valeur du traîneau) ;
  la valeur 15 redevient invalide (-> « aucune » au chargement).
- Modes de Noël : 11 neige, 12 sapin, 13 boule, 14 guirlande.

## 105.3.7 — beta — 2026-12-08 — beta/ uniquement, COMPRESSÉ (gzip)

Transitions de Noël à l'essai (source 00d8be2, md5 gzip
e3bf773bc8d5b07feb86b2ed9e200cad). Stable/racine inchangés (105.3.6).
- 5 nouveaux modes de transition, choisissables dans le portail et
  depuis le tableau de bord : 11 neige, 12 sapin, 13 traîneau,
  14 guirlande, 15 paquet cadeau. Couleurs festives pendant l'effet,
  heure finale dans la couleur réglée.
- Hors du tirage « Aléatoire » tant que le choix des effets à garder
  n'est pas fait.
- Aucun changement EEPROM (même octet 144, plage 0-15 au lieu de 0-10).

## 105.3.6 — STABLE — 2026-12-08 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur, binaire
identique à la beta (md5 3f486d2520cefa504838d232f932d6c3, source 65ed4ea).
Validé sur l'horloge beta f59d5a : 54 h et ~200 check-ins à 15 min sans
aucun redémarrage, pile libre minimale ~1,2 Ko (544 octets en 105.3.5).
Flotte stable en 105.3.5 : aucun plantage en 48 h.
Canal stable : vérification OTA + check-in toutes les 3 h (le cycle de
15 min reste réservé au canal beta).

## 105.3.6 — beta — 2026-12-06 — beta/ uniquement, COMPRESSÉ (gzip)

Marge de pile (source 65ed4ea). Stable/racine inchangés (105.3.5).
- 105.3.5 ne laissait que ~544 octets de pile libre : la mémoire utilisée
  pendant le check-in passe de 960 à 256 octets, celle de la lecture des
  marées de 912 à 512.
- Les animations (transitions, aperçu du portail, affichage marée) gardent
  leurs images en mémoire dynamique le temps de l'animation, plus sur la
  pile. Si la mémoire manque : affichage direct, sans animation.
Téléchargement OTA inchangé. Pas de changement EEPROM. Cycle beta ~15 min.

## 105.3.5 — STABLE — 2026-12-06 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur, binaire
identique à la beta (md5 832b78915e01a78ab5826d61efcdca4d, source b7d9b2a).
Validé sur l'horloge beta f59d5a : 9 h 20 et ~37 check-ins à 15 min sans
aucun redémarrage (contre un plantage tous les 2-3 check-ins en 105.3.4).
Regroupe depuis 105.3.0 :
- fin des plantages (watchdog) au check-in périodique (pile de la boucle
  principale 1072 -> 80 octets) ;
- la liste des ports de marée est lue par le navigateur, plus par
  l'horloge (fin des reboots en boucle des horloges à capteur) ;
- WiFi : nouvel essai toutes les 3 min depuis le portail de secours, cause
  de l'échec affichée, correctif du double reset après un « enregistrer » ;
- diagnostic du check-in (phases, durées, signal WiFi, pile libre).
Canal stable : vérification de mise à jour + check-in toutes les 3 h (+0-20
min aléatoires), inchangé. Le cycle de ~15 min ne s'applique qu'au canal beta.

## 105.3.5 — beta — 2026-12-05 — beta/ uniquement, COMPRESSÉ (gzip)

Plantages (watchdog) du check-in périodique (source b7d9b2a). Stable/racine inchangés (105.3.0).
- Tous les plantages beta de la journée tombaient pendant la poignée de main
  TLS du check-in lancé depuis la boucle principale (jamais celui du
  démarrage). Cause probable : pile de 4 Ko trop pleine (les tableaux des
  transitions restaient réservés pendant le check-in). Pile de la boucle
  principale : 1072 -> 80 octets.
- Le check-in remonte la pile libre minimale depuis le démarrage (cont_free).
Même rythme beta (cycle ~15 min). Pas de changement EEPROM ni du mécanisme OTA.

## 105.3.4 — beta — 2026-12-05 — beta/ uniquement, COMPRESSÉ (gzip)

Diagnostic du check-in corrigé (source 90825fe). Stable/racine inchangés (105.3.0).
- Les durées TLS / attente de réponse et la phase exacte du check-in (en cas
  de plantage) n'étaient jamais mesurées depuis 105.3.1 : la bibliothèque
  HTTP travaillait sur une copie du client. Corrigé.
- Portail : le message affiché quand la liste des ports ne se charge pas
  explique qu'il faut ouvrir la page depuis le WiFi habituel (avec Internet).
Même rythme beta (cycle ~15 min) que 105.3.3. Pas de changement EEPROM ni du mécanisme OTA.

## 105.3.3 — beta — 2026-12-05 — beta/ uniquement, COMPRESSÉ (gzip)

Test de stabilité du check-in (source ab864bd). Stable/racine inchangés (105.3.0).
- Horloges en beta : vérification de mise à jour + check-in toutes les
  ~15 min (au lieu de 3 h), pour reproduire vite les plantages du check-in
  périodique. Les horloges stables restent à 3 h.
Même code que 105.3.2 sinon. Pas de changement EEPROM ni du mécanisme OTA.

## 105.3.2 — beta — 2026-12-05 — beta/ uniquement, COMPRESSÉ (gzip)

Correctif reboots en boucle des horloges AVEC capteur marées (source f44878b).
Stable/racine inchangés (105.3.0).
- L'horloge ne télécharge plus la liste des ports : liste (6,3 Ko) + session
  HTTPS faisaient tomber la mémoire libre à ~5 Ko -> plantages répétés
  pendant "liste des ports". Le portail la lit maintenant directement sur
  le serveur Vercel (il faut que le téléphone/PC ait Internet).
- 7,5 Ko de mémoire rendus, une connexion HTTPS de moins au démarrage.
Pas de changement EEPROM ni du mécanisme OTA. Non testé sur USB.

## 105.3.1 — beta — 2026-12-05 — beta/ uniquement, COMPRESSÉ (gzip)

Diagnostic WiFi et check-in (source df40b77). Stable/racine inchangés (105.3.0).
- Correctif : après un échec WiFi au démarrage, "Enregistrer" dans le
  portail redémarrait l'horloge en la faisant passer pour un double reset ->
  portail direct, sans essayer les nouveaux identifiants.
- Portail ouvert après un échec WiFi : nouvel essai automatique toutes les
  3 min, redémarrage dès que le réseau revient (avant : bloquée à vie).
- Cause de l'échec (réseau introuvable / mot de passe refusé / refus /
  délai) et signal vu au scan : affichés dans le portail, remontés au
  dashboard.
- Check-in : signal WiFi, durées DNS/TLS/réponse, et phase exacte du
  check-in en cas de plantage.
Pas de changement EEPROM ni du mécanisme OTA. Non testé sur USB.

## 105.3.0 — STABLE — 2026-11-28 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur demande explicite de l'utilisateur. Même code
que 105.2.3, renuméroté x.y.0 (convention stable). Validé sur l'horloge
beta 3ae122 pendant une nuit : plus de boucle de redémarrages (plusieurs
heures de marche d'affilée au lieu d'un reboot toutes les ~50 s), OTA
réussi même en pleine boucle. Regroupe depuis 105.2.0 :
- diagnostic de redémarrage remonté au dashboard (tâche en cours, durée de
  marche, conso LED estimée, mémoire, exception, coupures d'alimentation) ;
- correctif des redémarrages en boucle de toute la flotte (liste des ports
  de marée trop grosse pour sa réservation, relancée toutes les 30 s) : liste
  chargée seulement avec le capteur ADXL, relances espacées.
Reste connu : watchdog logiciel occasionnel pendant le check-in périodique
(dans BearSSL), à suivre grâce au diagnostic.

## 105.2.3 — beta — 2026-11-27 — beta/ uniquement, COMPRESSÉ (gzip)

CORRECTIF des redémarrages en boucle de toute la flotte, identifiés grâce
au diagnostic 105.2.1 (plantages watchdog pendant la tâche « liste des
ports », 43/75 s après le boot) : la liste api-maree.fr (139 ports, 6352
octets) dépassait la réservation de 6200 octets, la lecture échouait et
était relancée toutes les 30 s. Liste chargée seulement si le capteur
ADXL est présent (réservation libérée sinon), réserve portée à 7500 avec
refus net au-delà, relances espacées de 30 s à 30 min.

## 105.2.2 — beta — 2026-11-27 — beta/ uniquement, COMPRESSÉ (gzip)

Même fonction que 105.2.1 (remplacée le jour même), mémoire vérifiée :
tampon du diagnostic hors de la pile pendant le HTTPS du check-in (1456 ->
912 octets, mesuré -fstack-usage), garde-fou de longueur et repli si le
realloc du tas échoue (JSON toujours refermé).

## 105.2.1 — beta — 2026-11-27 — beta/ uniquement, COMPRESSÉ (gzip)

Diagnostic de redémarrage pour comprendre les reboots fréquents (toute la
flotte remontait "Software Watchdog" sans autre indice). Au check-in :
tâche en cours juste avant le reboot, durée de fonctionnement, conso LED
estimée (au moment du plantage + pic), mémoire libre mini / plus gros
bloc, infos d'exception (exccause/epc1/excvaddr), et détection des vraies
coupures d'alimentation (mémoire RTC perdue). Stocké en mémoire RTC, aucun
changement EEPROM ni du mécanisme OTA. Historique côté dashboard
(table reboot_events, migration_013).

## 105.2.0 — STABLE — 2026-11-08 — racine + stable/ + beta/, COMPRESSÉ (gzip)

Promotion beta -> stable sur go explicite de l'utilisateur. Même code que
105.1.8, renuméroté x.y.0 (convention stable), publié en image gzip -9
(390 Ko). Validé par un vrai OTA sur les 3 horloges beta, toutes restées en
ancien code 105.1.0, sur deux réseaux WiFi différents : 105.1.8 installée et
fonctionnelle sur les trois. Regroupe depuis 105.1.0 :
- téléchargement OTA réécrit (cause racine des abandons : enregistrements
  TLS de 16 Ko envoyés par GitHub contre un tampon de 2 Ko) : petites
  requêtes Range de 1536 octets sur une connexion keep-alive, ETag vérifié,
  pile BearSSL réservée une seule fois, jauge OTA en luminosité réduite ;
- 3 comportements de nuit réglables depuis le portail (extinction auto /
  jamais éteinte, luminosité mini 15 % / mode nuit ignoré), octet EEPROM 279.

## 105.1.8 — beta — 2026-11-08 — beta/ uniquement, COMPRESSÉ (gzip)

Même code que 105.1.7. `beta/firmware.bin` contient cette fois une image
gzip -9 (390 Ko au lieu de 567 Ko) : l'Updater et le bootloader eboot du core
ESP8266 3.x reconnaissent le format et décompressent au démarrage, y compris
avec l'ancien code de téléchargement. Test : une horloge remise en 105.1.0
(ancien téléchargeur, comme toute la flotte stable) arrive-t-elle à récupérer
le nouveau firmware ?

## 105.1.7 — beta — 2026-11-08 — beta/ uniquement

Même code que 105.1.6, numéro seul : cible du test OTA.

## 105.1.6 — (non publiée) — 2026-11-08 — flash USB uniquement

Cause racine des blocages OTA trouvée au moniteur série : erreur BearSSL 6
(BR_ERR_TOO_LARGE). raw.githubusercontent.com n'accepte pas l'extension TLS
MFLN et envoie des enregistrements de 16 Ko, alors que le tampon de réception
de l'horloge fait 2 Ko. Le téléchargement se fait désormais par petites
requêtes Range de 1536 octets sur une seule connexion keep-alive (enregistrements
mesurés <= 1560 octets), repli automatique à 768/384/256 octets, ETag vérifié
à chaque morceau. Jauge OTA en luminosité réduite.

## 105.1.5 — beta — 2026-11-08 — beta/ uniquement

Même code que 105.1.4, numéro seul : cible du test OTA suivant.

## 105.1.4 — (non publiée) — 2026-11-08 — flash USB uniquement

Le test 105.1.2 -> 105.1.3 a échoué à 32 Ko : un blocage, puis 12 reprises
recevant bien 206 mais avec la session TLS déjà fermée juste après les
en-têtes. Ajout d'un diagnostic par tentative (code d'erreur BearSSL sur le
port série et ssl= au dashboard) et reprise immédiate quand la connexion est
fermée au lieu d'attendre 12 s.

## 105.1.3 — beta — 2026-11-08 — beta/ uniquement

Aucun changement fonctionnel par rapport à 105.1.2, numéro seul : cible d'un
vrai test OTA depuis une horloge flashée en 105.1.2 par USB (f59d5a).

## 105.1.2 — (non publiée) — 2026-11-08 — flash USB uniquement

Robustesse OTA : la pile BearSSL de 6,2 Ko est réservée une seule fois pour
tout le téléchargement. Avant, chaque reprise la réallouait et échouait faute
de bloc mémoire contigu (maxblk 5768 < 6200), d'où les "abandon après 40
reprises" à 30-92 Ko sur 560 Ko. Abandon désormais seulement après 12 essais
consécutifs sans progression (plafond 200 reprises / 25 min), attente
croissante 1 à 15 s, diagnostic cx/st/np/code/minblk/t au dashboard.
Attention : une horloge en <= 105.1.1 télécharge avec l'ancien code.

## 105.1.1 — beta — 2026-11-07 — beta/ uniquement

Trois comportements de nuit reglables depuis le portail (section Luminosite,
avec le calibrage LDR) : 0 = extinction auto (historique, defaut), 1 = jamais
eteinte avec luminosite mini 15 %, 2 = mode nuit ignore. Nouvel octet EEPROM
279 (EEPROM_SIZE 279 -> 280), rapporte au check-in fleet (night_setting,
affiche dans le dashboard, migration_012). Une horloge existante garde
l'extinction auto tant que rien n'est choisi.

## 105.1.0 — STABLE — 2026-10-18 — racine + stable/ + beta/

Même code que 105.0.10, renuméroté 105.1.0 à la demande de l'utilisateur
pour respecter la convention du projet (une version stable prend un numéro
x.y.0 ; les patchs servent aux itérations beta). 105.0.10 a été publiée en
stable quelques minutes avant d'être remplacée par celle-ci : les horloges
qui l'avaient déjà reçue refont une mise à jour vers 105.1.0, sans
changement de comportement ni d'EEPROM.

## 105.0.10 — promu en STABLE — 2026-10-18 — racine + stable/ + beta/

Promotion beta -> stable sur demande explicite de l'utilisateur, sans
changement de code. Regroupe depuis 104.0.4 : support italien complet
(grille dédiée, PIU/MENO, SONO LE seulement à l'heure pleine), portail
avec garde-fou couleur LED 0 + aperçu live persistant, check-in fleet
renvoyé après détection ADXL et après application d'une config distante.

## 105.0.10 — beta uniquement — 2026-10-18 — check-in renvoyé après application d'une config distante

Le check-in de boot envoyait l'état d'AVANT l'application de la config
reçue en réponse (valeurs LDR, recalibrage, transition, canal) : le
dashboard affichait donc d'anciennes valeurs jusqu'au check-in suivant
(~3 h). Si la réponse applique un changement, un seul check-in
supplémentaire est maintenant renvoyé (client TLS libéré avant, pas de
boucle). Aucun changement d'EEPROM.

## 105.0.9 — beta uniquement — 2026-10-18 — check-in fleet renvoyé après détection du capteur ADXL

Le check-in de boot partait avant adxlInit() et rapportait toujours
adxl_present=0 : le dashboard affichait « capteur non détecté » jusqu'au
check-in périodique suivant (~3 h). Un check-in supplémentaire est
maintenant envoyé juste après adxlInit(), seulement si le capteur est
détecté. Aucun changement d'EEPROM.

## 105.0.8 — beta uniquement — 2026-10-17 — italien : « SONO LE » / « È » / « L' » seulement à l'heure pleine

Demande utilisateur : même comportement que « IL EST » en français. Le
préfixe n'est allumé que pour les minutes 0-4 ; ensuite seul le mot de
l'heure (et les minutes) s'affiche. Aucun changement d'EEPROM.

## 105.0.7 — beta uniquement — 2026-10-17 — portail : l'aperçu live de la couleur LED reste visible

Correctif de 105.0.6 : l'aperçu couleur ne durait que ~1 s car la boucle
principale redessinait l'heure chaque seconde avec la couleur enregistrée.
L'aperçu reste maintenant actif tant qu'on bouge les curseurs, puis la
couleur enregistrée est restaurée 6 s après le dernier mouvement. Aucune
écriture EEPROM.

## 105.0.6 — beta uniquement — 2026-10-17 — portail : garde-fou couleur LED + aperçu live

Demande utilisateur : le portail empêche désormais d'enregistrer une
couleur LED R=G=B=W=0 (l'horloge n'afficherait plus jamais rien), avec
message d'erreur côté navigateur et côté horloge. Ajoute aussi un aperçu
en direct sur la vraie horloge pendant qu'on bouge les curseurs de
couleur (nouvelle route `/preview_color`, même principe que l'aperçu des
transitions déjà existant) — aucune écriture EEPROM tant que
"Enregistrer" n'est pas cliqué.

## 105.0.5 — beta uniquement — 2026-10-17 — filler cosmétique ligne 8 col 5 (L -> Y)

Changement purement esthétique demandé par l'utilisateur : trop de "L" sur
la grille italienne. Cette case (séparateur visuel entre MENO et VENTI)
n'est référencée par aucun mot et n'est jamais allumée.

## 105.0.4 — beta uniquement — 2026-10-17 — ordre de lecture VENTI/CINQUE + fuseau horaire (PIU 100%)

Corrige un bug signalé par l'utilisateur : "venticinque" (25) se lisait à
l'envers (CINQUE avant VENTI en lecture haut-bas). VENTI et MEZZA échangés
entre les lignes 8 et 10. En creusant plus largement, le même problème
affectait l'affichage du fuseau horaire au démarrage (UNO, DODICI, et plus
généralement PIU/MENO + nombre) — généralisé et corrigé : PIU (décalage
positif, le seul cas réel pour l'Italie) est désormais correct à 100%
pour les 12 décalages. MENO (négatif, jamais produit par une config
correcte) reste correct pour 5/12 — limite acceptée par l'utilisateur,
faute de lettres S/V disponibles ailleurs dans la grille sans modifier
la plaque physique.

## 105.0.3 — beta uniquement — 2026-10-17 — corrige un conflit plaque physique/logiciel (ligne 7 col 10)

105.0.2 avait réutilisé une case de la grille italienne pour le "O" de
"UNO" en la faisant passer de X à O — mais l'utilisateur avait déjà gravé
un X à cet endroit sur sa plaque physique réelle (choix fait explicitement
plus tôt pour éviter deux E consécutifs). Reverti : la case reste X, le O
de "UNO" vient maintenant d'une lettre différente, déjà existante
ailleurs dans la grille (le O de "SONO").

## 105.0.2 — beta uniquement — 2026-10-17 — fix affichage du décalage horaire italien

Corrige un bug signalé par l'utilisateur sur une horloge italienne réelle
(105.0.1) : au démarrage, les lettres G-M-T s'affichaient mais jamais le
décalage horaire (ex. "plus un"). `arrayTMZ_IT` était resté au stub à
zéro — et même rempli, l'ancien mécanisme d'affichage (segments de pixels
contigus) ne peut pas représenter le mot "PIU", qui est en diagonale sur
la grille italienne. Remplacé par un chemin dédié (mot/grille, comme pour
l'heure). Ajoute aussi "UNO" et "DODICI" à la grille (absents jusqu'ici,
nécessaires pour les décalages ±1 et ±12).

## 105.0.1 — beta uniquement — 2026-10-11 — support italien (grille dédiée) + seuil mode nuit resserré

Ajoute une troisième langue (italien) avec sa propre grille de lettres
11x11 (`include/lang_it.h`, `renderClockFrameIT()` dans `main.cpp`) — grille
conçue pour éviter la case morte du capteur LDR et tout contact visuel
involontaire entre mots indépendants (vérifié par simulation logicielle
exhaustive, pas sur horloge réelle : aucune horloge italienne physique
n'existe encore). Ajoute aussi l'animation d'anniversaire italienne
("BUON COMPLEANNO"). Resserre indépendamment le seuil d'entrée en mode
nuit de 10% à 5% de la plage calibrée (demande utilisateur).

**Risque connu accepté par l'utilisateur** : le portail propose désormais
"Italiano" comme langue sélectionnable sur TOUTES les horloges de ce
canal, y compris les horloges FR/EN existantes — une horloge FR/EN dont
le propriétaire sélectionnerait l'italien afficherait des lettres
incohérentes (sa grille physique ne correspond pas aux lettres
italiennes). Publié tel quel à la demande explicite de l'utilisateur,
sans flash USB préalable (ni pour l'italien, faute de matériel, ni pour
le changement de mode nuit).

## 104.0.4 — stable (+ beta) — 2026-10-01 — promotion après validation OTA réelle

Promue en stable sur les trois emplacements (racine, `stable/`, `beta/`
— aucune horloge, quel que soit son canal, ne reste bloquée derrière).
Validation OTA réelle confirmée par l'utilisateur sur une horloge beta :
mise à jour effectuée par OTA (pas seulement par flash USB), horloge et
dashboard tous deux sains après coup — condition posée lors de la
publication beta initiale (voir l'entrée ci-dessous) pour s'assurer que
le changement d'EEPROM (reprise du calibrage LDR) survit bien à une
vraie mise à jour, pas seulement à un flash neuf.

## 104.0.4 — beta uniquement — 2026-09-27 — calibrage LDR résistant + portail (transitions/WiFi)

Corrige un bug signalé par l'utilisateur : le calibrage LDR initial (24h)
ne survivait pas à un redémarrage (plantage Hardware Watchdog observé sur
le dashboard, coupure, OTA) — une horloge neuve qui redémarrait plus
souvent que toutes les 24h ne finissait jamais son calibrage. La
progression (durée écoulée + bornes partielles) est désormais persistée
en EEPROM toutes les 10 min et reprise au démarrage. Vérifié sur
matériel réel (chip f59d5a) : reprise confirmée après un reset à 50 min
de calibrage écoulées — **mais pas encore vérifié via une vraie mise à
jour OTA** (seulement testé par flash USB direct), d'où la publication
en beta uniquement pour l'instant.

Contient aussi deux demandes du portail : le choix de la transition
d'affichage passe du menu "Paramètres avancés" au menu par défaut ; la
liste des réseaux WiFi devient une liste déroulante triée par signal
(barres de signal avant le nom).

## 104.0.1 — beta uniquement — 2026-09-22 — fix couleur jauge marée descendante

Corrige un bug signalé par l'utilisateur dans `showTideDisplay()` : en
marée descendante, les lignes qui grandissaient au fil du temps étaient
BLEUES au lieu de JAUNES (le comportement voulu, documenté en commentaire
depuis 103.1.30, n'était pas ce que le code produisait réellement).
L'eau (bleu) occupe maintenant toujours les lignes du bas de la jauge,
montante ou descendante ; seul l'ordre de révélation change selon la
direction. Publiée en beta uniquement, en attente de confirmation
visuelle sur une horloge réelle avant promotion en stable.

## 104.0.0 — stable (+ beta) — 2026-09-21 — première stable du module marées

Promotion en stable du lot validé en beta de 103.1.23 à 103.1.55 (voir
les entrées 103.1.53 à 103.1.55 ci-dessous pour le détail). Publiée sur
les trois emplacements (racine, `stable/`, `beta/`) pour qu'aucune
horloge, quel que soit son canal, ne reste bloquée derrière.

Numéro de version : MAJOR avancé (103 → 104) à la demande explicite de
l'utilisateur pour marquer l'intégration du mode marée comme version
majeure, au lieu du 103.2.0 que donnait la convention MINOR+1 — la
comparaison est en tuple, donc toute horloge en 103.x la voit bien comme
plus récente. Le mécanisme OTA a été revalidé de bout en bout avant cette
promotion (103.1.55 installée sans reboucler, grâce au correctif de
`Update.write()` de 103.1.54).

Contenu : affichage marée (jauge LED animée, heure de la prochaine
marée pertinente à la direction, couleurs bleu/jaune, fondus), déclenchement
physique par double-tap (ADXL345, détecté à l'exécution : une horloge sans
le capteur fonctionne normalement, seule la section "Marées" du portail est
alors masquée), et remontée `adxl_present`/`tide_site` au check-in de flotte.

## 103.1.55 — beta uniquement — 2026-09-21 — OTA de test (aucun changement fonctionnel)

Binaire identique a 103.1.54, seul le numero de version change. Sert a
verifier que le correctif OTA de 103.1.54 (verification de la valeur de
retour de `Update.write()`) fonctionne reellement de bout en bout :
une horloge deja sur 103.1.54 doit telecharger, appliquer et redemarrer
sur 103.1.55 sans reboucler sur un nouveau telechargement.

## 103.1.54 — beta uniquement — 2026-09-21 — verifie enfin la valeur de retour de Update.write()

Symptome rapporte en direct : une mise a jour OTA se telechargeait
completement (barre de progression/logs jusqu'au bout) mais semblait ne
jamais s'appliquer -- au demarrage suivant, une nouvelle mise a jour etait
retelechargee, en boucle. Cause trouvee en lisant le vrai code source
d'Updater.cpp (framework) : `Update.write()` peut renvoyer MOINS d'octets
que demande (echec silencieux d'effacement/ecriture flash cote framework,
`_writeBuffer()`), mais sa valeur de retour n'etait jamais verifiee ici --
`written` avancait sur la base des octets RECUS du reseau, pas des octets
REELLEMENT ecrits en flash. Fix : ne compte desormais que les octets
reellement ecrits, et retente ce segment (meme mecanisme de reprise que
pour un echec reseau) si Update.write() en a ecrit moins que demande.

## 103.1.53 — beta uniquement — 2026-09-20 — module marées complet de bout en bout (affichage + double-tap physique)

Lot consolidé couvrant 103.1.23 → 103.1.53 (une seule entrée, pas 31 —
voir git log pour le détail commit par commit). Deux volets :

**Affichage marées** (jauge LED + heure de prochaine marée) : fetch
`fetchTideExtrema()` corrigé (synchro NTP déplacée avant l'appel, lecture
bufferisée manuelle au lieu de `HTTPClient`/`ArduinoJson`, tampon BearSSL
agrandi, buffers réseau libérés avant le parse JSON) ; jauge révélée ligne
par ligne avec fondu (bas→haut si montante, haut→bas si descendante),
scintillement de nuances de bleu sur les lignes immergées, heure affichée
= prochaine marée pertinente à la direction (haute si montante, basse si
descendante) colorée bleu/jaune, fondu retour à l'heure réelle en fin de
séquence. Un bug de dépassement de pile (`playTransitionFade()` avec 4
tableaux `NUM_LEDS` simultanés dans le contexte `webServer.on()`) corrigé
au passage.

**Déclenchement physique (ADXL345, double-tap)** : driver I2C écrit à la
main (pas de librairie), sonde de présence au boot (deux adresses
possibles), configuration du double-tap. Cause racine d'un long
diagnostic de câblage : le silkscreen D3/D4 de cette carte physique ne
correspond pas à la table de broches "d1" compilée par `platformio.ini`
(GPIO réels 0/2, convention "d1_mini"/NodeMCU) — déterminé empiriquement
par balayage GPIO. `THRESH_TAP` calibré à ~1.2g après plusieurs essais en
direct ; cooldown logiciel porté à 9s (> durée de l'affichage) pour éviter
un rebond mécanique pendant l'affichage qui redéclenchait aussitôt.

Section "Marées" du portail masquée entièrement si le capteur ADXL345
n'est pas détecté sur l'horloge (`adxlPresent` dans `/config`).

## 103.1.22 — beta uniquement — 2026-09-20 — accumulation directe dans tideSitesJson (évite les réallocations de body)

103.1.21 a bien détecté l'échec cette fois (sa vérification a
fonctionné), mais confirmé en direct sur 5 tentatives consécutives :
la copie était tronquée de façon **variable** à chaque fois (5056,
5033, 3520, 4032, 2496 octets sur 6057, jamais le même nombre) — pas
un problème de capacité simple, puisque `tideSitesJson.reserve(6200)`
était déjà appelé tout au début de `setup()`. Cause probable :
`String::changeBuffer()` (code source du core ESP8266) n'arrondit qu'au
multiple de 16 le plus proche de la taille demandée — pas de croissance
exponentielle — donc chaque `concat()` sur la String locale `body` qui
dépassait sa capacité courante déclenchait sa propre réallocation
indépendante pendant la lecture (une douzaine au total pour ~6 Ko lus
par blocs de 512 octets), chacune pouvant échouer selon l'état du tas
à cet instant précis, ce qui explique la variabilité observée. Fix :
accumulation directe dans `tideSitesJson` (déjà réservé), plus de
variable `body` intermédiaire ni de copie finale — plus aucune
réallocation nécessaire pendant la boucle de lecture.

## 103.1.21 — beta uniquement — 2026-09-20 — vérifie/réserve la copie de tideSitesJson (échec silencieux du tas)

Le diagnostic ajouté en 103.1.20 ("Tide sites: envoye X/Y octets") a
révélé "0/0" à chaque requête, alors même que "corps recu 6057/6057"
et "liste chargee" venaient de s'afficher juste avant, dans le même
boot — donc pas une histoire de troncature réseau ou d'API de
sérveur web, mais une donnée réellement vide côté ESP. Cause :
`String::operator=` peut échouer silencieusement sur Arduino si le
tas est trop fragmenté pour trouver un bloc contigu de la taille
voulue (~6 Ko, non négligeable face aux ~28 Ko de tas libre typiques à
ce stade du boot) — la String de destination reste alors vide, sans
exception ni erreur. Rien ne vérifiait le résultat de
`tideSitesJson = body;`, donc "liste chargee" s'affichait quand même,
masquant l'échec. Fix : vérifie explicitement la longueur après la
copie (si incorrecte, `tideSitesFetched` reste faux, `loop()`
retentera dans 30s) ; réserve aussi `tideSitesJson` (6200 octets) le
plus tôt possible dans `setup()`, avant toute autre allocation
WiFi/EEPROM/webServer, pour réclamer le bloc contigu quand le tas est
encore frais.

## 103.1.20 — beta uniquement — 2026-09-20 — écriture manuelle sur le client TCP brut pour /tide_sites

103.1.19 (découpage en morceaux de 512 octets avec yield() entre
chacun) a été testé en direct : même symptôme exact,
`SyntaxError: Unexpected end of JSON input` sur 20/20 tentatives. Le
découpage n'a rien changé car `webServer.sendContent()` renvoie
`void` — impossible de détecter un envoi partiel même avec cette API
en petits morceaux. Fix : écriture manuelle directe sur
`webServer.client()` (le `WiFiClient` brut), en-têtes HTTP construits
à la main, corps envoyé via `client.write()` avec vérification
explicite du nombre d'octets réellement écrits à chaque appel et
reprise à la bonne position sinon — même principe déjà appliqué à la
lecture réseau dans ce module, appliqué ici à l'écriture. Ajoute un
log série du nombre d'octets réellement envoyés pour confirmer ou
infirmer en direct.

## 103.1.19 — beta uniquement — 2026-09-20 — envoie /tide_sites en petits morceaux (yield entre chaque)

Diagnostic définitif obtenu via le `console.error()` ajouté en
103.1.18 : `SyntaxError: Failed to execute 'json' on 'Response':
Unexpected end of JSON input` sur les 20/20 tentatives, malgré un
statut 200 — la réponse arrivait **tronquée côté navigateur**, cette
fois sur le trajet ESP→navigateur (pas ESP→Vercel). Cause trouvée dans
le code source d'ESP8266WebServer : `send(code, type, String)` envoie
tout le corps en un seul appel bloquant à `Stream::sendSize()` (voir
`ESP8266WebServer-impl.h::sendContent()`), qui peut renvoyer moins
d'octets que demandé après un timeout d'écriture — silencieusement
pour l'appelant. Pour ~6 Ko d'un coup, ça correspond exactement au
symptôme. Fix : `setContentLength()` + `send(200, type, "")` pour
n'envoyer que les en-têtes, puis plusieurs `sendContent()` de 512
octets avec `yield()`+`delay(1)` entre chacun — même principe déjà
appliqué à la lecture réseau tout au long de ce module.

## 103.1.18 — beta uniquement — 2026-09-20 — force cache:no-store sur /tide_sites

103.1.17 a corrigé le timing des réessais, mais un nouveau test a
montré 20/20 tentatives renvoyant un statut 200 (confirmé via l'onglet
Réseau du navigateur) alors que le serveur confirmait avoir la liste
en cache (log `6057/6057 octets` / `liste chargee`) — le menu
déroulant restait pourtant vide en permanence. Hypothèse : le
navigateur re-servait une réponse mise en cache tôt (le `[]` d'un
essai avant que le fetch serveur n'ait abouti) sans jamais retaper
réellement le réseau, malgré un 200 affiché à chaque "tentative".
Fix côté client : `fetch('/tide_sites', {cache:'no-store'})`. Fix côté
serveur en complément : en-tête `Cache-Control: no-store` explicite
sur cette réponse. Ajoute aussi un `console.error()` dans le portail
pour révéler la vraie exception si cette hypothèse s'avère fausse au
prochain test.

## 103.1.17 — beta uniquement — 2026-09-20 — élargit la fenêtre de réessai du portail pour /tide_sites

103.1.16 a corrigé le fetch réseau lui-même (confirmé en direct, deux
succès consécutifs) mais un nouveau symptôme est apparu côté portail :
après avoir sélectionné un port et sauvegardé, le menu déroulant
apparaissait vide au redémarrage ET la sélection n'était pas
mémorisée. Cause : au démarrage, l'horloge enchaîne 4 appels HTTPS
séquentiels dans `setup()` (vérification MAJ, check-in de flotte,
horaires de marée, puis la liste des ports elle-même) avant que
`/tide_sites` ne réponde autre chose que `503` — confirmé en direct,
ce cycle peut prendre 10-20s. L'ancienne fenêtre de réessai côté
portail (3 essais × 1,5s = 4,5s) abandonnait bien avant, laissant le
`<select>` avec seulement l'option par défaut — et l'assignation de
la sélection sauvegardée (qui a besoin d'une `<option>` déjà présente
pour fonctionner) échouait donc silencieusement aussi, donnant
l'illusion d'un port "non mémorisé" alors que l'EEPROM était
vraisemblablement correcte. Passé à 20 essais × 1,5s (30s), avec un
message "Chargement…" affiché pendant les tentatives.

## 103.1.16 — beta uniquement — 2026-09-20 — contourne HTTPClient::getStreamPtr() + agrandit le buffer BearSSL RX

Le diagnostic ajouté en 103.1.14 a enfin montré le mécanisme précis
de l'échec `/tide_sites` : `HTTPClient::getStreamPtr()` (code source
de la lib) fait `if(connected()) return _client.get(); return
nullptr;`, et le log montrait `connected=0` juste après un `GET()`
200 avec pourtant un `Content-Length` correctement lu (6057, identique
à curl). `getStreamPtr()` renvoyait donc `nullptr`, et la boucle de
lecture n'était **jamais exécutée** — pas un problème de timing ni de
pile, juste ce garde-fou. Fix : lecture directe sur l'objet
`BearSSL::WiFiClientSecure` local (déjà en scope) au lieu de passer
par `getStreamPtr()`. Deuxième mode d'échec observé séparément
(`connected=1` mais 0 octet reçu quand même après 15s) : agrandit le
tampon de réception BearSSL de 1024 à 4096 octets pour cette fonction
uniquement (hypothèse : la réponse ~6 Ko, la plus grosse reçue par
cet ESP8266 hors OTA, dépasse la taille d'enregistrement TLS que le
tampon précédent pouvait contenir) — les autres appels HTTPS du
fichier (réponses bien plus petites) gardent leur tampon 1024.

## 103.1.15 — beta uniquement — 2026-09-20 — URGENT : revert CONT_STACKSIZE (cassait le boot)

103.1.14's `CONT_STACKSIZE=8192` empêchait l'horloge de démarrer :
plus aucune ligne "Firmware version" au moniteur série, boucle de
reset dès l'amorçage, confirmé en direct par l'utilisateur ("l'horloge
ne redemarre pas"). `cont_t s_cont` (qui embarque le tableau
`stack[CONT_STACKSIZE/4]`) est allouée sur la "SYS stack" du SDK
ESP8266 — une zone de taille FIXE déjà partagée avec le SDK lui-même
(WiFi, etc.), pas une pile extensible sans conséquence (voir le
commentaire au-dessus de `app_entry_redefinable()` dans
`core_esp8266_main.cpp`). Doubler à 8192 a dépassé ce budget avant
même `setup()`. Retour au défaut (4096) pour débloquer l'horloge
immédiatement. Le crash `cont_check`/Soft WDT du module marées reste
non résolu, à traiter autrement (voir `project_tide_module` en
mémoire) — ne pas ré-augmenter cette valeur sans d'abord vérifier la
taille réelle de la SYS stack disponible sur ce SDK/core.

## 103.1.14 — beta uniquement — 2026-09-20 — double CONT_STACKSIZE + diagnostic d'en-têtes /tide_sites

103.1.13 (fetch déplacé hors du callback webServer, donc plus de
nesting) a quand même reproduit le même crash `Exception (5)`
(addr2line → `cont_check`) qu'en 103.1.12 — preuve que le nesting
n'était pas (seul) en cause. Signature classique d'une pile de
continuation ESP8266 (~4 Ko par défaut) trop juste pour une poignée de
main BearSSL. Ajoute `build_flags = -D CONT_STACKSIZE=8192` dans
`platformio.ini` (vérifié applicable : les fichiers core concernés
sont recompilés à chaque build PlatformIO, pas une lib précompilée).
Séparément, le symptôme de base (`corps recu, 0/-1 octets`) persiste
même sans nesting ni crash — ajoute un log diagnostique
(Content-Length, Transfer-Encoding, Content-Encoding, Connection,
`getSize()`, `connected()`) sur la réponse réellement reçue par CET
ESP8266, pour trancher entre les hypothèses restantes au prochain test
plutôt que deviner un correctif de plus à l'aveugle.

## 103.1.13 — beta uniquement — 2026-09-20 — deplace le fetch /tide_sites hors du callback webServer

103.1.12 tentait de corriger un abandon prématuré de la lecture réseau
mais provoquait en fait de vrais crashs sur l'horloge réelle, à chaque
tentative d'ouverture du menu déroulant : `Exception (5)` (addr2line →
`cont_check`) une fois, puis `Soft WDT reset` + `Exception (4)`
(addr2line → `millis`) une autre fois — deux crashs distincts, tous
deux à des adresses génériques du framework, pas dans le code du
module. Cause réelle trouvée en comparant `handleTideSites()` aux
trois autres fonctions HTTPS de ce fichier (`fetchTideExtrema()`,
`checkForUpdate()`, `sendFleetCheckin()`) : c'était la SEULE à ouvrir
une connexion BearSSL depuis l'intérieur d'un callback
`webServer.on()` — les trois autres tournent toutes depuis
`setup()`/`loop()`. Piège ESP8266 connu : la pile de continuation
utilisée par les callbacks est petite (~4 Ko par défaut), et imbriquer
une poignée de main BearSSL (gourmande en pile) par-dessus la pile
déjà entamée par `webServer.handleClient()` peut la dépasser —
silencieusement ou via ce type de crash. Fix : plus aucun appel réseau
dans le handler HTTP. `fetchTideSitesList()` (nouvelle fonction, tourne
depuis `setup()` une fois puis `loop()` toutes les 30s tant que non
réussie) fait le travail réseau dans le même contexte sûr que les
autres appels HTTPS du fichier, et remplit un cache (`tideSitesJson`).
`handleTideSites()` relaie maintenant ce cache instantanément, sans
ouvrir la moindre connexion — en bonus, le menu déroulant du portail
se charge désormais sans latence réseau à l'ouverture.

## 103.1.12 — beta uniquement — 2026-09-20 — corrige l'abandon premature de la lecture /tide_sites

103.1.11 déportait bien /sites sur Vercel (curl confirme un JSON propre,
133 ports, Content-Length: 6057), mais le portail montrait un menu
déroulant vide et le moniteur série affichait systématiquement
"corps recu, 0/-1 octets" / "reponse incomplete, ignoree", à chaque
tentative, y compris juste après un reset. Cause : `https.connected()`
répond `false` dès le tout premier sondage de la boucle de lecture,
avant même l'arrivée d'un seul octet du corps -- la boucle sortait
donc immédiatement sans avoir rien lu, alors que le serveur envoyait
bien les données. Ajoute une marge de 300ms avant de faire confiance à
ce signal (au lieu de couper au premier sondage). Remplace aussi la
validation stricte par comptage d'octets (Content-Length peu fiable
sur cet ESP8266 tout au long de ce module, cf. 103.1.9/103.1.10) par
une validation de forme du JSON (tableau bien formé) quand la taille
annoncée est inconnue.

## 103.1.11 — beta uniquement — 2026-09-20 — /tide_sites déporté sur Vercel

Après six itérations de correctifs côté ESP8266 sur la récupération de
/sites (tampon JSON, parsing texte, détection de coupure, résynchro-
nisation) sans jamais obtenir une liste fiable à 100% -- corruption de
contenu confirmée en direct même sur des transferts "complets" en
octets, et même problème confirmé sur la liaison horloge->navigateur en
local (ERR_CONTENT_LENGTH_MISMATCH) -- changement d'approche, proposé
par l'utilisateur : la récupération + le nettoyage tournent maintenant
côté Vercel (horloge-sebsab-fleet/api/tide_sites.js, connexion
serveur-à-serveur fiable, cache 12h), l'horloge relaie une réponse déjà
propre et compacte. Simplifie fortement handleTideSites() (plus de
parsing/resynchronisation côté firmware).

## 103.1.10 — beta uniquement — 2026-09-20 — détecte le désynchronisme site_id/site_name

103.1.9 recevait bien le corps complet (received==total confirmé à
chaque fois) mais ne trouvait qu'entre 78 et 91 ports sur 133 réels,
de façon variable à chaque tentative. Cause : une corruption ponctuelle
peut faire apparaître un guillemet au mauvais endroit, associant un
site_id au site_name d'une AUTRE entrée plus loin dans le document --
ce désynchronisme se propage ensuite à toute la suite (chaque paire
mal alignée fausse la recherche de la suivante), bien au-delà de la
seule entrée touchée au départ. site_name doit toujours suivre
immédiatement site_id (séparés de ~15 caractères fixes) ; un écart
plus grand est maintenant détecté et ce site_id est ignoré au lieu de
laisser le décalage continuer. Entrées de longueur déraisonnable aussi
rejetées (protection contre un JSON de sortie invalide). Revérifié
contre les vraies données (133/133, zéro erreur) avant publication.

## 103.1.9 — beta uniquement — 2026-09-20 — rejette les réponses /tide_sites incomplètes + réessai auto

Cause exacte trouvée via la console du navigateur (ERR_CONTENT_LENGTH_
MISMATCH) : la liaison réseau coupe parfois en cours de transfert (même
phénomène que côté OTA toute cette session), et le code précédent
servait quand même ce qu'il avait reçu -- résultat observé en direct :
entrées visiblement corrompues (nom tronqué en plein milieu, ou du texte
d'un autre endroit du document collé à la suite) ou liste simplement
incomplète (arrêt avant la fin de l'alphabet). handleTideSites()
compare désormais explicitement les octets reçus à la taille annoncée
(Content-Length) et rejette (502 vide) toute réponse incomplète plutôt
que de la servir telle quelle. Côté portail, la liste réessaie
automatiquement jusqu'à 3 fois avant d'abandonner.

## 103.1.8 — beta uniquement — 2026-09-20 — récupère ~570 octets de RAM (cause précise identifiée)

Mesure directe demandée par l'utilisateur : compilation isolée (git
worktree) de la version juste avant le module marées, comparaison
binaire section par section. Trouvé : ce n'est PAS les variables
globales du module marées (~250 octets seulement) mais l'usage de
strftime() dans fetchTideExtrema() qui importait toute la table de
formatage/locale de la libc (noms des mois/jours, plusieurs formats
date/heure -- jamais utilisée ailleurs dans ce fichier, qui formate
toujours les dates à la main), soit l'essentiel des ~1,3 Ko de RAM
supplémentaires constatés. Remplacé par snprintf() (déjà le pattern
utilisé partout ailleurs). Gain secondaire : DeserializationError::
c_str() (table de messages ArduinoJson) remplacé par le code d'erreur
numérique. RAM 48444->47872 (-572 octets). Toujours ~924 octets
au-dessus de la version d'avant module marées (structures/chaînes
propres au module, attendu et accepté).

## 103.1.7 — beta uniquement — 2026-09-20 — réduit les tampons BearSSL de l'OTA (crash OOM répété)

Crash reproductible confirmé 4 fois d'affilée en direct via moniteur
série (dump de pile complet, décodé à l'addr2line) : "Unhandled C++
exception: OOM" dans BearSSL::WiFiClientSecureCtx::WiFiClientSecureCtx()/
_connectSSL(), y compris juste après un reset physique (tas mémoire
garanti neuf) -- donc pas une fragmentation accumulée. Cause probable :
le module marées (103.1.1-103.1.6) a fait grossir la RAM statique
d'environ 1,6 Ko (57,3%->59,3%), suffisant pour faire basculer
l'allocation des tampons BearSSL de l'OTA (4096/1024, déjà limite) du
côté "échoue systématiquement". Réduit à 2048/512 dans
downloadAndFlashOta(). **Flash USB recommandé plutôt qu'OTA** pour cette
version précise : l'horloge encore en 103.1.5/103.1.6 utilise l'ANCIEN
code (gros tampons) pour tenter de télécharger cette correction --
situation potentiellement bloquante en boucle si le crash est
suffisamment systématique.

## 103.1.6 — beta uniquement — 2026-09-20 — remplace https.getString() (renvoyait 0 octet)

Cause trouvée grâce aux logs de 103.1.5 : "Tide sites: corps recu, 0
octets" malgré un code HTTP 200 -- https.getString() échoue
silencieusement sur cette requête précise (pas d'exception, juste une
chaîne vide). Remplacée par une lecture manuelle du flux (stream->
available()/read()), le même schéma déjà éprouvé et fiable dans
downloadAndFlashOta() pour l'OTA elle-même -- pas une nouvelle méthode,
celle déjà validée par des dizaines de téléchargements réels sur cette
horloge.

## 103.1.5 — beta uniquement — 2026-09-20 — diagnostics /tide_sites

103.1.4 toujours vide côté portail, cause inconnue (aucune des branches
de handleTideSites() ne logguait, sauf l'échec HTTP non-200). Ajoute un
log sur chaque chemin (WiFi non connecté, échec https.begin(), taille du
corps reçu, nombre de ports trouvés) -- aucun changement de logique,
uniquement pour localiser la cause réelle avant de corriger.

## 103.1.4 — beta uniquement — 2026-09-20 — /tide_sites sans ArduinoJson (103.1.3 insuffisant)

103.1.3 (tampon 16384) toujours insuffisant en pratique -- confirmé en
direct sur une horloge réelle via moniteur série (crash "Unhandled C++
exception: OOM" avec 8192, échec propre "NoMemory" avec 16384, aucune
amélioration). Remplace complètement l'usage d'ArduinoJson pour
/tide_sites par un parsing texte simple (recherche de sous-chaînes) --
seul le corps brut (~13 Ko) est gardé en mémoire, jamais de document
JSON parsé en entier. Logique validée hors-cible contre la vraie réponse
api-maree.fr/sites (133 sites, accents/apostrophes inclus) avant
publication : zéro erreur.

## 103.1.3 — beta uniquement — 2026-09-20 — corrige la liste des ports vide

Bug réel remonté par l'utilisateur (liste de ports vide dans le portail
après OTA vers 103.1.2). Cause trouvée par calcul (pas de matériel
disponible) : le tampon JSON de /tide_sites (8192 octets) était trop
petit pour la vraie réponse de api-maree.fr/sites (133 ports, confirmée
en direct), causant un echec NoMemory silencieux cote ESP8266. Tampon
porte a 16384 octets.

## 103.1.2 — beta uniquement — 2026-09-20 — clé api-maree.fr déplacée côté serveur

Correction suite à 103.1.1 : la clé API api-maree.fr ne vit plus sur
l'horloge (ni codée en dur, ni saisie sur le portail) -- elle se serait
retrouvée extractible par n'importe qui depuis firmware.bin, distribué
publiquement. Les requêtes passent maintenant par un proxy
horloge-sebsab-fleet (api/tide.js, variable d'environnement Vercel
TIDE_API_KEY, jamais exposée à aucun client), même principe que
SUPABASE_SERVICE_ROLE_KEY déjà utilisée dans ce projet. Champ "Clé API"
retiré du portail ; seul le choix du port reste à configurer. EEPROM_SIZE
réduit (226-265 abandonnées, jamais réutilisées -- ce champ n'a jamais
tourné sur une horloge réelle).

## 103.1.1 — beta uniquement — 2026-09-20 — module marées (préparation, sans le déclencheur physique)

Nouvelle fonctionnalité en cours : affichage de la phase de marée sur la
grille de LED (jauge par lignes bleu/jaune puis fondu vers l'heure de la
prochaine pleine mer), destinée à être déclenchée par un double-tap
physique (accéléromètre ADXL345, pas encore posé). Ce qui est déjà là :
sélection du port suivi + clé API api-maree.fr depuis le portail (nouvelle
section "Marées"), récupération périodique (12h) des horaires PM/BM,
bouton "Aperçu marée" pour tester sans le capteur. Schéma JSON de
api-maree.fr vérifié en direct (clé réelle, port Port-en-Bessin) avant
publication -- correspond exactement à ce qui est codé. Toujours pas
testé sur une horloge physique. Voir project_tide_module (mémoire projet)
pour le détail complet des décisions de conception.

## 103.1.0 — STABLE — 2026-09-19 — promotion en stable (root + stable + beta)

Promotion de la 103.0.1 (validée : 3 OTA réussies d'affilée via le
mécanisme resumable v101, transition + nouvelle logique de comparaison
x.y.z toutes deux confirmées en direct). Convention respectée : MINOR
+1, PATCH remis à 0 (103.0.1 -> 103.1.0) pour marquer le passage en
stable, aucun changement de code au-delà du numéro de version. Publié
sur les trois canaux (root/, stable/, beta/) puisqu'il n'y a plus de
divergence active entre beta et stable à ce stade. Fin de la règle
"beta uniquement" qui protégeait la flotte pendant cette investigation
OTA — la flotte peut de nouveau recevoir des mises à jour stables
normalement.

## 103.0.1 — beta uniquement — 2026-09-19 — bump pur, aucun changement de code

Cible de test pour valider la NOUVELLE logique de comparaison par tuple
(103.0.0 → 103.0.0 avait seulement validé le parsing `toInt()` de
l'ANCIEN firmware ; ce bump teste le code de fetch/comparaison x.y.z
réécrit lui-même, une fois qu'une horloge tourne déjà en 103.0.0).

## 103.0.0 — beta uniquement — 2026-09-19 — NOUVELLE NUMÉROTATION x.y.z

À partir d'ici, numérotation MAJOR.MINOR.PATCH au lieu d'un entier
plat : **PATCH=0 signifie "version stable"**, PATCH≥1 signifie "N-ième
itération beta depuis la dernière stable". MINOR n'avance qu'au moment
de promouvoir une beta validée en stable (PATCH revient à 0). MAJOR
réservé aux changements d'architecture majeurs. Démarré à 103 (juste
après le dernier entier plat publié, v102) pour qu'une horloge encore
sur l'ancien schéma détecte correctement cette version comme plus
récente (elle compare de simples entiers, "103.0.0".toInt() = 103) sans
aucune modification de son côté. version.txt contient désormais la
chaîne complète "x.y.z", plus un entier seul. Test de la mécanique
elle-même avant toute promotion : transition ancien->nouveau schéma,
stockage EEPROM (nouvelles adresses 192/193 pour minor/patch), et
intégration dashboard (fw_version stocké en texte, migration Supabase
migration_009_fw_version_text.sql).

## v102 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v101 ait une cible OTA réelle,
exerçant ainsi pour de vrai le téléchargement reprenable (HTTP Range)
ajouté en v101 sur un vrai transfert.

## v101 — beta uniquement — 2026-09-19

Changement de stratégie majeur : après avoir écarté quatre causes
possibles (buffer TLS, hébergement/CDN, lecture octet-par-octet,
blocage flash pendant Update.write()) sans trouver la vraie cause du
"Stream Read Timeout" récurrent, le téléchargement OTA devient
reprenable au lieu de tout perdre à chaque coupure. GitHub supporte les
requêtes HTTP Range (vérifié) : sur un timeout, rouvre une connexion
avec `Range: bytes=<déjà reçu>-` et continue à écrire dans la même
session Update, au lieu d'abandonner tout le téléchargement. Budget de
10 minutes / 40 reprises max pour ne jamais bloquer indéfiniment. Les
coupures se produisant presque toujours entre ~15 et ~50 Ko sur un
fichier de ~530 Ko, quelques segments devraient statistiquement
suffire à compléter le fichier. Ne résout pas la cause profonde
(toujours inconnue) mais vise à rendre les mises à jour fiables malgré
elle.

## v100 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v99 ait une cible OTA réelle,
exerçant ainsi pour de vrai la mesure du temps Update.write() ajoutée
en v99.

## v99 — beta uniquement — 2026-09-19

Ajoute la mesure du temps passé dans Update.write() (cumulé + durée max
d'un appel) au diagnostic. Motivé par un vrai pattern observé en direct
sur cette session : la plupart des "Stream Read Timeout" se regroupent
entre 15400 et 15460 octets, proche d'une fenêtre de congestion TCP
initiale typique. Hypothèse à confirmer : l'effacement/écriture flash
déclenché par Update.write() tous les 4096 octets pourrait tourner
interruptions désactivées (comportement SDK ESP8266) et priver la pile
WiFi/TCP assez longtemps pour empêcher l'accusé de réception à temps.

## v98 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v97 ait une cible OTA réelle,
exerçant ainsi pour de vrai le correctif du crash getStreamPtr() ajouté
en v97.

## v97 — beta uniquement — 2026-09-19

Corrige un vrai crash trouvé en direct (session série + addr2line sur
epc1) : Exception (28) LoadProhibitedCause, excvaddr=0x00000000, dans
downloadAndFlashOta(). HTTPClient::getStreamPtr() peut renvoyer nullptr
si la connexion se referme entre GET() et cet appel — jamais vérifié
avant, provoquant un appel de méthode virtuelle sur pointeur null
(lecture à l'adresse 0). Ajoute la vérification manquante. N'explique
pas le Stream Read Timeout lui-même, mais élimine un vrai plantage
silencieux (reboot sans aucun message d'erreur) rencontré pendant
l'investigation.

## v96 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v95 ait une cible OTA réelle,
exerçant ainsi pour de vrai le diagnostic RSSI/canal WiFi ajouté en
v94 (conservé dans v95) sur un vrai échec.

## v95 — beta uniquement — 2026-09-19 — REPRISE DES PUBLICATIONS ICI

Le canal beta revient à GitHub (racine + stable inchangés pendant tout
ce temps) : le test Vercel (v90-94) n'a pas identifié le CDN GitHub/
Fastly comme cause du blocage déterministe récurrent — nouveau point
de blocage tout aussi déterministe sur Vercel, pas d'amélioration.
Infra Vercel (firmware/, vercel.json, api/clocks.js) nettoyée côté
dépôt firmware-releases fleet. Publications beta reprennent ici
normalement à partir de cette version.

## v90 — beta uniquement — 2026-09-19 — DERNIÈRE VERSION PUBLIÉE ICI PENDANT LE TEST

Route le canal beta vers l'infra Vercel/Supabase existante
(clocksebsab-fleet.vercel.app/firmware/beta/) au lieu de
raw.githubusercontent.com, pour tester si le CDN GitHub/Fastly est en
cause dans les coupures persistantes (ni 4096, ni 16384, ni 8192
n'ont déplacé le point de blocage récurrent à l'octet 16355). Stable
reste inchangé sur GitHub. v90 est publiée ici comme d'habitude car
l'horloge de test (v89) lit encore GitHub pour ce dernier saut — une
fois v90 confirmée installée, les publications suivantes du canal beta
se feront uniquement sur clocksebsab-fleet.vercel.app/firmware/beta/
(voir ce dépôt), pas ici, tant que ce test est en cours.

## v89 — beta uniquement — 2026-09-19

Clôt la piste "buffer TLS trop petit" (v82-v88) : trois configurations
différentes (4096, 16384, 8192) ont produit le même point de coupure
exact (octet 16355) — le point de blocage ne bougeant pas avec la
taille du buffer, ce n'en est vraisemblablement pas la cause. Retour à
4096 (valeur d'origine). Tout l'outillage de diagnostic construit
pendant cette investigation (comptage exact, heap/fragmentation) est
conservé. Publié en beta/ uniquement.

## v88 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v87 ait une cible OTA réelle,
exerçant ainsi pour de vrai le buffer TLS 8192 ajouté en v87.

## v87 — beta uniquement — 2026-09-19

Teste un buffer de réception TLS de 8192 (au lieu de 16384). Le
diagnostic ajouté en v85 a confirmé que 16384 échoue par fragmentation
mémoire (heap=23272 total mais maxblk=15688, insuffisant pour
l'allocation ~16,7 Ko requise) — 8192 reste le double de l'original
4096 tout en laissant une marge confortable sous les 15688 observés.
Publié en beta/ uniquement.

## v86 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v85 ait une cible OTA réelle,
exerçant ainsi pour de vrai le diagnostic heap/fragmentation
(heap=/maxblk=) ajouté en v85.

## v85 — beta uniquement — 2026-09-19

Le buffer TLS 16384 (v83) a échoué 3/3 fois avec "connection failed" à
0 octet — pistes possibles : allocation ~16 Ko contiguë qui échoue sur
un tas fragmenté, ou tout autre cause. Ajoute au diagnostic
lastOtaPreConnectHeap/MaxBlock (ESP.getFreeHeap()/getMaxFreeBlockSize()),
capturés juste avant l'appel de connexion, pour objectiver la cause
avant de choisir la prochaine taille de buffer. Buffer TLS conservé à
16384 pour ce test. Publié en beta/ uniquement.

## v84 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v83 ait une cible OTA réelle,
exerçant ainsi pour de vrai le buffer TLS élargi à 16384 ajouté en v83.

## v83 — beta uniquement — 2026-09-19

Teste la piste la plus solide à ce jour : remonte le buffer de réception
TLS de 4096 à 16384 octets (la taille maximale d'un enregistrement TLS,
et le "minimum sûr" que les auteurs de la librairie BearSSL utilisent
eux-mêmes par défaut). Motivé par deux échecs indépendants s'arrêtant
au même octet exact (16355, à 29 octets de 16384) sur v81/v82. IMPORTANT :
comme tout changement du mécanisme de téléchargement OTA lui-même, doit
être flashé en USB avant qu'un test OTA ne soit valide (l'horloge qui
tente le téléchargement exécute son firmware ACTUEL pendant la
tentative, pas la cible visée). Publié en beta/ uniquement.

## v82 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v81 ait une cible OTA réelle,
exerçant ainsi pour de vrai la correction clone() ajoutée en v81 (le
comptage exact d'octets devrait enfin apparaître correctement si un
échec survient).

## v81 — beta uniquement — 2026-09-19

Corrige `exact=0` malgré des octets réellement transférés (61440
confirmés écrits en flash sur l'échec précédent). Cause : HTTPClient::
begin() ne garde jamais l'objet client passé en argument, il appelle
client.clone() et travaille avec ce clone pour toute la connexion —
WiFiClientSecure::clone() fait `new WiFiClientSecure(*this)`, codé en
dur sur le type de base, donc même appelé sur CountingWiFiClientSecure
(v77) il "tranchait" l'objet et produisait un client nu sans le
compteur. Fix : clone() surchargé pour préserver la sous-classe. Publié
en beta/ uniquement.

## v80 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v79 ait une cible OTA réelle,
exerçant ainsi pour de vrai la correction de troncature du diagnostic
ajoutée en v79.

## v79 — beta uniquement — 2026-09-19

Corrige la troncature silencieuse du message d'erreur OTA : deux échecs
réels sur une horloge confirmée en v77 ont remonté `... @X/Yb` sans le
`exact=...` ajouté en v77, alors que le code l'ajoutait bien. Cause
probable : la chaîne de concaténations `String` (jusqu'à 7 allocations
temporaires) peut échouer silencieusement sur un tas fragmenté juste
après la fermeture d'une session TLS ratée — `String::concat()`
abandonne sans erreur. Remplacé par un seul `snprintf` dans un buffer
fixe (une seule allocation finale). Publié en beta/ uniquement.

## v78 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — publié pour qu'une
horloge fraîchement flashée en USB sur v77 ait une cible OTA réelle,
exerçant ainsi pour de vrai le comptage exact d'octets ajouté en v77.

## v77 — beta uniquement — 2026-09-19

Ajoute un comptage exact des octets reçus (`CountingWiFiClientSecure`,
sous-classe de `WiFiClientSecure` qui compte dans `read()`), en
complément de `lastOtaProgressBytes` (v74) qui s'est révélé arrondi au
dernier bloc flash de 4096 octets confirmé écrit (voir
`Updater::progress()`), pas la position réelle de coupure. Message
d'erreur désormais du type
`... @32768/533328b exact=35120`. Publié en beta/ uniquement.

## v76 — beta uniquement — 2026-09-19

Pur bump de version, aucun changement de code — l'horloge de test étant
déjà passée en v75 via OTA, elle se considérait "à jour" par rapport au
canal beta et ne redéclenchait plus l'écran de mise à jour au boot. v76
lui redonne une cible pour continuer à exercer le diagnostic OTA. Publié
en beta/ uniquement, racine et stable restent à v73.

## v74/v75 — rétrogradées en beta uniquement — 2026-09-19

v74 et v75 avaient été publiées directement en stable (racine + stable/ +
beta/, voir les deux entrées ci-dessous) au moment où elles ne
contenaient qu'un ajout de diagnostic à faible risque. Une fois utilisées
pour un vrai test OTA, elles se sont révélées un terrain de test actif
pour le problème Stream Read Timeout non résolu (voir project_ota_update
memory) — décision de l'utilisateur : ne pas exposer le reste de la
flotte (canal stable) à des versions encore en cours d'investigation.
`racine/` et `stable/` restaurés au binaire v73 (dernier état validé,
commit `98250a2`) ; `beta/` conservé à v75. Toute nouvelle version tant
que ce chantier est ouvert sera publiée en beta uniquement, jusqu'à
décision conjointe de promotion en stable.

## v75 — stable (racine + stable/ + beta/) — 2026-09-19

Pur bump de version, aucun changement de code — publié uniquement pour
qu'une horloge fraîchement flashée en USB sur v74 ait une cible réelle
vers laquelle tenter un OTA, et exerce ainsi pour de vrai le diagnostic
de position (octets) ajouté en v74.

## v74 — stable (racine + stable/ + beta/) — 2026-09-19

Ajoute au check-in de flotte la position atteinte (octets reçus/attendus)
au moment d'un échec OTA, en complément du message d'erreur seul. Sert à
objectiver l'hypothèse "fenêtre d'exposition" derrière les échecs
persistants Stream Read Timeout / connection lost (voir
project_ota_update memory) — ne change rien au mécanisme de
téléchargement lui-même, donc aucune amélioration de fiabilité attendue
avant la prochaine version. Publié directement en stable, pas de phase
beta.

## v73 — stable (racine + stable/ + beta/) — 2026-09-06

Persiste en EEPROM le timestamp d'entrée en mode nuit (ajouté en v72,
qui était en RAM uniquement et se perdait à chaque redémarrage). Publié
directement en stable, pas de phase beta.

## v72 — stable (racine + stable/ + beta/) — 2026-09-05

Ajoute le timestamp de dernière entrée en mode nuit au check-in de
flotte, pour que le dashboard sache si une horloge est passée en mode
nuit dans les dernières 24h (pas seulement son état instantané au
dernier check-in). Publié directement en stable, pas de phase beta.

## v71 — stable (racine + stable/ + beta/) — 2026-08-30

Corrige le clignotement de secours de la transition "Serpent (jeu)"
quand aucun chemin auto-évitant n'est trouvable (grille trop remplie) :
bascule sur la transition "Serpent" simple plutôt que d'afficher le
résultat final instantanément. Publié directement en stable, pas de
phase beta.

## v70 — stable (racine + stable/ + beta/) — 2026-08-30

Vérifie les mises à jour toutes les ~3h au lieu d'1x/jour (plus de
fenêtres de tentatives indépendantes face à un réseau instable), et
remonte au dashboard fleet un échec de simple vérification de version
(auparavant invisible). Ne change pas le mécanisme de téléchargement
lui-même. Publié directement en stable, pas de phase beta.

## v69 — stable (racine + stable/ + beta/) — 2026-08-29

Affiche la version firmware et l'ID de puce dans le portail de
configuration de l'horloge. Changement d'UI mineur, publié directement
en stable sur les trois emplacements, pas de phase beta.

## v68 — stable (racine + stable/ + beta/) — 2026-08-29

Introduit la configuration à distance (transition, bornes LDR, canal
OTA) et le mécanisme de canaux lui-même. Publié directement en stable
sur les trois emplacements (racine, `stable/`, `beta/`) — pas de phase
beta pour cette version fondatrice, puisqu'elle met en place le
mécanisme de canaux avant qu'il ne serve à quoi que ce soit.
