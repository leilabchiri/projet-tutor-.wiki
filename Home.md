
Introduction
Ce travail présent une suite de recherches réalisées, au premier semestre de l'année, sur les interfaces cerveau machine.
Nous nous sommes concentrés, dans ce deuxième moment, sur l’aspect «traitement du signal » relatif à la conception de ce dernier.
Notre travail s’inscrit dans l’ensemble des travaux visant à fournir des méthodes efficaces dans la reconnaissance de tâches mentales d'une personne automatiquement et au temps réel.
Ce que veut dire, faciliter l'extraction des informations spécifiques aux potentiels évoquées à partir d'EEG.
Afin d'extraire cette information, il est, d'abord, nécessaire de développer une méthodologie qui permet de simuler les différents signaux donnés et, au même temps, capable de calculer et préserver toute caractéristique nécessaire (fréquentielle et spatiale) de signal.
Donc, nous avons tenté de simplifier le travail du système de reconnaissance pour qu’il puisse reconnaître une tâche mentale spécifique parmi le contenu de l’activité cérébrale mesurée par EEG automatiquement et sans l'intervention d'un opérateur.
L'hypothèse de départ porte sur les signaux issus des capteurs.
Le résultat attendu de cette étape serait donc de:
•	Simuler les différentes données (les fichiers CSV).
•	Utilisant deux types d’information, spatiale et fréquentielle, relative à chaque courbe et les prendre comme référence de comparaison.
•	Faire une étude comparative avec les données 'références'.
•	Identifier la nature de l'activité à partir de données des courbes.

Synopsis
La première partie de ce rapport (chapitre1) constitue un rappel des concepts de base de BIC ainsi que les signaux EEG.
La seconde partie du rapport est consacrée à étudier les systèmes déjà développé pour identifier l’activité cérébrale.
Le chapitre 3 présente la description spécifique de notre travail ainsi que le résultat obtenu.
Finalement, quelques perspectives sont abordées en conclusion.



















I. Introduction
Ce chapitre présente les Interfaces Cerveau-Machines (ICM) et leur concept général.
Nous décrivons les différentes étapes de traitement qui sont nécessaires à leur conception. Après avoir défini le concept général d’une ICM.
Nous expliciterons après les principes de base de l’électroencéphalographie (EEG) le système actuellement le plus adapté à la conception d’ICM.
II. Interface cerveau machine:
Une ICM est un système qui permet le contrôle direct d’un ordinateur à partir des simples signaux émis par le cerveau.
Une ICM nécessite en effet l’assemblage de plusieurs briques de base pour pouvoir fonctionner. Ces briques sont explicitées de manière schématique sur la figure 1 :







L’activité induite par cette tâche mentale est évaluée, traitée puis convertie en une « commande mentale » qui est envoyée au système électronique.
La plupart des systèmes fournissent alors un retour perceptif au sujet afin qu’il puisse modifier et/ou corriger sa commande.

La fiabilité d’une ICM dépend de la capacité du système à extraire de l’ensemble de l’activité cérébrale du sujet les informations pertinentes caractérisant l’état mental de celui-ci.
III. Électroencéphalographie:
L’EEG (électroencéphalographie) qui est la technique la plus utilisée dans le domaine des ICM. Son faible coût et sa simplicité d’utilisation par rapport aux autres techniques d’imagerie en ont fait un système de choix. Les capteurs EEG sont des électrodes Ag/AgCl (Argent/Chlorure d’argent) d’un rayon d’environ 5 mm, généralement placés à des positions standardisées. Ils permettent de capter principalement l’activité des neurones orientés perpendiculairement à la surface du crâne.
On estime qu’il faut environ 106 neurones orientés dans le même sens et fonctionnant de manière synchrone pour que le potentiel engendré puisse être observable au niveau du scalp à l’aide de capteurs EEG.
III.1. Lecture d’EEG
Le traçage d’EEG dépend de l’état d’activation des neurones enregistrés, cet état se traduire par des variations de fréquence et d’amplitude des ondes enregistrées.
III.1.1.Modulation des rythmes cérébraux
Les activités des neurones sont classées selon leur fréquence en 5 groupes :
δ (delta) :
Oscillations très lentes (0,1 à 3,5 Hz) d’amplitude importante principalement observées chez l’adulte pendant le sommeil profond.
θ (thêta) :
Rythme légèrement plus rapide (4 à 7,5 Hz), il a été observé dans les processus émotionnels et cognitifs.



