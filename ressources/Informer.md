---
layout: document
date:  2026-12-17
title: "Recommandations pour l'affichage des informations d'accessibilité"
previous: ../pages/diffuser.html
titlePrev: Informer
draft: false
description: "Comment afficher les informations d'accessibilité des livres numériques sur un site de vente ou de prêt, d'après le guide du W3C."
---

<div markdown="1" id="principes">

Depuis le 28 juin 2025, les sites et portails proposant des livres numériques en prêt ou à la vente doivent informer les personnes des caractéristiques d’accessibilité des livres numériques qui leur sont proposés. Afin de faciliter la compréhension, mais aussi la tache des équipes qui doivent mettre en place l'affichage de ces informations, la communauté des éditeurs au <abbr title="consortium qui élabore les normes du Web (World Wide Web Consortium)">W3C</abbr> (<a href="https://www.w3.org/community/publishingcg/"><span lang="en">Publishing community group</span></a>, un espace ouvert et public auquel il est possible de participer sans adhérer au W3C) propose un Guide d'affichage des métadonnées d’accessibilité <a href="https://www.w3.org/publishing/a11y/metadata-display-guide/guidelines/"><span lang="en">(Accessibility Metadata Display Guide for Digital Publications 2.1)</span></a> accompagné de documents techniques pour faciliter l’implémentation, ainsi que d’une série de fichiers de formulations en différentes langues pour permettre la localisation du vocabulaire au plus proche des réalités culturelles et, potentiellement, des audiences spécifiques.

La version de référence est en anglais. Une <a href="displayguide20fr" target="_self">traduction française non officielle de la version 2.1</a> est disponible sur ce site. Cette page résume les informations à connaître pour utiliser au mieux ce guide.

<h3>Métadonnées généralistes</h3>

Toutes les métadonnées utilisées pour déterminer l'accessibilité d'une publication ne sont pas strictement classées dans la catégorie d'accessibilité. Les détails du produit, par exemple, fournissent des informations importantes sur la facilité d'utilisation d'un livre électronique par rapport aux besoins spécifiques de l'utilisateur.

En particulier, les informations suivantes devraient toujours être affichées&nbsp;:

* **Format de fichier** (<abbr title="format de publication numérique (electronic publication)">EPUB</abbr> 2 ou 3, <abbr title="format de document portable (Portable Document Format)">PDF</abbr>, <abbr title="format audio compressé (MPEG-1/2 Audio Layer III)">MP3</abbr>, livre audio, etc.) - Le format de fichier donne une forte indication de l'accessibilité&nbsp;: un PDF ne permet pas de modifier la typographie, l'EPUB 2 est déprécié, un EPUB 3 prend en charge la navigation dans les pages et une meilleure sémantique structurelle ; un livre audio au format MP3 sera moins structuré qu'un livre audio, etc.
* **Mesure de protection** ou absence de mesure de protection - La mesure de protection peut bloquer les technologies d'assistance telles que les lecteurs d'écran. En outre, de nombreux appareils de lecture électronique spécifiques, tels que les lecteurs <abbr title="système d'information numérique accessible (Digital Accessible Information System)">DAISY</abbr> ou les appareils de prise de notes en braille, ne sont pas équipés pour lire les fichiers cryptés.
* **Nom de la maison d'édition** - Le nom de la maison d'édition peut mettre en évidence les efforts qu'elle a faits en matière d'accessibilité.
* **Langue principale du contenu** - La langue principale du contenu permet aux lecteurs d'être sûrs qu'ils pourront lire avec leur technologie d'assistance qui utilise la voix synthétisée ou la table de traduction en braille correspondant à la langue.

Il n'est pas nécessaire d'inclure ces métadonnées dans la section relative à l'accessibilité ; il suffit de les mettre à la disposition des utilisateurs dans l'affichage des métadonnées d'une publication.

<h3>Les principales catégories d'accessibilité</h3>

Le guide du W3C identifie huit catégories clés pour informer sur l'accessibilité d'un livre numérique&nbsp;:

* Lisibilité (<span lang="en">Ways of reading</span>)&nbsp;: Peut-on modifier l'apparence du texte et de la mise en page&nbsp;? Peut-on lire ce livre en braille ou avec la voix de synthèse&nbsp;?
* Règles d'accessibilité (<span lang="en">Conformance</span>)&nbsp;: Le livre respecte-t-il des normes reconnues (comme <abbr title="règles pour l'accessibilité des contenus Web (Web Content Accessibility Guidelines)">WCAG</abbr> 2.1)&nbsp;?
* Points de repère (<span lang="en">Navigation</span>)&nbsp;: Le livre inclut-il des tables des matières, des index, ou des références de pagination&nbsp;?
* Contenus spécifiques (<span lang="en">Rich content</span>)&nbsp;: Les images, graphiques ou formules mathématiques sont-ils décrits de manière accessible&nbsp;?
* Points d'attention (<span lang="en">Hazards</span>)&nbsp;: Le livre contient-il des éléments potentiellement problématiques (flashs, sons intempestifs)&nbsp;?
* Informations supplémentaires (<span lang="en">Accessibility summary</span>)&nbsp;: Des détails sur l'accessibilité sont-ils fournis&nbsp;?
* Considérations juridiques (<span lang="en">Legal considerations</span>)&nbsp;: Le livre respecte-t-il les exigences légales en matière d'accessibilité&nbsp;?
* Informations complémentaires (<span lang="en">Additional accessibility information</span>)&nbsp;: D'autres fonctionnalités d'accessibilité sont-elles disponibles&nbsp;?

<h3>Les informations à toujours afficher</h3>

Parmi ces catégories, le guide recommande d'en afficher toujours deux, même en l'absence de métadonnées&nbsp;:
* Lisibilité (<span lang="en">Ways of reading</span>), en particulier&nbsp;:
  * les ajustements visuels&nbsp;: par exemple, «&nbsp;L'affichage peut être adapté&nbsp;»&nbsp;;
  * la lecture non visuelle&nbsp;: par exemple, «&nbsp;Entièrement lisible en voix de synthèse ou en braille&nbsp;».
* Règles d'accessibilité (<span lang="en">Conformance</span>)&nbsp;: par exemple, «&nbsp;Cette publication répond aux règles d'accessibilité reconnues&nbsp;».

Les autres catégories apportent des précisions utiles pour choisir un livre. Elles peuvent être masquées lorsque les métadonnées sont absentes.

<h3>Flexibilité</h3>

Pour assurer le consensus et permettre une adoption la plus large possible, le guide propose plusieurs points de flexibilité. 

<h4>Formulations compactes et descriptives</h4>

