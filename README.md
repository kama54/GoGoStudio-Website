# GoGoStudio — site officiel

Site central des applications Android de GoGoStudio. Les pages sont construites automatiquement à partir des dépôts publics `Stopododo-Website`, `ClikoSpido-Website` et `Zapiki-Website`, qui restent inchangés.

- Accueil : https://gogostudio.app/
- Stopododo : https://gogostudio.app/stopododo/
- ClikoSpido Launcher : https://gogostudio.app/clikospido/
- ZAPIKI : https://gogostudio.app/zapiki/

L'activation de GitHub Pages et la configuration du domaine dans Settings > Pages sont nécessaires avant le basculement DNS. Ne pas modifier les URLs existantes des pages légales référencées sur Google Play.

## Guides ClikoSpido

Les guides du dépôt source `ClikoSpido-Website` présentent désormais, en dix langues, les solutions concrètes proposées par ClikoSpido Launcher (grandes touches, proches avec photos, Mode Famille). Chaque guide conserve ses conseils Android et ajoute un lien direct vers Google Play. Les guides sont intégrés automatiquement au site officiel `https://gogostudio.app/clikospido/` à chaque publication GitHub Pages.

## Publication du centre d’aide ClikoSpido — 21 novembre 2026

Le dépôt source `ClikoSpido-Website` contient cinq nouvelles pages françaises sous
`fr/guides/` : `premiers-pas.html`, `utiliser-clikospido.html`,
`mode-famille.html`, `diagnostic-telephone.html` et
`questions-frequentes.html` (FAQ de 24 questions).

Leur adresse publique est **https://gogostudio.app/clikospido/fr/guides/**,
avec les fichiers HTML sous ce chemin. La synchronisation nécessite une
nouvelle publication de **ce dépôt central** après chaque mise à jour du
dépôt source. Les pages légales et les autres applications sont conservées.

## Vidéos Stopododo : balisage Google (10 novembre 2026)

Les dix pages de vidéos promotionnelles de Stopododo possèdent désormais `VideoObject.uploadDate` (date ISO 8601 sourcée du premier commit public des MP4, 31 octobre 2026). Cela corrige l'alerte Search Console « Champ uploadDate manquant ». Aucun fichier vidéo, visuel ou contenu commercial n'est modifié. Le déploiement de `gogostudio.app` reprend les pages du dépôt source `Stopododo-Website`.

## Publication du site unifié

Le dépôt `GoGoStudio-Website` construit et publie le domaine `gogostudio.app` en récupérant les branches `main` de chacun des trois dépôts `*-Website`. Un déploiement GitHub Pages du dépôt d'une application ne suffit donc **pas** à mettre à jour son sous-dossier sur `gogostudio.app`.

Après une modification de `Zapiki-Website`, `Stopododo-Website` ou `ClikoSpido-Website`, relancer le workflow **« Publier GoGoStudio et les trois sites »** dans ce dépôt (onglet Actions > Run workflow), ou déclencher une publication via un nouveau commit sur `main`. Une publication planifiée est également configurée chaque matin à 05 h 17 UTC.

## Présentation des APK sur l’accueil ZAPIKI

La page d’accueil ZAPIKI présente désormais le téléchargement sans Play Store dans une section autonome, conçue sur le modèle visuel « Un seul lecteur. Vos propres sources. ». La présentation mentionne les variantes Universal, ARM 32 bits et ARM 64 bits et renvoie à `/zapiki/download/`. La section est traduite en dix langues. Le texte auparavant ajouté sous les boutons principaux a été retiré.

## Affichage mobile du téléchargement APK ZAPIKI

Le bloc d'illustration de fichiers APK est masqué sur téléphone et tablette compacte (largeur CSS jusqu'à 800 px). Le titre, l'explication, les pastilles de compatibilité et le bouton de téléchargement restent visibles et espacés. Les dix pages linguistiques utilisent une URL CSS versionnée afin d'éviter les anciennes feuilles de style en cache. Le déploiement du domaine central recopie la branche principale de `Zapiki-Website`.

## Mise à jour ZAPIKI du 12 novembre 2026

Le téléchargement public ZAPIKI a été mis à jour de **1.0.0.0** vers **1.0.0.1** dans `kama54/Zapiki-Website` (branche `main`). La release officielle `kama54/Zapiki-Downloads/releases/tag/v1.0.0.1` contient les trois APK Release signés (Universal, ARM32 et ARM64). Ce commit de synchronisation déclenche l'assemblage et le déploiement du domaine principal `gogostudio.app`, qui recopie la version actuelle des sites applicatifs.

## Mise à jour des conditions d'utilisation — 15 novembre 2026

