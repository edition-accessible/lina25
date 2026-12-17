---
layout: document
title: "Guide d'affichage des métadonnées d'accessibilité pour les publications numériques 2.1"
subtitle: "Traduction française non officielle"
date: 2026-12-17
previous: ../pages/diffuser.html
titlePrev: Informer
description: "Traduction française non officielle du guide du W3C pour l'affichage des métadonnées d'accessibilité, version 2.1."
---

<style>
.note { border-left: 4px solid #5c64b4; padding: 0.5em 1em; margin: 1em 0; }
.document dt { font-weight: bold; margin-top: 1em; }
.document dd { margin-left: 2em; }
</style>

<div class="note" role="note" markdown="1">
**Ce document est une traduction française non officielle**, réalisée par <abbr title="laboratoire européen de la lecture numérique (European Digital Reading Lab)">EDRLab</abbr>, du rapport [Accessibility Metadata Display Guide for Digital Publications 2.1](https://www.w3.org/publishing/a11y/metadata-display-guide/guidelines/){:lang="en"}, publié en anglais par le Publishing Community Group du <abbr title="consortium qui élabore les normes du Web (World Wide Web Consortium)">W3C</abbr> le 22 décembre 2025. Elle peut contenir des erreurs&nbsp;: **seule la version originale en anglais fait référence**.

Les libellés à afficher ne sont pas traduits littéralement. Ils sont repris tels quels du [vocabulaire français établi par EDRLab](https://w3c-cg.github.io/publ-a11y-display-guide-localizations/lang/fr-FR/display_guide_vocabulary_edrlab.json), qui a été adapté au contexte français. Les documents vers lesquels renvoie cette page sont pour la plupart en anglais.

Pour une présentation résumée, consultez les [recommandations pour l'affichage des informations d'accessibilité](../ressources/Informer).
</div>

[Rapport final de groupe communautaire](https://www.w3.org/standards/types#reports), 22 décembre 2025

Version traduite&nbsp;:
: <https://www.w3.org/community/reports/publishingcg/CG-FINAL-a11y-display-guidelines-20251222/>

Dernière version publiée&nbsp;:
: <https://w3c-cg.github.io/publ-a11y/metadata-display-guide/guidelines/latest/>

Dernière version de travail&nbsp;:
: <https://w3c-cg.github.io/publ-a11y/metadata-display-guide/guidelines/>

Responsables de la rédaction&nbsp;:
: Charles LaPierre ([Benetech](https://benetech.org/))
: Gregorio Pellegrino ([Fondazione <abbr title="fondation italienne pour le livre accessible (Libri Italiani Accessibili)">LIA</abbr>](https://www.fondazionelia.org/))
: Gautier Chomel ([EDRLab](https://www.edrlab.org/))
: George Kerscher ([<abbr title="système d'information numérique accessible (Digital Accessible Information System)">DAISY</abbr> Consortium](https://daisy.org/))

Retours&nbsp;:
: [GitHub w3c/publ-a11y](https://github.com/w3c-cg/publ-a11y/) ([demandes d'intégration](https://github.com/w3c-cg/publ-a11y/pulls), [nouveau ticket](https://github.com/w3c-cg/publ-a11y/issues/new/choose), [tickets ouverts](https://github.com/w3c-cg/publ-a11y/issues))

[Copyright](https://www.w3.org/policies/#copyright) © 2025 les contributeurs et contributrices de la spécification <span lang="en">Accessibility Metadata Display Guide for Digital Publications 2.1</span>, publiée par le [Publishing Community Group](https://www.w3.org/groups/cg/publishingcg/){:lang="en"} selon les termes du [W3C Community Final Specification Agreement (FSA)](https://www.w3.org/community/about/agreements/fsa/){:lang="en"}. Un [résumé](https://www.w3.org/community/about/agreements/fsa-deed/) accessible aux non-juristes est disponible.

## Résumé {#abstract}

Il est utile de connaître l'accessibilité d'une publication, quelles que soient les capacités de la personne qui la lit&nbsp;: des fonctionnalités comme la possibilité d'ajuster l'affichage améliorent l'expérience de lecture pour tout le monde. Ces lignes directrices proposent un cadre commun pour présenter de manière conviviale les déclarations contenues dans les métadonnées d'accessibilité des publications. L'objectif est d'offrir des informations faciles à comprendre, quelles que soient les connaissances techniques, et cohérentes d'une publication à l'autre et d'un catalogue numérique à l'autre.

## Statut de ce document {#sotd}

Cette spécification a été publiée par le [Publishing Community Group](https://www.w3.org/groups/cg/publishingcg/){:lang="en"}. Elle n'est pas un standard du W3C et n'est pas sur la voie de standardisation du W3C. Veuillez noter que d'autres conditions s'appliquent en vertu du [W3C Community Final Specification Agreement (FSA)](https://www.w3.org/community/about/agreements/final/){:lang="en"}. En savoir plus sur les [groupes communautaires et les groupes d'affaires du W3C](https://www.w3.org/community/).

Les [tickets GitHub](https://github.com/w3c-cg/publ-a11y/issues) sont à privilégier pour discuter de cette spécification.

## Table des matières
{: #toc .no_toc}

* Table des matières
{:toc}

## 1. Introduction {#intro}

### 1.1 Vue d'ensemble {#overview}

Lire une publication numérique est une expérience très personnelle. Pour la plupart des gens, c'est une habitude, et l'on se préoccupe peu de la manière dont le titre a été obtenu avant d'être lu. On peut se rendre dans une librairie ou une bibliothèque, chercher le titre pour l'acheter en ligne, ou se le voir attribuer par un enseignant ou une enseignante pour un cours.

Imaginons maintenant que la personne est aveugle et qu'elle dépend d'une technologie d'assistance. Elle en a besoin pour l'achat autant que pour la lecture du livre numérique. Elle peut se demander&nbsp;: le lecteur d'écran fonctionnera-t-il avec ce titre&nbsp;; les images ont-elles des descriptions qui seront énoncées&nbsp;; y a-t-il des numéros de page accessibles&nbsp;; l'ordre de lecture est-il correct, de sorte qu'un avertissement soit annoncé avant le paragraphe qui pourrait présenter un danger&nbsp;? Toutes ces questions d'accessibilité sont autant d'obstacles possibles au moment d'acheter, puis de lire, une publication numérique, quel que soit son format.

La bonne nouvelle est que de plus en plus de maisons d'édition créent des publications numériques nativement accessibles (c'est-à-dire accessibles dès la conception, et non corrigées après coup) et font valider ou auditer leur accessibilité par des organisations indépendantes.

Ces lignes directrices aident celles et ceux qui souhaitent présenter directement les métadonnées d'accessibilité au public à comprendre comment restituer, dans une interface et une expérience utilisateur (UI/UX) conviviales, les déclarations d'accessibilité contenues dans des métadonnées lisibles par machine. Ce document s'adresse aux responsables de la mise en œuvre&nbsp;: librairies, bibliothèques, détaillants, distributeurs, etc. Les créateurs et créatrices de contenus auront intérêt à lire ces lignes directrices et sont encouragés à suivre la [section sur les exigences de conformité et de découvrabilité d'<abbr title="format de publication numérique (electronic publication)">EPUB</abbr> Accessibility 1.1 et ses techniques](https://www.w3.org/TR/epub-a11y-11/).

<div class="note" role="note" markdown="1">
**Note**

Ce document présente des lignes directrices générales, sans entrer dans les questions techniques liées aux différents standards de métadonnées de l'industrie du livre.

Des [techniques sont donc disponibles](#techniques) pour montrer aux équipes de développement comment récupérer les données et afficher les informations décrites dans ce document.
</div>

Les métadonnées présentes dans une publication numérique, ou dans une notice externe correspondante, peuvent contenir des déclarations d'accessibilité importantes, qui aident à trouver une publication et à déterminer si elle répond à des besoins d'accessibilité précis.

Ces métadonnées d'accessibilité utilisent des vocabulaires contrôlés. Elles peuvent ainsi être extraites et affichées de façon uniforme d'une publication à l'autre, et localisées dans différentes langues d'interface. La seule exception est le résumé d'accessibilité, qui permet de formuler des déclarations propres à une publication et d'ajouter des informations que les autres métadonnées ne couvrent pas.

Un point important&nbsp;: le rôle de la métadonnée de résumé d'accessibilité a changé dans la dernière version de la spécification EPUB Accessibility. Il est donc recommandé de lire attentivement la section [Résumé d'accessibilité](#accessibility-summary).

Ce document donne des indications sur la manière de regrouper et d'afficher, pour le public, les déclarations contenues dans les métadonnées. Il ne s'agit pas de règles strictes, mais de suggestions visant à offrir une expérience cohérente d'un portail à l'autre. Les différents responsables de la mise en œuvre peuvent choisir d'appliquer ces lignes directrices de façon légèrement différente. La section [Mises en œuvre](#implementations) en donne quelques exemples.

### 1.2 Traitement des métadonnées {#processing-guide}

Le schéma suivant montre comment ces lignes directrices s'articulent avec les techniques propres à chaque format, dans le processus de réception et d'affichage des métadonnées d'accessibilité.

![Schéma, en anglais, du traitement des métadonnées EPUB, PDF, ONIX et MARC. La description suit.](https://www.w3.org/community/reports/publishingcg/CG-FINAL-a11y-display-guidelines-20251222/media/MetadataProcessing.png)

<div class="note" role="note" markdown="1">
**Note**

L'intégration des formats <abbr title="format de document portable (Portable Document Format)">PDF</abbr> et <abbr title="format de catalogage lisible en machine (Machine-Readable Cataloging)">MARC</abbr> est en cours. Le schéma et le texte de cette section seront mis à jour dans de prochaines versions, au fur et à mesure que les documents correspondants seront finalisés.
</div>

Le schéma distingue deux façons dont les métadonnées accompagnent une publication. La première concerne les formats de publication numérique qui intègrent directement des métadonnées d'accessibilité (EPUB et PDF). La seconde concerne les formats de notices externes (<abbr title="norme d'échange d'informations sur les livres (Online Information Exchange)">ONIX</abbr> et MARC), qui accompagnent la publication numérique tout au long de la chaîne d'approvisionnement.

Dans certains cas, une publication numérique peut comporter à la fois des métadonnées internes et externes (par exemple, un EPUB peut contenir des métadonnées d'accessibilité dans son document de paquetage et être fourni à un revendeur avec une notice ONIX). Les revendeurs et les équipes qui développent les systèmes de lecture déterminent alors eux-mêmes quel jeu de métadonnées ils afficheront.

<div class="note" role="note" markdown="1">
**Note**

Ce guide suppose que les métadonnées sont déjà dans l'un des formats décrits dans le schéma. Selon la manière dont elles sont transmises, une transformation peut toutefois être nécessaire. Par exemple, un revendeur qui préfère ne traiter que des métadonnées ONIX pour l'affichage devra d'abord traiter les métadonnées intégrées dans un EPUB ou un PDF pour créer l'ONIX.

La transformation des métadonnées n'entre pas dans le champ de ce document, pas plus que la manière de concilier des métadonnées fournies sous plusieurs formes. Le guide suppose que ces traitements ont déjà eu lieu. Pour les correspondances entre formats, voir l'[Accessibility Properties Crosswalk](https://www.w3.org/2021/a11y-discov-vocab/latest/crosswalk/){:lang="en"}.
</div>

Le niveau suivant du schéma indique les standards d'encodage attendus pour chaque format. Ce guide suppose que les métadonnées sont conformes à un standard reconnu, sans quoi il serait difficile d'anticiper et de traiter les informations reçues&nbsp;:

- Pour EPUB, le standard EPUB Accessibility \[[epub-a11y-11](#bib-epub-a11y-11)\] définit les métadonnées obligatoires et recommandées pour les publications accessibles. Les techniques d'EPUB Accessibility \[[epub-a11y-tech-11](#bib-epub-a11y-tech-11)\] expliquent comment appliquer ces métadonnées.
- Pour ONIX, les caractéristiques d'accessibilité de la publication numérique correspondante sont exprimées à l'aide de [listes de codes](https://ns.editeur.org/onix/fr) \[[onix](#bib-onix)\]. La note d'application [Providing accessibility metadata in ONIX (advanced)](https://www.editeur.org/files/ONIX%203/APPNOTE%20Accessibility%20metadata%20in%20ONIX%20(advanced).pdf){:lang="en"} explique comment appliquer ces valeurs.
- Pour PDF, le standard PDF/UA \[[iso14289-1](#bib-iso14289-1)\] \[[iso14289-2](#bib-iso14289-2)\] et [Including Custom Metadata Structures in PDF](https://pdfa.org/wtpdf/){:lang="en"} définissent comment intégrer des métadonnées d'accessibilité dans les documents.

Une fois que l'on sait comment les métadonnées sont encodées et exprimées, l'étape suivante consiste à utiliser les algorithmes définis dans les documents de techniques correspondants pour repérer les informations et les traduire en énoncés lisibles par tout le monde. Ces documents s'adressent principalement aux équipes de développement, pour les aider à traiter les grammaires de balisage propres à ces métadonnées.

Enfin, le présent document apparaît à la dernière étape du traitement, car il définit plus en détail le rôle de chaque métadonnée et donne des priorités d'affichage pour le lectorat.

### 1.3 Techniques d'affichage {#techniques}

Pour aider les équipes de développement à mettre en œuvre ces lignes directrices, des notes détaillées expliquent comment extraire les informations des standards de métadonnées de l'industrie du livre.

Au moment de la publication de ce document, les techniques disponibles sont les suivantes&nbsp;:

- [Display Techniques for EPUB Accessibility Metadata 2.1](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/){:lang="en"} (techniques d'affichage des métadonnées d'accessibilité EPUB)
- [Display Techniques for ONIX Accessibility Metadata 2.1](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/){:lang="en"} (techniques d'affichage des métadonnées d'accessibilité ONIX)

<div class="note" role="note" markdown="1">
**Note**

Les maisons d'édition mettent à jour leurs notices ONIX lorsque c'est nécessaire. Il faut s'attendre à ce que des métadonnées d'accessibilité «&nbsp;inconnues&nbsp;» soient d'abord fournies, puis changent à mesure que des informations deviennent disponibles. Les responsables de la mise en œuvre doivent donc se préparer à actualiser les métadonnées d'accessibilité à chaque nouveau flux ONIX.
</div>

### 1.4 Terminologie {#terminology}

Plusieurs termes utilisés dans ces lignes directrices doivent être définis pour plus de clarté&nbsp;:

<dl>
<dt><dfn id="dfn-digital-publication">publication numérique</dfn> (<span lang="en">digital publication</span>)</dt>
<dd>
<p>Le terme «&nbsp;publication numérique&nbsp;» désigne dans ce document les publications produites dans toutes sortes de formats numériques. Les publications numériques ne se limitent pas aux livres&nbsp;: elles englobent toute œuvre écrite, visuelle ou audio distribuée et lue sous forme numérique.</p>
<p>Il peut s'agir par exemple de livres numériques, de livres audio, de mangas, de bandes dessinées, de revues, de manuels numériques, de livres d'images ou de livres d'images pour enfants accompagnés d'audio. Leurs formats sont notamment EPUB, PDF et <span lang="en">Digital Talking Books</span> (DTB).</p>
</dd>
<dt><dfn id="dfn-dynamic-braille">braille dynamique</dfn> (<span lang="en">dynamic braille</span>)</dt>
<dd>
<p>Le terme «&nbsp;braille dynamique&nbsp;» désigne un contenu généré en braille à la volée, par opposition aux formats de braille numérique préformatés. Ce rendu dynamique est parfois appelé braille électronique ou braille éphémère.</p>
<p>Le braille dynamique est généralement restitué sur un appareil distinct du <a href="#dfn-reading-system">système de lecture</a>, doté de picots mobiles qui présentent le braille sur une surface tactile. Ces appareils, couramment appelés afficheurs braille ou plages braille, peuvent être reliés à un ordinateur personnel. Il peut aussi s'agir de blocs-notes polyvalents et autonomes, dotés d'un afficheur braille.</p>
</dd>
<dt><dfn id="dfn-read-aloud-speech">lecture à voix haute</dfn> (<span lang="en">read aloud speech</span>)</dt>
<dd>
<p>Le terme «&nbsp;lecture à voix haute&nbsp;» désigne un contenu restitué à la volée en voix de synthèse, par opposition à une narration préenregistrée. Cette fonction est souvent proposée par les <a href="#dfn-reading-system">systèmes de lecture</a>, mais elle peut être fournie par une technologie d'assistance distincte.</p>
</dd>
<dt><dfn id="dfn-reading-system">système de lecture</dfn> (<span lang="en">reading system</span>)</dt>
<dd>
<p>Toutes les <a href="#dfn-digital-publication">publications numériques</a> nécessitent un système de lecture pour être présentées à la personne qui les lit. Il peut s'agir d'applications pour smartphone ou tablette, ou de logiciels pour ordinateur personnel. Certains systèmes de lecture sont intégrés à des appareils dédiés à ce seul usage. Il existe même des applications vocales pour enceintes connectées qui peuvent être considérées comme des systèmes de lecture.</p>
</dd>
</dl>

## 2. Affichage des métadonnées {#meta-display}

### 2.1 Section consacrée à l'accessibilité {#a11y-section}

#### 2.1.1 Titre de la section {#a11y-display-hd}

Pour présenter les métadonnées d'accessibilité fournies par la maison d'édition, il est suggéré d'introduire la section par des termes tels que «&nbsp;allégations&nbsp;» ou «&nbsp;déclarations&nbsp;» (par exemple, «&nbsp;Déclarations d'accessibilité&nbsp;»).

Le titre doit faire clairement comprendre que les informations proviennent directement de la maison d'édition et qu'elles correspondent à ce qu'elle souhaite communiquer en matière d'accessibilité.

#### 2.1.2 Champs d'affichage recommandés {#rec-fields}

Plusieurs informations sont essentielles pour décrire l'accessibilité d'une publication numérique&nbsp;:

- Les personnes qui ont besoin d'ajuster la présentation visuelle veulent savoir si elles peuvent agrandir le texte, ce qui est indispensable aux personnes malvoyantes. Les personnes dyslexiques doivent pouvoir choisir la police et régler les couleurs du texte et de l'arrière-plan, l'interligne et la longueur des lignes. Les personnes malvoyantes ou dyslexiques représentent la plus grande part des personnes empêchées de lire les textes imprimés.
- Les personnes qui utilisent un lecteur d'écran ont besoin de savoir si tout le contenu du titre leur sera accessible. Le texte de la publication doit pouvoir être converti en voix de synthèse ou en braille. De plus, lorsque les images ont une description textuelle (texte alternatif), l'indiquer dans les métadonnées permet de savoir qu'aucune information essentielle ne manquera. Cette information est très utile aux personnes aveugles, ainsi qu'à celles qui utilisent la fonction de lecture à voix haute des systèmes de lecture.
- Les personnes qui sélectionnent des documents pour des institutions publiques, comme les bibliothèques ou les écoles, ont besoin de savoir si le contenu est conforme aux normes reconnues.

C'est pourquoi ces lignes directrices recommandent d'afficher les [champs d'accessibilité](#a11y-display-fields) suivants&nbsp;:

- [Lisibilité](#ways-of-reading), et plus précisément les énoncés sur les [ajustements visuels](#visual-adjustments) et sur la [prise en charge de la lecture non visuelle](#supports-nonvisual-reading)
- [Règles d'accessibilité](#conformance-group)

Les autres champs apportent des précisions sur des fonctionnalités ou des lacunes particulières d'une publication. Ils donnent les informations nécessaires pour choisir une publication numérique en connaissance de cause.

#### 2.1.3 Ordre des champs d'affichage {#field-order}

Les responsables de la mise en œuvre peuvent choisir l'ordre dans lequel afficher les [champs de métadonnées d'accessibilité](#a11y-display-fields).

De plus, bien que les champs de métadonnées soient nommés dans ce document, il n'est pas obligatoire d'utiliser ces noms comme intitulés. D'autres noms peuvent être employés s'ils sont plus pertinents dans le contexte d'affichage.

#### 2.1.4 Métadonnées d'accessibilité additionnelles {#additional-a11y-meta}

Ce document présente des exemples de métadonnées importantes, que l'on s'attend à trouver dans un large éventail de publications. Les schémas de métadonnées disponibles permettent toutefois de décrire bien d'autres caractéristiques.

Les [documents de techniques](#techniques) expliquent comment restituer des informations supplémentaires qui ne figurent pas ici. Les responsables de la mise en œuvre peuvent aussi choisir d'afficher des métadonnées qui ne sont couvertes ni par ce document ni par les techniques.

#### 2.1.5 Métadonnées manquantes {#missing-metadata}

Lorsque la maison d'édition ne fournit aucune métadonnée d'accessibilité, il vaut mieux éviter tout énoncé négatif qui pourrait lui être attribué (par exemple, indiquer que l'on ne sait pas si une fonctionnalité est disponible pourrait laisser croire que la maison d'édition dit ne pas en être sûre). L'énoncé neutre «&nbsp;Aucune information disponible&nbsp;» est affiché dans ce cas.

Il peut arriver que le distributeur n'ait pas le droit d'afficher des énoncés que la maison d'édition n'a pas formulés. Il est alors acceptable de masquer ces sections.

### 2.2 Énoncés alternatifs {#alt-statements}

Les énoncés proposés dans ce document et dans les [documents de techniques](#techniques) sont recommandés, et ils ont été traduits pour faciliter la localisation. Les responsables de la mise en œuvre peuvent néanmoins préférer une autre formulation dans certaines situations.

Ce document n'interdit pas d'utiliser d'autres formulations, mais tout écart doit se faire avec prudence. Les phrases définies ici sont le fruit de nombreuses discussions entre spécialistes de l'accessibilité et de retours d'utilisateurs et d'utilisatrices.

Si une autre formulation est rendue nécessaire par un problème de traduction, il est recommandé de [le signaler dans un ticket](https://github.com/w3c-cg/publ-a11y/issues) afin qu'il soit corrigé.

### 2.3 Métadonnées non spécifiques à l'accessibilité {#non-a11y-meta}

Les métadonnées qui servent à déterminer l'accessibilité d'une publication ne sont pas toutes classées comme métadonnées d'accessibilité. Les détails du produit, par exemple, donnent des informations importantes sur la facilité d'utilisation d'un livre numérique au regard de besoins précis.

En particulier, les informations suivantes devraient toujours être affichées&nbsp;:

- Format de fichier (EPUB 2 ou 3, PDF, <abbr title="format audio compressé (MPEG-1/2 Audio Layer III)">MP3</abbr>, Audiobook, etc.)&nbsp;: le format de fichier donne une forte indication de l'accessibilité. Un PDF ne permet pas de modifier la typographie, l'EPUB 2 est déprécié, un EPUB 3 prend en charge la navigation par page et une meilleure sémantique structurelle, un livre audio au format MP3 sera moins structuré qu'un Audiobook, etc.
- Mesure de protection, ou absence de mesure de protection&nbsp;: la mesure de protection peut bloquer les technologies d'assistance telles que les lecteurs d'écran. De plus, de nombreux appareils de lecture spécialisés, comme les lecteurs DAISY ou les blocs-notes braille, ne sont pas équipés pour lire des fichiers chiffrés.
- Nom de la maison d'édition&nbsp;: il peut mettre en évidence les efforts qu'elle a faits en matière d'accessibilité.
- Langue principale du contenu&nbsp;: elle permet d'avoir l'assurance de pouvoir lire avec une technologie d'assistance qui utilise une voix de synthèse ou une table de transcription braille correspondant à cette langue.

Ces métadonnées n'ont pas besoin de figurer dans la section consacrée à l'accessibilité. Il suffit qu'elles soient disponibles dans l'affichage des métadonnées de la publication.

## 3. Champs d'affichage de l'accessibilité {#a11y-display-fields}

### 3.1 Lisibilité (<span lang="en">Ways of reading</span>) {#ways-of-reading}

<div class="note" role="note" markdown="1">
**Note**

Ce champ doit être affiché même en l'absence de métadonnées.
</div>

Le champ «&nbsp;Lisibilité&nbsp;» est un titre général qui regroupe les informations suivantes sur la façon dont le contenu facilite l'accès&nbsp;:

- [ajustements visuels](#visual-adjustments)&nbsp;: s'il est possible d'agir sur le texte et la mise en page (par exemple, pour augmenter la taille des caractères ou l'interligne, ou pour changer les couleurs du texte et de l'arrière-plan)&nbsp;;
- [lecture non visuelle](#supports-nonvisual-reading)&nbsp;: si tout le contenu de la publication est disponible sous forme de texte, pour être lu par la fonction de lecture à voix haute d'un système de lecture ou restitué en braille dynamique sur un afficheur braille&nbsp;;
- [audio préenregistré](#prerecorded-audio)&nbsp;: si la publication comporte une narration préenregistrée (livres audio ou publications synchronisant texte et audio) ou de l'audio intégré (clips audio autonomes ou pistes audio d'une vidéo).

Cette section est divisée en sous-sections pour expliquer chacun des affichages possibles, mais ce découpage ne sert qu'à faciliter la lecture. Les sous-sections ne correspondent ni à de nouveaux champs d'affichage ni à des titres. Toutes les informations doivent apparaître sous le titre «&nbsp;Lisibilité&nbsp;», comme le montrent les [exemples](#wr-examples).

#### 3.1.1 Ajustements visuels {#visual-adjustments}

Indique s'il est possible de modifier l'apparence du texte et la mise en page, selon les possibilités offertes par le système de lecture.

Ces énoncés indiquent si les ajustements visuels sont possibles, impossibles ou inconnus.

Les personnes ayant une déficience visuelle ou un handicap cognitif ont besoin de pouvoir changer la couleur du texte et de son arrière-plan (contraste), la famille et la taille de la police, ainsi que les espaces entre les lettres, les mots, les phrases ou les paragraphes.

Savoir qu'une publication peut s'adapter à la zone d'affichage du système de lecture ne suffit pas pour savoir que l'on peut modifier la police, les espacements et les couleurs, ni que ces changements ne poseront pas d'autres problèmes de lisibilité (par exemple, du texte coupé par son conteneur).

##### 3.1.1.1 Énoncés à afficher {#va-statements}

Les énoncés compacts et descriptifs pour les ajustements visuels sont les suivants.

Si l'affichage est modifiable&nbsp;:
: *Compact*&nbsp;: L'affichage peut être adapté
: *Descriptif*&nbsp;: L'apparence du texte et la mise en page peuvent être modifiées en fonction des capacités du système de lecture (famille et taille des polices, espaces entre les paragraphes, les phrases, les mots et les lettres, ainsi que la couleur de l'arrière-plan et du texte)

Si l'affichage n'est pas modifiable&nbsp;:
: *Compact*&nbsp;: Mise en page fixe
: *Descriptif*&nbsp;: L'aspect du texte et la mise en page ne peuvent pas être modifiés, l'expérience de lecture est proche d'une version imprimée, mais les systèmes de lecture peuvent toujours offrir des options de zoom

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information sur les possibilités d'adaptation de l'affichage
: *Descriptif*&nbsp;: Aucune information sur les possibilités d'adaptation de l'affichage n'est disponible

##### 3.1.1.2 Techniques d'affichage pour les ajustements visuels {#va-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: ajustements visuels](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#visual-adjustments)
- [ONIX&nbsp;: ajustements visuels](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#visual-adjustments)

#### 3.1.2 Prise en charge de la lecture non visuelle {#supports-nonvisual-reading}

Indique si tout le contenu nécessaire à la compréhension peut être consulté sous forme de texte, et s'il est donc disponible pour les systèmes de lecture dotés de fonctions de [lecture à voix haute](#dfn-read-aloud-speech) ou de [braille dynamique](#dfn-dynamic-braille).

Ces énoncés indiquent si la lecture non visuelle est possible, impossible ou inconnue.

Les publications numériques dont une partie du contenu essentiel est présentée sous une forme non textuelle (images, photographies, graphiques, tableaux ou équations présentés comme des images, vidéos, etc.) doivent inclure des alternatives textuelles. Les personnes qui lisent avec d'autres sens que la vue (principalement l'ouïe et le toucher) ont ainsi accès aux mêmes informations que celles qui lisent avec les yeux. Selon la nature du contenu, ces alternatives peuvent être des textes alternatifs pour les images, des descriptions longues, des transcriptions, des sous-titres, etc.

##### 3.1.2.1 Énoncés à afficher {#nv-statements}

Les énoncés compacts et descriptifs pour la lecture non visuelle sont les suivants.

Si tout le contenu est lisible sous forme de texte&nbsp;:
: *Compact*&nbsp;: Entièrement lisible en voix de synthèse ou en braille
: *Descriptif*&nbsp;: Tous les contenus peuvent être lus à haute voix ou en braille

Si une partie du contenu n'est pas lisible sous forme de texte&nbsp;:
: *Compact*&nbsp;: Pas entièrement lisible en voix de synthèse ou en braille
: *Descriptif*&nbsp;: Tous les contenus ne pourront pas être lus en voix de synthèse ou en braille

Si le contenu ne peut pas être lu sous forme de texte&nbsp;:
: *Compact*&nbsp;: Non lisible en voix de synthèse ou en braille
: *Descriptif*&nbsp;: Le contenu n'est pas lisible en lecture à haute voix ou en braille

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information sur les possibilités de lecture en voix de synthèse ou en braille
: *Descriptif*&nbsp;: Aucune information sur les possibilités de lecture en voix de synthèse ou en braille n'est disponible

Si des alternatives textuelles sont fournies&nbsp;:
: *Compact*&nbsp;: Images décrites
: *Descriptif*&nbsp;: Les images sont décrites par un texte

##### 3.1.2.2 Techniques d'affichage pour la lecture non visuelle {#nv-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: prise en charge de la lecture non visuelle](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#supports-nonvisual-reading)
- [ONIX&nbsp;: prise en charge de la lecture non visuelle](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#supports-nonvisual-reading)

#### 3.1.3 Audio préenregistré {#prerecorded-audio}

<div class="note" role="note" markdown="1">
**Note**

Les énoncés sur l'audio préenregistré peuvent être masqués si les métadonnées sont absentes. Il est aussi possible d'indiquer «&nbsp;Aucune information sur les enregistrements audio n'est disponible&nbsp;».
</div>

Indique la présence d'audio préenregistré et précise si cet audio est autonome (livre audio), s'il constitue une alternative au texte (texte synchronisé avec l'audio) ou s'il est complémentaire (extraits audio, par exemple la lecture d'un poème).

Les livres audio créés pour le grand public offrent un accès important à de nombreuses personnes handicapées, même s'ils ne sont pas accessibles à toutes. Leur popularité grandissant, ils pourraient offrir davantage d'options d'accessibilité à l'avenir.

Certaines publications proposent de l'audio préenregistré synchronisé avec le texte. Les personnes ayant une déficience auditive peuvent ainsi accéder à l'intégralité du contenu de ces livres.

##### 3.1.3.1 Énoncés à afficher {#prerecorded-audio-statements}

Les énoncés compacts et descriptifs pour l'audio préenregistré sont les suivants.

Si la publication est un livre audio préenregistré&nbsp;:
: *Compact*&nbsp;: Audio préenregistré uniquement
: *Descriptif*&nbsp;: Livre audio sans texte alternatif

Si de l'audio préenregistré est synchronisé avec le texte&nbsp;:
: *Compact*&nbsp;: Audio préenregistré synchronisé avec du texte
: *Descriptif*&nbsp;: Tous les contenus sont disponibles comme audio préenregistrés synchronisés avec le texte

S'il y a des clips audio préenregistrés&nbsp;:
: *Compact*&nbsp;: Clips audio préenregistrés
: *Descriptif*&nbsp;: Des clips audio préenregistrés sont intégrés au contenu

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information sur les enregistrements audio n'est disponible
: *Descriptif*&nbsp;: Aucune information sur les enregistrements audio n'est disponible

##### 3.1.3.2 Techniques d'affichage pour l'audio préenregistré {#prerecorded-audio-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: audio préenregistré](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#prerecorded-audio)
- [ONIX&nbsp;: audio préenregistré](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#prerecorded-audio)

#### 3.1.4 Exemples {#wr-examples}

**Exemple 1&nbsp;: publication avec du texte et des images**
{: #example-publication-with-text-and-images}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication textuelle courante, dont les images ont des alternatives textuelles.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Lisibilité</strong></p>
<p>L'affichage peut être adapté</p>
<p>Entièrement lisible en voix de synthèse ou en braille</p>
<p>Images décrites</p>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Lisibilité</strong></p>
<p>L'apparence du texte et la mise en page peuvent être modifiées en fonction des capacités du système de lecture (famille et taille des polices, espaces entre les paragraphes, les phrases, les mots et les lettres, ainsi que la couleur de l'arrière-plan et du texte)</p>
<p>Tous les contenus peuvent être lus à haute voix ou en braille</p>
<p>Les images sont décrites par un texte</p>
</dd>
</dl>

**Exemple 2&nbsp;: publication avec texte et audio synchronisés**
{: #example-publication-with-synchronized-text-and-audio}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication dont l'affichage est modifiable, qui est compatible avec la lecture non visuelle et dont l'audio préenregistré est synchronisé avec le texte.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Lisibilité</strong></p>
<p>L'affichage peut être adapté</p>
<p>Entièrement lisible en voix de synthèse ou en braille</p>
<p>Audio préenregistré synchronisé avec du texte</p>
<p>Images décrites</p>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Lisibilité</strong></p>
<p>L'apparence du texte et la mise en page peuvent être modifiées en fonction des capacités du système de lecture (famille et taille des polices, espaces entre les paragraphes, les phrases, les mots et les lettres, ainsi que la couleur de l'arrière-plan et du texte)</p>
<p>Tous les contenus peuvent être lus à haute voix ou en braille</p>
<p>Tous les contenus sont disponibles comme audio préenregistrés synchronisés avec le texte</p>
<p>Les images sont décrites par un texte</p>
</dd>
</dl>

### 3.2 Règles d'accessibilité (<span lang="en">Conformance</span>) {#conformance-group}

<div class="note" role="note" markdown="1">
**Note**

Ce champ doit être affiché même en l'absence de métadonnées.
</div>

Indique si la publication numérique déclare respecter des normes de conformité en matière d'accessibilité reconnues internationalement.

Les métadonnées de conformité emploient souvent une terminologie que la plupart des gens ne comprendront pas. Il convient donc de fournir des [énoncés simples](#conf-statements) lorsque les niveaux EPUB Accessibility et <abbr title="règles pour l'accessibilité des contenus Web (Web Content Accessibility Guidelines)">WCAG</abbr> sont identifiés.

Si la publication ne comporte pas de déclaration de conformité, l'énoncé doit indiquer qu'aucune information n'est disponible.

Dans la plupart des cas, les gens voudront en savoir plus sur la conformité et la certification de la publication. L'organisme certificateur doit être identifié, avec ses accréditations, immédiatement après l'énoncé de conformité.

#### 3.2.1 Énoncés à afficher {#conf-statements}

<div class="note" role="note" markdown="1">
**Note**

Certains énoncés de conformité intègrent des métadonnées de la publication. Pour indiquer où ce texte sera inséré, les énoncés comportent des variables, signalées par des accolades (par exemple, `{variable}`).
</div>

<div class="note" role="note" markdown="1">
**Note**

Les énoncés de conformité n'ont pas tous une forme compacte et une forme descriptive. Dans ce cas, le même texte est utilisé pour les deux.
</div>

<div class="note" role="note" markdown="1">
**Note de traduction**

Le vocabulaire français propose deux formes pour des énoncés qui n'en ont qu'une en anglais&nbsp;: elles sont indiquées ci-dessous. Il ne contient pas encore les variables introduites par la version 2.1&nbsp;: elles ont été ajoutées ici à la fin des libellés concernés.
</div>

##### 3.2.1.1 Conformité générale {#conformance-general}

Si la publication répond aux exigences minimales d'accessibilité&nbsp;:
: *Compact*&nbsp;: Cette publication répond aux règles minimales d'accessibilité
: *Descriptif*&nbsp;: La publication indique qu'elle respecte les règles d'accessibilité EPUB et WCAG 2 niveau A

Si la publication répond aux exigences d'accessibilité largement reconnues&nbsp;:
: *Compact*&nbsp;: Cette publication répond aux règles d'accessibilité reconnues
: *Descriptif*&nbsp;: La publication indique qu'elle respecte les règles d'accessibilité EPUB et WCAG 2 niveau AA

Si la publication dépasse les exigences d'accessibilité reconnues&nbsp;:
: *Compact*&nbsp;: Cette publication dépasse les règles d'accessibilité reconnues
: *Descriptif*&nbsp;: La publication indique qu'elle respecte les règles d'accessibilité EPUB et WCAG 2 niveau AAA

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information disponible
: *Descriptif*&nbsp;: Aucune information disponible

Si le nom de l'organisme certificateur est fourni&nbsp;:
: *Compact*&nbsp;: Accessibilité évaluée par `{certifier}`
: *Descriptif*&nbsp;: Le respect des normes d'accessibilité a été évaluée par `{certifier}`

Si l'organisme certificateur a une accréditation&nbsp;:
: *Compact*&nbsp;: L'évaluateur est accrédité par `{certifier_credentials}`
: *Descriptif*&nbsp;: L'évaluateur est accrédité par `{certifier_credentials}`

<div class="note" role="note" markdown="1">
**Note**

Si la valeur de la métadonnée est un badge textuel ou une accréditation, seul le texte est affiché. Si le badge ou l'accréditation est exprimé par une <abbr title="adresse Web (Uniform Resource Locator)">URL</abbr>, celle-ci peut devenir un lien. L'affichage de logos ou de badges sous forme d'images fait généralement l'objet d'un accord entre l'organisme certificateur et le distributeur. Il revient au distributeur de reconnaître le texte de l'accréditation et de le remplacer par l'image.
</div>

##### 3.2.1.2 Conformité détaillée {#detailed-conformance-information}

Les informations détaillées qui suivent peuvent être trop techniques pour le grand public, c'est pourquoi elles sont séparées des informations générales de conformité. Les responsables de la mise en œuvre peuvent choisir de les présenter sans les distinguer des informations générales. Il peut toutefois être plus utile de les séparer clairement, par exemple en les plaçant dans un encadré dépliable (voir les [exemples](#conf-examples)) ou en les faisant précéder d'un titre. Il est également possible de ne pas les afficher si elles sont trop techniques pour le public visé.

Si une déclaration de conformité détaillée est fournie&nbsp;:
: *Compact*&nbsp;: Respecte `{epub_accessibility}` `{wcag_version}` `{wcag_level}`
: *Descriptif*&nbsp;: Cette publication indique respecter `{epub_accessibility}` `{wcag_version}` `{wcag_level}`

<div class="note" role="note" markdown="1">
**Note**

Les variables de ces énoncés permettent d'afficher chaque version du standard concerné. Par exemple, les énoncés descriptifs pour WCAG 2 seraient&nbsp;:

- Règles pour l’accessibilité des contenus Web (WCAG) 2.0
- Règles pour l’accessibilité des contenus Web (WCAG) 2.1
- Règles pour l’accessibilité des contenus Web (WCAG) 2.2
</div>

Si la date de certification est fournie&nbsp;:
: *Compact*&nbsp;: Accessibilité évaluée le `{certification_date}`
: *Descriptif*&nbsp;: Le respect des normes d'accessibilité a été évaluée le `{certification_date}`

Si l'organisme certificateur fournit un rapport d'accessibilité&nbsp;:
: *Compact*&nbsp;: Pour plus d'informations, voir le rapport d'évaluation
: *Descriptif*&nbsp;: Pour plus d'informations, voir le rapport d'évaluation

#### 3.2.2 Exemples {#conf-examples}

**Exemple 3&nbsp;: déclaration de conformité aux règles d'accessibilité reconnues, suivie d'informations détaillées**
{: #example-conformance-statement-that-claims-to-meet-accepted-accessibility-standards-followed-by-detailed-conformance-information}

Dans cet exemple, les informations détaillées sont repliées par défaut dans l'affichage compact et dépliées dans l'affichage descriptif.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Règles d'accessibilité</strong></p>
<p>Cette publication répond aux règles d'accessibilité reconnues</p>
<p>Accessibilité évaluée par <span lang="en">Foo's Accessibility Testing</span></p>
<p>L'évaluateur est accrédité par «&nbsp;<span lang="en">Enterprise Accessibility Rating</span>&nbsp;»</p>
<details>
<summary>Informations détaillées sur les règles d'accessibilité</summary>
<p>Respecte EPUB Accessibilité 1.1 WCAG 2.1 Niveau AA</p>
<p>Accessibilité évaluée le 2021-09-07</p>
<p>Pour plus d'informations, voir le rapport d'évaluation (lien vers le rapport)</p>
</details>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Règles d'accessibilité</strong></p>
<p>La publication indique qu'elle respecte les règles d'accessibilité EPUB et WCAG 2 niveau AA</p>
<p>Le respect des normes d'accessibilité a été évaluée par <span lang="en">Foo's Accessibility Testing</span></p>
<p>L'évaluateur est accrédité par «&nbsp;<span lang="en">Enterprise Accessibility Rating</span>&nbsp;»</p>
<details open="open">
<summary>Informations détaillées sur les règles d'accessibilité</summary>
<p>Cette publication indique respecter EPUB Accessibilité 1.1 Règles pour l’accessibilité des contenus Web (WCAG) 2.1 Niveau AA</p>
<p>Le respect des normes d'accessibilité a été évaluée le 2021-09-07</p>
<p>Pour plus d'informations, voir le rapport d'évaluation (lien vers le rapport)</p>
</details>
</dd>
</dl>

**Exemple 4&nbsp;: déclaration de conformité absente**
{: #example-missing-a-conformance-statement}

**Règles d'accessibilité**

Aucune information disponible

<div class="note" role="note" markdown="1">
**Note**

Les affichages compact et descriptif sont identiques dans ce cas.
</div>

#### 3.2.3 Techniques d'affichage pour la conformité {#conf-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: conformité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#conformance-group)
- [ONIX&nbsp;: conformité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#conformance-group)

### 3.3 Points de repère (<span lang="en">Navigation</span>) {#navigation}

<div class="note" role="note" markdown="1">
**Note**

Ce champ peut être masqué si les métadonnées sont absentes. Il est aussi possible d'indiquer «&nbsp;Aucune information disponible&nbsp;».
</div>

Indique les fonctions de navigation présentes dans la publication.

Pouvoir naviguer dans une publication numérique par une table des matières, un index, des titres ou un accès direct aux pages est important pour atteindre facilement chaque partie du contenu. Ces fonctions sont à la fois essentielles pour l'accessibilité et importantes pour l'ensemble du lectorat. Il est donc important d'indiquer clairement quelles fonctions de navigation sont disponibles, pour permettre de bien choisir un titre.

À noter&nbsp;: les règles pour l'accessibilité des contenus Web (WCAG) 2.1 exigent qu'une page web puisse être située par plus d'un moyen dans un ensemble de pages web ([critère de succès 2.4.5 Accès multiples](https://www.w3.org/TR/WCAG21/#multiple-ways)).

<div class="note" role="note" markdown="1">
**Note**

Sans que ce soit obligatoire, il peut être utile d'afficher, si elles sont disponibles, les informations bibliographiques sur la source des sauts de page indiquée dans les métadonnées de la publication numérique. Disposer d'assez d'informations pour identifier la source imprimée garantit aux élèves, aux étudiants et au corps enseignant que la version numérique correspond bien à la version imprimée utilisée en classe. Le but est que la fonction d'accès à une page conduise au même endroit que dans la version imprimée.
</div>

#### 3.3.1 Énoncés à afficher {#nav-statements}

Les énoncés compacts et descriptifs pour la navigation sont les suivants.

Si une table des matières est fournie&nbsp;:
: *Compact*&nbsp;: Table des matières
: *Descriptif*&nbsp;: Table des matières

Si un ou plusieurs index sont fournis&nbsp;:
: *Compact*&nbsp;: Index
: *Descriptif*&nbsp;: Index comportant des liens vers les entrées référencées

Si une navigation structurelle est fournie&nbsp;:
: *Compact*&nbsp;: Titres
: *Descriptif*&nbsp;: Contient des titres pour une navigation structurée

Si une navigation par page est fournie&nbsp;:
: *Compact*&nbsp;: Aller à la page
: *Descriptif*&nbsp;: Permet d'accéder aux pages de la version source imprimée

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information disponible
: *Descriptif*&nbsp;: Aucune information disponible

#### 3.3.2 Exemples {#nav-examples}

**Exemple 5&nbsp;: publication avec quelques fonctions de navigation**
{: #example-publication-with-some-navigation-features}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication avec une table des matières et une navigation par page.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Points de repère</strong></p>
<ul>
<li>Table des matières</li>
<li>Aller à la page</li>
</ul>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Points de repère</strong></p>
<ul>
<li>Table des matières</li>
<li>Permet d'accéder aux pages de la version source imprimée</li>
</ul>
</dd>
</dl>

#### 3.3.3 Techniques d'affichage pour la navigation {#nav-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: navigation](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#navigation)
- [ONIX&nbsp;: navigation](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#navigation)

### 3.4 Contenus spécifiques (<span lang="en">Rich content</span>) {#rich-content}

<div class="note" role="note" markdown="1">
**Note**

Ce groupe ne doit être affiché que si les métadonnées indiquent la présence, dans le titre, de mathématiques accessibles, de formules chimiques accessibles, de descriptions longues, de sous-titres ou de transcriptions de vidéos, ou de transcriptions de contenus audio. Sinon, il peut être masqué. Il est aussi possible d'indiquer «&nbsp;Aucune information disponible&nbsp;».
</div>

Indique la présence de mathématiques, de formules chimiques et de descriptions longues pour les images riches en informations (graphiques, diagrammes, figures, courbes, etc.), et précise si ces contenus sont dans un format accessible ou disponibles sous une autre forme&nbsp;: par exemple, si les mathématiques et les formules chimiques sont navigables avec des technologies d'assistance, ou si des descriptions longues sont disponibles pour les images riches en informations. Indique également la présence de vidéos, et si des sous-titres activables, des sous-titres incrustés ou des transcriptions de l'audio préenregistré sont disponibles.

#### 3.4.1 Énoncés à afficher {#rc-statements}

Les énoncés compacts et descriptifs pour les contenus spécifiques sont les suivants.

Si les mathématiques sont balisées en <abbr title="langage de balisage mathématique (Mathematical Markup Language)">MathML</abbr>&nbsp;:
: *Compact*&nbsp;: Mathématiques en MathML
: *Descriptif*&nbsp;: Formules mathématiques en format accessible (MathML)

Si les mathématiques sont balisées en LaTeX&nbsp;:
: *Compact*&nbsp;: Mathématiques en LaTeX
: *Descriptif*&nbsp;: Formules mathématiques en format accessible (LaTeX)

Si les équations mathématiques sont décrites&nbsp;:
: *Compact*&nbsp;: Mathématiques décrites en texte
: *Descriptif*&nbsp;: Des descriptions textuelles des mathématiques sont fournies

Si les formules chimiques sont balisées en MathML&nbsp;:
: *Compact*&nbsp;: Formules chimiques en MathML
: *Descriptif*&nbsp;: Formules chimiques en format accessible (MathML)

Si les formules chimiques sont balisées en LaTeX&nbsp;:
: *Compact*&nbsp;: Formules chimiques en LaTeX
: *Descriptif*&nbsp;: Formules chimiques en format accessible (LaTeX)

Si des descriptions longues sont fournies pour les images&nbsp;:
: *Compact*&nbsp;: Descriptions longues pour les images
: *Descriptif*&nbsp;: Les images porteuses d'informations complexes sont décrites par des descriptions longues

Si des sous-titres activables sont fournis pour les vidéos&nbsp;:
: *Compact*&nbsp;: Sous-titres disponibles pour les vidéos
: *Descriptif*&nbsp;: Des sous titres sont disponibles pour les vidéos

Si des sous-titres incrustés sont fournis pour les vidéos&nbsp;:
: *Compact*&nbsp;: Sous-titres incrustés dans les vidéos
: *Descriptif*&nbsp;: Des sous titres sont incrustés pour les vidéos

Si des transcriptions sont fournies pour les contenus sonores&nbsp;:
: *Compact*&nbsp;: Transcriptions fournies
: *Descriptif*&nbsp;: Des transcriptions textuelles sont fournies pour les contenus audio ou vidéo

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information disponible
: *Descriptif*&nbsp;: Aucune information disponible

#### 3.4.2 Exemples {#rc-examples}

**Exemple 6&nbsp;: publication avec des mathématiques et des vidéos**
{: #example-publication-with-math-and-video}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication avec des équations mathématiques en MathML et des vidéos accompagnées de sous-titres activables et de transcriptions des dialogues.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Contenus spécifiques</strong></p>
<ul>
<li>Mathématiques en MathML</li>
<li>Sous-titres disponibles pour les vidéos</li>
<li>Transcriptions fournies</li>
</ul>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Contenus spécifiques</strong></p>
<ul>
<li>Formules mathématiques en format accessible (MathML)</li>
<li>Des sous titres sont disponibles pour les vidéos</li>
<li>Des transcriptions textuelles sont fournies pour les contenus audio ou vidéo</li>
</ul>
</dd>
</dl>

#### 3.4.3 Techniques d'affichage pour les contenus spécifiques {#rc-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: contenus spécifiques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#rich-content)
- [ONIX&nbsp;: contenus spécifiques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#rich-content)

### 3.5 Points d'attention (<span lang="en">Hazards</span>) {#hazards}

<div class="note" role="note" markdown="1">
**Note**

Ce champ peut être masqué si les métadonnées sont absentes. Il est aussi possible d'indiquer «&nbsp;Aucune information disponible&nbsp;».
</div>

Indique les risques potentiels (par exemple, éléments clignotants, sons et simulation de mouvement) qui pourraient affecter des personnes physiologiquement sensibles.

<div class="note" role="note" markdown="1">
**Note**

Les recherches n'ont pas permis de trouver une source qui précise ce qui constitue un risque sonore dans les publications numériques. Lorsqu'une bonne pratique sera disponible, elle sera intégrée à ces lignes directrices. Le choix de ce qui doit figurer dans les métadonnées est laissé à l'appréciation de la maison d'édition. En cas de risque sonore possible, une solution consiste à ajouter l'information dans le résumé d'accessibilité.
</div>

Contrairement à d'autres propriétés d'accessibilité, la présence de risques peut être exprimée de manière positive ou négative. En effet, les gens cherchent des contenus sans danger pour eux, et veulent aussi savoir quand un contenu est potentiellement dangereux pour eux.

Le vocabulaire de la propriété relative aux risques comprend une valeur «&nbsp;inconnu&nbsp;». Elle signifie que la personne qui a créé les métadonnées reconnaît explicitement que les risques n'ont pas été vérifiés pour cette ressource. C'est différent de l'absence de métadonnées pour cette propriété.

#### 3.5.1 Énoncés à afficher {#hazards-statements}

Les énoncés compacts et descriptifs pour les risques sont les suivants.

S'il n'y a aucun risque&nbsp;:
: *Compact*&nbsp;: Aucun points d'attention
: *Descriptif*&nbsp;: La publication ne présente aucun risque lié à la présence de flashs lumineux, sensations de mouvement ou sons

Si les risques ne sont pas connus&nbsp;:
: *Compact*&nbsp;: La présence de risques est inconnue
: *Descriptif*&nbsp;: La présence de risques liés aux flashs lumineux, sensations de mouvement ou sons est inconnue

S'il y a un risque de clignotement&nbsp;:
: *Compact*&nbsp;: Flashs lumineux
: *Descriptif*&nbsp;: La publication contient des flashs lumineux qui peuvent provoquer des crises de photosensibilité

S'il n'y a pas de risque de clignotement&nbsp;:
: *Compact*&nbsp;: Pas de flashs lumineux
: *Descriptif*&nbsp;: La publication ne contient pas de flashs lumineux susceptibles de provoquer des crises de photosensibilité

Si le risque de clignotement n'est pas connu&nbsp;:
: *Compact*&nbsp;: Pas d'information concernant la présence de flashs lumineux
: *Descriptif*&nbsp;: La présence de flashs lumineux susceptibles de provoquer des crises de photosensibilité n'a pas pu être déterminée

S'il y a un risque de simulation de mouvement&nbsp;:
: *Compact*&nbsp;: Sensations de mouvement
: *Descriptif*&nbsp;: La publication contient des sensations de mouvement qui peuvent provoquer le mal des transports

S'il n'y a pas de risque de simulation de mouvement&nbsp;:
: *Compact*&nbsp;: Pas de sensations de mouvement
: *Descriptif*&nbsp;: La publication ne contient pas de sensations de mouvement susceptibles de provoquer de l'inconfort

Si le risque de simulation de mouvement n'est pas connu&nbsp;:
: *Compact*&nbsp;: Pas d'information concernant la présence de sensations de mouvement
: *Descriptif*&nbsp;: La présence de sensations de mouvement susceptibles de provoquer de l'inconfort n'a pas pu être déterminée

S'il y a un risque sonore&nbsp;:
: *Compact*&nbsp;: Sons
: *Descriptif*&nbsp;: La publication contient des sons qui peuvent causer des troubles de la sensibilité

S'il n'y a pas de risque sonore&nbsp;:
: *Compact*&nbsp;: Pas de risques sonores
: *Descriptif*&nbsp;: La publication ne contient pas de sons susceptibles de provoquer des troubles de la sensibilité

Si le risque sonore n'est pas connu&nbsp;:
: *Compact*&nbsp;: Pas d'information concernant la présence de sons
: *Descriptif*&nbsp;: La présence de sons susceptibles de causer des troubles de sensibilité n'a pas pu être déterminée

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information disponible
: *Descriptif*&nbsp;: Aucune information disponible

#### 3.5.2 Exemples {#hazards-examples}

**Exemple 7&nbsp;: publication sans risque**
{: #example-publication-with-no-hazards}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication sans risque de clignotement, de simulation de mouvement ni de son.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Points d'attention</strong></p>
<p>Aucun points d'attention</p>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Points d'attention</strong></p>
<p>La publication ne présente aucun risque lié à la présence de flashs lumineux, sensations de mouvement ou sons</p>
</dd>
</dl>

#### 3.5.3 Techniques d'affichage pour le signalement des risques {#hazards-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: risques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#hazards)
- [ONIX&nbsp;: risques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#hazards)

### 3.6 Résumé d'accessibilité (<span lang="en">Accessibility summary</span>) {#accessibility-summary}

<div class="note" role="note" markdown="1">
**Note**

Ce champ peut être masqué si les métadonnées sont absentes. Il est aussi possible d'indiquer «&nbsp;Aucune information disponible&nbsp;».
</div>

<div class="note" role="note" markdown="1">
**Note de traduction**

Dans le vocabulaire français, l'intitulé de ce champ est «&nbsp;Informations d'accessibilité supplémentaires fournies par l'éditeur&nbsp;».
</div>

À l'origine (dans EPUB Accessibility 1.0), le résumé d'accessibilité devait décrire, dans un texte rédigé, les fonctionnalités d'accessibilité présentes dans la publication ainsi que ses éventuelles lacunes. Depuis la version 1.1 d'EPUB Accessibility, il est devenu un résumé rédigé de l'accessibilité qui complète les autres métadonnées de découvrabilité, sans les répéter.

Il s'agit d'un champ libre, qui permet aux auteurs et autrices d'ajouter des informations aux propriétés d'accessibilité de la ressource.

De ce fait, aucun traitement particulier du contenu n'est nécessaire&nbsp;: il suffit d'extraire le texte des métadonnées et de l'afficher.

#### 3.6.1 Exemples {#sum-examples}

**Exemple 8&nbsp;: un exemple de résumé d'accessibilité**
{: #example-an-example-accessibility-summary}

**Informations d'accessibilité supplémentaires fournies par l'éditeur**

Les textes alternatifs ont été rédigés par des spécialistes du sujet. Les tableaux sont présentés sous forme d'images, et le texte intégral de chaque tableau est fourni sous l'image, dans un élément «&nbsp;details&nbsp;» qui peut être déplié. Plusieurs courtes vidéos en langue des signes américaine expliquent les concepts clés.

#### 3.6.2 Techniques d'affichage pour le résumé d'accessibilité {#sum-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: résumé d'accessibilité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#accessibility-summary)
- [ONIX&nbsp;: résumé d'accessibilité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#accessibility-summary)

### 3.7 Considérations juridiques (<span lang="en">Legal considerations</span>) {#legal-considerations}

<div class="note" role="note" markdown="1">
**Note**

Ce champ doit être masqué si les métadonnées sont absentes.
</div>

<div class="note" role="note" markdown="1">
**Note**

Avertissement&nbsp;: rien dans ce document ne peut être interprété comme un avis juridique fourni par le W3C ou par les groupes ou les personnes qui y ont contribué. Demandez toujours l'avis de votre service juridique ou de votre conseil pour évaluer la conformité légale et les risques.
</div>

Dans certaines juridictions, les maisons d'édition peuvent se prévaloir d'une exemption à l'obligation de fournir des publications accessibles, y compris des métadonnées d'accessibilité. Ce point doit toujours être clarifié avec un conseil juridique pour chaque juridiction. Au moment de la rédaction, la directive européenne sur l'accessibilité (<span lang="en">European Accessibility Act</span>, <abbr title="acte européen d'accessibilité (European Accessibility Act)">EAA</abbr>) en donne un exemple, lorsque la maison d'édition est une microentreprise (c'est-à-dire une entreprise qui emploie moins de 10 personnes et dont le chiffre d'affaires annuel ou le total du bilan n'excède pas 2 millions d'euros).

D'autres considérations juridiques actuellement prévues par l'EAA peuvent concerner des exceptions pour certaines versions d'un titre&nbsp;: la juridiction n'exige pas que le titre soit accessible si cela suppose une modification fondamentale du contenu ou si cela impose une charge disproportionnée à la maison d'édition. (Cela peut varier dans d'autres juridictions.)

Les maisons d'édition peuvent avoir besoin d'indiquer une exemption ou une exception dans les métadonnées, pour des raisons juridiques ou de clarté, à l'intention des organismes chargés de faire appliquer la législation ou dans d'autres échanges entre entreprises. Il n'est toutefois pas nécessaire d'afficher ces informations sur des sites publics&nbsp;: elles ne disent rien à la plupart des consommateurs et consommatrices et pourraient créer des malentendus. L'objectif reste néanmoins de fournir autant d'informations que possible sur l'accessibilité.

#### 3.7.1 Énoncés à afficher {#legal-statements}

Les énoncés compacts et descriptifs pour les exemptions légales sont les suivants.

<div class="note" role="note" markdown="1">
**Note**

Dans de nombreux cas, aucune information sur une exception ou une exemption légale ne sera présentée. L'exemple suivant est une explication possible lorsqu'une telle information doit être présentée.
</div>

Si la publication se prévaut d'une exemption&nbsp;:
: *Compact*&nbsp;: Dérogation en matière d'accessibilité dans certaines juridictions
: *Descriptif*&nbsp;: Cette publication fait l'objet d'une dérogation en matière d'accessibilité dans certaines juridictions

Si aucune métadonnée n'est fournie&nbsp;:
: *Compact*&nbsp;: Aucune information disponible
: *Descriptif*&nbsp;: Aucune information disponible

#### 3.7.2 Exemples {#legal-examples}

**Exemple 9&nbsp;: publication faisant l'objet d'une exemption**
{: #example-publication-with-an-exemption}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication qui se prévaut d'une exemption légale aux exigences d'accessibilité d'une juridiction.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Considérations juridiques</strong></p>
<p>Dérogation en matière d'accessibilité dans certaines juridictions</p>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Considérations juridiques</strong></p>
<p>Cette publication fait l'objet d'une dérogation en matière d'accessibilité dans certaines juridictions</p>
</dd>
</dl>

#### 3.7.3 Techniques d'affichage pour les considérations juridiques {#legal-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: considérations juridiques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#legal-considerations)
- [ONIX&nbsp;: considérations juridiques](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#legal-considerations)

### 3.8 Informations complémentaires sur l'accessibilité (<span lang="en">Additional accessibility information</span>) {#additional-accessibility-information}

<div class="note" role="note" markdown="1">
**Note**

Ce champ peut être masqué si les métadonnées sont absentes.
</div>

Cette section présente des métadonnées complémentaires qui peuvent aider à mieux comprendre les caractéristiques d'accessibilité des publications numériques. Il s'agit de métadonnées qui n'entrent pas dans les autres catégories ou qui sont rarement utilisées dans l'édition grand public.

Les informations complémentaires sur l'accessibilité couvrent un large éventail d'informations liées au contenu de la publication.

#### 3.8.1 Énoncés à afficher {#add-info-statements}

Les énoncés compacts et descriptifs pour les informations complémentaires sont les suivants.

<div class="note" role="note" markdown="1">
**Note**

De nombreuses caractéristiques peuvent être présentes. Seules certaines d'entre elles sont indiquées ici. Les techniques en donnent la liste complète.
</div>

S'il y a des rôles <abbr title="applications Web riches accessibles (Accessible Rich Internet Applications)">ARIA</abbr>&nbsp;:
: *Compact*&nbsp;: Information enrichie pour les technologies d'assistances
: *Descriptif*&nbsp;: La structure est enrichi de rôles ARIA afin d'optimiser l'organisation et de faciliter la navigation via les technologies d'assistances

S'il y a des marqueurs de saut de page&nbsp;:
: *Compact*&nbsp;: Pagination identique à l'imprimé
: *Descriptif*&nbsp;: Contient une pagination identique à la version imprimée

S'il y a des graphiques tactiles&nbsp;:
: *Compact*&nbsp;: Graphiques tactiles
: *Descriptif*&nbsp;: Des graphiques tactiles ont été intégrés pour faciliter l'accès des personnes aveugles aux éléments visuels

#### 3.8.2 Exemples {#add-info-examples}

**Exemple 10&nbsp;: publication avec des rôles ARIA et des sauts de page**
{: #example-publication-with-aria-roles-and-page-breaks}

L'exemple suivant présente les énoncés compacts et descriptifs qui s'afficheraient pour une publication qui comporte des rôles ARIA et des numéros de page statiques.

<dl>
<dt>Affichage compact</dt>
<dd>
<p><strong>Informations complémentaires sur l'accessibilité</strong></p>
<ul>
<li>Information enrichie pour les technologies d'assistances</li>
<li>Pagination identique à l'imprimé</li>
</ul>
</dd>
<dt>Affichage descriptif</dt>
<dd>
<p><strong>Informations complémentaires sur l'accessibilité</strong></p>
<ul>
<li>La structure est enrichi de rôles ARIA afin d'optimiser l'organisation et de faciliter la navigation via les technologies d'assistances</li>
<li>Contient une pagination identique à la version imprimée</li>
</ul>
</dd>
</dl>

#### 3.8.3 Techniques d'affichage pour les informations complémentaires sur l'accessibilité {#add-info-techniques}

Des techniques précises pour respecter ce principe sont définies dans les documents suivants&nbsp;:

- [EPUB Accessibility&nbsp;: informations complémentaires sur l'accessibilité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#additional-accessibility-information)
- [ONIX&nbsp;: informations complémentaires sur l'accessibilité](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#additional-accessibility-information)

## 4. Découvrir des contenus accessibles {#discovering-accessible-content}

Les lignes directrices de ce document sur la présentation des métadonnées d'accessibilité visent à améliorer l'expérience des lecteurs et lectrices qui consultent la notice d'une publication dans un catalogue. Les métadonnées d'accessibilité ont aussi un rôle essentiel à jouer pour les aider à découvrir les publications qui leur sont accessibles.

Les fournisseurs de publications, comme les revendeurs et les bibliothèques, créent des outils de recherche et de filtrage qui interprètent les métadonnées d'accessibilité pour faciliter cette découverte. Le nombre et la variété des filtres dépendent du public auquel ils s'adressent et du type de livres qu'ils proposent.

Les retours des utilisateurs et utilisatrices montrent qu'en l'absence de filtres d'accessibilité spécifiques, les détails du produit, comme le format de fichier et les mesures de protection (par exemple, la gestion des droits numériques), leur paraissent déterminants pour juger de la facilité d'utilisation.

Compte tenu de ces réalités, les sections suivantes proposent un ensemble minimal et un ensemble étendu d'options de filtrage. Toute autre information peut être ajoutée si elle est jugée utile au public de la plateforme.

### 4.1 Ensemble minimal de filtres {#minimum-filtering-set}

Les systèmes de lecture et les plateformes de vente et de distribution ont généralement leurs propres options de filtrage. Une certaine uniformité sur les aspects essentiels et des indications pour une approche standardisée peuvent faciliter la recherche de titres pertinents. Cela ne doit toutefois pas empêcher les personnes ayant des besoins de lecture particuliers de trouver les livres qu'elles cherchent. Pour atteindre cet objectif, il est recommandé que toutes les plateformes proposent au minimum deux critères, centrés sur les façons de consulter le contenu&nbsp;:

1. les titres qui permettent les ajustements visuels&nbsp;;
2. les titres qui prennent en charge la lecture non visuelle.

Il est à noter que seules les valeurs positives doivent être utilisées.

<div class="note" role="note" markdown="1">
**Note**

Il est recommandé de filtrer sur les valeurs d'origine des métadonnées d'accessibilité. Les libellés présentés pour le filtrage peuvent s'inspirer des énoncés affichés au public.
</div>

**Exemple 11&nbsp;: options de filtrage minimales**
{: #example-minimum-filtering-options}

- Prend en charge la lecture non visuelle
- Permet les ajustements visuels

### 4.2 Ensemble étendu de filtres {#extended-filtering-set}

Dans certains domaines, il sera important d'ajouter d'autres options pour aider à trouver des contenus qui répondent à un besoin ou à une situation particulière. Chaque domaine guidera le choix des éléments appropriés. En voici quelques exemples (non exhaustifs)&nbsp;:

- Dans un contexte universitaire, la présence des numéros de page de l'édition imprimée peut être indispensable pour retrouver ou faire une citation.
- Dans un contexte technique ou scientifique, les informations sur l'accès aux contenus spécifiques tels que les graphiques, les diagrammes, les figures, les courbes, les mathématiques et les formules chimiques seront importantes.
- Sur les marchés où le respect de la législation est exigé, il peut être obligatoire de comprendre les informations de conformité.
- Les plateformes qui vendent des livres pour enfants et des contenus interactifs peuvent vouloir permettre de sélectionner des livres sans risque, ou informer de la présence d'audio préenregistré.

**Exemple 12&nbsp;: options de filtrage étendues**
{: #example-extended-filtering-options}

- Aller à la page
- Mathématiques en MathML
- Descriptions longues pour les images
- Cette publication répond aux règles d'accessibilité reconnues
- Aucun points d'attention
- Audio préenregistré

## 5. Localisation {#localization}

Un livre numérique peut être acheté dans n'importe quel pays et mis à disposition par un distributeur ou une bibliothèque. Les lecteurs et lectrices veulent un affichage cohérent des informations d'accessibilité dans toutes les langues, et c'est là le rôle premier de ce guide d'affichage. Les formulations proposées ont été largement débattues par un grand groupe représentant différents acteurs du monde anglophone. Elles ont été améliorées après des essais de traduction et examinées par des panels de testeurs et testeuses dans plusieurs pays.

Nous savons que certains pays, ou certains services destinés à un public particulier, peuvent vouloir employer un langage spécifique, et le guide a été conçu avec assez de souplesse pour le permettre. Traduire simplement les libellés ne suffit pas&nbsp;: il faut localiser le sens subtil des mots et des expressions liés à l'accessibilité pour qu'ils soient compris au mieux. Un mécanisme est donc proposé à la communauté de l'édition pour produire collectivement des traductions qui localisent les libellés et communiquent aussi efficacement dans toutes les langues. Nous espérons que cet espace de localisation deviendra la référence pour l'élaboration et la diffusion de jeux de libellés pour chaque langue et chaque variante régionale.

[Espace de développement et de contribution pour la localisation](https://w3c-cg.github.io/publ-a11y-display-guide-localizations/)

## 6. Mises en œuvre {#implementations}

Ces lignes directrices donnent un cadre général et des suggestions pour l'affichage des métadonnées d'accessibilité. Elles ne constituent pas une description normative de ce qui doit être fait. Des exemples de mises en œuvre issus de la communauté sont donc instructifs.

Le Publishing Community Group a créé une page web qui rassemble des exemples tirés de sites d'organisations ayant accepté de présenter leur travail d'affichage des métadonnées d'accessibilité.

[Exemples de mises en œuvre de ces lignes directrices](https://w3c-cg.github.io/publ-a11y/metadata-display-guide/implementations/)

## 7. Journal des modifications {#change-log}

*Cette section n'est pas normative.*

<div class="note" role="note" markdown="1">
**Note**

Cette section recense les modifications de fond entre les versions. Pour la liste complète, consulter le [suivi des tickets](https://github.com/w3c-cg/publ-a11y/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aa11y-display-guide).

Pour les modifications apportées aux techniques, voir les journaux des [techniques EPUB](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/epub/#change-log) et des [techniques ONIX](https://www.w3.org/publishing/a11y/metadata-display-guide/techniques/onix/#change-log).
</div>

Modifications depuis la [version finale 2.0 du 22 avril 2025](https://www.w3.org/community/reports/publishingcg/CG-FINAL-a11y-display-guidelines-20250422/)&nbsp;:

- 11 septembre 2025&nbsp;: ajout de variables dans les libellés suivants (identifiant entre parenthèses)&nbsp;: organisme certificateur (`conformance-certifier`), accréditation de l'organisme certificateur (`conformance-certifier-credentials`), déclaration de conformité (`conformance-details-claim`) et date de certification (`conformance-details-certification-info`). Voir le [ticket 688](https://github.com/w3c-cg/publ-a11y/issues/688) et les demandes d'intégration [741](https://github.com/w3c-cg/publ-a11y/pull/741) et [732](https://github.com/w3c-cg/publ-a11y/pull/732).

## A. Remerciements {#acknowledgements}

*Cette section n'est pas normative.*

Les personnes suivantes ont joué un rôle central dans la réalisation de ce guide, par leur travail de pilotage et de rédaction&nbsp;:

- Avneesh Singh
- Charles LaPierre
- Chris Saynor
- Gautier Chomel
- George Kerscher
- Gregorio Pellegrino
- Madeleine Rothberg
- Matt Garrish

Les membres suivants du Publishing Community Group ont contribué à l'élaboration de ce document&nbsp;:

- Chris Oliver
- Christopher Carr
- Hadrien Gardeur
- James Yanchak
- Jason White
- Jonas Lillqvist
- Miia Kirsi
- Naomi Kennedy
- Rick Johnson
- Simon Mellins

## B. Références {#references}

### B.1 Références informatives {#informative-references}

<dl>
<dt id="bib-epub-a11y-11">[epub-a11y-11]</dt>
<dd><a href="https://www.w3.org/TR/epub-a11y-11/" lang="en">EPUB Accessibility 1.1</a>. George Kerscher&nbsp;; Matt Garrish&nbsp;; Charles LaPierre&nbsp;; Avneesh Singh&nbsp;; Gregorio Pellegrino. W3C. 17 octobre 2024. Recommandation du W3C.</dd>
<dt id="bib-epub-a11y-tech-11">[epub-a11y-tech-11]</dt>
<dd><a href="https://www.w3.org/TR/epub-a11y-tech-11/" lang="en">EPUB Accessibility Techniques 1.1</a>. Matt Garrish&nbsp;; George Kerscher&nbsp;; Charles LaPierre&nbsp;; Gregorio Pellegrino&nbsp;; Avneesh Singh. W3C. 13 mars 2025. Note de groupe de travail du W3C.</dd>
<dt id="bib-iso14289-1">[iso14289-1]</dt>
<dd><a href="https://www.iso.org/standard/82278.html" lang="en"><abbr title="Organisation internationale de normalisation" lang="fr">ISO</abbr> 14289-1:2024: Document management applications — Electronic document file format enhancement for accessibility — Part 1: Use of ISO 32000-1 (PDF/UA-1)</a>. ISO.</dd>
<dt id="bib-iso14289-2">[iso14289-2]</dt>
<dd><a href="https://www.iso.org/standard/64599.html" lang="en">ISO 14289-2:2024: Document management applications — Electronic document file format enhancement for accessibility — Part 2: Use of ISO 32000-2 (PDF/UA-2)</a>. ISO.</dd>
<dt id="bib-onix">[onix]</dt>
<dd><a href="https://www.editeur.org/8/ONIX/" lang="en">ONIX for Books 3.0</a>.</dd>
</dl>