Le guide propose des formulations courtes ou longues à utiliser selon le contexte, la place disponible et le niveau d’information nécessaire aux personnes utilisatrices. Par exemple, la formulation courte “L'affichage peut être adapté" correspond à la formulation longue “L'apparence du texte et la mise en page peuvent être modifiées en fonction des capacités du système de lecture (famille et taille des polices, espaces entre les paragraphes, les phrases, les mots et les lettres, ainsi que la couleur de l'arrière-plan et du texte)."

<h4>L’intitulé de la section </h4>

Les informations d’accessibilités doivent être regroupées dans une section facilement atteignable et identifiable, notamment par les technologies d’assistance. Le titre de cette section doit  clairement indiquer à l'utilisateur final que les informations proviennent directement de l'éditeur et qu'elles représentent l'intention de communication de ce dernier. Il est suggéré d'introduire la section en utilisant des termes tels que « Déclarations d'accessibilité.

<h4>L'ordre dans lequel afficher les informations</h4>

Selon le contexte, l’ordre de présentation des informations permet de mettre en avant une activité de certification ou, au contraire, de mettre l’accent sur les fonctionnalités liées à la lecture. 

<h4>Utilisation ou non des titres de catégories</h4>

Bien que les catégories de métadonnées soient nommés dans le guide, il n'est pas nécessaire que les responsables de la mise en œuvre utilisent ces noms comme en-têtes de champ. Ils peuvent utiliser d'autres noms de champs s'ils ont plus de sens dans leur contexte d'affichage.

<h4>Afficher ou masquer l’absence d’information </h4>

Lorsque l'éditeur ne fournit aucune métadonnée d'accessibilité, il est préférable d'éviter de faire une déclaration négative qui pourrait lui être attribuée (par exemple, déclarer que l'on ne sait pas si une fonctionnalité est disponible pourrait être interprété à tort comme une déclaration de l'éditeur indiquant qu'il n'est pas sûr). La mention neutre « Aucune information n'est disponible » est à privilégier dans ce cas.

Dans certains cas, le distributeur peut ne pas être autorisé à afficher des déclarations que l'éditeur n'a pas faites. Dans ce cas, il est préférable de masquer ces sections.

<h3> Techniques</h3>
Le guide est accompagné de deux documents techniques détaillant les algorithmes en language XPath qui permettent d’obtenir ces affichages depuis des métadonnées disponibles dans un EPUB ou dans une fiche <abbr title="norme d'échange d'informations sur les livres (Online Information Exchange)">ONIX</abbr>. Des documents similaires sont attendus pour les documents PDF et les notices <abbr title="format de catalogage lisible en machine (Machine-Readable Cataloging)">MARC</abbr>. Pour le moment, le document de référence <a href="https://w3c.github.io/a11y-discov-vocab/crosswalk/">Accessibility Properties Crosswalk (schema.org, ONIX, MARC21 & <abbr title="format universel de catalogage lisible en machine (Universal Machine-Readable Cataloging)">UNIMARC</abbr>)</a> peut permettre de palier aux besoins. 

<h3>Outils de test</h3>

* <a href="https://daisy.github.io/a11y-meta-viewer/">DAISY Accessibility Metadata Viewer</a>&nbsp;: Le visualiseur de métadonnées d'accessibilité DAISY est un outil de test gratuit basé sur un navigateur qui permet aux utilisateurs d'examiner les métadonnées qui seront générées selon les directives et les techniques d'affichage. Il peut être exécuté en ligne ou téléchargé et exécuté localement. La visionneuse permet d'afficher les mentions descriptives ou compactes, de sélectionner la langue d'affichage et de supprimer les champs pour lesquels aucune information n'est disponible.
* <a href="https://thorium.edrlab.org/">Thorium Desktop</a>&nbsp;: Cette application de lecture développée par <abbr title="laboratoire européen de la lecture numérique (European Digital Reading Lab)">EDRLab</abbr> affiche les informations d'accessibilité disponibles dans les livres au format EPUB ainsi que celles fournies via un flux de catalogue <abbr title="format de catalogue de publications en ligne (Open Publication Distribution System)">OPDS</abbr>.

<h3>Les défis à relever</h3>

Malgré les progrès réalisés, plusieurs défis subsistent&nbsp;:

* **Enrichir les métadonnées**&nbsp;: Tous les éditeurs ne fournissent pas encore des métadonnées d'accessibilité complètes, cela est encore plus vrai lorsqu’il s’agit d’ajouter de l’information aux livres du fond. Des règles d’inférence existent et peuvent être mise en oeuvre, notamment en utilisant l’utilitaire <a href="https://github.com/readium/cli">Readium <abbr title="interface en ligne de commande (command-line interface)">CLI</abbr></a> (précédement inclut dans le Readium Go Toolkit).
* **Implémenter le guide à tous les niveaux**&nbsp;: que ce soit sur un catalogue en ligne comportant des centaines de milliers de référence ou bien sur la page du site de l’éditeur, ces informations devraient être disponibles partout. Le guide et son appareillage permettent une implémentation facile.
* **Associer les lecteurs**&nbsp;: Les utilisateurs doivent être informés de la présence de ces métadonnées pour choisir des livres adaptés à leurs besoins, il est suggéré de mettre en oeuvre des pages de documentation dédiées, des sondages et des communications pour associer les lecteurs.
* **Collecter et comparer**&nbsp;: des études statistiques devraient être mises en oeuvre pour faire connaître et mesurer l’évolution du nombre de livres disponibles avec des fonctionnalités d’accessibilité. 


<h3>Au sujet des livres imprimés</h3>
<p>Les livres imprimés ne peuvent prétendre à une accessibilité universelle, à moins d'être livrés en différentes versions dans une même édition. Cependant certaines éditions spécialisées peuvent répondre à des besoins spécifiques. </p>
<p>ONIX permet d'informer sur ces éditions. Si la liste 196 est dédiée à l'accessibilité numérique, la <a href="https://ns.editeur.org/onix/fr/21">liste 21</a> permet d'indiquer un type d'édition particulier. On retiendra en particulier&#8239;:</p>

* <a href="https://ns.editeur.org/onix/fr/21/HRE">21:HRE Édition haute lisibilité</a>
* <a href="https://ns.editeur.org/onix/fr/21/BRL">21:BRL Édition en Braille</a>
* <a href="https://ns.editeur.org/onix/fr/21/ETR">21:ETR Édition facile à lire</a>
* <a href="https://ns.editeur.org/onix/fr/21/LTE">21:LTE Édition en grands caractères</a>
* <a href="https://ns.editeur.org/onix/fr/21/ULP">21:ULP Édition en très gros caractères</a>
  
<p>Les libellés peuvent être utilisés tels que proposés par ONIX.</p>

</div>