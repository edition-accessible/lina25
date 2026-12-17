---
layout: page
title: Traiter
fullTitle: Traiter le fonds
date: 2026-12-17
subtitle: le fonds de livres numériques
orientation: rendre accessibles, au plus tard le 28 juin 2030, les livres numériques édités avant le 28 juin 2025 et toujours commercialisés.
audience: services de production et prestataires techniques des éditeurs, distributeurs
previous: ../pages/produire.html
next: ../pages/collecter.html
titleNext: Renseigner
titlePrev: Produire
description: "Rendre accessible un fonds de livres numériques avant le 28 juin 2030 : analyser, prioriser, corriger ou déclarer une exemption."
---

<div markdown="1" id="principes">

{%- include principes.html -%}

Les livres numériques édités avant le 28 juin 2025 et toujours commercialisés doivent répondre aux exigences d'accessibilité **au plus tard le 28 juin 2030**. Ce délai de cinq ans laisse aux éditeurs le temps de traiter leur fonds, mais la tâche est considérable&nbsp;: lors des travaux du projet européen ABELab, le nombre de livres numériques disponibles en Europe était estimé à 3,5 millions.

Sur les plateformes de livres numériques, la «&nbsp;longue traîne&nbsp;» (titres anciens et de niche) pèse plus lourd que dans le monde du livre imprimé, où les magasins mettent surtout en avant les nouveautés et les meilleures ventes. Or la plupart des titres du fonds ne se vendent qu'à quelques exemplaires par an, et beaucoup ont une structure complexe. Si leur mise en accessibilité coûte trop cher, ils risquent d'être retirés de la vente&nbsp;: un représentant de l'association des éditeurs néerlandais estimait qu'une obligation de rendre accessible tout le fonds pourrait conduire à retirer jusqu'à 80&nbsp;% de l'offre de livres numériques. Ce serait une perte pour la diversité culturelle comme pour les lecteurs en situation de handicap.

Les retours d'expérience montrent qu'un fonds se traite mieux par lots que titre par titre. La démarche proposée ici s'appuie sur les résultats du projet ABELab et du projet SOLIMAN.

### Analyser le fonds avant d'agir

Un fonds de livres numériques n'est pas homogène&nbsp;: les fichiers ont été produits à des époques, avec des outils et des prestataires différents. Avant d'engager des moyens, il faut mesurer ce qu'il contient&nbsp;: versions d'<abbr title="format de publication numérique (electronic publication)">EPUB</abbr>, présence de métadonnées d'accessibilité, nombre et nature des images, tableaux, déclarations de langue, etc.

L'outil libre <a href="https://github.com/readium/cli">Readium <abbr title="interface en ligne de commande (command-line interface)">CLI</abbr></a>, enrichi dans le cadre du projet SOLIMAN, extrait ces informations de chaque fichier EPUB, quelle que soit sa version. Il déduit les fonctionnalités d'accessibilité présentes et donne le détail des images (dimensions, poids, empreintes). Les empreintes permettent de repérer les images répétées d'un titre à l'autre, comme les logos, qui peuvent être traitées une seule fois pour tout le fonds. Ces déductions ne rendent pas un fichier accessible, mais elles établissent un état des lieux fiable.

### Répartir le fonds en lots

Les statistiques permettent de regrouper les titres qui ont des besoins semblables. Dans le fonds de FeniXX analysé par le projet SOLIMAN, par exemple&nbsp;:

* près de la moitié des fichiers contenait moins de trois images&nbsp;: une fois la structure et les métadonnées vérifiées, ces livres sont déjà lisibles par une synthèse vocale ou en braille&nbsp;;
* un quart, avec peu d'images, pouvait être traité rapidement&nbsp;;
* le dernier quart, avec beaucoup d'images, demandait un effort nettement plus important.

Chaque lot reçoit ensuite le traitement qui lui convient, en commençant par les titres les plus vendus ou les plus demandés.

### Commencer par les actions à fort impact

Certaines corrections peuvent être appliquées automatiquement ou en série à l'ensemble du fonds&nbsp;:

* **ajouter des métadonnées d'accessibilité à tous les titres**, y compris ceux qui ne sont pas encore accessibles. Dans le fonds de FeniXX, 49&nbsp;% des fichiers n'en contenaient pas. Des métadonnées exactes indiquent aux lecteurs ce que le livre permet et ce qui lui manque&nbsp;; elles doivent aussi être transmises dans les notices <abbr title="norme d'échange d'informations sur les livres (Online Information Exchange)">ONIX</abbr> (voir <a href="../pages/collecter.html">Renseigner</a>)&nbsp;;
* **corriger les déclarations de langue**, indispensables pour que la synthèse vocale prononce correctement le texte&nbsp;;
* **traiter les images répétées**&nbsp;: logos, ornements et images décoratives peuvent être marqués comme tels une fois pour toutes&nbsp;;
* **identifier les en-têtes des tableaux**, pour qu'ils puissent être parcourus avec un lecteur d'écran.

Les distributeurs peuvent aussi contribuer&nbsp;: De Marque utilise déjà Readium CLI pour enrichir les métadonnées de l'ensemble des fichiers qu'il distribue.

### Remédier titre par titre, par ordre de priorité

Les titres qui restent à traiter, souvent ceux qui comptent beaucoup d'images ou une mise en page complexe, demandent une remédiation plus approfondie&nbsp;: descriptions d'images, structure, navigation. Le projet ABELab a testé plusieurs <a href="https://www.abelab.eu/activities/tools/">outils de remédiation</a> et publié des recommandations pour leurs concepteurs.