Les pages `/zapiki/conditions.html`, `/clikospido/conditions.html` et `/stopododo/conditions.html` sont reprises des dépôts applicatifs et ont été actualisées avec l'identité de l'éditeur (BAEK CORNU Yeon Ju / GogoStudio.app), ses coordonnées professionnelles et les modalités Free/Premium propres à chaque application. Les dix déclinaisons linguistiques des conditions de Stopododo et celles de ClikoSpido ont aussi été harmonisées. Ce commit relance la synchronisation et la publication des pages sur le domaine principal.

## Assistance Google Play — conditions d'utilisation (15 novembre 2026)

Les trois applications disposent désormais dans leurs conditions d'utilisation de liens directs vers l'aide Google Play pour les remboursements, et, pour ZAPIKI et ClikoSpido, la gestion des abonnements. Les pages expliquent que l'assistance Google Play n'est pas un médiateur de la consommation et rappellent l'adresse de contact de GogoStudio.app. Les dix versions linguistiques des conditions de Stopododo et de ClikoSpido ont été complétées. Ce commit relance la publication du site unifié.

## Synchronisation SEO ClikoSpido — 19 novembre 2026

Synchronisation du site unifié pour publier les balises SEO et les titres visibles mis à jour dans `kama54/ClikoSpido-Website` : intitulé `ClikoSpido Launcher` dans le H1 et le titre HTML, ainsi que liens de navigation consolidés vers `/clikospido/`. Les URLs canoniques, le sitemap et les pages légales restent inchangés.

## Synchronisation des nouveaux tarifs ClikoSpido — 20 novembre 2026

Publication du site unifié après la modification de `ClikoSpido-Website` : prix Premium **en France** de **2,99 €/mois** (abonnement) ou **29,99 € à vie** (achat unique). Les pages françaises, coréennes, les autres langues et les conditions d'utilisation proviennent du dépôt source mis à jour. Le prix effectivement appliqué hors de France est celui indiqué par Google Play avant achat. Cette modification sur `main` relance l'assemblage et la publication GitHub Pages de `gogostudio.app`.

## Centre d’aide ClikoSpido multilingue — 21 novembre 2026

Synchronisation des cinq guides officiels et de la FAQ de 24 questions dans les dix langues du site (FR, EN, ES, IT, DE, NL, PT, AR, JA, KO). Les 50 pages possèdent leurs propres URL canoniques et liens hreflang réciproques. La recherche est localisée et la version arabe est adaptée au sens de lecture RTL. Source : ClikoSpido-Website, commit c370a0e8833c792f0e10f7dd5011ab604153e983. Publication sur https://gogostudio.app/clikospido/ ; pages légales inchangées.

## Affiche ClikoSpido A4 à télécharger — 22 novembre 2026

Le dépôt source ClikoSpido-Website publie désormais la section française « Faites découvrir ClikoSpido autour de vous » sur /clikospido/ et /clikospido/fr/index.html. Le PDF original (A4, une page, 897 634 octets) se trouve sous /clikospido/assets/downloads/ClikoSpido_A4_pret_a_imprimer.pdf et l'aperçu WebP optimisé est placé au même emplacement. Les neuf autres accueils linguistiques et les pages légales ne sont pas modifiés. Cette publication resynchronise les trois sites et déploie le domaine principal. Source : commit 63f08e6666a9210903ced140cb0ca18e1cb95da4.

## Publication publique ZAPIKI sur Google Play — 23 novembre 2026

ZAPIKI est désormais disponible en production sur Google Play (`com.zapiki.tv`). Les onze accueils du site ZAPIKI annoncent la disponibilité immédiate, remplacent les appels à l'action de lancement par des liens directs Google Play, et indiquent `https://schema.org/InStock` dans leurs données structurées. La page `/zapiki/download/` privilégie le Play Store tout en conservant les trois APK officiels pour les appareils compatibles sans Play Store. Les textes commerciaux et légaux traduits ont été corrigés.

L'accueil central présente maintenant un lien de téléchargement Google Play pour chacune des trois applications publiées : Stopododo, ClikoSpido Launcher et ZAPIKI. Ce commit sur `main` déclenche la publication du domaine unifié et la récupération de la dernière branche `main` de chaque dépôt `*-Website`.

## Synchronisation des APK ZAPIKI — 1er décembre 2026

La page `/zapiki/download/` du dépôt `Zapiki-Website` (commit `97a97b025bf19b0f47cbf64eec4dd4df838a60da`) référence désormais les trois APK officiels de la release `v1.0.0.2` dans `kama54/Zapiki-Downloads`, avec les tailles et empreintes SHA-256 actualisées et les libellés de version dans les dix langues. Ce commit déclenche le redéploiement du domaine unifié afin de remplacer les liens 1.0.0.1 encore servis par le site central.
