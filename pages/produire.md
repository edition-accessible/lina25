---
layout: page
title: Produire & corriger
banner: Produire
date:  2026-12-17
subtitle: un titre et des collections
orientation: assurer la qualité des fichiers produits et leur conformité avec les exigences de la directive européenne.
audience: services de production et prestataires techniques des éditeurs
previous: ./concevoir.html
next: ./collecter.html
titleNext: Renseigner
titlePrev: Concevoir
description: "Produire et corriger des fichiers EPUB accessibles : normes, bonnes pratiques, outils de vérification et cas des mises en page fixes."
---

<div markdown="1" id="principes">

{%- include principes.html -%}

L’accessibilité est une démarche d’amélioration continue, exigeant de suivre l’évolution des standards, des technologies d’assistance et des retours utilisateurs. À ce titre, les travaux du groupe normes et standards du <abbr title="Syndicat national de l'édition">SNE</abbr>, du Consortium <abbr title="système d'information numérique accessible (Digital Accessible Information System)">DAISY</abbr> et du <span lang="en">Publishing Community Group</span> constituent des sources d’information actualisées pour s’aligner sur les bonnes pratiques internationales et anticiper les évolutions réglementaires. 

Les personnes en situation de handicap recourent à des dispositifs dits *technologies d’assistance*, par exemple&#8239;: lecteurs d’écran, logiciels de synthèse vocale, lecteurs de livres audio structurés, logiciels d’adaptation automatique des paramètres d’affichage des textes, ou afficheurs braille. Il est donc souhaitable d’utiliser des formats de publication interopérables, qui puissent être pris en charge par ces technologies. Parce qu’il répond à ces attentes, l’<abbr title="format de publication numérique (electronic publication)">EPUB</abbr> 3 est aujourd’hui le format de référence pour les professionnels du secteur en matière d’accessibilité. Les documents de référence *<span lang="en">EPUB Accessibility</span>* et *<span lang="en">EPUB Accessibility Techniques</span>* sont publiés comme version stable et version en cours de développement. POur les ressources internes à l'EPUB, ce sont les *Guides d'accessibilité des contenus web* qui font référence. 

### Reproduire les information sémantiques dans le code

Les technologies d'assistance comme les dispositifs de lecture s'appuient sur la richesse sémantique du balisage des contenus. Pour chaque groupe et portion de texte, il faut ainsi assigner la sémantique correspondante. Il faut privilégier le vocabulaire <abbr title="langage de balisage des pages Web (HyperText Markup Language)">HTML5</abbr>, mais comme ce dernier reste très générique, il est nécessaire de le préciser à l'aide des vocabulaires `EPUB-type` et `role` <abbr title="applications Web riches accessibles (Accessible Rich Internet Applications)">ARIA</abbr>. Ces deux derniers sont complémentaires, le premier adressant les dispositifs de lecture et le second les technologies d'assistance. Vous pouvez vous référer aux document des standards
<span lang="en"><cite>EPUB 3 Structural Semantics Vocabulary 1.1</cite></span> et
<span lang="en"><cite><abbr title="rôles ARIA pour la publication numérique (Digital Publishing WAI-ARIA)" lang="fr">DPUB-ARIA</abbr> vocabulary</cite></span>. En cas de doute la Base de connaissance
<span lang="en"><cite>Accessible Publishing Knowledge Base</cite></span> maintenue par le Consortium Daisy vous permettra de consulter des exemples et de trouver de l'information supplémentaire. Les balises génériques comme `div` et `span` ne devraient être utilisées que pour des besoins non couverts par les balises HTML.

Afin de faciliter et standardiser la production de livres numériques nativement accessibles au format EPUB 3, le SNE (Syndicat national de l’Edition) a rédigé une charte technique “EPUB NAC” (pour _Nativement ACcessible_) qui reprend les recommandations des référentiels d’accessibilité internationaux et apporte des éclaircissements sur tout ce qui fait question dans les standards applicables au format EPUB.