Les motifs d'exemption prévus par la loi (modification fondamentale, charge disproportionnée) s'apprécient livre par livre. Les campagnes de déclaration ouvertes à ce jour par l'<abbr title="Autorité de régulation de la communication audiovisuelle et numérique">Arcom</abbr> portent sur les livres édités depuis le 28 juin 2025&nbsp;; pour les titres du fonds, renseignez-vous auprès de l'<a href="https://www.arcom.fr/nous-connaitre-nos-missions/garantir-le-pluralisme-et-la-cohesion-sociale/accessibilite-du-livre">Arcom</a>. Voir aussi <a href="../pages/loi.html">Ce que dit la loi</a>.

### Vérifier le résultat

Chaque fichier corrigé doit être contrôlé comme une nouveauté&nbsp;: EPUBCheck pour la validité du format, Ace by <abbr title="système d'information numérique accessible (Digital Accessible Information System)">DAISY</abbr> pour les tests automatiques, puis une vérification manuelle, par exemple avec la liste de contrôle Qualebook. Voir <a href="../pages/produire.html">Produire</a>.

<h3 id="abelab"> <span lang="en">Accessible Backlist Ebooks Laboratory (ABELab)</span></h3>

Le projet européen ABELab, porté par <abbr title="laboratoire européen de la lecture numérique (European Digital Reading Lab)">EDRLab</abbr> avec la <span lang="it">Fondazione <abbr title="fondation italienne pour le livre accessible (Libri Italiani Accessibili)">LIA</abbr></span> et la <span lang="nl">Koninklijke Bibliotheek</span>, a étudié pendant 18 mois comment chiffrer et organiser la mise en accessibilité des fonds de livres numériques en Europe. Ses conclusions, publiées en 2024, ont montré deux difficultés principales&nbsp;: l'hétérogénéité des fonds, qui oblige à les analyser pour les découper en lots, et le manque d'outils libres et de documentation pour automatiser ce qui peut l'être. Le projet SOLIMAN a ensuite mis ces constats en pratique.

<h3 id="soliman">Le projet SOLIMAN</h3>

Le projet SOLIMAN a appliqué cette méthode au fonds de FeniXX, qui réédite en numérique des livres du XX<sup>e</sup> siècle indisponibles. Il visait à rendre explicitement accessible environ la moitié du fonds et à doter l'autre moitié de métadonnées décrivant ce qui lui manque. Voir le <a href="./soliman">retour d'expérience du projet SOLIMAN</a>.

</div>

<section  class="ressources" markdown="1">

<h2>Ressources</h2>

<a href="./soliman" class="link color_orange">Retour d'expérience de l'analyse du fonds FeniXX (projet SOLIMAN)</a>

<a href="https://github.com/readium/cli" class="link color_orange">Readium CLI, outil d'analyse des fichiers EPUB (en anglais)</a>

<a href="https://blog.readium.org/accessibility-backlist-cli/" class="link color_orange"><span lang="en">Assessing the accessibility of your backlist with Readium CLI</span>, Readium, 2026 (en anglais)</a>

<a href="https://www.abelab.eu" class="link color_orange">Site du projet européen ABELab (en anglais)</a>

<a href="https://www.abelab.eu/outcomes/final_report/" class="link color_orange">Rapport public final du projet ABELab (en anglais)</a>

<a href="https://www.abelab.eu/outcomes/guidelines_tools/" class="link color_orange">Lignes directrices pour les producteurs d'outils de remédiation (en anglais)</a>

<a href="https://www.abelab.eu/outcomes/backlist_data/" class="link color_orange">Rapport sur la composition des fonds (en anglais)</a>

<a href="https://www.abelab.eu/outcomes/gap_analysis/" class="link color_orange">Analyse des écarts à combler (en anglais)</a>

<a href="https://www.edrlab.org/events/digital-publishing-summit-2024/#1705884145875-dba73dea-4250" class="link color_orange">Vidéo de la présentation des résultats du projet ABELab (en anglais)</a>

<h3>Outils de remédiation et de vérification&#8239;:</h3>

<a href="https://www.abelab.eu/activities/tools/" class="link color_orange">Outils de remédiation testés dans le cadre du projet ABELab (en anglais)</a>

<a href="https://www.edrlab.org/events/digital-publishing-summit-2024/#1709112159380-98033590-4250" class="link color_orange">Vidéo de la présentation <span lang="en">High impact action items for your accessibility workflow</span> (en anglais)</a>

<a href="https://daisy.org/activities/software/ace/" class="link color_orange">Ace by DAISY, vérification automatique de l'accessibilité des EPUB (en anglais)</a>

<a href="https://qualebook.edrlab.org/fr/" class="link color_orange">Qualebook, liste de contrôle qualité pour les livres numériques (<abbr title="Syndicat national de l'édition">SNE</abbr> et EDRLab)</a>

<a href="https://www.arcom.fr/nous-connaitre-nos-missions/garantir-le-pluralisme-et-la-cohesion-sociale/accessibilite-du-livre" class="link color_orange">Accessibilité du livre&#8239;: obligations, exemptions et questions fréquentes (Arcom)</a>

<a href="../pages/faq.html" class="link color_orange">Questions fréquentes</a>

</section>
