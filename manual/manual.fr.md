# Mode d'emploi de Health-y

Health-y est un carnet pour votre santé : tension artérielle, glycémie, température, poids, oxygène sanguin et médicaments avec rappels, pour une ou plusieurs personnes. Tout reste sur votre téléphone et dans les emplacements de sauvegarde que vous choisissez.

Health-y n'est pas un dispositif médical et ne donne pas de conseils médicaux. L'application compare seulement vos chiffres à des limites. Parlez de vos valeurs à votre médecin et, en cas d'urgence, appelez le 112.

Autres langues : [English](manual.en.md) · [Deutsch](manual.de.md) · [Lëtzebuergesch](manual.lb.md) · [Italiano](manual.it.md)

## Pour commencer

### Installation et mises à jour

Health-y n'est pas sur le Play Store. Installez l'APK de la dernière version depuis la [page des versions](https://github.com/yank555-lu/health-y-releases/releases/latest). Android demande une fois si les applications de cette source peuvent être installées.

Ensuite, l'application se met à jour elle-même. Elle cherche une nouvelle version à l'ouverture et une fois par jour, et affiche une notification par version. Touchez-la pour ouvrir **Paramètres > Mises à jour et infos**, où vous la téléchargez et l'installez. Vous pouvez aussi y vérifier vous-même ou désactiver la recherche quotidienne.

### Premier démarrage

Une courte visite guidée (7 pages) explique l'essentiel. Une page montre ce qu'Android doit autoriser pour les rappels, comme les notifications et les alarmes en plein écran : touchez chaque ligne qui n'est pas encore autorisée. Vous la retrouvez à tout moment dans **Paramètres > Mises à jour et infos**.

### Les cinq onglets

| Onglet | À quoi il sert |
| --- | --- |
| Aujourd'hui | Cocher les tournées du jour, saisir une nouvelle mesure et voir celles du jour |
| Mesures | La dernière valeur de chaque type et toutes les précédentes, et les 7 derniers jours de chaque médicament |
| Tournées | Ce que vous faites ensemble à une heure de la journée, dans l'ordre |
| Médics | Vos médicaments, avec quantité, tournées et jours |
| Paramètres | Affichage, personnes, unités, rappels, sauvegardes, mises à jour |

## Saisir des mesures

Dans **Aujourd'hui**, touchez **+** et choisissez ce que vous avez mesuré. Les chiffres partent de votre dernière valeur : faites-les défiler, ou touchez-en un pour le saisir. La date et l'heure enregistrées sont celles du moment où vous touchez **Enregistrer**. Si la mesure est plus ancienne, touchez-les pour en choisir d'autres. **Maintenant** revient à l'heure actuelle. La note est facultative.

| Type | Ce que vous pouvez ajouter |
| --- | --- |
| Tension artérielle | Valeur haute et basse, pouls, quel bras ou poignet |
| Glycémie | Moment : à jeun, avant ou après un repas, au coucher. Mesurée avec : doigt, CGM (un capteur) ou laboratoire ; réglez l'habituel dans **Paramètres > Personnes** |
| Température | Endroit de la mesure, par exemple l'oreille droite ou gauche |
| Poids | |
| Oxygène sanguin | Le pouls, si vous le connaissez |

**Plusieurs mesures à la suite**, de la tension ou de la température (dans les deux oreilles, par exemple) : touchez **Mesuré à nouveau** et saisissez la suivante. Elles comptent comme une seule mesure, avec leur moyenne. Pour la température, chacune a son propre endroit : l'oreille droite est proposée pour la première, la gauche pour la deuxième. Dans **Paramètres > Unités**, choisissez l'ordre inverse ou toujours le même endroit (rien n'est alors proposé pour la première).

**Avec un tensiomètre, un thermomètre ou un oxymètre Bluetooth**, les chiffres arrivent tout seuls. Voir [Appareils de mesure](#appareils-de-mesure).

**Valeurs inhabituelles :** si un chiffre ressemble à une faute de frappe ou à la mauvaise unité, ou si l'heure est dans le futur, Health-y demande **Est-ce correct ?** avant d'enregistrer. Vous pouvez alors enregistrer quand même. Ce qui n'est pas possible du tout, comme 377 °C ou une tension basse au-dessus de la haute, ne peut pas être enregistré.

**Corriger :** touchez une mesure pour la modifier, ou supprimez-la avec la corbeille.

### Alimentation

Avec **+ > Alimentation**, vous notez ce que vous avez mangé ou bu. Le **Repas** (petit-déjeuner, déjeuner, dîner, collation ou boisson) suit l'heure ; choisissez-en un autre s'il ne convient pas. Si c'est presque toujours le même, choisissez-le dans **Paramètres > Unités**, sous **Repas proposé**. Sous **Quoi**, écrivez-le avec vos propres mots, ou choisissez avec la flèche une saisie récente. Vous pouvez aussi laisser ce champ vide.

Si vous comptez les **glucides**, activez **Noter les glucides** dans **Paramètres > Unités**. Chaque repas a alors un champ pour les grammes, et Aujourd'hui les affiche à droite.

Un repas peut aussi être une étape d'une tournée : dans **Tournées**, touchez **Ajouter**, puis **Alimentation**. Si le moment suivant a un délai, par exemple 2 heures après le repas, il compte à partir de l'heure où vous avez vraiment mangé.

## Les cartes de Mesures

**Mesures** a une carte pour tout ce que vous mesurez et pour chaque médicament que vous prenez. Ce que vous utilisez pour la première fois reçoit sa carte à la fin.

Dans les petits graphiques de la glycémie, de la température, du poids et de l'oxygène sanguin, une bande verte derrière la courbe montre la plage à respecter : votre plage cible pour la glycémie, 36,1 à 37,2 °C pour la température (habituel chez un adulte en bonne santé), 95 à 100 % pour l'oxygène sanguin (habituel avec des poumons sains), et jusqu'à 1 kg au-dessus ou en dessous de votre poids visé. Si vous êtes encore loin de votre poids visé, la bande n'apparaît pas.

La carte d'un médicament qui est dans une tournée montre les 7 derniers jours, avec la quantité prise sous chaque jour : une coche pour pris, ✕ pour ignoré, un **?** rouge pour oublié, un cercle vide pour encore à prendre aujourd'hui, et un petit point quand il n'y avait rien à prendre. Si vous ne l'avez pas pris depuis une semaine, la carte indique seulement la dernière prise. Pour un médicament au besoin, la carte montre plutôt les 6 derniers mois, avec le total pris chaque mois, et la dernière prise. Si vous préférez les jours là aussi, changez-le dans **Paramètres > Graphiques**. Touchez une carte pour voir la liste de toutes les fois où vous l'avez pris, ignoré ou oublié, par mois. Si c'était prévu pour la veille, par exemple parce que vous l'avez pris après minuit, c'est indiqué en dessous : la carte le compte au jour où c'était prévu. Touchez-y une ligne pour la corriger, ou le crayon en haut pour modifier le médicament.

Ce que mesurent votre montre et votre balance Garmin, comme le sommeil, le stress ou les pas, reçoit aussi des cartes une fois chargé. Voir [Garmin](#garmin).

**Personnaliser**, à la fin de la page, permet de choisir les cartes : − en retire une, + la remet, et ≡ sert à les faire glisser dans l'ordre voulu. Rien n'est supprimé. Chaque personne a ses propres cartes.

## Graphiques

Dans **Mesures**, la carte de chaque type de mesure montre les derniers jours en petit : 7 au départ, un mois pour le poids. La ligne grise avec le cœur, au-dessus de la tension et de l'oxygène sanguin, est le pouls. Touchez une carte pour ouvrir le grand graphique. En dessous se trouvent les moyennes, puis la valeur la plus basse et la plus haute, et toutes les mesures de la période affichée. Les moyennes sont calculées à partir des valeurs telles que vous les voyez, déjà arrondies. **ø sur 8** est la moyenne de 8 valeurs, et le petit nombre derrière une tension est le pouls. La durée affichée et ses dates restent en haut de la page quand vous la faites défiler.

- **Période :** 1 semaine, 1, 3, 6 ou 9 mois, 1 an, ou **Tout**. Les flèches permettent de remonter dans le temps et de revenir. Une courte période montre chaque mesure ; une plus longue montre des moyennes, un point par jour, par semaine, ou par 4 semaines quand elle couvre plusieurs années.
- **Avec les doigts :** écartez deux doigts pour voir moins de temps avec plus de détails, rapprochez-les pour en voir plus. Balayez vers la gauche ou la droite pour parcourir les dates.
- **Détails :** touchez un point. Ou gardez le doigt sur le graphique et faites-le glisser.
- **La tension** a un graphique pour chacune des deux valeurs, sur les couleurs de ses niveaux, et un pour le pouls. Un toucher marque la même mesure dans tous.
- **La glycémie** a deux graphiques, avec un bouton pour chacun. **Jour par jour** suit le temps ; pour les moyennes, un trait va de la valeur la plus basse à la plus haute. **Par heure** superpose tous les jours de 0:00 à 24:00, un point par mesure (ou par heure, avec la moyenne, quand il y en a beaucoup) : vous voyez à quelles heures vos valeurs sont hautes ou basses. Sous le graphique, **14 dernières mesures** montre la moyenne de vos 14 valeurs les plus récentes, et celles du matin (avant 12:00) et du reste de la journée parmi elles, quelle que soit la période affichée.
- **Les repas** figurent sous le graphique de la glycémie quand il montre une semaine ou moins, jour par jour : sous forme de points, et de couverts dès que vous zoomez sur 3 jours. Touchez-en un pour voir ce que vous avez mangé et comment votre glycémie a changé : la dernière valeur avant, jusqu'à 3 heures, et la plus proche de 2 heures après.
- **Le poids** montre votre objectif, **la température** la ligne de la fièvre (38 °C) et, sous le graphique, aussi la moyenne du matin (avant 12:00) et du reste de la journée. Chaque poids et chaque température indique la différence avec la mesure précédente, p. ex. ↓ 0,4, aussi sous **Aujourd'hui**.
- **Capteur de glycémie** montre ce qu'un FreeStyle Libre a noté, une fois [importé](#importer-depuis-libreview) : pour chaque jour la moyenne, avec une barre de la valeur la plus basse à la plus haute. En dessous se trouve la courbe du jour que vous avez touché, avec un point toutes les 5 minutes ; pour une période plus longue, vous choisissez avec **Jour** ou **Moyenne** si c'est un seul jour, d'abord le dernier de la semaine touchée, ou la moyenne de ces jours. **Mes propres mesures en points** place sur la courbe ce que vous avez noté vous-même, pour comparer. Ce que vous avez noté ce jour-là sous **Alimentation** a une ligne et des couverts à son heure : touchez les couverts pour voir ce que vous avez mangé et comment la valeur a changé. Les repas à moins de 45 minutes d'intervalle partagent les mêmes couverts, et un toucher les montre tous. La valeur la plus haute du jour et celle de chaque autre pic net sont écrites au-dessus, aussi sur les graphiques du pouls et de la Body Battery au fil de la journée, mais pas pour la moyenne de plusieurs jours. Faites glisser cette courbe vers la droite pour le jour précédent, vers la gauche pour le jour suivant. Touchez la date pour choisir un jour dans le calendrier. La bande verte va de 70 à 180 mg/dL (3,9 à 10,0 mmol/L), la plage habituelle pour les capteurs, tant que vous n'en réglez pas une vous-même. Au-dessus, le graphique devient orange, puis rouge, et rouge en dessous ; vous pouvez changer ces [limites](#capteur-de-glycémie). Les cases montrent la part du temps passée dedans, en dessous et au-dessus. En dessous figurent la **variabilité** (à quel point les valeurs montent et descendent : l'écart type en pourcentage de la moyenne ; l'objectif habituel est de 36 % au plus) et le **GMI**, une estimation de l'HbA1c à partir de la moyenne. Ces valeurs ne figurent ni dans **Aujourd'hui**, ni dans la liste de vos mesures, ni dans leurs moyennes. Deux boutons changent de graphique : **Jour par jour** est celui décrit ici. **Par heure** superpose tous les jours de la période de 0:00 à 24:00 ; vous voyez ainsi à quelles heures vos valeurs sont hautes ou basses. Jusqu'à 14 jours, chaque jour a sa propre ligne fine ; au-delà, une bande foncée contient la moitié centrale des valeurs et une bande claire 8 valeurs sur 10. La ligne forte est la moyenne. Touchez le graphique pour voir les valeurs à cette heure. Au-delà de 300 mesures personnelles, les points montrent la moyenne de chaque heure.
- **Garmin** donne une valeur par jour. **Le sommeil** est une barre par nuit avec le temps de chaque phase (profond, léger, REM, éveillé) ; en dessous, deux rangées de cases montrent les moyennes, les heures au lit, le score et le temps de chaque phase. Une nuit appartient au jour où elle se termine ; la carte et la ligne sous le graphique donnent donc les deux dates, comme pour la VFC. La ligne sur les barres est votre objectif de chaque nuit ; le temps éveillé, tout en haut, ne compte pas. **Le stress** a les couleurs de ses niveaux, et des cases pour le temps passé dans chacun. Pour la Body Battery et l'oxymétrie, un trait descend jusqu'à la valeur la plus basse du jour. Les pas, les étages et l'hydratation montrent l'objectif fixé chez Garmin. Sur les pages de la **Body Battery** et du **Pouls au repos**, un deuxième graphique montre l'évolution de la Body Battery ou du pouls au fil de la journée. Touchez un jour, sur le graphique au-dessus ou dans la liste, pour voir sa courbe ; pour une période plus longue, vous choisissez avec **Jour** ou **Moyenne** si c'est un seul jour, d'abord le dernier de la semaine touchée, ou la moyenne de ces jours. Touchez la courbe pour voir la valeur à cette heure. Faites glisser cette courbe vers la droite pour le jour précédent, vers la gauche pour le jour suivant. Touchez la date pour choisir un jour dans le calendrier. Les cartes en montrent aussi une partie : une zone verte pour un stress faible, pour votre VFC habituelle et pour une SpO₂ à partir de 95 %, et une ligne à l'objectif pour le sommeil, les boissons, les pas et les étages. La carte de la **Body Battery** montre en grand la dernière valeur avec son heure, et en dessous la plus haute et la plus basse du jour.
- **Tournez le téléphone sur le côté** et le graphique remplit l'écran.

Dans **Paramètres > Graphiques**, vous réglez la période pour chaque type de mesure : une fois pour le petit graphique sur la carte, une fois pour le grand à l'ouverture. Les changements faits sur le graphique ne durent que jusqu'à ce que vous quittiez la page. Ce qui vient [de Garmin](#garmin) y figure aussi, un par un, dès que vous avez enregistré une clé et tant que c'est coché dans **Paramètres > Garmin**. Les cartes du capteur de glycémie, du pouls et de la Body Battery peuvent aussi montrer les dernières **24 heures**, valeur par valeur jusqu'à la plus récente.

## Médicaments et tournées

Une **tournée**, c'est ce que vous prenez et mesurez ensemble à un moment de la journée, par exemple Matin, toujours dans le même ordre.

### Mise en place

1. Dans **Tournées**, touchez **Matin, Midi, Soir** pour commencer avec les trois habituelles, ou **+** pour la vôtre.
2. Dans **Médics**, touchez **+** et saisissez le nom, le dosage et la forme. Avec **Ajouter à une tournée**, choisissez la tournée, le moment (par exemple **Tout d'abord** ou **Avant le repas**) et la quantité. Ajoutez-le à autant de tournées qu'il faut.
3. Choisissez les **Jours** : tous les jours de la tournée, certains jours de la semaine ou tous les quelques jours, par exemple tous les 2 jours à partir d'une date. S'ils ne sont pas les mêmes dans chaque tournée, cochez **Des jours différents pour chaque tournée**.
4. De retour dans **Tournées**, touchez le crayon d'une tournée pour tout mettre dans l'ordre et y ajouter ce que vous mesurez avec **Ajouter**. Les médicaments peuvent aussi s'ajouter là.

La page **Tournées** montre vos tournées repliées, avec ce qui est au programme dans chacune. Touchez-en une pour voir son contenu. Les médicaments en pause ou terminés n'y figurent pas ; avec **Afficher les arrêtés** en haut, ils apparaissent en gris et sans numéro.

| Dans une tournée | Ce que ça fait |
| --- | --- |
| Heure | Quand elle commence. **Une autre heure le week-end** en fixe une seconde pour samedi et dimanche, et si vous voulez pour les jours fériés (**Paramètres > Rappels**) |
| Jours de la semaine | Les jours où la tournée a lieu |
| Rappel | Voir plus bas |
| Ordre | Faites glisser ≡ pour déplacer un élément, aussi vers un autre moment. Tenu au bord de l'écran, il fait défiler la page. Touchez-le pour changer la quantité et les jours : tous les jours, certains jours de la semaine ou tous les quelques jours. Pour la glycémie, vous réglez aussi le **moment**, par exemple à jeun ; au départ, il suit le moment de la tournée |
| Moments | Facultatifs : une nouvelle tournée liste simplement ce que vous ajoutez. **Ajouter un moment** la divise. Les trois tournées habituelles commencent avec **Tout d'abord**, **Avant le repas**, **Pendant le repas** et **Après le repas**. Avec ⋮, vous en renommez, déplacez ou retirez un ; ce qu'il contenait passe au moment précédent, du premier, à **Sans moment**. Celui-ci est toujours en haut, pour ce qui n'appartient à aucun moment ; sans autre moment, la tournée est une simple liste. **Ajouter un moment** accepte un nom à vous ou un de la liste |
| Rappel d'un moment | Avec le moment précédent, ou un certain temps après qu'il est fait, p. ex. 2 heures après le repas. Le délai s'affiche alors derrière son nom, par exemple **(+2 h)** |

Un élément qui a sa propre heure est simplement une tournée avec un seul élément.

Les modifications d'une tournée comptent à partir d'aujourd'hui, même si son heure est passée : ce que vous ajoutez apparaît tout de suite dans **Aujourd'hui**. Les jours passés gardent ce qui était prévu.

### Médicaments

- **Médics** a trois groupes : **Actifs**, ce qui est dans une tournée ; **Au besoin**, ce qui n'est dans aucune (avec un bouton **Prendre**) ; **Inactifs**, ce qui est en pause ou terminé.
- **Je ne le prends pas en ce moment** met un médicament en pause : il garde ses tournées et ses quantités, mais à partir d'aujourd'hui il n'est plus prévu et ne vous rappelle rien. Décochez pour reprendre. Un éventuel dernier jour ne change pas.
- Une prise en plus d'un médicament d'une tournée se note avec **+** dans **Aujourd'hui**.
- Pour noter un médicament pris hors tournée, touchez **+** dans **Aujourd'hui**, puis **Médicaments**. Choisissez ce que vous avez pris, puis **Ajouter un médicament** pour un autre ; la quantité, l'heure et une note peuvent être modifiées. La liste a les mêmes groupes que **Médics**, avec ceux pris au besoin en premier et ceux en pause ou terminés à la fin ; noter une prise ne les rend pas actifs.
- **Stock** est ce qu'il reste. Il baisse à chaque prise. Health-y prévient une fois quand il reste moins d'une semaine. Laissez le champ vide si vous ne voulez pas compter.
- **Date de début** et **Pendant … jours** servent à un traitement limité dans le temps. S'il n'est pas pris tous les jours, le nombre compte les prises. S'il est dans plusieurs tournées par jour, **Le premier jour** indique combien de prises il reste ce jour-là (toujours les dernières), et **Compter** si le nombre désigne des jours ou des prises : 6 prises, deux fois par jour à partir de ce soir, se terminent un matin. La fin est affichée en dessous. Sans nombre, il n'y a pas de fin ; **Arrêter après aujourd'hui** y met fin. Après son dernier jour, un médicament passe sous **Inactifs** et garde son passé.
- Supprimer un médicament le retire aussi de tous les jours passés.

### Au fil de la journée

**Aujourd'hui** montre les tournées du jour. La prochaine chose à faire porte la mention « suivant ». Tout ce qui est en retard est mis en évidence, puis passe en rouge avec la mention « oublié » après 4 heures ; vous pouvez toujours le saisir. Il en va de même pour un moment avec un délai qui n'a pas pu commencer, avec ce délai après le précédent. Une fois le précédent fait, le délai compte à partir de là. Le nombre d'heures se change dans **Paramètres > Rappels**. Touchez une ligne pour la prendre ou la saisir. Une page s'ouvre pour confirmer, puis vous revenez à Aujourd'hui. L'heure enregistrée est toujours celle où vous confirmez, pas l'heure prévue, sauf si vous en choisissez une autre. Une glycémie saisie depuis une tournée sait déjà si elle est à jeun, avant ou après le repas, comme réglé dans la tournée.

Par défaut, Aujourd'hui passe au jour suivant à minuit. Si vos soirées sont longues, réglez **Nouveau jour à partir de** dans **Paramètres > Rappels**, à la minute près et jusqu'à 06:00 : jusque-là, Aujourd'hui, le widget et les cartes des médicaments restent sur la veille, et ce que vous prenez, mesurez ou mangez après minuit y figure, avec son heure réelle. Une tournée avant cette heure, par exemple à 01:00, est alors la dernière de la veille, après celle de 23:00, et suit le jour de la semaine de la veille ; son rappel arrive à l'heure. Les graphiques, les exports et la liste des prises d'un médicament gardent les dates du calendrier. Si vous choisissez un pays sous **Jours fériés** dans **Paramètres > Rappels**, ses jours fériés comptent comme week-end : les tournées et la récupération quotidienne de Garmin suivent alors leur heure du week-end, si elles en ont une. Le jour de la semaine reste le même : une tournée prévue seulement le lundi a aussi lieu le lundi de Pâques. Ce sont les jours fériés de tout le pays, pas ceux d'une seule région ; l'app les connaît environ dix ans à l'avance, sans aller en ligne. Là où ils dépendent de la lune, ils peuvent être décalés d'un jour.

Les médicaments d'un même moment de la tournée se confirment ensemble. Décochez ce que vous n'avez pas pris : cela reste ouvert. Touchez une quantité pour la changer juste pour cette fois, et ajoutez une note si vous voulez. **Ignorer** laisse un élément de côté, **Plus tard** reporte le rappel ; Aujourd'hui montre alors quand il revient.

Ce qui est fait affiche sa valeur ou une coche (pour la tension, le petit nombre derrière est le pouls : **125/75 58**), ce qui est ignoré un ✕ et ce qui est oublié un **?** rouge. Une mesure ajoutée avec **+** ou importée coche la même mesure d'une tournée si elle a été faite à moins de 3 heures de l'heure prévue, la plus proche d'abord. Toutes les autres figurent en dessous, sous **Mesuré aussi**. Il en va de même pour l'alimentation : un déjeuner ajouté avec **+** coche le déjeuner prévu. Une fois que c'est fait, touchez la ligne pour **Changer l'heure** et **Annuler cette saisie**. Gardez le doigt sur une mesure pour ouvrir son grand graphique, ou sur un médicament pour voir quand vous l'avez pris. Pour la glycémie, c'est le graphique du capteur qui s'ouvre s'il a des valeurs pour ce jour. Un jour avec des éléments passés compte comme en ordre.

Les cercles en haut sont les jours. Faites-les défiler aussi loin que vous voulez, en arrière ou en avant, ou touchez le mois (ou maintenez un jour appuyé) pour choisir une date. **Aujourd'hui**, à côté du mois, vous ramène. Pour les jours passés, l'anneau montre quelle part du plan a été faite ; un jour complet est rempli en vert, et s'il manque quelque chose, en rouge (ce que vous avez ignoré exprès ne compte pas). Le jour même passe en rouge dès que quelque chose compte comme oublié, jusqu'à ce que vous le saisissiez ou le passiez. Touchez un jour pour le voir ou pour compléter ce qui manque. Les jours à venir montrent ce qui est prévu, à titre d'aperçu seulement.

### Rappels

| Rappel | Ce qu'il fait |
| --- | --- |
| Pas de rappel | La tournée apparaît seulement dans Aujourd'hui |
| Normal | Une notification |
| Insistant | Revient toutes les 5 minutes jusqu'à votre réponse, pendant une heure au plus (réglage de départ). C'est chaque fois une nouvelle notification : une montre vibre donc aussi à nouveau |
| Alarme | Comme Insistant, mais sonne comme un réveil et remplit l'écran, même si le téléphone est verrouillé |

Le rappel indique l'heure de son étape : pour un moment avec un délai, c'est sa propre heure, pas celle de la tournée. Répondez avec **Confirmer** (coche tous les médicaments de la liste, pris maintenant), **Plus tard** (revient dans 30 minutes ; modifiable dans **Paramètres > Rappels**) ou **Ignorer**. S'il n'y a que des mesures, **Saisir** ouvre la page pour la valeur. Touchez la notification pour ouvrir Aujourd'hui.

Dans **Paramètres > Rappels**, vous changez ces durées, choisissez les sons et essayez chaque type. Les rappels insistants et les alarmes s'arrêtent après la durée choisie, de 30 minutes à 8 heures. Avec **Jamais**, ils continuent jusqu'à votre réponse, mais un jour au plus : le suivant arrive alors. Un essai arrive après un compte à rebours de 10 secondes, le temps de verrouiller le téléphone. Si Android bloque quelque chose, par exemple les notifications, la page le dit : touchez la ligne pour l'autoriser. Sur un téléphone verrouillé, les noms sont masqués, sauf si vous désactivez **Masquer les noms sur l'écran verrouillé**. Pendant que vous utilisez le téléphone, une alarme apparaît comme une notification qui sonne en haut de l'écran ; activez **Alarmes toujours en plein écran** pour qu'elle remplisse l'écran là aussi. Android demande pour cela d'autoriser Health-y à s'afficher par-dessus les autres applis. Si l'interrupteur y est grisé, ouvrez d'abord la page d'Android sur l'app (maintenez l'icône de Health-y, puis **Infos sur l'appli**) et choisissez **Autoriser les paramètres restreints** dans le menu à trois points.

Les rappels continuent tout seuls après un redémarrage, une mise à jour de l'application ou un changement de fuseau horaire. Un rappel encore affiché revient aussitôt, sans son.

### Médics pour un voyage

**Médics pour un voyage** est une carte dans **Mesures**, et la valise en haut de **Médics**. Choisissez le jour du départ et celui du retour : la liste montre tous les médicaments nécessaires et la quantité de chacun, ces deux jours compris. Ce que vous avez déjà coché aujourd'hui n'est pas compté. Si vous suivez le stock d'un médicament, l'app indique aussi quand il ne suffira pas, en tenant compte de ce que vous prendrez encore avant le départ. Les médicaments au besoin sont listés sans quantité, car vous seul savez combien en emporter. La carte peut être retirée avec **Personnaliser**.

## Revoir ses mesures

L'onglet **Mesures** montre la dernière valeur de chaque type. Touchez-en une pour voir toutes ses mesures, les plus récentes d'abord, et ajoutez-en une avec **+**.

## Plusieurs personnes

Ajoutez des personnes dans **Paramètres > Personnes**. Chacune a un nom, une couleur, ses propres mesures et ses propres plages cibles. L'**Endroit habituel pour la tension** (bras ou poignet) et le **Côté habituel pour la tension** sont préremplis pour chaque nouvelle mesure. **Glycémie habituellement mesurée avec** l'est aussi. Dès qu'il y en a deux, un bouton avec le nom de la personne apparaît en haut : touchez-le pour changer. En modifiant une mesure, vous pouvez aussi l'attribuer à la bonne personne.

Supprimer une personne supprime aussi toutes ses mesures et tous ses médicaments.

## Plages cibles

Dans **Paramètres > Personnes**, touchez une personne et saisissez les limites qu'on vous a données, par exemple votre médecin : pour la tension haute et basse, pour la glycémie et pour la glycémie après un repas. Un champ vide signifie : pas de limite.

- **La glycémie** n'est comparée qu'à vos propres limites. **Dans la cible** n'apparaît que si les deux limites sont définies. La plage après un repas sert aux mesures marquées « après un repas » ; si elle est vide, la plage générale compte. Les limites elles-mêmes sont encore dans la cible.
- **La tension** a trois limites pour chacun des deux chiffres, ce qui donne quatre niveaux : **Bas** jusqu'à sa limite comprise (≤), **Élevé** et **Haut** au-dessus de la leur (>), et **Normal** entre les deux. Vous pouvez n'en remplir que certaines. Là où vous laissez **Élevé** ou **Haut** vide, ce sont les limites européennes pour les mesures à domicile qui comptent, affichées en gris dans le champ : élevée à partir de 120/70, haute à partir de 135/85. Il n'y en a pas pour les valeurs basses. Le moins bon des deux chiffres compte.
- **Le poids** peut avoir un objectif ; l'onglet Mesures montre l'écart.
- **Objectif de sommeil** existe avec [Garmin](#garmin). **De Garmin** est ce qu'il calcule pour chaque nuit, en général de 7 à 9 heures. Ou choisissez une durée, la même pour toutes les nuits ; celle de Garmin apparaît alors comme un petit point sur chaque barre.
- **La température** et **l'oxygène sanguin** ne sont pas évalués.

## Paramètres

| Paramètre | Ce qu'il fait |
| --- | --- |
| Affichage | Thème (clair, sombre, noir), couleurs du fond d'écran ou couleur d'accentuation au choix (toute faite, ou n'importe laquelle avec **Personnalisée…**), langue, format de date, orientation |
| Personnes | Les personnes et leurs plages cibles |
| Unités | mg/dL ou mmol/L, °C ou °F, kg ou lb. Vous pouvez changer à tout moment ; les mesures sont converties. C'est aussi ici que vous activez les glucides pour l'alimentation et choisissez le repas proposé |
| Graphiques | Pour chaque type de mesure, la période de la carte dans Mesures et celle du grand graphique à l'ouverture, le graphique de glycémie affiché en premier, et si les médicaments au besoin montrent les jours ou les mois |
| Rappels | Comment ils se répètent, ce qu'ils montrent, quand commence un nouveau jour, le pays dont les jours fériés comptent comme week-end, et un essai |
| Verrouillage et widget | Qui peut ouvrir l'app, ce qu'on peut y modifier, et ce que montre l'écran d'accueil. Voir plus bas |
| Garmin | Reprend ce que mesurent votre montre et votre balance Garmin. Voir plus bas |
| Capteur de glycémie | Récupère tout seul les valeurs d'un FreeStyle Libre depuis LibreLinkUp ou les reprend d'un fichier ; limites pour leurs couleurs. Voir plus bas |
| Appareils de mesure | Reprend les valeurs directement de tensiomètres, de thermomètres et d'oxymètres Bluetooth. Voir plus bas |
| Exporter | Le rapport pour le médecin (PDF), ou toutes les données dans un fichier pour d'autres programmes. Voir plus bas |
| Importer et supprimer | Reprend des mesures d'un fichier Excel, ou les supprime toutes. Voir plus bas |
| Sauvegardes | Voir plus bas |
| Mises à jour et infos | Recherche de mises à jour, notifications, visite guidée, ce mode d'emploi, À propos |

### Verrouillage et widget

Avec **Verrouiller l'app**, Health-y ne s'ouvre qu'avec votre doigt, votre visage ou le code du téléphone, demandés par Android. Quand vous quittez l'app, elle se reverrouille après le temps choisi, 1 minute au départ. Ce que vous étiez en train de saisir est toujours là après le déverrouillage. La liste des apps récentes n'en montre pas d'image non plus (avant Android 13, les captures d'écran sont alors impossibles aussi). Le téléphone doit avoir son propre verrouillage d'écran. Cela vous est demandé une fois pour l'activer, et une fois pour le désactiver. Les rappels et leurs boutons continuent de fonctionner sans déverrouiller.

Avec **Seulement Aujourd'hui et Mesures**, Health-y est en **mode verrouillé**. Il est fait pour un téléphone où tout est réglé et où personne ne doit rien changer par accident. Vous pouvez toujours cocher, saisir et corriger dans **Aujourd'hui** et **Mesures**, et consulter les médicaments pour un voyage, mais les tournées, la liste des médicaments et **Personnaliser** ont disparu. Le reste est derrière le cadenas en haut à droite : maintenez-le jusqu'à ce qu'il s'ouvre, puis touchez-le dans les 3 secondes. Toute l'app est alors là, paramètres compris, et le cadenas reste ouvert. Touchez-le pour reverrouiller. Il se ferme aussi tout seul : avec le verrouillage de l'app, ou sans celui-ci après 5 minutes hors de l'app, et toujours après un redémarrage. Une valeur en cours de saisie reste. Quand vous activez le mode, le cadenas est encore ouvert et vous pouvez continuer à tout régler : touchez-le pour commencer, ou laissez-le se fermer tout seul. Pour désactiver le mode verrouillé, ouvrez le cadenas et allez dans **Paramètres**. Toucher la notification d'une nouvelle version ouvre toujours la mise à jour ; celles des sauvegardes et de Garmin n'ouvrent qu'**Aujourd'hui**. Contrairement au verrouillage de l'app, ce mode ne demande pas de code : il protège des accidents, pas des autres personnes. Si vous voulez qu'il le demande, activez **Déverrouiller avec le doigt ou le code**, sous les modes dès que l'un d'eux est activé. Maintenir le cadenas demande alors aussitôt votre doigt, votre visage ou le code du téléphone, au lieu de le toucher. Le téléphone doit avoir son propre verrouillage d'écran. Cela vous est demandé une fois pour l'activer, et une fois pour le désactiver.

Le **mode facile** va plus loin, pour quelqu'un qui n'est pas à l'aise avec les apps. Il comprend le mode verrouillé et ne montre qu'une page : ce qu'il faut faire maintenant, en grand. Pour les médicaments, il y a **Tout est pris**, ou **Pas tout pris** pour cocher ceux qui l'ont été ; les autres restent ouverts, ou vous choisissez **Ignorer le reste**. Avant d'ignorer quelque chose, la page demande confirmation. Les valeurs se saisissent avec de grandes touches, l'une après l'autre avec **Suivant** ; un nombre impossible, comme 1132 avec un chiffre de trop, est refusé. Un repas se confirme en touchant **Mangé**. La suite vient toute seule. Ce qui a été oublié vient en premier, en rouge. Si vous répondez que c'est pris, mangé ou mesuré, choisissez entre **À l'instant** et l'heure prévue. **Annuler** reprend la dernière réponse pendant 5 minutes. Quand il n'y a rien à faire, la page le dit, avec l'heure de la prochaine tournée. **Le faire dès maintenant** l'ouvre avant l'heure (**Retour** la referme), et **Déjà fait aujourd'hui** montre la journée avec les valeurs mesurées. Pour une tension ou une température, **Mesurer encore** en ajoute une, et **Retour** l'enlève. Le mode facile montre toujours les chiffres vus sur l'appareil ; la moyenne de plusieurs mesures n'est que dans les pages normales. Pour mesurer quelque chose entre-temps, touchez **+** en haut et choisissez quoi. Une erreur ? Dans **Déjà fait aujourd'hui**, touchez la ligne. **Modifier** permet de ressaisir une valeur, **Retirer** l'enlève. Ce qui fait partie d'une tournée est alors de nouveau à faire, et ce qui figure sous **Mesuré aussi** est supprimé. La page demande d'abord confirmation. Les médicaments à la demande ne peuvent pas être saisis en mode facile. Pour tout le reste, ouvrez le cadenas : toute l'app s'affiche, et la page facile revient quand il se ferme.

Le **widget** sur l'écran d'accueil existe en quatre styles : avec un anneau qui montre ce qui est déjà fait, en ligne avec toutes les tournées du jour, avec la journée de haut en bas, ou avec l'heure en grand sur votre couleur. Chacun montre la prochaine tournée du jour, son contenu, ce qui a été oublié et ce qui vient ensuite. Comme sous **Aujourd'hui**, ce qui est en retard est sur fond de votre couleur, et ce qui a été oublié est en rouge. La ligne colorée va jusqu'à la tournée dont c'est le tour, dès que la précédente est complète. Agrandissez-le pour en voir plus. La journée de haut en bas peut occuper toute la hauteur de l'écran : plus elle est haute, plus de tournées montrent leur contenu. Si tout n'y tient pas, vous pouvez la faire défiler, et elle commence à la prochaine tournée (à partir d'Android 12). Ce qui a été mesuré y figure avec sa valeur, colorée selon vos plages : vert, jaune, rouge, ou bleu si elle est trop basse. Ce que vous avez ignoré porte un ✕ rouge. Touchez-le pour ouvrir **Aujourd'hui**. Ajoutez-le avec **Ajouter à l'écran d'accueil** et le style de votre choix, ou en gardant le doigt sur l'écran d'accueil. S'il y a plusieurs personnes, il montre à qui est la tournée.

Sans **Montrer le contenu de la tournée**, le widget ne montre que l'heure, la tournée et ce qui reste. Activer le verrouillage désactive aussi cette option ; vous pouvez la réactiver.

### Exporter

**Paramètres > Exporter** crée un fichier à enregistrer ou à partager. Choisissez d'abord le **Format** : le rapport pour le médecin en PDF, ou les données pour d'autres programmes. Choisissez ensuite la personne, la **Période** et la **Langue**, puis touchez **Enregistrer**, qui demande où mettre le fichier, ou **Partager**, qui le donne à une autre app, par exemple le courrier.

La langue peut être celle de la personne qui reçoit le fichier, comme votre médecin : elle ne change pas celle de l'app. Ce que vous avez écrit vous-même, comme les noms des médicaments, reste tel quel. Vos notes ne figurent dans le fichier que si vous cochez **Inclure mes notes**, et l'alimentation que si vous cochez **Inclure l'alimentation**. Chaque type de mesure a sa propre case, toutes cochées au départ, et le **Capteur de glycémie** aussi. Pour les médicaments, il y en a deux : **Dans les tournées**, et **Au besoin** pour ce que vous avez pris sans tournée. Ce qui vient de Garmin a aussi une case pour chaque type, comme **Sommeil** ou **Stress**. Seul ce dont il y a des données figure dans la liste. Pour le pouls, la Body Battery et le capteur, les fichiers pour d'autres programmes contiennent aussi la moyenne de chaque heure. L'app retient ces choix.

#### Rapport pour le médecin (PDF)

Le rapport concerne une seule personne. Pour chaque type de mesure de la période, il montre :

- les moyennes, ainsi que la valeur la plus basse et la plus haute ; pour la tension aussi celles du matin et de l'après-midi, pour la glycémie aussi celles de chaque moment, par exemple à jeun
- combien de mesures sont basses, dans la cible, élevées ou hautes, et les limites auxquelles elles sont comparées
- les graphiques ; la glycémie aussi par heure de la journée

Le **Capteur de glycémie**, s'il est coché, a deux pages à lui, avec ce que les médecins connaissent des rapports de LibreView. La première donne le temps dans chaque plage avec les objectifs habituels, la moyenne, le GMI, la variabilité, la part du temps où le capteur était actif, et la courbe par heure. La seconde donne le graphique jour par jour, les chiffres de la nuit au soir, et une petite courbe pour chacun des 14 derniers jours. Si vous avez réglé vos propres limites, les objectifs des plages n'y figurent pas. Vient ensuite ce que vous incluez de Garmin : pour chaque type, la moyenne, la valeur la plus basse et la plus haute, et le graphique. Si vous l'incluez, ce que vous avez mangé suit, jour par jour. À la fin viennent les médicaments, s'ils sont cochés : lesquels, quand et combien, et combien des prises prévues ont été faites pendant cette période.

#### Toutes les données

Les autres formats contiennent les mesures, les médicaments, les tournées, les prises, et les personnes avec leurs plages cibles, pour une personne ou pour **Tout le monde**. La période vaut pour les mesures et les prises :

| Format | Ce que vous obtenez |
| --- | --- |
| Excel, LibreOffice | Un fichier avec une feuille par type de données. Les dates, heures et nombres sont de vrais nombres : vous pouvez trier et calculer |
| CSV | Un zip avec un fichier par type de données, avec virgules et point décimal |
| JSON | Un seul fichier avec tout, pour les programmeurs ; les noms y sont les mêmes dans toutes les langues |

Les valeurs sont dans les unités réglées dans l'app.

Les fichiers ne sont pas chiffrés : toute personne qui en obtient un peut le lire. Ils ne peuvent pas non plus être restaurés ; pour cela, faites une sauvegarde.

### Importer depuis Excel

**Paramètres > Importer et supprimer** reprend ce que vous avez mesuré jusqu'ici d'un fichier Excel (.xlsx) ou CSV avec une ligne par date et heure.

1. Touchez **Choisir un fichier**. S'il y a plusieurs personnes, choisissez d'abord à qui sont les valeurs.
2. Vérifiez les **Colonnes**. Elles sont reconnues à leurs titres ; corrigez ce qui ne va pas. Les colonnes calculées, comme les moyennes, ne sont pas nécessaires. Une **Note** est reprise pour chaque mesure de sa ligne.
3. Pour la glycémie, vous pouvez choisir ce qui est noté pour les valeurs avant et après midi, par exemple **À jeun**. Sinon, rien n'est noté. Vous pouvez aussi choisir avec quoi elles ont été mesurées.
4. **Trouvé** montre combien il y a de valeurs de chaque type, de quand à quand, et la plus basse et la plus haute. Les valeurs impossibles sont laissées de côté : touchez la ligne rouge pour voir dans quelles lignes elles se trouvent. Les lignes sans heure comptent comme 12:00 et sont aussi indiquées.
5. Touchez **Importer**. C'est seulement là que les mesures sont enregistrées.

Vous pouvez réimporter le même fichier à tout moment : ce qui est déjà dans l'app à la même minute est ignoré. Vous pouvez donc corriger dans Excel une valeur laissée de côté et réimporter.

Les unités sont reconnues à la grandeur des valeurs (mg/dL ou mmol/L, °C ou °F). Le poids est pris dans l'unité réglée dans l'app.

### Supprimer toutes les mesures

Sur la même page, **Tout supprimer** enlève toutes les mesures d'une personne : tension, glycémie, température, poids et oxygène sanguin. Par sécurité, il faut taper **oui**. Seule une sauvegarde les ramène. Les poids venant de Garmin sont chargés à nouveau, tant que c'est activé. Les tournées et les médicaments restent ; les mesures prévues réapparaissent comme ouvertes. Les valeurs d'un capteur restent ; elles ont leur propre bouton sous **Paramètres > Capteur de glycémie**.

## Garmin

Si vous avez une montre ou une balance Garmin, Health-y peut reprendre ce qu'elles mesurent et le garder comme votre propre copie, sur le téléphone et dans vos sauvegardes. L'application ne fait que lire et ne change rien chez Garmin.

### La clé

Il vous faut votre propre clé de Garmin. Elle est gratuite, et chaque personne a besoin de la sienne.

1. Dans **Paramètres > Garmin**, touchez **Créer une clé chez Garmin**. Votre navigateur ouvre la bonne page. Connectez-vous et créez une clé.
2. Copiez la clé et collez-la dans **Clé**. Garmin ne l'affiche qu'une fois.
3. Sous **Clé valable jusqu'au**, saisissez la date affichée par Garmin, puis touchez **Enregistrer**.

La clé reste chiffrée, sur ce téléphone et dans les sauvegardes chiffrées. Elle est valable un an au plus. Health-y vous prévient 14 jours et 3 jours avant la fin (7 et 3 jours pour une clé valable un mois), et quand Garmin ne l'accepte plus. Créez-en alors une nouvelle et saisissez-la avec le crayon : tout ce qui est déjà chargé reste.

### Ce qui est chargé

Cochez ce que vous voulez, chaque type séparément :

| Type | Ce que vous voyez |
| --- | --- |
| Sommeil | La durée, le temps de chaque phase, au lit de quand à quand, le score et le sommeil qu'il vous fallait |
| Stress | La moyenne du jour, la valeur la plus haute, et le temps à chaque niveau |
| Body Battery | La valeur la plus haute et la plus basse, chargé et utilisé, et l'évolution au fil de la journée |
| Pouls au repos | Aussi le pouls le plus bas et le plus haut du jour, et l'évolution du pouls au fil de la journée. Ce que vous avez noté sous **Alimentation** y a une ligne et des couverts : touchez les couverts pour voir ce que vous avez mangé, et la moyenne du pouls dans l'heure avant et les 2 heures après |
| Variabilité cardiaque (VFC) | La moyenne de la nuit, celle de 7 jours, et votre plage habituelle. La zone verte du graphique la suit ; vous voyez ainsi comment elle évolue avec le temps |
| Oxygène dans le sang (SpO₂) | La moyenne et la valeur la plus basse |
| Respiration | Respirations par minute, avec la valeur la plus basse et la plus haute |
| Hydratation | Ce que vous avez saisi chez Garmin, et votre objectif |
| Pas | Aussi la distance, les calories actives et les minutes d'effort |
| Étages montés | Aussi les étages descendus, et votre objectif |
| Masse grasse | D'une balance Garmin, aussi l'eau, les muscles et les os |
| Poids | D'une balance Garmin. Il rejoint vos autres poids ; un poids de même valeur ce jour-là n'est pas ajouté deux fois |

Il y a une valeur par jour. Seuls le pouls et la Body Battery ont aussi une courbe au fil de la journée, avec un point toutes les 5 et toutes les 15 minutes ; Garmin n'en donne pas pour le stress. Sauf pour le sommeil, la VFC et la Body Battery, un jour est chargé une fois terminé. La Body Battery du jour est aussi chargée quand vous ouvrez **Mesures**, au plus toutes les 15 minutes. Elle est seulement aussi récente que ce que votre montre a transmis en dernier à Garmin Connect. Seul ce que votre montre ou votre balance mesure peut s'y trouver. Les activités, comme la course, ne sont pas chargées.

Si vous décochez un type, il n'est plus chargé et n'a plus de carte dans **Mesures**. Ce qui est déjà là reste enregistré et réapparaît dès que vous le cochez.

### Quand c'est chargé

**Récupérer les nouvelles données chaque jour** le fait une fois par jour, à 11:00 au départ, pour que la nuit y soit. **Une autre heure le week-end** en fixe une deuxième pour le samedi et le dimanche, par exemple si vous dormez plus longtemps ces jours-là. **Récupérer maintenant** le fait tout de suite. Le bouton en haut à droite de la page d'une de ces valeurs, comme **Sommeil**, fait la même chose. Si vous avez déjà récupéré les données ce jour-là, la récupération quotidienne n'a pas lieu, sauf si le sommeil de la nuit manque encore. Les derniers jours sont redemandés à chaque fois, car Garmin les corrige parfois.

Vous venez de vous peser ? Quand vous saisissez un poids, aussi depuis une tournée, **Récupérer de Garmin** demande tout de suite le poids d'aujourd'hui et le remplit avec l'heure de la pesée. Vérifiez-le, puis touchez **Enregistrer**. Le bouton est là tant que **Poids** est coché et que Garmin accepte votre clé. Si Garmin n'a encore rien d'aujourd'hui, attendez que la balance l'ait envoyé à Garmin Connect.

Les données plus anciennes suivent petit à petit en arrière-plan, des plus récentes aux plus anciennes, jusqu'à ce qu'il n'y en ait plus. Pour de nombreuses années, cela peut prendre quelques heures. Les courbes du pouls viennent en dernier et lentement, 8 jours toutes les 2 heures, car il faut demander chaque jour séparément à Garmin : une année prend environ 4 jours.

Si Garmin demande une pause, Health-y attend un peu plus longtemps que demandé. Jusque-là, **Récupérer maintenant** est désactivé, et la page indique à partir de quand il fonctionne à nouveau.

## Capteur de glycémie

Les valeurs d'un FreeStyle Libre peuvent arriver toutes seules, par internet. Health-y se connecte pour cela à LibreLinkUp, où l'on partage les valeurs d'un Libre avec d'autres. Votre application Libre continue comme avant, avec ses alarmes.

1. Dans l'application Libre, invitez un compte à LibreLinkUp, de préférence un deuxième à vous avec une autre adresse e-mail.
2. Installez l'application LibreLinkUp, créez-y ce compte et acceptez l'invitation. Vous pouvez ensuite supprimer l'application ; si de nouvelles conditions doivent être acceptées un jour, il vous la faudra de nouveau.
3. Dans **Paramètres > Capteur de glycémie**, saisissez l'adresse et le mot de passe de ce compte et touchez **Se connecter**. Si plusieurs personnes partagent leurs valeurs avec lui, choisissez sous **Valeurs de**.

**Récupérer les nouvelles valeurs** fixe la fréquence en arrière-plan, toutes les 4 heures au début. LibreLinkUp n'a que les 12 dernières heures environ ; il n'y a donc pas de trou tant que votre téléphone est en ligne de temps en temps. L'ouverture des **Mesures** récupère aussi les dernières valeurs, et sur la page du capteur elles arrivent chaque minute tant que vous la regardez. La dernière valeur, avec son heure et une flèche qui montre si elle monte ou descend, se trouve en haut de cette page et sur la carte dans les mesures, là avec la moyenne de la journée jusqu'ici. Une valeur de plus de 15 minutes n'est pas montrée ainsi. Pour des jours plus anciens ou un trou, [importez le fichier de LibreView](#importer-depuis-libreview) : les deux se complètent.

Cette valeur a une couleur : verte de 70 à 180 mg/dL (3,9 à 10,0 mmol/L), orange au-dessus, et rouge en dessous de 70 ou au-dessus de 250 mg/dL (13,9 mmol/L). Les graphiques du capteur ont les mêmes couleurs derrière la ligne, et le petit sur la carte la plage verte. Réglé sur une semaine, celui-ci montre chaque valeur ; pour des durées plus longues, la moyenne de chaque jour. Ce sont les limites d'Abbott, affichées en gris sous **Couleurs des valeurs**. Saisissez-y les vôtres si vous en voulez d'autres, même sans compte. La part du temps passée dans la plage est aussi comptée avec elles, même pour les jours passés.

Le fabricant Abbott ne propose pas cet accès officiellement : il peut cesser de fonctionner un jour, et Abbott pourrait bloquer le compte. Pour les alarmes et les décisions, seule l'application Libre compte. Le mot de passe reste chiffré, sur ce téléphone et dans les sauvegardes chiffrées.

### Importer depuis LibreView

Pour des jours plus anciens ou un trou, reprenez le fichier de LibreView sur la même page, **Paramètres > Capteur de glycémie**. Cela fonctionne aussi sans compte LibreLinkUp. Touchez **Ouvrir LibreView** pour aller sur [libreview.com](https://www.libreview.com) dans votre navigateur ; le crayon à côté change le nom et l'adresse, par exemple vers la page dont vous avez toujours besoin ou vers le site d'un autre capteur. Health-y ne peut toutefois lire que les fichiers de capteur de LibreView. Connectez-vous et téléchargez vos données de glucose en fichier CSV sur votre téléphone. Choisissez-le avec **Choisir un fichier**. **Trouvé** montre combien de jours sont nouveaux. Le fichier contient toujours tout ; importez donc simplement le plus récent de temps en temps : seul ce qui est nouveau est ajouté, et les valeurs que l'app du capteur a corrigées entre-temps le sont aussi ici. Les valeurs d'une goutte de sang qu'il contient rejoignent vos mesures de glycémie habituelles. L'insuline, l'alimentation et les notes de LibreView ne sont pas reprises.

**Supprimer les valeurs du capteur CGM**, en bas de la page, enlève toutes les valeurs du capteur. Vos propres mesures restent.

## Appareils de mesure

Health-y peut reprendre les valeurs directement de tensiomètres, de thermomètres et d'oxymètres Bluetooth, sans autre appli. Cela marche avec les appareils qui suivent la norme Bluetooth pour la tension ou la température ; ce n'est pas le cas de tous. Le Braun ThermoScan 7+ Connect et l'oxymètre Beurer PO 60 ont chacun leur propre méthode, que Health-y connaît aussi.

1. Activez la localisation dans Android : elle sert à trouver l'appareil, pas à savoir où vous êtes.
2. Maintenez la touche de démarrage de l'appareil jusqu'à ce qu'il soit en mode appairage. Certains affichent « Pr » ou « bt ». S'il affiche un code à la connexion, saisissez-le sur le téléphone.
3. Dans **Paramètres > Appareils de mesure**, touchez **Connecter un appareil**, autorisez les appareils à proximité et choisissez le vôtre. Vous pouvez connecter plusieurs appareils de la même façon ; Health-y attend ceux qui sont cochés, le crayon en renomme un, par exemple avec le nom de la personne à qui il est, et la corbeille en retire un. S'il demande ce que l'appareil mesure, touchez la bonne réponse : certains disent savoir faire les deux.

Ensuite, ouvrez la page de saisie d'une tension, d'une température ou de l'oxygène sanguin, aussi depuis une tournée ou en mode facile, et mesurez. Les valeurs et l'heure se remplissent toutes seules ; vérifiez-les et touchez **Enregistrer**. Si vous mesurez à nouveau pendant que la page est ouverte, les valeurs suivantes s'ajoutent en dessous et comptent pour la moyenne. L'écran reste allumé pendant 10 minutes.

**Thermomètres :** beaucoup ne sont joignables que quelques secondes après la mesure ; ouvrez donc la page d'abord. Health-y note aussi l'endroit de la mesure, si le thermomètre l'indique. Sinon, cochez avec le crayon dans **Paramètres > Appareils de mesure** où il peut mesurer, par exemple **Bouche** et **Aisselle** : une mesure avec lui ne propose alors que ces endroits. Si vous en cochez plusieurs, choisissez aussi l'**Endroit habituel** : la mesure commence avec lui.

**Braun ThermoScan 7+ Connect :** appareil éteint, maintenez la touche marche environ 5 secondes, jusqu'à ce que l'écran soit bleu et que « bt » clignote. Une fois choisi, il affiche un PIN de 6 chiffres ; saisissez-le sur le téléphone. Health-y règle son horloge tout seul.

**Beurer PO 60 :** il n'envoie rien pendant la mesure, mais dès que vous retirez le doigt. Ouvrez donc la page, mesurez et retirez le doigt : il affiche SYNC, et l'oxygène et le pouls arrivent tout seuls. Si vous mesurez encore, les nouvelles valeurs remplacent celles de la page ; l'heure sous les chiffres, avec les secondes, montre desquelles il s'agit. Si rien n'arrive, attendez qu'il soit éteint et maintenez sa touche 5 secondes, jusqu'à ce qu'il affiche de nouveau SYNC. Pour le connecter, mesurez une fois et choisissez-le pendant qu'il affiche SYNC ; cela ne dure qu'environ 10 secondes. Si Android demande un code, saisissez les 6 chiffres affichés sur l'appareil et prenez votre temps : Health-y attend, et si l'appareil s'éteint entre-temps, mesurez simplement encore une fois. Son horloge ne peut pas être réglée à la main ; si elle est fausse, Health-y la règle.

**Medisana TM 750 connect :** réglez sa date et son heure à la main, pour que Health-y sache que la mesure vient d'être faite. Il indique lui-même si c'était l'oreille ou le front.

**Cela ne marche pas ?** **Copier le journal de connexion**, en bas de la page, met dans le presse-papiers ce que le téléphone et l'appareil se sont dit depuis le démarrage de l'app, pour la personne qui vous aide. Il contient les valeurs envoyées.

**Mesuré sans le téléphone ?** Les tensions prises jusqu'à 15 minutes avant la dernière sont reprises avec elle, l'une sous l'autre, 5 au plus : retirez avec la corbeille celles qui n'ont rien à faire là, sinon elles comptent pour la moyenne. En mode facile, seule la dernière compte. Toutes les autres mesures enregistrées dans l'appareil sont laissées de côté même s'il les envoie ; saisissez-les à la main. Si son horloge a plus de 5 minutes d'écart, Health-y demande si la mesure vient d'être faite (pas en mode facile) ; réglez alors l'horloge (pour le PO 60 et le boso medicus system, Health-y le fait lui-même).

**Quel appareil était-ce ?** Health-y le note pour chaque mesure qui vient d'un appareil, et pour les poids de Garmin ; c'est aussi dans la liste sous le graphique et dans les exports. Quand vous saisissez une valeur, choisissez vous-même l'**Appareil** sur la page de la mesure, tout de suite ou plus tard. Pour un appareil sans Bluetooth, comme le tensiomètre du bureau, touchez **Ajouter sans Bluetooth** dans **Paramètres > Appareils de mesure** et donnez-lui un nom. Si vous retirez un appareil, ses mesures gardent son nom. Pour un tensiomètre, le crayon règle aussi s'il mesure au **bras** ou au **poignet** : ses nouvelles mesures le reprennent alors d'elles-mêmes, aussi en mode facile. La liste l'indique sous le nom. Sinon, c'est l'endroit habituel de la personne. Gauche ou droit vient toujours de la personne, et vous pouvez encore le changer pour chaque mesure.

**Bon à savoir :** beaucoup d'appareils n'envoient une mesure qu'à une seule appli, puis l'effacent. Fermez donc l'appli de l'appareil. Après un changement de piles, reconnectez un tensiomètre. La liste des appareils est dans les sauvegardes, avec leurs noms et leurs adresses Bluetooth, mais pas la connexion : sur un nouveau téléphone, connectez-les encore une fois. Health-y les reconnaît alors, ou demande si c'est l'un des anciens.

## Sauvegarder et restaurer

Chaque sauvegarde est un seul fichier avec toutes les personnes, toutes les mesures, tous les médicaments et tous les réglages. Ce qui a été chargé de Garmin s'y trouve aussi, tout comme vos destinations de sauvegarde. Les sauvegardes chiffrées contiennent aussi les mots de passe des destinations, votre clé Garmin et votre compte LibreLinkUp.

### Chiffrement

Les sauvegardes sont chiffrées dès le départ. Choisissez donc d'abord un mot de passe : **Paramètres > Sauvegardes > Définir le mot de passe** (au moins 8 caractères). **Aucune sauvegarde n'est faite avant.**

**Notez ce mot de passe en lieu sûr.** Sans lui, personne ne peut ouvrir vos sauvegardes, pas même vous. Si vous le changez, les anciennes sauvegardes gardent le mot de passe avec lequel elles ont été faites.

Vous pouvez désactiver **Chiffrer les sauvegardes**. Toute personne qui obtient un fichier de sauvegarde peut alors lire vos données de santé. Les mots de passe, la clé Garmin et le compte LibreLinkUp ne figurent pas dans les sauvegardes non chiffrées.

### Destinations

Ajoutez-en autant que vous voulez avec **Ajouter une destination**.

| Type | Ce que vous saisissez |
| --- | --- |
| Dossier sur ce téléphone | Choisissez un dossier (téléphone, carte SD ou dossier synchronisé par une autre application, p. ex. Syncthing) |
| Nextcloud / WebDAV | Adresse du serveur, nom d'utilisateur, un mot de passe d'application (Nextcloud : Paramètres > Sécurité), chemin facultatif (p. ex. `/backups/Health-y`) |
| Partage réseau (SMB) | Nom ou IP du serveur, partage, chemin facultatif, nom d'utilisateur, mot de passe, domaine facultatif |
| Serveur SFTP | Serveur, port (22), chemin facultatif, nom d'utilisateur, mot de passe. L'empreinte du serveur est acceptée la première fois, puis vérifiée |

**Tester la connexion** vérifie une destination. Son mot de passe est stocké chiffré sur le téléphone et ne figure que dans les sauvegardes chiffrées.

### Quand les sauvegardes ont lieu

- **Sauvegarde quotidienne** à l'heure de votre choix (03:00 par défaut). Elle démarre à la minute près, même quand le téléphone est en veille.
- **Sauvegarder après les modifications**, quelques minutes après une modification.
- **Sauvegarder maintenant** à tout moment, vers les destinations des sauvegardes quotidiennes (vers toutes les destinations actives s'il n'y en a pas).

Les anciennes sauvegardes sont supprimées : par défaut, chaque destination garde les 10 dernières quotidiennes et les 5 dernières après modifications.

Dans une destination, vous choisissez quelles sauvegardes automatiques y vont. Pour les destinations en réseau, vous choisissez aussi la **Connexion** : données mobiles même en itinérance, données mobiles sauf en itinérance (par défaut) ou Wi-Fi uniquement. Si la connexion n'est pas autorisée, la sauvegarde attend et se fait toute seule plus tard.

Après chaque sauvegarde, l'application récupère le fichier et le compare à vos données. Si tout correspond, la destination affiche « vérifié ✓ ». Sinon, elle indique ce qui ne va pas.

Si une sauvegarde automatique échoue encore après quelques essais, une notification dit où et pourquoi. Touchez-la pour ouvrir les sauvegardes. Elle disparaît quand tout fonctionne à nouveau. **Paramètres** montre aussi ce qui a échoué.

### Restaurer

**Restaurer** montre les sauvegardes d'une destination ou vous laisse choisir **Un fichier…**. Les sauvegardes chiffrées portent un cadenas. Pour une sauvegarde chiffrée, l'application utilise votre mot de passe actuel ou demande celui avec lequel elle a été faite. La sauvegarde est d'abord vérifiée ; ensuite, elle remplace toutes les personnes, les mesures, les médicaments et les réglages. Les destinations et les clés Garmin qui ne sont pas encore sur ce téléphone sont ajoutées ; les autres restent inchangées. Une destination ajoutée est désactivée, pour que deux téléphones n'écrivent pas au même endroit par erreur : activez-la quand vous le voulez. Un dossier du téléphone doit être choisi à nouveau, et un mot de passe absent de la sauvegarde doit être saisi : touchez pour cela la destination.

## Astuces

- **Changer de téléphone :** installez Health-y, restaurez la dernière sauvegarde avec **Un fichier…** et votre mot de passe de sauvegarde, puis activez vos destinations. La clé Garmin et le compte LibreLinkUp sont repris aussi.
- **Après un plantage :** au prochain démarrage, Health-y montre ce qui s'est passé. Touchez **Copier** et envoyez les détails. Rien n'est envoyé automatiquement.
