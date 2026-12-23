# Site de Valentin Castelli : consignes pour Claude

Lis ce fichier avant toute modification du site.

## Qui, pour qui

Valentin Castelli, consultant en innovation et en stratégie chez Baker Tilly France à Nantes, chargé de mission IA du groupe.
Le site est un site d'expert personnel. Il sert à rendre Valentin crédible auprès des dirigeants de PME et d'ETI de Nantes et des Pays de la Loire, qui le cherchent après une conférence, un jury ou une recommandation. Il ne sert pas à vendre.

Positionnement : conseiller de dirigeants sur la stratégie, le financement de l'innovation (CIR, CII, JEI, Bpifrance, aides régionales) et l'IA dans l'entreprise, y compris son volet humain (organisation du travail, consultation du CSE, gouvernance, AI Act). Startups et création d'entreprise : portes d'entrée, pas cœur de métier.

## Contraintes liées à l'employeur

Valentin est salarié de Baker Tilly. Donc :
- aucune page de services, aucun tarif, aucune offre commerciale ;
- aucun nom de client sans accord écrit ;
- la mention de son poste chez Baker Tilly reste visible ;
- le pied de page garde la phrase « Site personnel. Les opinions exprimées ici n'engagent que moi et pas mon employeur. »

## Fichiers

Site en HTML pur, plusieurs pages qui partagent le même en-tête et le même pied de page (à recopier à l'identique sur chaque page en cas de changement du menu).

- `index.html` : accueil (accroche, questions de dirigeants, bloc « Le cap », vitrine des dernières nouveautés, contact)
- `articles.html` : liste des articles, le plus récent en premier. Articles repris de LinkedIn (les articles, pas les posts), une page par article dans `articles/`, avec date et lien vers l'original.
- `cours.html` : fiches de management de l'innovation, rangées en séries. 28 fiches en six séries (Comprendre, Regarder les autres, Trouver des idées, Étudier un marché, Décider et conduire, S'outiller), une page par fiche dans `cours/`, avec leur propre feuille `cours/cours.css` (tableaux, schémas, encadrés). La fiche Decathlon repose sur des sources publiques (reportage Capital, presse), accord de Valentin le 22 décembre 2026 : ne jamais y évoquer une mission. Huit fiches viennent des webinaires et formations Baker Tilly de Valentin (accord de Baker Tilly et de Solenne Noël confirmé par Valentin le 23 décembre 2026) : aucun nom de client, aucune image de livre, les dix cas de « Dix erreurs repérées avant d'investir » restent anonymes.
- `ressources.html` : artefacts, skills, gabarits créés à titre personnel. Rien qui ait été fait pour Baker Tilly sans accord.
- `outils/` : six outils musique personnels programmés avec l'IA, une page par outil, présentés dans la section `#artefacts` de `ressources.html`. Chaque outil garde son style propre ; `outils.css` porte le bandeau et le pied communs (classes `vc-`), `polices.css` et `polices/` les polices hébergées sur le site. Vignettes dans `images/outils/`.
- `outils/autodiagnostic.html` : autodiagnostic d'entreprise, 31 questions sur sept thèmes, dont trois questions sur l'IA, adapté du questionnaire de Valentin. Tout se passe dans la page : ne jamais y ajouter d'envoi, de nom ni d'adresse. Lié depuis `cours.html` et `ressources.html#autodiagnostic`.
- `parcours.html` : frise, situation actuelle, enseignement, interventions.
- `_modeles/article.html` : gabarit d'article à copier dans `articles/`. Le dossier commence par `_`, Jekyll ne le publie pas.
- `style.css` : palette Automne (Color Me Beautiful) : chocolat, ivoire, sarcelle, moutarde, rouille, olive, camel. Titres en Oswald, texte en Georgia. Pas de charte Baker Tilly.
- `fonts/oswald-latin.woff2` : police hébergée sur le site, pas chez Google (pas de transfert d'IP vers Google).
- `CNAME` : contient `valentincastelli.fr`. Ne pas supprimer, sinon le domaine se détache.
- `README.md`, `.gitignore`, `CLAUDE.md`
- Les textes provisoires ont la classe CSS `provisoire` (rouille, italique). Les retirer quand le vrai texte arrive.

Passage éventuel à Jekyll et Markdown plus tard : décision de Valentin, reportée (21 décembre 2026).

## Façon de travailler

1. Valentin décrit le changement en langage courant.
2. Claude modifie les fichiers dans ce dossier, puis montre une capture de la page rendue avant publication.
3. Valentin publie lui-même avec GitHub Desktop : Commit to main, puis Push origin.

Claude ne lance aucune commande git dans ce dossier (fichiers de verrou bloqués côté bridge) et ne manipule jamais les identifiants GitHub.

## Hébergement

- Hébergé par GitHub Pages, branche `main`, dossier racine.
- Domaine `valentincastelli.fr` acheté chez OVH (décembre 2026, 3 ans). Zone DNS : quatre enregistrements A vers 185.199.108.153 à 185.199.111.153, `www` en CNAME vers `valentincastellik.github.io.` (nom d'utilisateur GitHub à confirmer), MX OVH conservés pour la messagerie.

## Style rédactionnel (règles strictes de Valentin)

- Ton direct, phrases de longueurs variées, voix active, faits concrets et vérifiables.
- Pas de tirets cadratins. Pas de listes de trois éléments. Pas de puces « terme en gras : explication ». Pas d'emojis.
- Pas de langage promotionnel ni de formules creuses (« Dans un monde où… », « En conclusion… », « Il est important de noter… »).
- Mots bannis, entre autres : permettre, souligner, favoriser, renforcer, offrir, garantir, optimiser, transformer, crucial, essentiel, majeur, stratégique, innovant, notamment, également, clairement, levier, enjeu, écosystème, dynamique, paradigme, synergie, et les participes présents en fin de phrase (permettant, renforçant…).
- Pas de titres qui commencent par « Ce qui », « Ce que », « Ce dont ».

## Reste à faire (au 19 décembre 2026)

- Remplacer les textes provisoires : parcours (formation, années d'expérience, chiffres clés, certifications), interventions, premier article.
- Ajouter le lien LinkedIn.
- Créer l'adresse contact@valentincastelli.fr dans l'espace client OVH.
- Cocher Enforce HTTPS dans Settings > Pages une fois le contrôle DNS validé.
- Prévenir le responsable de Valentin chez Baker Tilly avant de diffuser le site.