Il n'existe pas à ce jour de document répertoriant l'usage des roles ARIA par les technologies d'assistance comme les lecteurs d'écrans. Nous savons néanmoins que les meilleures prises en charge sont assurées par talkback (android) et donc constatables sur les applications Google Play Livre ou Cantook (Aldiko).

### Insérer les descriptions des ressources graphiques

Il est possible que l’auteur du livre n’ait pas décrit les images de l’ouvrage. Les services de production devront alors se référer au guide de bonnes pratiques rédigé par le SNE pour la rédaction des alternatives aux images. Le document _Mise en accessibilité des images dans les EPUBs - synthèse des travaux du groupe normes et standard du SNE_ apporte des explications sur les principes et techniques à appliquer.

Le groupe de travail sur la transition vers l'EPUB du Consortium DAISY maintient un document <span lang="en"><cite>Best Practices for Authoring Extended Descriptions in EPUB</cite></span> qui vous permettra de tester les possibilités et d'étudier leur réalisation.

Les recommandations peuvent varier d'un document à l'autre, notamment en ce qui concerne la longueur du texte alternatif court (alt text). Ces variations correspondent à des expériences utilisateur différentes. L'éditeur doit spécifier son choix.

### Contrôler la qualité des fichiers

Une fois produits, les fichiers EPUB 3 devront être validés par la version à jour de EPUBCheck. Mais cet outil ne teste pas l’accessibilité des publications. Pour cela, il faudra faire appel à l’outil de test Ace by DAISY développé par le Consortium DAISY. Le logiciel Ace n’est pas conçu pour être utilisé de manière automatique&#8239;: il ne délivre pas un jugement du type _“cet EPUB est / n’est pas accessible”_ mais génère un rapport HTML mettant l'accent sur les enfreintes aux règles d'accessibilité&#8239;; il met également en évidence la structure de la publication et affiche les attributs d’accessibilité présents dans ses images. La qualité sémantique de la publication n’est pas jaugée par la mécanique de cet outil. La génération de métadonnées d’accessibilité, et en particulier l’évaluation d’un niveau de conformité <abbr title="règles pour l'accessibilité des contenus Web (Web Content Accessibility Guidelines)">WCAG</abbr>, nécessite un audit du rapport Ace.

Le Consortium DAISY a donc également développé un outil nommé SMART (<span lang="en">Simple Manual Accessibility Report Tool</span>), qui indique les contrôles manuels nécessaires pour garantir la conformité aux exigences EPUB et WCAG. SMART est le compagnon idéal de Ace, il vous guide pour établir et générer un rapport de conformité complet. Ensemble, ils fournissent la méthode la plus complète pour les tests de conformité d'accessibilité des publications EPUB.

Pour utiliser SMART, vous devez d'abord faire passer votre EPUB par Ace, qui effectue une vérification automatisée et recueille des informations sur les caractéristiques du titre. Ace génère un rapport au format <abbr title="format d'échange de données (JavaScript Object Notation)">JSON</abbr>, qui est ensuite chargé par l'utilisateur dans l'outil SMART. SMART remplit les informations de l'évaluation et configure intelligemment le protocole de test manuel sur la base des résultats de Ace.

À partir de ce moment&#8239;:

-   SMART vous guide tout au long du processus de vérification manuelle
-   Les points de contrôle sont adaptés en fonction des propriétés de votre publication
-   SMART génère un rapport cohérent et clair

SMART est conçu pour être polyvalent. Il s'intègre à la base de connaissances sur la publication accessible de DAISY pour fournir des informations sur l'accessibilité qui font autorité aux auteurs, aux éditeurs et aux fournisseurs de services. Il peut être intégré à de nombreux flux de travail différents dans une variété de points de contrôle d'assurance qualité.

SMART est libre d'utilisation. Créez un compte à l’adresse smart.daisy.org pour avoir un accès complet à l'application. À ce jour, SMART n’est disponible qu’en anglais.