α (alpha) :
Oscillations entre 8 et 13 Hz souvent associées à des états de relaxation. Il est particulièrement visible dans les parties occipitales et a l’amplitude la plus importante des différents rythmes connus.
• μ (mu) : ∼ 10 Hz :
Ce rythme se distingue du rythme α par les zones cérébrales qu’il implique : le cortex sensori-moteur. Pour cette raison, on l’appelle aussi le rythme sensori-moteur. Il est bloqué lors de la préparation d’un mouvement.
• β (beta) :
Oscillations relativement rapides (entre 13 et 30 Hz) observées chez l’adulte éveillé. Il est particulièrement impliqué dans l’exécution des mouvements.
γ (gamma) :
Oscillations rapides (> 30 Hz) souvent associées aux processus cognitifs supérieurs.
Le Figure ci-dessous présente ces rythmes 








Les paroxysmes EEG :
Un paroxysme EEG peut être décrit comme un événement transitoire, une forme d’onde, avec un départ brutal et une fin brutale, qui atteint très rapidement son maximum amplitude. Son amplitude est au moins deux fois supérieure à l’activité de fond.
III.2.2 L''interpretation de EEG
L’interprétation de l’EEG reste le travail des neurologues ou des neurophysiologistes, pour automatiser l'interprétation d’EEG, il faut absolument extraire certains paramètres.
Après quelque recherche fait, on a constaté que l’analyse d’une trace EEG repose sur deux types de paramètres:
•	La fréquence
•	L’amplitude 
•	ou des rythmes dominants (dont on a parlé dans les paragraphes d'avant)
On a pris cette hypothèse comme la base de notre travail présentée dans chapitre 3.
Après avoir décrit les différents systèmes qui sont en mesure de créer un moyen de communication entre le cerveau, nous allons à présent nous intéresser aux techniques qu’il faut mettre en œuvre pour rendre le système capable de reconnaître une activité cérébrale spécifique parmi un ensemble d’activités.
Les traitements se font généralement en deux parties :
Tout d’abord, on extrait à partir de l’activité cérébrale un ensemble de caractéristiques qui sont aptes à rendre compte de l’état mental du sujet. 
Ensuite on compare ces caractéristiques à un ensemble de données connues.
Cette procédure est très générale et vise à trouver une fonction mathématique qui permet d’inférer la tâche que réalise le sujet en fonction de son activité cérébrale.


Le nombre de méthodes utilisées dans ce domaine est très important, la plupart d'eux a été développé pour des systèmes basés sur l’EEG.(on présente quelque uns dans le chapitre 2).
Or on a vu dans les sections précédentes qu’une tâche mentale pouvait la plupart du temps être caractérisée selon trois domaines.
Ces paramètres, serons appelés dans la suite de ce travail, pour l'identification de l’activité cérébrale.
VI. Conclusion:
Ce chapitre était une introduction pour préciser les points qui nous intéresse dans le domaine de traitement de signal EEG  et que serons par la suite une hypothèse dans notre travail









Chapitre 2 : 
OpenViBE










I. Introduction :
Le nombre de laboratoires travaillant sur les interfaces cerveau-ordinateur est maintenant très élevé et les publications scientifiques augmentent de manière exponentielle dans ce domaine
Les défis scientifiques posés par les interfaces cerveau-ordinateur peuvent être décomposés en quatre axes de recherche :
•	Recherche sur le matériel d’acquisition des données cérébrales, de manière à minimiser le nombre d’électrodes utilisées et à augmenter au maximum le rapport signal/bruit.

•	Une recherche neurophysiologique, pour découvrir et valider des activités mentales qui sont à la fois facilement contrôlables par l’utilisateur du système et détectables par le système dans l’EEG.

•	Une recherche en traitement du signal, pour optimiser et rendre plus rapides et plus fiables l’extraction et l’analyse en temps-réel des activités mentales de l’utilisateur.

•	Une recherche pour améliorer l’utilisation des interfaces et l’exploitation du nombre réduit d’états mentaux qu’il est actuellement possible d’extraire.

II. OpenViBE :

OpenViBE est un logiciel libre et open source. Il fonctionne sur les systèmes d'exploitation Windows et Linux. C’est une plateforme logicielle dédiée à la conception, les essais et l'utilisation d'interfaces cerveau-ordinateur.

Le logiciel OpenViBE propose un outil simple d’accès, mis au service d’applications dans les domaines du multimédia et de la santé.
Il s’adresse aussi bien à un public d’initiés (laboratoire de recherche en traitement du signal pouvant l'utiliser pour réaliser des prototypes et tester des prototypes d’interfaces cerveau-ordinateur) que de non-spécialistes : cliniciens (souhaitant simplement utiliser une telle interface dans une application thérapeutique) ou entreprises (développeurs de jeu vidéo utilisant OpenViBE comme périphérique d’interaction).
II.1.Quelques exemples d’applications développées avec OpenViBE :
II.1.a. P300 Speller
Des lignes et des colonnes de lettres sont successivement surlignées sur l’écran. Il est alors demandé à l'utilisateur de focaliser son attention sur une lettre à épeler.
Lorsque la ligne ou la colonne contient la lettre choisie, une réponse cérébrale particulière est générée. Cette réponse est déclenchée quand l’individu a détecté un stimulus attendu qui apparaît de manière imprévisible.
Elle est connue des chercheurs sous le nom de P300, car il s'agit d'une onde positive qui survient environ 300 ms après la stimulation.
Grâce à cette réponse, on peut donc savoir sur quelle lettre la personne focalisait son attention. Ce qui traduit aussi la rapidité de programme dans la lecture et l'identification de l’action transmit le  signal EEG.
Le figure ci-dessous montre l'interface OpenVibe utilise le P300 :









II.2.b. Les jeux vidéo :
Le jeu vidéo entre dans le projet OpenViBE2.
OpenViBE2 a permis aux chercheurs d’inventer de nouveaux concepts pour interagir avec des jeux vidéo de manière plus originale et efficace, et de proposer plusieurs premières mondiales :
- Intégration naturelle des ICO dans les mondes virtuels :
Les chercheurs ont étudié comment mieux intégrer les stimulations nécessaires à certaines interfaces cerveau ordinateur basées sur des réponses cérébrales en intégrant les stimuli visuels directement dans le monde virtuel.
- Adaptation automatique du monde virtuel à l’état mental du joueur : l’environnement virtuel est modifié automatiquement en fonction de l’état mental.
Exemples de jeu :
•	MindShooter (Inria) : Dans ce jeu, l’utilisateur contrôle un vaisseau spatial représenté en bas de l’écran et doit détruire des vaisseaux ennemis situés en haut de l’écran. Il dispose de trois commandes : aller à droite, aller à gauche, et tirer. Pour les activer, il doit se concentrer sur
la zone du vaisseau correspondant à l’action qu’il souhaite déclencher.

•	Bain Invaders (GIPSA-LAb): Ce jeu est inspiré du jeu japonais « Space Invaders ». Il faut également détruire les vaisseaux situés à l’écran grâce à une réponse cérébrale qui se produit dès qu’un évènement rare et attendu surgit.

•	Brain Arena (Inria) : Ce jeu « multi-joueurs » de football simplifié permet à deux utilisateurs de jouer ensemble ou l’un contre l’autre avec leur activité cérébrale

III. Conclusion :
Ce chapitre était une brève présentation du logiciel OpenViBE, c’est qui montre la capacité de ce logiciel d’identifier l’action transmis dans  EEG.
 Dans le chapitre qui suit, nous allons présenter notre travail et montrer le résultat qu’on a obtenu  après la réalisation.





















Chapitre 3: 
Conception et réalisation

















I. Objectifs
Le présent chapitre est consacré à la présentation de la phase d’analyse et de conception détaillée et la partie réalisations. 
Pour mieux comprendre le système à développer (une méthodologie de traitement dédiée à l’identification de l'activité cérébrale émis par l'enregistrement EEG), nous allons présenter les diagrammes de cas d’utilisation, séquences et le diagramme d’activité. Pour cela nous avons choisi d’adopter l’approche orientée objet et le langage de modélisation UML. 

II. Contraintes
Il est à prendre en considération qu'on travail sur des données sur des fichiers csv et pas vraiment en temps réel
Aussi le fait que nous avons découvert le sujet de ICM, donc la moitié de notre temps était plus pour approfondir la connaissance de cette technologie et surtout de préciser l'état de l'art.
Nous avons donc fait évoluer notre travail en fonction des données acquis.
Dans un premier temps on va décrit l'architecture de notre travail:
III. Conception 
III.1 Architecture:
On va partager cette partie comme suit selon le type de l'architecture :
•	L’architecture fonctionnelle, qui raisonne en termes de fonctionnalités de l’application et des liens entre ces fonctionnalités.

•	L’architecture technique, qui fait les choix techniques d’outils et d’implémentation et s’intéresse a la problématique du déploiement.



III.1.1 Architecture fonctionnelle:
Il s’agit a cette étape de prendre en compte le cahier des charges de notre interface
a.	 Identification des acteurs.

Les acteurs sont les utilisateurs du système et qui sont responsables de son exploitation
Acteur humain :
Utilisateur de l'application
Acteur non humain :

 
Tableau 1: Acteur non humain
b.	Diagramme de cas d’utilisation :

Ce diagramme illustre les relations entre les cas d’utilisation de l’application, ainsi il permet de décrire le comportement du système via utilisateur :
 
 


c. Diagramme d’activités 

Le diagramme d'activités contient des activités qui s'enchainent. 

 

b.Diagramme de séquence :

 

Les différents scenarios proposés : 
Description générale de l'interface :


 

	Tableau 2 Description générale de l'interface

 

V.1.1 Description de fonctionnement de menu droite:
 
Tableau 3 : Description de fonctionnement de menu droite










V.2 Scénario 2

V .2.1 Description de fonctionnement de menu gauche :
 

Tableau4 : Description de fonctionnement de menu gauche
VIII. Architecture technique
L’architecture technique fait des choix d’implémentation matériels et logiciels.
Pour réaliser notre application on a utilisé Logiciel :  
•	Matlab
•	StarUml 
•	Accès 
Langage
•	 Uml 
Matlab : 


VIII.1. MATLAB
Le logiciel MATLAB  est l’un des logiciels de mathématique les plus utilisés 
MATLAB permet d’effectuer plusieurs tâches comme les calculs numériques, l’implémentation d’algorithme, la création d’interface d’utilisateur ou encore la communication avec des logiciels dans plusieurs langues différentes.
En plus de ces quelques fonctions, le logiciel offre à l’utilisateur la possibilité d’accéder à des bibliothèques et des fonctions mathématiques très variées. 
Il est également équipé d’une fonction qui permet de créer des interfaces graphiques en 2D et 3D.
 Ce logiciel est plus utilisé par les universitaires, les centres de recherche, et il  est compatible avec l’environnement Windows.

Exemple de ligne de code réalisé :
TELECHARGER LE FICHIER CSV:










VIII.2. StarUml 
Nous avons réalisé la conception de ce projet à l’aide de l’AGL (Atelier de Génie Logiciel) «StarUML ». StarUML offre un environnement complet de développement de logiciels en équipe. C’est un ensemble d’outils permettant de couvrir le cycle de vie du logiciel (Analyse, conception, réalisation, maintenance,…). Son objectif consiste à améliorer le suivi, améliorer la qualité (fiabilité, maintenance, évolutivité…), améliorer la productivité… Il intègre des outils adaptés aux différentes phases de la production d'un logiciel et facilite la communication et la coordination entre ces différentes phases.
VIII.3. Accès : 
Pour la base de données on a choisie Access via que nos données est sous forme de fichiers 
CSV.
Access est un Système de Gestion de Bases de Données Relationnelles...

VIII. 4. UML 
           L’UML est le langage de modélisation orienté objet le plus connu et le plus utilisé au monde. Il est indépendant des langages d’implémentation et des domaines d’application. C’est une notation graphique conçue pour représenter, spécifier, construire et documenter les systèmes logiciels. [7] Objectifs : – modélisation de systèmes utilisant les techniques orientées objet, depuis la conception jusqu’à la maintenance. – création d’un langage abstrait compréhensible par l’homme et interprétable par les machine.
IX. Réalisation 
Cette partie concerne la présentation de l’application et le travail accompli avec des captures d’écrans de l’application : 
IX.1. Interface d’accueil :
Comme on voit sur la capture d’écran ci-dessous, l’interface est très basique.
Il contient tous les composants nécessaires pour visualiser, importer , afficher et comparer les  objets. On peut exécuter de nombreuses tâches directement dans cette interface.

 

Le simple appuie sur un de ces boutons mène a la l’affichages de l’electogramme EEG de l’activité choisie, ce qui est pour nous les références de comparaison.

 


Au meme temps que l’affichage de signal EEG, l’amplitude et la fréquence  serons calculé et affiché :

 
Figure : Simulation et affichage de l’amplitude et fréquence

 
Figure 8 : l’apport des nouvelles données





Dans cette capture écran, nous voulons monter les différentes étapes de fonctionnement de l’application. Après la sélection de données comme indique la capture d’avant, on appuie sur 
 
Figure 9 : Résultat de traitement de signal entrant
le bouton « Résultat », on voix que l’application a réussi de connaitre la nature de l’activité apporté dans le signal EEG.










Conclusion générale et perspectives

Dans ce chapitre final, nous revenons sur le travail accompli et proposons des pistes de poursuite du projet.
A ses débuts, notre travail avait été lancé avec plusieurs objectifs:
Le premier était de recenser les apports existants de l'apprentissage automatique des signaux EEG et de chercher à développer de nouveau.
Le deuxième était de penser à un modèle et un moteur de prise de décision automatique pour identifier la nature de l'activité exercée.
Le troisième était de développer cette application en utilisant les outils proposés.
Après une étude de domaine d’apprentissage et de traitement des signaux, nous avions pu préciser notre problématique. Notre objectif principal a, alors, été d'améliorer les possibilités identification automatique de signal EEG.
Notre deuxième objectif, dans le courant de ce travail, était d'étudier les possibilités de trouver un algorithme qui soit la base de cette identification et la référence de la prise de décision.
Suivant ces objectifs, nous nous sommes alors attelés à la conception et à la réalisation d'une application regroupant les fonctionnalités que nous avions définies:
•	Capable de simuler les données.
•	Réaliser une étude comparative avec la nouvelle donnée entrante. 
•	Décider et donner la nature de l'activité.
Nous avons, grâce à cette interface, pu mener notre première expérience de développement avec MATLAB.



Toutefois, nous avons débuté ce projet avec un sujet très vaste.
 C'est pour cela, il reste encore beaucoup à faire, dont nous n’avons pas eu l’occasion d’aborder tous les

 aspects. Notamment, nous avons identifié une autre problématique (la différence entre l'état d'esprit de chaque personne.)Nous avons bien conscience que les résultats de tests, que nous avons à présenter, sont peu nombreux et donc peu pertinents.

Comme perspectives nous allons ici mentionner les pistes que nous voyons pour la poursuite de notre projet.
Toutefois, des futurs tests seront de changer notre carenciel de travail, développer une interface avec le langage JAVA J2EE et le HTML5 et pourraient être encore facilités par l’ajout de fonctionnalités, comme l’import automatique des données EEG, et, aussi, plus loin, de développer un mécanisme capable de répondre et réagir après l’identification










Sommaire
Introduction	1
I. Introduction	3
II. Interface cerveau machine:	3
Figure1: Représentation schématique d’une interface cerveau-machine	3
III. Électroencéphalographie:	4
III.1. Lecture d’EEG	4
III.1.1.Modulation des rythmes cérébraux	4
III.2.2 L''interpretation de EEG	6
VI. Conclusion:	7
Chapitre 2 :	8
OpenViBE	8
I. Introduction :	9
II. OpenViBE :	9
II.1.Quelques exemples d’applications développées avec OpenViBE :	10
II.1.a. P300 Speller	10
II.2.b. Les jeux vidéo :	11
III. Conclusion :	11
Chapitre 3:	13
Conception et réalisation	13
I. Objectifs	14
II. Contraintes	14
III. Conception	14
III.1 Architecture:	14
III.1.1 Architecture fonctionnelle:	15
Acteur non humain :	15
V.1.1 Description de fonctionnement de menu droite:	19
V.2 Scénario 2	20
V .2.1 Description de fonctionnement de menu gauche :	20
VIII. Architecture technique	20
VIII.1. MATLAB	20
VIII.2. StarUml	21
VIII.3. Accès :	22
VIII. 4. UML	22
IX. Réalisation	22
IX.1. Interface d’accueil :	22
Conclusion générale et perspectives	27


