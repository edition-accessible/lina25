---
layout: document
title: "Mentions légales"
subtitle:
date: 2026-12-17
previous: ../index.html
titlePrev: Accueil
description: "Éditeur, hébergeur, propriété intellectuelle et données personnelles : mentions légales du site LINA25 et refus de la mesure d'audience."
---

## Éditeur

Ce site est publié par <abbr title="laboratoire européen de la lecture numérique (European Digital Reading Lab)">EDRLab</abbr> (<i lang="en">European Digital Reading Lab</i>), 15 rue de la Bûcherie, 75005 Paris, France.

Contact&nbsp;: [contact@edrlab.org](mailto:contact@edrlab.org) (de préférence) ou [01 40 41 11 89](tel:+33140411189).

Directeur de la publication&nbsp;: Laurent Le Meur.

## Hébergement

Ce site est hébergé par GitHub Pages, un service de GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, États-Unis.

## Propriété intellectuelle

Sauf mention contraire, le code et les textes de ce site sont diffusés sous [licence GPL-3.0](https://github.com/edition-accessible/lina25/blob/main/LICENSE). Les documents proposés comme ressources restent soumis à leur propre licence. Les illustrations sont la propriété de Marion Raveau et les logos celle de leurs détenteurs respectifs&nbsp;: ils ne peuvent pas être réutilisés sans autorisation écrite préalable.

## Données personnelles

Lorsque vous consultez ce site, certaines données relatives à votre visite sont traitées. Nous utilisons Matomo, un outil libre de mesure d'audience, pour connaître la fréquentation du site et l'améliorer.

### Données collectées

* Adresse <abbr title="protocole Internet (Internet Protocol)">IP</abbr>, anonymisée avant enregistrement (les deux derniers octets sont masqués)
* Type de navigateur et système d'exploitation
* Pages consultées et temps passé sur chaque page
* Mots saisis dans la recherche du site
* Site de provenance
* Localisation approximative (pays), déduite de l'adresse IP anonymisée

### Matomo

Notre instance Matomo est fournie par Matomo Cloud (InnoCraft) et les données sont stockées dans l'Union européenne. Elles sont utilisées uniquement par EDRLab. Elles ne sont ni vendues, ni partagées, ni transférées à des tiers, et ne servent ni à la publicité ni au profilage. Les données de mesure d'audience sont conservées 13 mois au maximum.

Matomo est configuré sans cookie de suivi, selon les recommandations de la <abbr title="Commission nationale de l'informatique et des libertés">CNIL</abbr> pour les outils de mesure d'audience exemptés de consentement.

### Refuser la mesure d'audience

Le site respecte le réglage «&nbsp;Ne pas me pister&nbsp;» (<i lang="en">Do Not Track</i>) de votre navigateur. Vous pouvez aussi refuser la mesure d'audience ici. Votre choix est enregistré dans un cookie qui ne sert qu'à cela&nbsp;: il est donc à renouveler sur chaque navigateur que vous utilisez.

<div id="matomo_refus" class="matomo_refus">
<noscript><p>JavaScript est désactivé dans votre navigateur&nbsp;: vos visites ne sont pas mesurées.</p></noscript>
</div>

### Services tiers

Certaines pages chargent des contenus depuis d'autres services. Pour les fournir, ces services reçoivent votre adresse IP et des informations techniques sur votre navigateur&nbsp;:

* Google Fonts (Google), sur toutes les pages, pour les polices de caractères
* Font Awesome (Fonticons), sur toutes les pages, pour les icônes
* GitHub, pour les images et la vidéo de certains documents
* <abbr title="consortium qui élabore les normes du Web (World Wide Web Consortium)">W3C</abbr>, pour une image de la traduction du guide d'affichage des métadonnées d'accessibilité
* Consortium <abbr title="système d'information numérique accessible (Digital Accessible Information System)">DAISY</abbr>, DataTables, Bootstrap et jQuery, sur les exemples de rapports de conformité

Chaque service traite ces données selon sa propre politique de confidentialité.

### Journaux de l'hébergeur

Notre hébergeur peut enregistrer l'adresse IP des visiteurs pour des raisons de sécurité et de fonctionnement.

### Finalité

Les données sont traitées pour analyser la fréquentation du site, améliorer ses contenus et sa facilité d'utilisation, et mesurer les performances de ses pages.

### Base légale

Le traitement repose sur l'intérêt légitime d'EDRLab à mesurer l'audience de son site, dans les conditions fixées par la CNIL pour les mesures d'audience exemptées de consentement.

### Transferts de données

Les données de mesure d'audience sont stockées dans l'Union européenne et n'en sortent pas. Les services tiers cités ci-dessus et GitHub peuvent traiter des données en dehors de l'Union européenne, notamment aux États-Unis.

### Vos droits

Le règlement général sur la protection des données (RGPD) vous donne le droit d'accéder à vos données, de les rectifier, de les effacer, d'en limiter le traitement ou de vous y opposer. Vous pouvez aussi adresser une réclamation à une autorité de contrôle comme la CNIL ([www.cnil.fr](https://www.cnil.fr)).

Pour exercer ces droits, écrivez à [gdpr@edrlab.org](mailto:gdpr@edrlab.org).

## Liste de contact et avis

Le [formulaire d'inscription à notre liste de contact](https://ec.europa.eu/eusurvey/runner/fd17005b-558f-0050-4e7f-a3294314708a), qui permet aussi de donner votre avis, est hébergé par EUSurvey, un service de la Commission européenne soumis à sa propre politique de confidentialité. Nous utilisons les informations que vous y saisissez pour vous informer des évolutions du site et prendre en compte vos commentaires, sur la base de votre consentement. Vous pouvez retirer ce consentement à tout moment en écrivant à [gdpr@edrlab.org](mailto:gdpr@edrlab.org).

<script>
    (function () {
        const zone = document.getElementById("matomo_refus");
        const etat = document.createElement("p");
        etat.setAttribute("role", "status");
        etat.textContent = "La mesure d'audience n'est pas active dans votre navigateur (elle est peut-être bloquée par vos réglages ou une extension).";
        zone.append(etat);

        // Exécuté par Matomo une fois chargé ; « this » est alors le traceur
        (window._paq = window._paq || []).push([function () {
            const bouton = document.createElement("button");
            bouton.type = "button";
            const actualiser = () => {
                const refus = this.isUserOptedOut();
                etat.textContent = refus
                    ? "Vous avez refusé la mesure d'audience : vos visites ne sont pas mesurées."
                    : "Vos visites sont actuellement prises en compte dans la mesure d'audience.";
                bouton.textContent = refus ? "Accepter la mesure d'audience" : "Refuser la mesure d'audience";
            };
            bouton.addEventListener("click", () => {
                if (this.isUserOptedOut()) this.forgetUserOptOut();
                else this.optUserOut();
                actualiser();
            });
            actualiser();
            zone.append(bouton);
        }]);
    })();
</script>