Notez que pour vérifier comment sont rendus les arguments ARIA Role il est nécessaire de lire et manipuler le livre avec un lecteur d'écran. Les fabricants de ces derniers ne communiquent pas sur l'usage qu'ils en font, ce dernier pouvant être influencé par le paramétrage de verbosité sélectionné par l'utilisateur.

epubtest.org donne une visibilité sur la prise en charge des fonctionnalités d'accessibilité par les dispositifs de lecture. Les fichiers utilisés pour ces tests sont disponibles à la même adresse et peuvent servir d'exemple si vous avez des doutes sur les formes et imbrications à utiliser.

### Ajouter des métadonnées d’accessibilité aux fichiers



La classe schema.org CreativeWork comprend un ensemble de propriétés utilisées pour identifier les qualités d'accessibilité d'une publication. Ces métadonnées doivent être incluses dans le paquet <abbr title="format du fichier qui décrit le contenu de l'EPUB (Open Packaging Format)">OPF</abbr> du fichier EPUB. Le document <cite>Schema.org Accessibility Properties for Discoverability Vocabulary</cite> apporte des précisions et des exemples.

Les métadonnées obligatoires sont <span lang="en">**accessMode**, **accessModeSufficient**, **accessibilityFeature**</span> et <span lang="en">**accessibilityHazard**. **accessibilitySummary**</span> est fortement recommandé. Le nom de ce dernier est trompeur. Il ne s'agit pas d'un résumé complet, mais d'un complément d'information, d'une clarification et d'une amélioration des autres métadonnées d'accessibilité. Lors de la création du résumé d'accessibilité, il faut partir du principe que les autres métadonnées d'accessibilité ont déjà été présentées et que le résumé d'accessibilité sert à améliorer ces métadonnées. Si la publication présente des caractéristiques ou des lacunes qui ne sont pas exprimées dans les autres métadonnées d'accessibilité, le résumé d'accessibilité est l'endroit approprié pour inclure ces informations. Un guide de rédaction de ce résumé est publié par le groupe communautaire des éditeurs du <abbr title="consortium qui élabore les normes du Web (World Wide Web Consortium)">W3C</abbr>.


### Le cas des EPUB Fixed Layout et des PDF

La directive Européenne exige que le livre numérique utilise _une police de caractères de taille et de forme appropriées compte tenu des conditions d’utilisation prévisibles, ainsi qu’un contraste suffisant, et en ménageant un espace ajustable entre les lettres, les lignes et les paragraphes (Section III-b-v)_.

Cette exigence est remplie par le format EPUB redistribuable puisqu'il permet à l'utilisateur de modifier la police, la taille et les espacements. Ce n'est pas le cas des formats fixes tels que l'EPUB Fixed-Layout ou le <abbr title="format de document portable (Portable Document Format)">PDF</abbr>.

Dans ce cas, il est recommandé de prévoir une version accessible de l'ouvrage au format EPUB redistribuable. Le W3C a publié en avril 2026 une note sur les difficultés propres au Fixed Layout et les bonnes pratiques pour les limiter&#8239;; un document de techniques est en cours de rédaction.

Le format fixe n'est pas interdit, mais un livre numérique doit respecter l'ensemble des exigences d'accessibilité pour être considéré comme accessible. Si ce n'est pas possible, l'éditeur doit évaluer puis déclarer une exemption auprès de l'<abbr title="Autorité de régulation de la communication audiovisuelle et numérique">ARCOM</abbr>, titre par titre. Les conditions et le calendrier sont présentés dans la page <a href="./loi.html#declarer-une-exemption">Ce que dit la loi</a>.

### Traiter le fonds

Les livres numériques édités avant le 28 juin 2025 et toujours commercialisés doivent être rendus accessibles **au plus tard le 28 juin 2030**. Pour la plupart des éditeurs, c'est le principal chantier des années à venir.

Un fonds se traite mieux par lots que titre par titre&nbsp;:

1. analyser les fichiers pour mesurer ce qu'ils contiennent (métadonnées, images, tableaux, langues), par exemple avec l'outil libre Readium <abbr title="interface en ligne de commande (command-line interface)">CLI</abbr>&nbsp;;
2. répartir le fonds en lots de titres aux besoins semblables&nbsp;;
3. appliquer à tout le fonds les corrections à fort impact, à commencer par des métadonnées d'accessibilité exactes&nbsp;;
4. corriger les titres restants un par un, par ordre de priorité, et vérifier chaque fichier.

<a href="../ressources/traiter" class="link color_orange" target="_self">Lire la démarche détaillée pour traiter le fonds</a>

</div>

<section  class="ressources" markdown="1">

<h2>Ressources</h2>
<ul>
<li>
<a href="https://w3c-cg.github.io/publ-a11y/" class="link color_orange"><span lang="en">Publishing Community Group</span></a>
</li>
<li>
  <a href="https://edition-accessible.github.io/ePubAccessibleCharteSNE/charte.html#charte-1-1" class="link color_orange">Charte technique pour la production d’EPUBs “textuels” nativement accessibles (SNE)</a>
</li>
<li>
  <span lang="en"><a href="https://kb.daisy.org/publishing/docs/" class="link color_orange">Accessible Publishing Knowledge Base <span lang="fr">(en anglais, base de connaissance maintenue par le consortium DAISY)</span></a></span></li>
<li>
  <a href="https://www.oreilly.com/library/view/accessible-epub-3/9781449329297/" class="link color_orange">Accessible EPUB 3, by Matt Garrish <span lang="fr">(en anglais, ebook publié par O’Reilly, téléchargement gratuit)</span></a>
</li>
<li>
  <a href="https://www.w3.org/TR/epub-fxl-a11y/" class="link color_orange" lang="en">EPUB Accessibility - Fixed Layout Challenges and Best Practices <span lang="fr">(en anglais, note du W3C, avril 2026)</span></a>
</li>
<li>
  <a href="https://w3c.github.io/epub-specs/wg-notes/fxl-a11y-tech/" class="link color_orange" lang="en">EPUB Accessibility - Fixed Layout Techniques <span lang="fr">(en anglais, en cours de rédaction)</span></a>
</li>
<li>
  <a href="https://qualebook.edrlab.org/fr/" class="link color_orange">Qualebook, liste de contrôle qualité pour les livres numériques (SNE et <abbr title="laboratoire européen de la lecture numérique (European Digital Reading Lab)">EDRLab</abbr>)</a>
</li>
<li>
  <a href="../ressources/traiter" class="link color_orange" target="_self">Traiter le fonds, éviter la disparition d’un grand nombre de livres numériques</a>
</li>
<li>
  <a href="../ressources/soliman" class="link color_orange">Retour d'expérience de l'analyse du corpus FeniXX (projet Soliman)</a>
</li>
</ul>

### Les référentiels

