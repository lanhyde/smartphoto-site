---
layout: default
title: Politique de confidentialité de SmartPhoto
lang: fr
---

{% include langs.html kind="privacy" %}

# Politique de confidentialité de SmartPhoto

Date d’entrée en vigueur : 13 décembre 2026

SmartPhoto est une application permettant d’organiser, d’afficher et de modifier des photos sous Windows. La présente politique explique comment SmartPhoto traite vos données. En cas de divergence entre les versions linguistiques, la version en chinois simplifié fait foi.

## Résumé

- Les photos, les visages, les lieux et les résultats de reconnaissance sont stockés uniquement sur votre PC et ne sont jamais téléversés.
- Il n’y a pas de compte, aucune statistique d’utilisation n’est collectée et il n’y a pas de publicité.
- SmartPhoto ne se connecte à Internet que dans les cas énumérés ci-dessous à la section « Fonctionnalités utilisant Internet », et aucun d’eux n’envoie vos photos.

## Données stockées sur votre PC

SmartPhoto stocke les données suivantes sur votre PC afin d’organiser et de rechercher vos photos :

- L’index des photos : emplacement des fichiers, date de prise de vue, lieu, dimensions, etc., ainsi que les miniatures.
- Les résultats de reconnaissance : le texte figurant dans les photos, les résultats de l’analyse du contenu, les regroupements de visages et d’animaux, ainsi que les noms que vous avez attribués.
- Vos actions : favoris, albums, historique des modifications, paramètres, etc.

Ces données sont stockées dans le dossier de données de SmartPhoto (que vous pouvez ouvrir depuis « Paramètres › Diagnostics »). Elles ne sont pas écrites dans les fichiers photo et ne sont pas incluses lorsque vous exportez ou partagez des photos. Pour la version installée depuis le Microsoft Store, Windows supprime ce dossier lors de la désinstallation.

Les fichiers photo eux-mêmes restent dans les dossiers que vous avez choisis. SmartPhoto ne modifie les fichiers photo que lorsque vous effectuez une opération telle qu’une modification, une suppression ou un déplacement ; les photos supprimées sont d’abord déplacées dans « Supprimés récemment ».

**Reconnaissance faciale** : effectuée sur votre PC, elle peut être désactivée dans « Paramètres › Personnes et animaux ». Sa désactivation supprime toutes les données relatives aux visages et aux animaux ainsi que les noms que vous avez attribués. Les photos de l’album privé ne font l’objet d’aucune reconnaissance.

**Album privé** : les photos sont chiffrées puis stockées dans le dossier de votre choix (par défaut « Documents\SmartPhoto Private »). SmartPhoto ne conserve pas votre mot de passe ; si vous oubliez le mot de passe et ne disposez pas de la clé de récupération, personne ne peut ouvrir les photos.

**Sauvegarde** : elle est écrite uniquement dans un dossier que vous avez vous-même choisi.

## Fonctionnalités utilisant Internet

SmartPhoto se connecte à Internet dans les cas suivants. En dehors de ceux-ci, l’organisation, la reconnaissance et la modification sont entièrement effectuées sur votre PC et ne nécessitent pas de connexion réseau.

| Fonctionnalité | Service contacté | Contenu envoyé |
| --- | --- | --- |
| Téléchargement des modèles d’IA (Recherche par contenu, Recherche visuelle, Retouche, Détourer le sujet, Colorisation automatique ; lorsque vous activez la fonctionnalité ou l’utilisez pour la première fois) | Hugging Face (huggingface.co) | Une requête ordinaire de téléchargement de fichier. Aucune photo n’est envoyée. |
| Carte en ligne (proposée lors de la première ouverture de la carte ; peut être désactivée dans les paramètres) | OpenFreeMap (tiles.openfreemap.org) | La zone de la carte que vous consultez. Ni les photos ni leur emplacement ne sont envoyés. |
| Recevoir via LocalSend (désactivé par défaut) | Appareils du même réseau local | Les fichiers envoyés par d’autres appareils sont reçus uniquement au sein du réseau local, sans passer par Internet. |
| Musique Spotify (uniquement si vous saisissez votre propre Client ID et vous connectez) | Spotify (accounts.spotify.com, api.spotify.com) | Les informations de connexion sont traitées par la page web de Spotify ; SmartPhoto lit les titres des playlists que vous indiquez. Les identifiants de connexion sont stockés dans le Gestionnaire d’identification de Windows. |
| Ouverture de pages web (par exemple « Voir sur Wikipédia » dans la Recherche visuelle, ou les pages d’extensions du Microsoft Store) | Le site web ouvert par votre navigateur | Les pages sont ouvertes par votre navigateur ; la politique de confidentialité propre à ce site s’applique. |

Lors de la connexion aux services ci-dessus, ceux-ci voient votre adresse IP et d’autres informations, comme pour toute requête réseau ordinaire ; la politique de confidentialité propre à chaque service s’applique.

## Ce que nous ne faisons pas

- Nous ne téléversons ni photos, ni données faciales, ni informations de localisation.
- Nous ne collectons ni statistiques d’utilisation ni rapports de plantage. Le fichier crash.log généré en cas d’erreur est stocké uniquement sur votre PC ; nous ne le voyons que si vous nous l’envoyez vous-même.
- Nous n’affichons pas de publicité et nous ne partageons ni ne vendons de données à des tiers.

## Microsoft Store

Lors de l’installation et de la mise à jour via le Microsoft Store, Microsoft traite les données associées (par exemple l’historique des téléchargements et des achats) conformément à sa propre déclaration de confidentialité. SmartPhoto ne peut pas accéder à ces données.

## Enfants

SmartPhoto ne collecte aucune information personnelle de qui que ce soit, y compris des enfants.

## Modifications de la présente politique

En cas de modification de la présente politique, nous mettrons à jour cette page et modifierons la date d’entrée en vigueur.

## Nous contacter

Pour toute question, veuillez envoyer un e-mail à {{ site.support_email }}.
