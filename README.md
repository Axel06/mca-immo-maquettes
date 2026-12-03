# Maquettes de page d'accueil, refonte de mcaimmo.fr

Trois maquettes HTML autonomes, créées le 3 décembre 2026, pour proposer à MCA Immo (cabinet de courtage en prêt immobilier à Mouy, Oise) la refonte de son site WordPress actuel (WPBakery + Slider Revolution, pied de page « © 2022 »).

(c) Axel Caron 2026. Proposition non contractuelle. Textes et photos : MCA Immo.

Méthode et structure reprises de Sylvain Caron (page de choix + barre jaune, voir alter-et-go-maquettes).

## Ouvrir

- `index.html` : page de choix avec les trois aperçus.
- `maquette-1-repere.html` : fidèle au site actuel, hero photo, quatre engagements, services, simulateur, expertise en 4 points, avis, équipe, rendez-vous, actualités.
- `maquette-2-simulation.html` : simulateur de mensualité en haut de page, parcours en 4 étapes, services en accordéon, zone d'intervention autour de Mouy, avis.
- `maquette-3-proximite.html` : locale et affirmée, hero jaune avec carte du cabinet (Mathieu, Aline, adresse, horaires), villes de l'Oise, services en liste, simulateur en bandeau, équipe, avis, actualités. Remplace la version « Duo » (éditoriale, jugée pas du tout adaptée le 03/12).
- `maquette-4-actuelle.html` (TEST, pas encore sur la page de choix) : look 2026 demandé par Aline, nav flottante, mosaïque de blocs arrondis avec simulateur en direct, avis qui défilent, FAQ balisée pour Google et les IA (FAQPage), Geist + Geist Mono.

Paramètres d'adresse : `?nobar=1` masque la barre jaune (captures), `?static=1` affiche tout sans animation.

## Décisions

- Palette du logo partout : bleu marine `#0a2c4e` et jaune `#ffb600`. Seules la mise en page, les polices et l'ambiance changent.
- Polices : Poppins (1, proche du site actuel), Archivo + Inter (2), Barlow Condensed + Barlow (3).
- Le simulateur remplace le bloc « Faire une estimation de votre prêt » du site actuel, qui affiche « Cette calculatrice n'est plus proposée en intégration ». Calcul fait sur la page, sans service extérieur, présenté comme indicatif.
- Témoignages : vrais avis du site, signés prénom + initiale du nom.
- Adresse à montrer au client : un mot lié à l'activité, jamais le nom de famille (règle de Sylvain). « MCA » = Mathieu Clara Accompagnement, donc pas de « clara » dans l'adresse.

## Contenu, relevé sur le site en ligne le 03/12/2026 (lecture seule)

- Accueil : accroche, 4 engagements, 4 services, expertise (Écoute, Expérience, Professionnalisme, Résultat), note 5/5 sur 267 avis, 3 actualités, horaires, adresse, téléphone.
- Qui sommes-nous : installés à Mouy depuis 2015, Mathieu Clara et Aline Effroy, 17 ans d'expertise (10 en courtage, 7 en banque), 2 pros, 98 % de concrétisation.
- Prêts immobiliers, rachat de prêts, recherche de biens (40 agents partenaires), défiscalisation (Pinel, LMNP, Censi-Bouvard), assurance emprunteur (loi Hamon, amendement Bourquin), liste des villes.
- Photos : logo, portraits de l'équipe, photos de dossiers à leur logo, images des actualités.

## Points à signaler au client (vus sur le site actuel)

- Taux de concrétisation : 92 % sur l'accueil, 98 % sur « Qui sommes-nous » et « Rachat de prêts ». Les maquettes prennent 98 %, à confirmer.
- Second numéro incomplet sur la page Rachat de prêts (« 07 86 81 25 » au lieu de « 07 86 77 81 25 »).
- Loi Pinel présentée comme active alors qu'elle a pris fin le 31/12/2024 : non reprise dans les maquettes.
- Calculatrice de prêt hors service sur l'accueil : widget Cyberprêt (plugin cyberpret-calculettes) qui affiche « Cette calculatrice n'est plus proposée en intégration » et renvoie vers cyberpret.com, un autre courtier (vérifié le 03/12/2026).

## Fichiers

- `assets/img/` : logo, portraits, photos et images d'actualités du site actuel.
- `assets/barre.css` : barre jaune inter-maquettes (reprise de Sylvain, non modifiée).
- `assets/commun.js` : barre, apparition au défilement, menu mobile, formulaires factices, simulateur.
- `apercus/` : captures 1440 px et 390 px pour l'index.

## Contrôles faits

- Captures à 1440 px et 390 px des trois maquettes et de l'index.
- Aucun tiret long dans les fichiers.
- Formulaires : rien n'est envoyé (message « Maquette : rien n'est envoyé »).
