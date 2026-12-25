---
description: "Dossiers dans CrediMatch : remplir un dossier de crédit par étapes, le vérifier auprès des banques (pré-scoring), enregistrer des simulations et établir la demande de crédit."
---

# Dossiers

Sur cet écran, vous gérez les dossiers de crédit de vos bureaux. Vous remplissez un dossier par étapes, dans l'ordre d'un
entretien avec le client, et vous le vérifiez auprès des banques : le pré-scoring. Chaque vérification peut être
enregistrée comme simulation, avec un montant et une durée propres. Si CrediMatch connaît le formulaire de demande de la
banque, vous établissez la [demande de crédit](#la-demande-de-credit) à partir d'une simulation enregistrée.

!!! note "Environnement d'essai"
    Si le message sur l'environnement d'essai figure en haut de la liste, travaillez uniquement avec des données fictives.
    Les vrais dossiers ne seront possibles qu'une fois les accords sur les données personnelles finalisés : ce message
    disparaît alors.

!!! note "Dossiers d'exemple"
    Un dossier dont la description commence par **Fictief voorbeeld** a été préparé par ADM pour que vous puissiez essayer, avec une
    simulation par banque. Vous pouvez y travailler comme avec n'importe quel autre dossier.

![La liste Dossiers avec les filtres Afficher et Bureau, et les colonnes Description, Bureau, Simulations et Mis à jour](images/dossiers-lijst-fr.png "La liste Dossiers")

## Ouvrir l'écran

Dans le menu, cliquez sur **Dossiers**. Vous voyez les dossiers des bureaux que vous pouvez voir (voir
[Bureaux](kantoren.md)).

## La liste

| Colonne | Ce que c'est |
|---|---|
| # | le numéro d'ordre du dossier dans votre organisation |
| Description | par exemple le nom du client et l'objet |
| Bureau | le bureau auquel appartient le dossier |
| Simulations | le nombre de simulations enregistrées |
| Mis à jour | la date de la dernière modification des données du dossier. Ouvrir un dossier ou parcourir ses étapes ne compte pas, une simulation enregistrée non plus |

Cliquez sur une ligne pour ouvrir le dossier.

Au-dessus de la liste, vous choisissez ce que vous voulez voir :

- **Afficher :** *Tous les dossiers ouverts*, *Nouveaux ce mois-ci*, *Avec des données manquantes*, *Positif auprès d'au moins
  une banque*, ou *Durée de conservation dépassée*. Ce sont les mêmes dossiers que derrière les tuiles du [Tableau de bord](dashboard.md). Avec *Avec des données
  manquantes*, une colonne **Données nécessaires** s'ajoute, avec le nombre de données que les banques demandent encore.
- **Bureau :** n'apparaît que si vous voyez plus d'un bureau.

## Créer un dossier

1. Cliquez sur **Nouveau dossier**.
2. Choisissez le **Bureau**. Si vous n'avez qu'un seul bureau, il est déjà choisi.
3. Saisissez une **Description**, par exemple le nom du client et l'objet.
4. Cliquez sur **Créer**. Le dossier s'ouvre aussitôt.

## Le dossier par étapes

En haut figure la **barre des étapes**, avec sept étapes dans l'ordre d'un entretien avec le client. Avec **Suivant** et
**Précédent** en bas, vous avancez étape par étape. Vous pouvez aussi sauter : cliquez sur une étape dans la barre, par
exemple pour revenir aux demandeurs si le client avait oublié quelque chose.

| Étape | Ce que vous y remplissez |
|---|---|
| 1. Objet | ce que le client veut faire, son ménage, et la date d'introduction (aujourd'hui pour un nouveau dossier) |
| 2. Demandeurs | pour chaque demandeur, son nom et ses coordonnées, son emploi et ses revenus, et ce que la [demande de crédit](#ce-que-la-demande-reprend-du-dossier) demande à son sujet |
| 3. Antécédents et charges | un enregistrement à la Banque nationale, des arriérés, et les crédits en cours |
| 4. Garanties | les biens : le bien financé et ce qui est donné en garantie, avec leur adresse pour la [demande de crédit](#ce-que-la-demande-reprend-du-dossier) |
| 5. Plan financier | les travaux, les frais, les fonds propres, la durée, le taux et le crédit demandé en tranches. Si vous laissez le taux vide, chaque banque calcule avec son propre tarif |
| 6. Particularités | ce qu'une banque ne demande que dans un cas particulier : un refinancement, une expertise ou un [crédit-pont](#un-credit-pont) |
| 7. Pré-scoring | vérifier par banque, et enregistrer des simulations |

### Quels champs vous voyez

Vous ne voyez que les champs liés à vos choix :

| Votre choix | Ce qui change |
|---|---|
| **Statut** (étape 2, par demandeur) | un employé, un ouvrier ou un fonctionnaire ne voit pas *indépendant depuis*. Un indépendant ou un dirigeant d'entreprise ne voit pas les questions sur son contrat, son entrée en service, le temps plein, les chèques-repas et une voiture de société. Un pensionné ne voit ni l'un ni l'autre |
| **Type de charge** (étape 3) | pour un prêt personnel, un prêt auto ou un crédit hypothécaire, vous saisissez la mensualité, la date de fin et le solde, et pour la demande de crédit le prêteur, le montant emprunté, la première échéance et si le crédit est remboursé. Pour une ligne de crédit, le montant de la ligne, le prêteur et si elle est remboursée. Pour un loyer ou une pension alimentaire, la mensualité, la date de fin et le solde |
| **Enregistrement négatif en cours à la BNB** (étape 3) | avec *Non*, la question sur son montant disparaît |
| **A connu un règlement collectif de dettes** (étape 3) | avec *Non*, la question sur sa fin disparaît |
| **Type de taux** (étape 5) | avec un taux fixe, le taux maximal disparaît |
| **Objet** (étape 1) | les questions sur un refinancement à l'étape 6 n'apparaissent que pour l'objet *Refinancement*. À l'étape 4, les *années depuis l'achat* n'apparaissent que pour *Rénovation*, et les *années depuis l'achat du terrain* que pour *Construction neuve*. La question de savoir si un [deuxième bien](#un-deuxieme-bien) est acheté en même temps n'apparaît que pour un achat |
| **Certificat PEB disponible** (étape 4, par bien) | avec *Oui*, la dispense de certificat PEB disparaît |

Tant que vous n'avez rien choisi, tous les champs sont affichés. Un champ déjà rempli reste affiché, même si vous modifiez votre choix. Si une banque demande tout de même une donnée masquée, le champ apparaît chez le demandeur, pour le crédit ou pour le bien concerné.

La question sur un *autre bien belge en pleine propriété en garantie*, à l'étape 4, n'apparaît que si une banque la pose, par exemple pour un bateau-logement ou une très petite unité d'habitation. De même pour la question sur un *achat à l'étranger sans paiement direct au notaire sur place* : une banque ne la pose que pour un bien à l'étranger. Les banques demandent les autres champs de cette étape pour chaque dossier : ils restent donc affichés.

### La commune du bien

À l'étape 4, vous choisissez pour chaque bien la **commune**, dans la liste des communes belges. Tapez une partie du nom et choisissez :
*Puurs* trouve Puurs-Sint-Amands. Prenez la commune après les fusions, pas l'ancienne commune : pour un bien à Lippelo, c'est
Puurs-Sint-Amands. Un nom qui ne figure pas dans la liste n'est pas accepté. Pour vider le champ, cliquez sur la croix.

Certaines banques appliquent un plafond plus élevé dans certaines communes. Si vous laissez la commune vide et qu'une telle banque en a
besoin, son pré-scoring est *pas entièrement vérifié* et la liste des données manquantes demande la commune.

### Un deuxième bien

Le bien 1 est toujours celui que le crédit finance. Si vous ajoutez un deuxième bien lors d'un achat, répondez à la question *bien acheté en même temps* :

| Votre réponse | Ce que cela signifie | Ce qui compte pour les banques |
|---|---|---|
| **Oui** | le client l'achète avec le bien 1, par exemple un garage ou un terrain | il fait partie de l'achat, comme le bien 1 |
| **Non** | le client le possède déjà et le donne en garantie | la valeur d'expertise. Le prix payé à l'époque ne sert qu'à la demande de crédit |
| **Non connu** | vous ne le savez pas encore | le pré-scoring n'est *pas entièrement vérifié* et le demande |

Pour un autre objet qu'un achat, la question n'apparaît pas : le client possède alors déjà le deuxième bien, et c'est sa valeur d'expertise qui compte.

### Un bien mis en location

À l'étape 4, une seule question porte sur le bien du crédit (bien 1) : **Que fait le client du bien ?**

| Votre réponse | Quand la choisir |
|---|---|
| **Le client l'utilise lui-même** | il va y habiter, ou ce sera sa seconde résidence |
| **Le client y habite et en loue une partie** | par exemple un studio ou un commerce dans le même bâtiment |
| **Le client le loue entièrement** | il n'y habite pas lui-même |
| **Non connu** | vous ne le savez pas encore. CrediMatch vérifie alors comme si le client utilisait le bien lui-même, et une banque qui doit le savoir le demande |

La carte de chaque banque indique avec quoi le contrôle a été fait, par exemple *loué entièrement*.

Chaque banque traite autrement un bien loué entièrement :

- **Record** : CrediMatch applique les règles pour un bien loué : au maximum 80 % de la valeur au lieu de 90 %, au maximum 25 ans, et un PEB de 300 kWh/m² au maximum, au
  besoin après des travaux économiseurs d'énergie. Le client paie les frais de notaire avec ses fonds propres. S'il n'y a pas encore de loyer à l'acte, Record demande un gage-espèces.
- **Elantis** a un autre crédit pour un bien loué. CrediMatch ne le vérifie pas encore : vous obtenez **appréciation humaine**.
- **Une autre banque dont CrediMatch ne connaît pas encore les règles pour la location** reçoit aussi **appréciation humaine**, avec la raison sous le résultat.

Si *C'est le taux pour une habitation propre* figure sous le taux, la banque peut demander un autre taux pour un bien loué. Vérifiez-le auprès de la banque.

Si vous complétez des **revenus locatifs**, indiquez-les par mois, et uniquement pour la location classique à long terme en Belgique. Le loyer payé par la famille ou par la propre
société du client ne compte pas.

### En cas de construction neuve

Si vous choisissez *Construction neuve* à l'étape 1, trois champs changent de nom, car ils portent alors autre chose :

| Champ | Étape | Ce que vous saisissez |
|---|---|---|
| *prix ou valeur du terrain* | 4 | ce que le terrain coûte ou vaut. Pour un achat sur plan : la part du prix pour le terrain |
| *coût de construction (TVAC, architecte et raccordements)* | 5 | ce que la construction coûte. Pour un achat sur plan : la part du prix pour le bâtiment |
| *valeur du bien achevé (expertise)* | 5 | la valeur issue de l'expertise, s'il y en a une. Sinon, laissez le champ vide. Une banque qui en a besoin, comme [Record](#travaux-et-construction-neuve-chez-record), la demande alors |

À l'étape 4, à *dispense de certificat PEB*, choisissez **construction neuve** pour le bien à construire : il n'a pas encore de certificat. Si une banque demande tout de même le chiffre du PEB, saisissez le score attendu. Un deuxième bien en garantie n'est pas une construction neuve : vous y saisissez l'expertise et le PEB comme d'habitude.

Les autres choix de cette dispense sont *bien sans PEB*, *sortie d'indivision* et *acquis avant l'obligation PEB*. La banque ne demande alors pas de certificat, mais peut encore demander le chiffre du PEB.

!!! note "Toutes les banques ne calculent pas de la même façon"
    Chez une banque, le terrain et le coût de construction suffisent ; une autre demande en plus une expertise et le PEB. La liste de ce qui manque encore indique ce qu'il faut par banque. Toutes les banques n'acceptent pas la construction en gestion propre.

### Travaux et construction neuve chez Record

Pour un achat avec travaux, une rénovation ou une construction neuve, **Record** examine deux quotités. Les deux doivent rester sous la limite.

| Quotité | Le crédit | La valeur |
|---|---|---|
| **à l'acte** | ce qui est libéré à l'acte : le crédit demandé sans les travaux | la valeur actuelle |
| **après travaux** | le crédit entier | la valeur après travaux |

Un exemple : un bien de 200 000 €, des travaux de 60 000 €, un crédit de 220 000 € et une valeur après travaux de 260 000 €. À l'acte, 160 000 € sont libérés, soit
80 % de 200 000 €. Après les travaux, c'est 220 000 € sur 260 000 €, soit 84,6 %.

Sur la carte de Record, la quotité est la plus élevée des deux, avec les deux chiffres en dessous : *à l'acte 80,0 % · après travaux 84,6 %*. Saisissez donc aussi, à
l'étape 5, la *valeur après travaux*, telle que l'expert la détermine. Pour une construction neuve, ce champ s'appelle *valeur du bien achevé*. Sans cette valeur, le
dossier n'est *pas entièrement vérifié* chez Record.

### Un crédit-pont

Si le client achète un nouveau bien avant d'avoir vendu l'actuel, indiquez le **crédit-pont** à l'étape 6. S'il n'y en a pas, laissez le champ vide : vide
signifie « pas de crédit-pont ».

1. Indiquez le montant, le type (classique ou Light), la durée en mois et éventuellement le taux. Avec un crédit-pont **classique**, le client paie l'intérêt
   chaque mois ; avec un **Light**, rien pendant la durée : l'intérêt est remboursé avec le montant à la vente. Si vous laissez le taux vide, chaque banque
   calcule avec le taux du crédit-pont de son propre tarif.
2. Indiquez les données du bien à vendre : le type (logement privé, bien mixte ou immeuble de rapport), le pays, et ce qui prouve la valeur : le prix d'achat
   d'origine, une expertise, ou le prix de vente avec un compromis signé.
3. Si une hypothèque grève encore ce bien, indiquez le solde restant et le prêteur. S'il n'y en a pas, indiquez 0.
4. Si le bien rapporte actuellement un loyer, indiquez ce loyer par mois : il disparaît après la vente.

**Ce que les banques en font :**

- **Elantis** évalue le montant (de 25 000 € à 500 000 €), la durée (de 13 à 24 mois), le maximum selon la valeur du bien à vendre (90 % pour un logement privé,
  80 à 85 % pour un bien mixte ou un immeuble de rapport) et les emprunteurs. L'intérêt mensuel compte dans le taux d'endettement. Une hypothèque sur le bien à
  vendre doit être reprise dans le crédit-pont.
- **Record** évalue la durée (12 mois ; avec travaux, la période de prélèvement s'y ajoute, comptée au maximum 24 mois), le maximum de 90 % de la valeur du bien
  à vendre (en Light avec l'intérêt sur 24 mois), et la quotité tant que l'ancien bien n'est pas vendu : le crédit plus le crédit-pont par rapport à la valeur des
  deux biens, au maximum 90 %, ou 80 % si le nouveau bien est entièrement mis en location. Avec des travaux, Record vérifie cela à l'acte et après les travaux.
  Avec un crédit-pont classique, l'intérêt mensuel compte dans le taux d'endettement, et Record vérifie à nouveau le taux d'endettement et la marge de confort
  pour après la vente : sans l'intérêt et sans le loyer du bien vendu. Sans taux propre, CrediMatch calcule avec le tarif 3/3/3 de Record à votre quotité, plus
  le supplément pour le crédit-pont.
- **BNP Paribas Fortis Credit Brokers** n'accorde un crédit-pont qu'avec un crédit à long terme. Le maximum découle de ce que prouve la valeur du bien à
  vendre : 80 % du prix d'achat d'origine, 90 % d'une expertise par l'expert de la banque, ou 100 % du prix de vente avec un compromis signé. BNPPF n'accepte
  pas d'hypothèque d'un autre prêteur sur le bien à vendre ; une hypothèque chez BNPPF est déduite du maximum. L'intérêt mensuel compte dans le taux
  d'endettement et le revenu résiduel, pas pour le taux du crédit à long terme. Sans taux propre, CrediMatch calcule avec le taux du crédit-pont de la carte
  tarifaire de la semaine.
- **Une banque qui n'évalue pas encore le crédit-pont** reçoit **appréciation humaine**, avec la raison. Ainsi, aucune banque ne donne un résultat comme s'il n'y
  avait pas de crédit-pont.
- Le crédit-pont ne compte pas dans la quotité ordinaire : celle-ci porte sur le crédit à long terme et le nouveau bien. Record vérifie en outre la quotité
  avec le crédit-pont compris.

### L'estimation des frais d'acquisition

À l'étape 5, CrediMatch estime les frais d'acquisition selon les tarifs des notaires. Vous voyez les droits d'enregistrement, les honoraires du notaire, les frais du crédit, les frais administratifs et la TVA, avec le total en dessous.

1. Remplissez l'objet, le bien avec sa province et son prix d'achat, *logement propre et unique* et le crédit demandé. S'il manque quelque chose, l'estimation le demande. Pour un [deuxième bien](#un-deuxieme-bien), elle demande aussi s'il est acheté en même temps.
2. Cliquez sur **Reprendre dans le dossier**. Le total arrive dans le champ *frais d'acquisition*, et vous pouvez encore le modifier ensuite.
3. Si le montant du dossier diffère de l'estimation, l'écran l'indique.

Pour des travaux ou un refinancement, vous ne voyez que les frais du crédit. Pour une construction neuve, un terrain (à bâtir ou non), plusieurs biens achetés, un mandat hypothécaire ou un bien à l'étranger, il n'y a pas d'estimation : l'écran explique pourquoi, et vous saisissez les frais vous-même.

!!! note "Une estimation, pas un décompte"
    Le notaire établit le décompte. Les réductions comme la reportabilité n'y sont pas comprises. Le résultat des banques ne dépend presque jamais de ce montant.

!!! note "Flandre : 3 % à partir du 1er janvier 2027"
    Pour l'unique habitation propre en Flandre, les droits d'enregistrement sont de 2 % si le compromis date d'avant le 1er janvier 2027, et de 3 % à partir de ce jour. CrediMatch
    calcule avec le taux d'aujourd'hui. Sous l'estimation figure l'autre taux, avec la différence en euros.

### Ce que la barre des étapes vous indique

Chaque étape de la barre montre s'il manque encore quelque chose aux banques :

| Vous voyez | Ce que cela signifie |
|---|---|
| une coche verte | aucune banque ne demande encore une donnée de cette étape |
| un nombre orange | le nombre de données de cette étape qu'une banque demande encore |
| seulement le numéro | rien n'a encore été vérifié, par exemple parce qu'aucune banque n'est active pour votre organisation |

Pour cela, CrediMatch vérifie le dossier tel qu'il est à ce moment, avec le crédit demandé et la durée du dossier : à
l'ouverture et chaque fois que le dossier est enregistré. Cette vérification n'enregistre rien. Une coche indique
seulement qu'aucune banque ne demande encore rien. Elle ne signifie pas que chaque champ de l'étape est rempli.

### À droite : le dossier en chiffres

À côté de chaque étape, vous voyez le dossier en chiffres : le crédit demandé (la somme des tranches) avec la durée et le
taux, le total du projet, l'apport propre, le nombre de demandeurs avec leur revenu net ensemble, et le bien. En
dessous figurent le résultat par banque, et la liste **Encore … données nécessaires** avec un bouton vers l'étape où vous
saisissez chaque donnée. Si un montant n'est pas encore saisi, un tiret apparaît et l'écran indique quel montant manque. Avec plusieurs tranches, vous voyez par exemple *2 tranches · jusqu'à 25 ans*.

Vous ajoutez un demandeur, un crédit en cours, un bien ou une tranche avec le bouton sous l'étape (par exemple **Ajouter
un demandeur** ou **Ajouter une tranche**). Vous en retirez un avec **Supprimer** en haut de sa carte.

![Un dossier avec la barre d'étapes, l'étape Objet avec les cartes de choix, et à droite Le dossier en chiffres](images/dossier-stappen-fr.png "Le dossier par étapes"){ .volle-breedte }

### Ce que vous ne savez pas, laissez-le vide

Un champ vide signifie **non connu**. Le pré-scoring indique alors la donnée manquante, au lieu de deviner.

- Pour une question **oui/non**, trois boutons figurent côte à côte : **Oui**, **Non** et **Non connu**. *Non connu*
  est autre chose que *Non* : le pré-scoring le signale comme manquant.
- Une liste courte, comme la situation familiale ou le groupe cible, se choisit aussi avec des boutons, avec **Non
  connu** en plus.
- L'**objet** se choisit avec une carte, par exemple **Achat avec travaux**. Si vous cliquez encore sur la carte choisie,
  l'objet redevient *non connu*.
- Un champ où vous pouvez indiquer plusieurs choix, comme les **caractéristiques du bien**, a deux boutons en dessous : **Aucun**
  si aucun choix ne s'applique, et **Non connu** si vous ne le savez pas encore. Le pré-scoring signale *Non connu* comme
  manquant, pas *Aucun*. Cochez tout ce qui s'applique, même si cela se ressemble : chaque banque utilise ses propres termes.
  Si vous choisissez *Aucun* alors que quelque chose s'applique, le résultat peut être trop favorable.
- Un montant nul se saisit **0**. S'il n'y a pas de travaux, saisissez **0** aux travaux : vide signifie que les
  travaux ne sont pas connus. C'est aussi indiqué sous le champ.

### Si un nombre ou une date n'est pas correct

**Ce qui est impossible** est signalé en rouge sous le champ : un montant négatif, une durée en dehors de 1 à 40 ans, une date de naissance dans le futur ou une année erronée. CrediMatch
n'enregistre et ne calcule qu'une fois la valeur corrigée. Si vous ne la connaissez pas encore, laissez le champ vide. Seul un PEB peut être négatif.

**Ce qui est inhabituel mais possible** figure sous **Est-ce correct ?**. Cela ne bloque rien. CrediMatch pose par exemple la question pour :

- un revenu ou un loyer par mois qui ressemble plutôt à un montant par an ;
- un demandeur de moins de 18 ans ou de plus de 85 ans ;
- un crédit bien plus élevé que la valeur du bien, travaux compris ;
- des crédits à rembourser qui dépassent ensemble le crédit demandé ;
- un bien qui est vendu, sans crédit-pont.

### Saisir un taux, et choisir dans une liste

**Un taux ou une partie privée** se saisit en pour cent : **3,5** pour 3,5 %. Le champ ajoute le signe %. Un taux se situe entre 0,1 % et 20 %. Si vous saisissez une
valeur impossible, le champ indique ce qui est possible, et CrediMatch n'enregistre et ne calcule qu'une fois la valeur corrigée. Si vous ne connaissez pas le taux,
laissez le champ vide : chaque banque calcule alors avec son propre tarif.

**Dans une liste**, vous cherchez une partie du nom, avec ou sans accents. Pour un pays, les six pays les plus fréquents figurent en haut, puis tous les autres par
ordre alphabétique. Vous choisissez toujours dans la liste : le champ n'accepte pas un texte qui n'y figure pas.

Pour un **prêteur** seulement, vous pouvez aussi indiquer un nom vous-même. Choisissez **un autre prêteur** et saisissez le nom dans le champ en dessous. Ce nom figure
aussi sur la [demande de crédit](#la-demande-de-credit).

### L'aperçu du plan financier

Sous l'étape **Plan financier** figure un aperçu : le prix d'achat des biens, les travaux, les frais d'acquisition, le
total du projet, le crédit demandé (la somme des tranches) et l'apport propre (la différence). C'est un contrôle. Un
montant qui n'est pas encore saisi apparaît comme un tiret : sans tous les montants, il n'y a pas de total, et l'écran
indique quel montant manque. La quotité et le taux d'endettement sont calculés par chaque banque à sa façon : vous les
voyez au pré-scoring.

### Documents

Sous chaque étape se trouve le bloc **Documents**. Cliquez dessus pour l'ouvrir.

1. Cliquez sur **Pièce jointe** et choisissez un ou plusieurs fichiers, jusqu'à 25 Mo par fichier.
2. Le fichier apparaît dans la liste. Le nom permet de le télécharger. Un PDF ou une photo peut aussi être consulté dans le navigateur.
3. Le menu **⋯** permet de modifier la description ou de supprimer le document.

Chaque document est enregistré de façon chiffrée, et seuls ceux qui peuvent voir ce bureau peuvent l'ouvrir. Pour un dossier provenant d'une autre application, vous pouvez uniquement consulter les documents. Ce que cette application a ajouté y figure aussi ; elle seule peut le supprimer.

!!! warning "Uniquement des documents fictifs"
    Dans l'environnement d'essai, vous travaillez uniquement avec des documents fictifs. Les documents réels ne seront possibles que lorsque les accords sur les données personnelles seront conclus.

### La durée de conservation d'un dossier

À droite dans le dossier, vous voyez jusqu'à quand il est conservé, selon la [durée de conservation](bewaartermijn.md) de votre organisation. Si cette date est dépassée, **dépassée** s'affiche. CrediMatch ne supprime rien automatiquement.

Un dossier doit rester plus longtemps, par exemple parce que le crédit est toujours en cours ? Cliquez sur **Prolonger**, choisissez une date dans le futur et indiquez la raison. La raison reste sur le dossier et figure aussi dans un export. Le bouton **Retirer la prolongation** remet le dossier sur la durée habituelle. Une prolongation ne peut que conserver un dossier plus longtemps, jamais moins, et elle ne compte pas comme une modification des données. C'est aussi possible pour un dossier provenant d'une autre application.

### Exporter un dossier

Cliquez à droite dans le dossier sur **Exporter le dossier**, puis sur **Télécharger**. Vous obtenez un fichier zip avec tout ce que CrediMatch conserve sur ce dossier, par exemple lorsqu'un client demande quelles données vous détenez sur lui.

| Dans le zip | Ce que c'est |
|---|---|
| `overzicht.pdf` | Le dossier à lire : les données par étape, les demandeurs, les adresses des biens, les simulations enregistrées (chaque tranche sur sa propre ligne) et la liste des documents. Pour chaque document figurent la description et le type, et pour un document provenant d'un autre logiciel, aussi ce logiciel |
| `gegevens.json` | Les mêmes données pour un autre logiciel, avec aussi tout ce que chaque simulation a reçu et donné |
| `documenten/` | Les fichiers chargés |
| `documenten/verwijderd/` | Les documents que vous avez supprimés, car ils sont encore conservés |

- Ce que vous venez de saisir est d'abord enregistré.
- Les résultats et les taux de l'export sont indicatifs : la banque décide toujours.
- L'historique des modifications n'y figure pas.
- CrediMatch note qui a exporté et quand.
- Vous pouvez aussi exporter un dossier provenant d'une autre application. Pas un dossier dans la [Corbeille](prullenbak.md) : remettez-le d'abord.

!!! warning "Le fichier n'est pas chiffré"
    Sur votre ordinateur, l'export est lisible tel quel. Conservez-le en lieu sûr et supprimez-le lorsque vous n'en avez plus besoin. Si le dossier contient plusieurs demandeurs, leurs données figurent ensemble dans l'export : vérifiez ce que vous transmettez avant de le remettre à l'un d'eux.

!!! note "Incomplet"
    Si **Attention** figure en haut de l'aperçu, un document n'a pas pu être lu et ne se trouve pas dans le zip. Le reste est correct. Signalez-le à ADM-Concept.

### Supprimer un dossier

Cliquez à droite dans le dossier sur **Supprimer le dossier** et confirmez. Le dossier va à la [Corbeille](prullenbak.md), avec ses
simulations. Il ne figure alors plus dans **Dossiers**, dans **Simulations** ni sur le tableau de bord. Avec **Restaurer**, vous le
remettez, avec ses simulations. Un dossier provenant d'un autre logiciel est ici en lecture seule et n'a pas ce bouton. Si ce logiciel le met dans la corbeille, vous pouvez toutefois l'y remettre.


### Supprimer définitivement un dossier

La suppression définitive est autre chose que la suppression. Un dossier dans la [Corbeille](prullenbak.md) reste conservé et peut revenir. Un dossier supprimé définitivement a réellement disparu. Utilisez cette fonction uniquement à la demande de la personne concernée ou lorsque la [durée de conservation](bewaartermijn.md) est dépassée. Si quelque chose a simplement été mal saisi, utilisez **Supprimer le dossier**.

Vous avez besoin du droit **Supprimer définitivement des dossiers** (voir [Rôles & droits](rollen.md)). Par défaut, seul l'administrateur de votre organisation en dispose.

1. Cliquez à droite dans le dossier sur **Supprimer définitivement**. Vous trouvez aussi ce bouton sous [Dossiers](#la-liste), avec *Durée de conservation dépassée* dans le choix **Afficher**. Un dossier qui se trouve depuis 30 jours dans la corbeille y figure aussi. S'il s'y trouve depuis moins longtemps, remettez-le d'abord : dans la corbeille, il n'a pas ce bouton.
2. Choisissez la raison : *Demande de la personne concernée* ou *Durée de conservation dépassée*.
3. Saisissez le numéro de dossier et cliquez sur **Supprimer définitivement**.

Le dossier, ses demandeurs, simulations et documents disparaissent, y compris les documents que vous aviez déjà supprimés, ainsi que leur historique. C'est aussi possible pour un dossier provenant d'une autre application. Cette application ne peut ensuite plus le renvoyer.

Ce qui reste ne contient aucune donnée sur la personne concernée : le journal indique par exemple *Dossier 12 gewist (verzoek van de betrokkene), 3 documenten, 5 simulaties*. Le numéro n'est pas réutilisé.

!!! warning "Cette action est irréversible"
    Votre bureau décide si la suppression est autorisée : une obligation légale de conservation peut primer. Vérifiez-le avant de cliquer.

!!! note "Ce que la suppression n'atteint pas"
    Ce qui se trouve en dehors de CrediMatch, vous devez le supprimer vous-même : un [export](#exporter-un-dossier), une [demande de crédit](#la-demande-de-credit) ou une impression sur votre ordinateur, et ce qu'une banque ou une autre application a déjà reçu. Dans les sauvegardes de CrediMatch, les données restent jusqu'à l'expiration de ces sauvegardes. Si une sauvegarde est un jour restaurée, CrediMatch supprime à nouveau le dossier.

### Enregistrer

Le dossier est enregistré chaque fois que vous passez à une autre étape : avec **Suivant**, avec **Précédent** ou en
cliquant sur la barre des étapes. Sous chaque étape, vous lisez où en est l'enregistrement : *enregistré à* avec l'heure, ou *pas encore
enregistré* dès que vous modifiez quelque chose. Si vous voulez rester sur une étape, cliquez sur **Enregistrer**.

Si l'enregistrement échoue, par exemple parce que la description est vide, vous passez quand même à l'étape choisie. Ce
que vous avez saisi reste, et le message reste en haut jusqu'à ce que l'enregistrement réussisse. Si vous quittez le
dossier avec des modifications non enregistrées, l'écran vous demande d'abord si vous voulez vraiment partir.

**En cas de panne**, le message indique que l'enregistrement n'a pas réussi. Laissez l'écran ouvert : ce que vous avez saisi y est toujours. Cliquez un peu plus tard à
nouveau sur **Enregistrer**.

**Si votre connexion est brièvement interrompue**, CrediMatch affiche une fenêtre jusqu'à ce que la connexion soit rétablie. Ne rechargez pas la page entre-temps. Ce
que vous avez saisi reste en place. Ce que vous avez choisi pendant l'interruption dans une liste, avec un bouton ou dans le calendrier, vous le choisissez à nouveau.
Vérifiez ensuite sous l'étape si tout est enregistré.

## Pré-scoring et simulations

1. Ouvrez l'étape **7. Pré-scoring**.
2. Vérifiez le **Montant** et la **Durée (années)**. Ils reprennent le crédit demandé et la durée du dossier ; vous
   pouvez vérifier un autre montant ou une autre durée. Si le dossier compte plusieurs tranches, il y a une ligne par tranche. Une durée avec une demi-année est
   possible, par exemple 17,5 (voir [Une durée qui n'est pas un nombre entier d'années](#une-duree-qui-nest-pas-un-nombre-entier-dannees)).
3. Choisissez éventuellement une autre **Date de test**, ou une autre variante pour une banque. Chez EB Lease, c'est par exemple
   **destination mobilière**, pour un crédit hypothécaire à destination mobilière, et chez BNP Paribas Fortis **All-in Plan**, pour un premier achat avec
   une quotité supérieure à 100 %. Si la variante ne correspond pas au dossier, la carte indique laquelle convient.
4. Cliquez sur **Pré-scoring**.

Chaque banque reçoit une carte ; les banques figurent côte à côte, pour que vous puissiez les comparer. Sur chaque carte :

- le **résultat**, en grand en haut, avec la version des règles et la date jusqu'à laquelle elles sont vérifiées ;
- pour un refus ou une appréciation humaine, la **raison** juste en dessous ;
- le montant, la durée et l'usage du bien **avec lesquels le contrôle a été fait** ;
- trois chiffres clés, tels que cette banque les calcule : la **quotité**, le **taux d'endettement** et le **solde après
  toutes les charges**, avec le minimum vital en dessous. Pour des travaux ou une construction neuve, [Record](#travaux-et-construction-neuve-chez-record)
  affiche deux quotités. Si la banque ne peut pas encore calculer un chiffre, un tiret
  apparaît avec une raison courte, et la partie déjà connue. L'explication complète figure sous **Ce qui pèse sur le
  résultat** ;
- le **taux** de cette banque, avec la mensualité et vos choix (voir [Le taux par banque](#le-taux-par-banque)) ;
- s'il manque des données, la liste **Ces données manquent**, chaque donnée une seule fois, avec un bouton **vers
  l'étape …** qui ouvre la bonne étape. S'il y en a beaucoup, vous voyez les six premières ; les autres s'ouvrent avec
  **Afficher les … autres** ;
- **Ce qui pèse sur le résultat** : cliquez dessus pour voir les règles qui pèsent sur le résultat, avec la raison. Si un dossier dépasse à peine une limite, la phrase montre plus de
  chiffres après la virgule, pour que vous voyiez la différence. Pour une limite sur la quotité figure aussi le montant qui reste possible.

| Résultat | Ce que cela signifie |
|---|---|
| positif | aucune règle ne bloque le dossier |
| positif sous conditions | c'est possible, sous une condition indiquée à la règle |
| appréciation humaine | la banque juge elle-même ce cas : ses règles le laissent ouvert ou n'en disent rien, ou CrediMatch ne le vérifie pas encore chez cette banque |
| pas entièrement vérifié | il manque une donnée, ou quelque chose que CrediMatch ne peut pas vérifier : la raison est indiquée |
| refus | une règle de la banque exclut le dossier |

Le calcul n'enregistre rien et ne modifie pas le dossier. Un pré-scoring est une indication : la banque décide.

Si le dossier contient quelque chose dont les règles d'une banque ne disent rien, CrediMatch donne pour cette banque **appréciation humaine**, jamais un résultat positif. Cela vaut pour un
crédit-pont, un bien loué entièrement, un règlement collectif de dettes encore en cours, des fonds propres empruntés, des risques spéciaux et un bien situé hors de Belgique.

### Une durée qui n'est pas un nombre entier d'années

Vous pouvez saisir une durée avec une partie d'année, par exemple **17,5**. CrediMatch calcule alors avec 210 mois, chez chaque banque et dans chaque tranche. Les banques
publient leurs durées en années entières. C'est pourquoi un dossier qui serait positif reçoit **appréciation humaine**, avec la question de vérifier auprès de la banque si c'est possible.

Si votre durée ne compte pas un nombre entier de mois, comme 17,3 ans, le dossier n'est **pas entièrement vérifié**. Deux chiffres après la virgule suffisent : pour 17 ans et
4 mois, saisissez 17,33.

### Un crédit en plusieurs tranches

Un crédit peut comporter plusieurs tranches, chacune avec sa durée, sa formule et son remboursement. Vous l'utilisez surtout lorsqu'un
demandeur aura plus de 67 ans à l'échéance du crédit. Après la pension, son revenu compte moins, et les banques conseillent alors deux
tranches : l'une remboursée avant la pension. Cette mensualité disparaît ensuite.

À l'étape **Pré-scoring** :

1. Si un demandeur aura plus de 67 ans à l'échéance, le bouton **Scinder jusqu'à 67 ans** apparaît. Cliquez dessus. Vous obtenez deux
   tranches : la courte sur le plus grand nombre d'années entières remboursé au 67e anniversaire, et la moitié du montant chacune. CrediMatch
   calcule aussitôt.
2. Cette moitié est un début, pas un conseil. Adaptez les montants et cliquez sur **Pré-scoring**. La tranche courte augmente la mensualité
   avant la pension, et celle-ci doit aussi passer la vérification.
3. Avec **Ajouter une tranche** et **Supprimer**, vous choisissez vous-même le nombre de tranches à vérifier. Le dossier n'est pas modifié.

Si les tranches font partie du dossier, ajoutez-les à l'étape 5, avec **Ajouter une tranche**. À partir de deux tranches, la durée, le type de
taux, le taux et le remboursement apparaissent par tranche. Ce que vous laissez vide pour une tranche suit ce qui figure en haut : ce choix
s'appelle donc **Comme ci-dessus**.

Sur la carte d'une banque figurent par tranche le taux, la première mensualité, la composition et la **Formule**, que vous choisissez par
tranche. En dessous figure la **Première mensualité, au total**. La quotité, les conditions et la réduction valent pour tout le crédit.

!!! note "Là où la banque ne dit rien"
    Les documents des banques ne disent pas toujours comment une règle s'applique à plusieurs tranches. CrediMatch choisit alors la lecture
    la plus stricte : si une banque demande par exemple un taux fixe, CrediMatch le demande pour chaque tranche. La banque décide.

![L'étape Pré-scoring avec Tranche 1 et Tranche 2, et sur la carte d'Elantis le Taux par tranche](images/dossier-schijven-fr.png "Un crédit en deux tranches"){ .volle-breedte }

### Le taux par banque

Chaque banque vérifie avec son propre taux, issu de son tarif en vigueur à la **Date de test**. Les banques gèrent elles-mêmes leurs tarifs et les
modifient souvent : la même vérification peut donner un autre taux la semaine prochaine.

!!! note "Taux fictifs"
    Les taux, les réductions et les noms sur les images de ce manuel sont inventés. Les tarifs des banques ne sont visibles que dans
    CrediMatch, après la connexion.

Sur la carte d'une banque :

- **Taux selon le tarif …** : le taux, avec la formule et la durée en dessous, et depuis quand ce tarif est en vigueur. S'il y a des conditions, le taux sans ces conditions figure aussi ;
- **Première mensualité**, pour un taux variable aussi **Mensualité au taux minimal** et **Mensualité au taux maximal**, et les **Frais de dossier** si la banque les mentionne. Le taux minimal est le taux moins la plus forte baisse que la formule permet, et jamais moins de 0 %. Si le tarif de la banque ne mentionne pas cette baisse, un trait figure avec la raison ;
- **Comment ce taux est composé** : cliquez dessus pour voir le taux de base, les réductions et les majorations. Si une banque plafonne ses majorations cumulées, ce que ce plafond retire figure aussi : **Plafond des majorations cumulées** ;
- **Formule** : la formule qui correspond au type de taux du dossier. Vous pouvez en choisir une autre. Si aucune ne correspond, un trait figure à côté du taux et la carte demande d'en choisir une. Cela ne compte pas comme une donnée manquante ;
- **Réduction commerciale** : la réduction définie par votre organisation (voir [Banques](banken.md)). Vous choisissez dans la limite du plafond ; si vous ne choisissez rien, le standard s'applique ;
- les **conditions** de la banque, par exemple un compte à vue ou une assurance : elles sont cochées, et vous décochez ce que votre client ne prend pas. Le taux est recalculé aussitôt.

CrediMatch retient ce que vous choisissez. La formule, la réduction et les conditions restent par banque dans le dossier : si vous le rouvrez plus tard, la carte calcule immédiatement avec votre choix, et le tableau de bord en tient compte. Les données du dossier et sa date de mise à jour n'en sont pas modifiées.

Ce qui découle du dossier, comme la quotité et la performance énergétique, vous ne le choisissez pas : la carte en tient compte. S'il manque une donnée pour cela, par exemple la valeur de vente forcée chez EB Lease, la carte calcule avec le taux le plus élevé qui peut s'appliquer et le signale : avec la donnée, le taux peut être plus bas. CrediMatch n'affiche pas de TAEG : il figure dans l'ESIS de la banque.

Ce qui peut figurer sur la carte à la place du tarif :

| Vous voyez | Ce que cela signifie |
|---|---|
| **Taux propre du dossier** | un taux figure à l'étape 5. Il l'emporte, pour chaque banque. La carte indique aussi ce que le tarif donnerait. Laissez le taux vide pour calculer avec le tarif. Chez Record, avec un taux variable, choisissez aussi la formule : elle décide de la majoration du minimum vital. Sans formule, vous obtenez *pas entièrement vérifié*. |
| un trait et *Aucun tarif* | la banque n'a pas de tarif à la date de test. Saisissez un taux à l'étape 5, ou choisissez une autre date |
| un trait et *La quotité n'est pas connue* | le taux dépend de la quotité. Complétez d'abord les données qui manquent en dessous |
| un trait pour une formule choisie auparavant | le tarif en vigueur ne connaît plus cette formule. Choisissez-en une autre |
| *Saisissez le taux pour chaque tranche, ou pour aucune* | un taux propre figure pour une partie des tranches. Saisissez-le partout, ou videz-le partout |

### Enregistrer une simulation

Pour une banque, cliquez sur **Enregistrer comme simulation**. La simulation apparaît dans le tableau **Simulations
enregistrées**, avec son propre montant et sa propre durée, le résultat, le taux avec la formule et la mensualité, et la date de
l'enregistrement. La variante, la version du tarif et des règles, et l'auteur s'affichent avec le choix des colonnes. Vous pouvez ainsi faire varier le montant ou la durée jusqu'à ce que cela passe, sans modifier le
dossier lui-même.

Une banque que votre organisation a désactivée (voir [Banques](banken.md)) n'est pas vérifiée. Elle figure en bas sous
**Désactivées par votre organisation**.

![L'étape Pré-scoring avec les banques Elantis et Record Credits côte à côte, chacune avec son résultat et ses chiffres clés, et en dessous Simulations enregistrées](images/dossier-prescoring-fr.png "Le pré-scoring par banque"){ .volle-breedte }

Avec plusieurs tranches, une simulation enregistre le montant total et la durée la plus longue. Les formules figurent côte à côte, et le taux reste
vide s'il diffère.

Toutes les simulations enregistrées de vos bureaux figurent ensemble sur l'écran [Simulations](simulaties.md).

## La demande de crédit

Pour une banque dont CrediMatch connaît le formulaire de demande, vous établissez la demande de crédit à partir d'une simulation
enregistrée, en pdf, dans les rubriques de ce formulaire. CrediMatch connaît le formulaire d'**EB Lease**. Vous téléchargez la demande et
la remettez vous-même à la banque : CrediMatch ne transmet rien.

### Ce que la demande reprend du dossier

Le formulaire demande plus que le pré-scoring : l'adresse et l'employeur de chaque demandeur, les crédits en cours, l'adresse des biens,
et qui introduit la demande. Vous complétez cela ici :

| Où | Quoi |
|---|---|
| Étape **2. Demandeurs**, par demandeur, dans le bloc **Pour la demande de crédit** | GSM, lieu de naissance, adresse, profession, employeur avec son adresse et son téléphone |
| Étape **3. Antécédents et charges**, par crédit en cours | le prêteur, le montant emprunté, la première échéance, et si le crédit est remboursé par le nouveau crédit. Un crédit remboursé ne compte plus dans les charges ni dans le taux d'endettement, auprès d'aucune banque. Si vous ne le précisez pas, le pré-scoring n'est pas entièrement vérifié et la liste des données manquantes le demande pour ce crédit. Pour un loyer ou une pension alimentaire, CrediMatch ne le demande pas |
| Étape **4. Garanties**, par bien, dans le bloc **Pour la demande de crédit** | rue et numéro, code postal et commune. Le pays figure déjà au bien |
| Étape **6. Particularités**, au crédit-pont | l'adresse du bien à vendre |
| **Organisation** > **Bureaux**, pour le bureau du dossier | le numéro d'inscription à la FSMA, le numéro d'entreprise et l'adresse (voir [Bureaux](kantoren.md#creer-ou-modifier-un-bureau)) |

Sur la carte d'EB Lease à l'étape **Pré-scoring** figure **Pour la demande de crédit : encore … données**. Cliquez dessus : vous voyez ce
que le formulaire demande encore, avec un bouton **vers l'étape 2** ou un lien **sous Bureaux**. Si tout est complété, vous lisez **Pour la
demande de crédit : tout ce que CrediMatch peut compléter est complété**. Rien de tout cela n'est obligatoire : ce qui reste vide figure comme ligne vide sur la demande, et
le client le complète à la main.

En dessous figure **Sur la feuille même, à la main** : ce que le formulaire demande et que CrediMatch ne sait pas. C'est toujours la case de l'autorisation, le lieu et la
date, et les signatures. Selon le dossier peuvent s'y ajouter : la date d'achat ou de construction d'un bien, les inscriptions hypothécaires, les revenus locatifs, la pension
alimentaire et le loyer.

L'adresse d'un bien figure à *Gelegen in*, avec le pays si le bien ne se trouve pas en Belgique. Le formulaire ne la demande que pour un
bien que le client possède déjà : le bien à vendre, un autre bien en garantie, et pour des travaux, une rénovation ou un refinancement
aussi le bien financé. Pour un achat, le bien acheté n'appartient pas encore au client et ne figure pas parmi les biens ; la liste ne
demande alors pas son adresse.

### Établir une demande de crédit

1. Chez EB Lease, enregistrez une simulation avec le montant et la durée que le client demande (voir [Enregistrer une simulation](#enregistrer-une-simulation)).
2. Dans **Simulations enregistrées**, cliquez sur **Demande**, sous **Reprendre**. Ce que vous venez de saisir est d'abord enregistré.
3. La fenêtre **Demande de crédit pour EB Lease** montre la simulation avec son résultat, et ce qui manque encore. Si la simulation n'est
   pas une acceptation, la fenêtre l'indique : vous pouvez tout de même établir la demande, la banque décide.
4. Pour chaque demandeur, saisissez le **Numéro de registre national**, le **Numéro de carte d'identité** et le **Numéro de compte**.
   Vous pouvez aussi les laisser vides : le client les complète alors à la main.
5. Cliquez sur **Établir la demande**. Vous voyez la demande telle qu'elle figure dans le pdf. Téléchargez-la avec le bouton de l'aperçu.
   <!-- AFBEELDING: la fenêtre Demande de crédit pour EB Lease avec la simulation, le résultat et les trois numéros par demandeur, du client d'essai fictif -->

Sur la demande figurent :

- le montant, la durée et la formule de la simulation, avec l'objet du crédit. Avec plusieurs tranches, ils y figurent par tranche, et un crédit-pont y figure
  séparément. Le taux n'y figure pas : c'est la banque qui le fixe. Le
  numéro du prospectus et la date de la liste des tarifs proviennent du tarif avec lequel la simulation a calculé. Si CrediMatch ne
  retrouve plus ce tarif, ils restent ouverts et la fenêtre le signale ;
- les demandeurs, leur ménage, leurs revenus et charges, et les biens, du dossier tel qu'il est à ce moment. Pour le bien à vendre figure *wordt verkocht* (sera vendu),
  avec la banque et le solde de l'hypothèque ;
- la case de l'autorisation à la banque, vide : le client la coche lui-même ;
- les données de votre bureau, et une place pour la signature de chaque demandeur.

La demande est en néerlandais : EB Lease ne fournit son formulaire qu'en néerlandais. Le nom du fichier contient la banque, le numéro du
dossier et la date, pas le nom du client.

Le numéro de registre national et le numéro de compte ont un chiffre de contrôle. Si l'un d'eux n'est pas correct, le message figure près de ce
champ et CrediMatch n'établit pas la demande. Un numéro bis est accepté. Le numéro de carte d'identité n'est pas contrôlé, car une carte
étrangère a une autre forme.

**Corriger quelque chose ?** Fermez l'aperçu. Vous revenez dans la fenêtre, et les numéros y sont encore. Adaptez ce qu'il faut et cliquez à nouveau sur **Établir la demande**.

### Ce que CrediMatch ne conserve pas

CrediMatch ne conserve pas la demande, ni les numéros de registre national, de carte d'identité et de compte. Ils figurent uniquement dans
le pdf que vous téléchargez. Si vous fermez la fenêtre, ils disparaissent ; pour une nouvelle demande, vous les saisissez à nouveau. Si la fenêtre contient des numéros avec
lesquels vous n'avez pas encore établi de demande, CrediMatch vous demande d'abord si vous voulez vraiment fermer. Ils ne
figurent pas non plus dans un [export](#exporter-un-dossier) du dossier.

CrediMatch note bien que vous avez établi une demande, pour quelle banque et pour quel dossier, mais sans les numéros.

!!! warning "Le pdf n'est pas chiffré"
    La demande contient les numéros et les données des demandeurs. Conservez-la en lieu sûr, et supprimez-la de votre ordinateur dès que
    la banque l'a reçue.

## Erreurs fréquentes

!!! warning "Presque chaque règle donne pas entièrement vérifié"
    Il manque une donnée dont la banque a besoin, par exemple la date de naissance d'un demandeur. La liste **Ces données
    manquent** indique lesquelles. Cliquez sur **vers l'étape …** et complétez-les. Revenez ensuite à l'étape
    **Pré-scoring** et cliquez à nouveau sur **Pré-scoring** : la barre des étapes montre déjà quelles étapes manquent
    encore de quelque chose.

!!! warning "Un achat avec deux biens n'est entièrement vérifié chez aucune banque"
    Indiquez à l'étape 4, pour le bien 2, si le client l'achète en même temps. Sans cette réponse, les banques ne savent pas si c'est le prix ou la valeur
    d'expertise qui compte (voir [Un deuxième bien](#un-deuxieme-bien)).

!!! warning "Un bien loué reçoit un résultat trop favorable"
    Vérifiez à l'étape 4 la réponse à *Que fait le client du bien ?*. Si elle est vide ou sur **Le client l'utilise lui-même**, les banques vérifient comme si le client
    y habitait lui-même. Dans un dossier plus ancien, cette réponse peut être erronée (voir [Un bien mis en location](#un-bien-mis-en-location)).

!!! warning "CrediMatch n'enregistre pas ou ne calcule pas"
    Un nombre ou une date est impossible quelque part. Le message cite le champ, et le demandeur, la charge, la tranche ou le bien concerné
    (voir [Si un nombre ou une date n'est pas correct](#si-un-nombre-ou-une-date-nest-pas-correct)).

!!! warning "Une banque indique que le dossier ne peut pas être calculé"
    Les autres banques calculent normalement. Vérifiez si le dossier contient un nombre ou une date inhabituels. Si vous ne trouvez rien, signalez-le avec le bouton en haut à droite.

!!! warning "Toutes les banques affichent le même taux"
    Un taux figure à l'étape 5 : il l'emporte pour chaque banque. Videz-le pour calculer avec le tarif de chaque banque.

!!! warning "Après la scission, la mensualité est plus élevée"
    C'est normal : une tranche plus courte a une mensualité plus élevée. Le client paie donc plus avant la pension, et moins après. Si la
    banque refuse encore, adaptez les montants : moins dans la tranche courte réduit la mensualité avant la pension.

!!! warning "Le dossier d'un collègue n'apparaît pas dans la liste"
    Vous ne voyez que les dossiers des bureaux que vous pouvez voir. Demandez à l'administrateur de votre organisation de
    vous ajouter à ce bureau (voir [Bureaux](kantoren.md)).

!!! warning "Une banque manque au pré-scoring"
    Votre organisation l'a désactivée. Vous le voyez sous **Organisation** > **Banques**.

!!! warning "Une simulation n'a pas de bouton Demande"
    Le bouton n'apparaît que pour une simulation enregistrée d'une banque dont CrediMatch connaît le formulaire de demande, et pour un
    dossier créé dans CrediMatch. Pour un dossier qui provient d'une autre application, il n'apparaît pas.

!!! warning "La fenêtre indique qu'un numéro n'est pas correct"
    Un chiffre a été mal saisi, ou le numéro figure dans le mauvais champ. Vérifiez-le sur la carte d'identité ou l'extrait de compte du
    client. Si vous ne pouvez pas le vérifier, laissez le champ vide : le client le complète à la main.

## Voir aussi

- [Tableau de bord](dashboard.md)
- [Simulations](simulaties.md)
- [Bureaux](kantoren.md)
- [Banques](banken.md)