<ul>
<li>
<a href="http://www.edrlab.org/public/sne/TAE_HTML_V3/Techniques_d_Accessibilite_EPUB%201.0.htm" class="link color_orange">Techniques d’Accessibilité EPUB 1.0</a></li>
<li>
<a href="https://www.w3.org/Submission/epub-a11y/" class="link color_orange">EPUB Accessibility 1.0 <span lang="fr">(en anglais, première version)</span></a></li>
<li>
<a href="https://idpf.org/epub/a11y/techniques/" class="link color_orange">EPUB Accessibility Techniques 1.0 <span lang="fr">(en anglais, première version)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-a11y-11/" class="link color_orange">EPUB Accessibility 1.1 <span lang="fr">(en anglais, version stable, recommandation du W3C)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-a11y-tech-11/" class="link color_orange">EPUB Accessibility Techniques 1.1 <span lang="fr">(en anglais, version stable)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-a11y-12/" class="link color_orange">EPUB Accessibility 1.2 <span lang="fr">(en anglais, version en cours de validation)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-a11y-tech-12/" class="link color_orange">EPUB Accessibility Techniques 1.2 <span lang="fr">(en anglais, accompagne la version 1.2)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-a11y-explain-12/" class="link color_orange">EPUB Accessibility 1.2 Explainer <span lang="fr">(en anglais, présentation de la version 1.2)</span></a></li>
<li>
<a href="https://www.w3.org/TR/epub-34/" class="link color_orange">EPUB 3.4 <span lang="fr">(en anglais, version en cours de validation)</span></a></li>
<li>
<span lang="en"><a href="https://www.w3.org/TR/epub-ssv/" class="link color_orange">EPUB 3 Structural Semantics Vocabulary 1.1 <span lang="fr">(en anglais)</span></a></span></li>
<li>
<span lang="en"><a href="https://www.w3.org/TR/dpub-aria/" class="link color_orange">DPUB-ARIA vocabulary <span lang="fr">(en anglais)</span></a></span></li>
<li>
<a href="https://www.w3.org/TR/2024/REC-WCAG22-20241212/" class="link color_orange">Web Content Accessibility Guidelines (WCAG) 2.2 <span lang="fr">(en anglais)</span></a></li>
<li>
<a href="https://www.w3.org/Translations/WCAG21-fr/" class="link color_orange">Règles pour l’accessibilité des contenus Web (WCAG) 2.1 <span lang="fr">(en français, applicables aux pages Web qui constituent les ressources des fichiers EPUB 3)</span></a></li>
<li>
<a href="https://www.w3.org/WAI/ARIA/apg/" class="link color_orange">ARIA Authoring Practices Guide <span lang="fr">(en anglais, applicables aux pages Web qui constituent les ressources des fichiers EPUB 3)</span></a>
</li>
</ul>

### Alternatives aux ressources graphiques

<ul>

<li><a href="https://edition-accessible.github.io/ePubAccessibleCharteSNE/charte-image.html" class ="link color_orange"><cite>Mise en accessibilité des images dans les EPUB - Groupe normes et standard du SNE.</cite> Août 2025.</a></li>

<li>

<a href="https://daisy.github.io/transitiontoepub/best-practices/extended-desc/ExtendedDescriptionsBestPractices.html" class="link color_orange">Best Practices for Authoring Extended Descriptions in EPUB <span lang="fr">(en anglais)</span></a></li>

</ul>

### Contrôle

<ul>

<li>
<a href="https://github.com/w3c/epubcheck/releases" class="link color_orange">EPUBCheck <span lang="fr">(en anglais)</span></a></li>

<li>

<a href="https://daisy.org/activities/software/ace/" class="link color_orange">Ace by DAISY</a></li>

<li>

<a href="https://daisy.org/activities/services/smart/" class="link color_orange">SMART by DAISY <span lang="fr">(en anglais)</span></a></li>

<li>

<a href="https://epubtest.org/results" class="link color_orange">epubtest.org <span lang="fr">(en anglais)</span></a></li>

 <!-- permet de vérifier la prise en charge des fonctionnalitées par les dispositifs de lecture. Les fichiers test peuvent aussi être utiles comme exemples. -->
</ul>

### Métadonnées

<ul>

<li>
<a href="https://www.w3.org/2021/a11y-discov-vocab/latest/" class="link color_orange">Schema.org Accessibility Properties for Discoverability Vocabulary <span lang="fr">(en anglais)</span></a>
</li>

<li>
<span lang="en"><a href="https://w3c-cg.github.io/publ-a11y/package-metadata-authoring-guide/latest/" class="link color_orange">
Expressing Accessibility Metadata in the EPUB Package Document <span lang="fr">(en anglais)</span></a></span></li>

<li>
<span lang="en"><a href="https://www.w3.org/publishing/a11y/schema-a11y-summary/" class="link color_orange">
Accessibility Summary Authoring Guidelines for EPUB Publications <span lang="fr">(en anglais, guide de rédaction du résumé d'accessibilité)</span></a></span></li>

</ul>

</section>
