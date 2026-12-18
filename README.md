# boosterstop.com — structure du site

Site statique hébergé sur GitHub Pages, assemblé par **Jekyll** (intégré à GitHub Pages, rien à installer).
Le header, le footer, la nav mobile et la bannière cookies sont écrits **une seule fois** dans `_includes/` et injectés dans les 12 pages au moment du déploiement.

```
_config.yml              configuration Jekyll (ne pas supprimer)
_includes/
  head.html              <head> commun : GA4 + consentement, viewport, favicon, polices, site.css
  nav.html               header (menu + switch EN/FR)
  footer.html            footer + nav mobile + bannière cookies + site.js
assets/
  site.css               CSS de l'habillage commun
  site.js                JS commun (bannière cookies, consentement GA4)
index.html, stock.html, licences-geneve.html, expansion.html, newsletter.html, privacy.html   → versions EN
fr/…                     mêmes pages en FR
```

## Modifier le menu, le footer, la bannière cookies

Éditer **uniquement** le fichier concerné dans `_includes/`, commit, et les 12 pages sont à jour après le déploiement (1 à 2 min, onglet Actions du dépôt).

- Ajouter un lien dans le menu → `_includes/nav.html` (une ligne `<li>` ; les textes EN/FR sont côte à côte avec `{% if fr %}…{% else %}…{% endif %}`)
- Couleurs, tailles, espacement du header/footer → `assets/site.css`
- Texte de la bannière cookies → `_includes/footer.html`

## Anatomie d'une page

```html
---
lang: en          ← en ou fr
page: stock       ← index | stock | licences-geneve | expansion | newsletter | privacy
---
<!DOCTYPE html>
<html lang="en">
<head>
{% include head.html %}
<title>…</title>            ← SEO propre à la page : title, description, canonical, hreflang, OG, JSON-LD
<link rel="stylesheet" href="/assets/xxx.css?v=…">   ← CSS propre à la famille de pages (voir « Feuilles de style »)
</head>
<body>
{% include nav.html %}
… contenu de la page …
{% include footer.html %}
… scripts propres à la page …
</body>
</html>
```

Les 4 premières lignes (`---` … `---`) sont **obligatoires** et doivent rester tout en haut du fichier : c'est ce qui dit à Jekyll de traiter la page. `lang` et `page` pilotent les liens du menu (racine ou `/fr/`), l'entrée active et le switch EN/FR.

## Créer une nouvelle page

1. Copier `privacy.html` (la plus simple), changer `page:` dans le front matter, le `<title>`, les metas, le contenu.
2. Copier dans `fr/` avec `lang: fr`.
3. Ajouter le lien dans `_includes/nav.html` si elle doit apparaître au menu, et l'URL dans `sitemap.xml`.

## Ajouter / connecter une machine

Depuis décembre 2026, tout part de `_data/machines.yml`. Une machine suisse = **une entrée dans ce fichier + deux petites pages** (EN et FR). Tout le reste se met à jour tout seul : accueil (carte, liste, compteurs), Stock Live (onglets, cantons), page Distributeurs, pages licences, page presse, Expansion, pied de page, encart du blog, `llms.txt`, textes « sept machines… ».

1. **Ajouter l'entrée** dans `_data/machines.yml` (copier une entrée King Jouet récente) : `id`, `pays`, `canton`, `hote` (`la-poste`, `king-jouet`, `carrefour`), `nom`, `court`, `lieu`, `adresse`, `rue`, `cp`, `ville`, `lat`, `lng`, `ouverture` (un horaire par jour, jour absent = fermé), `fichier`, `worker`, `live`, et les textes propres au lieu : `titre`, `h1`, `intro`, `pres`, `faq_ou` (en `fr` et `en`). Facultatifs : `lieu_long` (nom long du fil d'Ariane), `atout` (la phrase qui distingue le lieu), `faq_ou_a` (réponse sur mesure à « où est la machine »), `enseigne` (nom du magasin s'il diffère), `zones` (villes desservies, pour les données structurées).
2. **Créer les deux pages** `distributeur-xxx.html` et `fr/distributeur-xxx.html`. Elles tiennent en six lignes, le gabarit `_layouts/machine-ch.html` écrit la page :

   ```
   ---
   layout: machine-ch
   lang: fr
   page: distributeur-lausanne
   machine: king-jouet-lausanne
   ---
   ```
3. **Ajouter les deux URL** dans `sitemap.xml`.

**Annoncer une machine avant son installation** : `mise_en_service: 2027-01-01`. Avant cette date, la machine est annoncée partout (« Mise en service le 1er janvier 2027 », « dès le 1er janvier ») mais elle n'est pas comptée dans les chiffres. Le jour venu, tout bascule sans intervention : le site est republié chaque matin par le relevé du stock, et le JavaScript de l'accueil et de Stock Live bascule à minuit, heure de Zurich.

**Stock live** : `worker:` vide = « Stock live bientôt ». Pour brancher une machine : ajouter son id zhongdacloud à la fin de `MACHINE_IDS` dans le Worker, puis écrire l'index obtenu dans `worker:` et passer `live: true`. Depuis décembre 2026, les sept anciennes pages machines (Rive, Charmilles, Petit-Lancy, Plainpalais, Thônex, Carouge, Ecublens) et la page King Jouet Carouge passent par le même gabarit : plus aucun `WORKER_INDEX` à tenir dans les pages, tout est lu dans `machines.yml`.

**Selon l'hôte.** Le gabarit adapte ses phrases à `hote` (`la-poste` ou `king-jouet`) : les variantes sont dans `_data/suisse.yml`, bloc `hotes`. Pour un nouvel hôte, y ajouter un bloc ; sans bloc, les phrases King Jouet servent par défaut.

**Jours fériés.** Aucune machine n'est affichée « ouverte » un jour férié de son canton. Une filiale La Poste, ou une machine marquée `ferie: ferme` dans `machines.yml` (King Jouet Le Croset à Ecublens), est annoncée « Fermé (jour férié) », avec la phrase du canton sous ses horaires ; les autres affichent « Jour férié : horaires à vérifier ». `_data/cantons.yml` porte pour Genève et Vaud cette phrase (`feries_txt`) et les dates des jours fériés à venir (`fermetures`, 2026 à 2028), déclarées à Google dans les données structurées. À prolonger d'une année chaque hiver.

Index actuels du Worker : `0` Rive (4017), `1` Charmilles (3996), `2` Petit-Lancy (3995), `3` King Jouet Carouge (4260), `4` La Poste de Carouge (4259), `5` Plainpalais (4261), `6` King Jouet Ecublens (4262, l'ancienne machine de Meyrin), `7` Thônex (4258) — ordre de `MACHINE_IDS` dans le Worker : toujours ajouter à la fin, ne jamais réordonner.

Les huit machines suisses installées avant 2027 sont branchées. Les cinq King Jouet du 1er janvier 2027 (Vernier, Lausanne, Etoy, Fribourg, Marin) n'ont pas encore d'index : leur `worker:` est vide.

**Où sont les réglages**

| Fichier | Rôle |
|---|---|
| `_data/machines.yml` | les machines : adresses, horaires, dates, textes propres au lieu |
| `_data/cantons.yml` | jours fériés par canton (Genève, Vaud, Fribourg, Neuchâtel) |
| `_data/suisse.yml` | textes partagés des machines suisses, par langue |
| `_data/jours.yml`, `_data/nombres.yml` | noms des jours, nombres en toutes lettres, mois |
| `_includes/reseau.html` | calcule les chiffres du réseau (`rs_ge`, `rs_ch`, `rs_m_ge`…), appelé par `head.html` donc disponible partout |
| `_includes/reseau-phrase.html` | les phrases « Sept machines dans le canton de Genève… », « Cinq nouvelles machines entrent en service… » |
| `_includes/horaires.html`, `date.html`, `nb.html`, `liste.html` | mise en forme des horaires, dates, nombres, énumérations |
| `_includes/ch-ouverture.html` | ouvert / fermé / férié / à venir, en direct, heure de Zurich |
| `_includes/accueil-ch-*.html`, `stock-ch-*.html`, `ch-villes.html` | accueil et Stock Live |
| `_includes/hub-cartes.html`, `licence-machines.html`, `presse-machines.html`, `ld-machines-ch.html` | page Distributeurs, pages licences, presse, données structurées |
| `_layouts/machine-ch.html`, `assets/machine.css` | la page d'une machine suisse et son habillage |
| `_includes/titre.html` | règle des titres : « \| BoosterStop » seulement si le titre tient en 65 caractères |

Dans un texte, écrire `{{ rs_m_ge }}` plutôt que « sept » : le nombre suit les machines en service.

## Déplacement temporaire d'une machine (travaux, fermeture)

Exemple en cours : en novembre 2026, la machine de La Poste de Thônex est installée à La Poste des Eaux-Vives pendant les travaux de Thônex.

- Tout se règle dans `_data/machines.yml`, bloc `temporaire` de la machine : `actif: true`, puis le nom, l'adresse, les coordonnées et les horaires de l'emplacement provisoire, et `retour` (le texte affiché après « Retour à Thônex prévu »).
- **Retour à la normale : une date `retour_le: 2026-12-18`** dans le bloc. Jusqu'à la veille, le site annonce « Retour à Thônex prévu vendredi 18 décembre » ; à partir de ce jour, toutes les pages reprennent l'adresse habituelle sans intervention (le site est republié chaque matin par le relevé du stock). Sans date connue : `actif: false` le jour du retour, ou supprimer le bloc.
- `_includes/machine.html` lit ce bloc et fournit les variables `mx_…` (nom, adresse, horaires, phrase d'information). Il est appelé avec `id="thonex"` par Stock Live, la carte de l'accueil, la page de la machine, la page Distributeurs, les listes des pages licences, la presse, le pied de page, l'encart du blog et `llms.txt`.
- L'adresse de la page ne change pas (`distributeur-thonex.html`), ni son titre : seul un bandeau jaune « Emplacement provisoire » s'ajoute. Le Worker non plus : c'est la même machine (index 7).
- Les distances par quartier (Chêne-Bourg, Chêne-Bougeries, Les Eaux-Vives, Champel) de `cartes-pokemon-geneve.html` et `distributeurs-geneve.html` sont écrites en dur pour l'emplacement « Eaux-Vives » : pour un autre emplacement provisoire, elles gardent les valeurs de Thônex et sont à recalculer.
- Les phrases générales qui citent les six filiales La Poste (accueil, expansion, FAQ des pages licences) et la liste de la newsletter ne changent pas.

## Calendrier des sorties

- Toutes les sorties sont dans `_data/sorties.yml` : `date`, `licence`, `titre` et `note` en `fr` et `en`. Facultatifs : `precision` (`mois`, `trimestre`, `annee` quand le jour n'est pas connu), `confirme: false` (date non officielle), `type: produit` (coffret ou produit dérivé, pas une extension).
- **Une sortie change de rubrique toute seule** : le lendemain de sa date, elle passe de « À venir » à « Sorties récentes » sur `sorties-tcg-geneve.html` (EN et FR) et sur la page de sa licence. Les sorties passées restent affichées douze mois. Une date non confirmée n'est jamais présentée comme sortie : une fois sa période passée, l'entrée disparaît du calendrier. Il faut donc la confirmer (retirer `confirme: false` et mettre la vraie date) ou la repousser.
- Ajouter une sortie = une entrée dans `liste`. Après une vérification des dates, mettre à jour `verifie` en haut du fichier : c'est la date affichée sous « Dates vérifiées le ».
- `_includes/sorties.html` (les deux listes du calendrier), `licence-sorties.html` (le bloc « Sorties récentes et à venir » d'une page licence, appelé avec `lic="pokemon"`), `prochaine-sortie.html` (la réponse « quand sort le prochain set »), `ld-sorties.html` (données structurées).

## Ouvertures annoncées (Belgique, Lille, Émirats)

- Le mois des trois annonces est dans `_data/ouvertures.yml` : `be` (5 nouvelles machines Carrefour en Belgique), `fr` (3 machines à Lille), `ae` (25 machines entre Dubaï et Abu Dhabi), au format `"AAAA-MM"`. **Une ouverture qui glisse = une ligne à changer** : l'accueil, la page Expansion, la page Belgique et `llms.txt` suivent dans les quatre langues.
- `_includes/ouvertures.html`, appelé par `reseau.html`, fournit à toutes les pages `ouv_be` et `ouv_fr` (« en février 2027 »), `ouv_ae` (« dès février 2027 ») et `ouv_debut` (le premier de ces mois encore à venir, pour une phrase qui cite les trois pays). Dans un texte de `_data/belgique.yml`, l'emplacement s'écrit `%quand%`.
- **Un mois passé n'est plus affiché** : le 1er du mois suivant, le site écrit « prochainement » (« soon », « binnenkort », « قريباً ») à la place, tout seul. Il reste alors à mettre le nouveau mois, ou à ajouter les machines ouvertes dans `_data/machines.yml` et à retirer l'annonce. Écrire toute nouvelle phrase pour qu'elle reste correcte dans les deux cas (« arrivent en février 2027 » / « arrivent prochainement »).
- Les libellés « Bientôt » des onglets et des bandeaux ne portent pas de date : ils ne changent pas.

## Feuilles de style

- Le CSS de chaque famille de pages est dans `assets/` et non plus recopié dans les pages : `accueil.css`, `stock.css`, `licence.css` (les pages `cartes-…`), `machine.css` (pages machines suisses et belges, page Distributeurs), `catalogue.css` (`licences-geneve`), `expansion.css`, `installer.css`, `rachat.css`, `presse.css`, `privacy.css`, `sorties.css`, `lieu.css`, `partenaire.css`, `newsletter.css`, `landing.css` (landing Suisse). Le navigateur les garde en cache d'une page à l'autre.
- Le lien porte `?v={{ site.time | date: '%s' }}` : chaque publication renouvelle le cache, rien à faire à la main.
- Modifier l'apparence d'une famille = éditer son fichier. Un style propre à une seule page peut rester dans un `<style>` de cette page, après le lien.
- Jamais de `<style>` dans le corps d'une page ou d'un include : le navigateur le lit après avoir affiché le haut de la page, et la mise en page saute (c'était le cas de Stock Live sur téléphone). Tout va dans le fichier de `assets/`.

## Polices

- Les polices sont servies par le site, sans appel à Google Fonts : fichiers dans `assets/fonts/`, règles `@font-face` en tête de `assets/site.css` (Bebas Neue, DM Sans) et dans `assets/fonts-ar.css` (Cairo, pages en arabe). `_includes/head.html` précharge les deux fichiers utiles dès l'affichage.
- Mêmes graisses qu'avant : DM Sans 300, 400, 500, 700 ; Cairo 400, 600, 700, 800. Licence des polices : `assets/fonts/OFL.txt`.

## Images et carte

- Image principale de l'accueil : `assets/hero-machine.avif` (73 kB, 605 × 900) et sa version téléphone `hero-machine-400.avif` (37 kB, 400 × 595), choisies par le navigateur (`srcset`), `hero-machine.webp` et `hero-machine-400.webp` en repli, puis le PNG d'origine `front transparent.png`. Pour la remplacer, regénérer les cinq à partir du même fichier.
- Carte de partage (aperçu du lien sur WhatsApp, iMessage, Discord, LinkedIn, X…) : `assets/og/boosterstop-en.jpg`, `-fr`, `-nl`, `-ar`, en 1200 × 630, déclarée une fois pour toutes les pages dans `_includes/head.html`. Les articles du blog gardent leur image.
- Logo du menu et du pied de page : `assets/logo.webp`, avec `logo.png` en repli (et pour les partages).
- Google Maps ne se charge plus à l'ouverture de l'accueil : le script arrive quand la carte approche de l'écran (`window.bsChargerCarte` dans les pages d'accueil). Sur Stock Live, la carte est en haut de page et se charge d'office.
- Carte suisse (accueil et Stock Live) : elle s'ouvre sur une vue d'ensemble de toutes les machines, comme la carte belge. Le bouton « Toutes » et les boutons de canton viennent de `_includes/ch-villes.html` ; le cadrage et le regroupement des points trop proches en un point numéroté sont dans `_includes/ch-carte.html`. Rien à régler quand une machine ouvre : la carte s'adapte aux coordonnées de `_data/machines.yml`. Si le réseau s'étend beaucoup vers le nord ou le sud, la vue d'ensemble dézoome d'un cran et regroupe davantage.
- Sur l'accueil, les cartes des autres pays (Belgique, France, Émirats, Portugal) ne sont créées qu'à l'ouverture de leur onglet : une seule carte Google chargée pour la plupart des visiteurs.
- Ajouter un pays « bientôt » : un `<li>` dans le bandeau de l'accueil, un onglet et un panneau de carte (`switchTab`, `cartes.<pays>` dans `initMap`), un onglet et un panneau « Prévenez-moi » sur Stock Live (`NOTIFY`), une section sur la page expansion, une ligne dans `llms.txt`, une entrée dans `_data/pays.yml` (encart « Nos distributeurs » du blog). Le Portugal a été ajouté ainsi, dans les quatre langues. Dans cet encart, le lien « Être prévenu de l'ouverture » mène à la newsletter du pays ; si le pays n'a pas de newsletter dans `_data/newsletter.yml`, mettre `alerte: stock` dans `pays.yml` pour l'envoyer vers le formulaire « Prévenez-moi » de Stock Live (France, Portugal).

## Titres et descriptions

- Longueurs visées : 65 caractères pour un titre, 160 pour une description. Au-delà, Google coupe.
- Les titres écrits dans les données (`machines.yml`, `belgique.yml`, `lieux.yml`, `partenaire.yml`, `newsletter.yml`) et ceux du blog gardent « | BoosterStop » ; `_includes/titre.html` le retire de lui-même quand le titre complet dépasse 65 caractères. Dans une page écrite à la main, faire de même : pas de suffixe si le titre est long.
- Pas de tiret long dans les titres, les descriptions et les textes.

## Données structurées et assistants IA

- `_includes/ld-org.html` : la marque (Organization, WebSite), commune aux quatre pages d'accueil. Les deux sociétés (Suisse, Belgique) y sont déclarées séparément.
- `_includes/ld-page.html` : WebPage et fil d'Ariane pour une page sans données propres (Stock Live, confidentialité, newsletter, partenaire local, versions NL et AR). La page capture son titre et sa description une fois (`pg_titre`, `pg_desc`) et les passe à l'include.
- Les données structurées d'une page décrivent cette page, dans sa langue et à son adresse : pas d'adresse anglaise ni de texte anglais dans une page française. Une FAQ déclarée doit reprendre mot pour mot la FAQ visible.
- `llms.txt` : fiche du site pour les assistants IA, en anglais, générée depuis les données (machines, horaires, sorties à venir). `robots.txt` autorise nommément les robots des assistants ; la liste est à revoir de temps en temps, les noms changent.

## Pièges à connaître

- Jekyll interprète `{{ … }}` et `{% … %}` dans les pages. Si un jour du JavaScript en contient, entourer le `<script>` de `{% raw %}` … `{% endraw %}`.
- Les dossiers et fichiers commençant par `_` ne sont pas publiés (c'est voulu pour `_includes`).
- Un bloc qui ne contient qu'une espace, comme `{% if x %} {% endif %}`, n'écrit rien : Liquid ignore les blocs vides. Pour écrire une espace sous condition, utiliser `{{ " " }}`.
- Les scripts Python (`*.py`) et ce README sont exclus de la publication via `_config.yml`.

## Migration (à faire une seule fois dans le dépôt GitHub)

1. **Supprimer le fichier `.nojekyll`** à la racine du dépôt (il désactive Jekyll).
2. Uploader le contenu de cette archive : les 6 pages racine, le dossier `fr/`, les dossiers `_includes/` et `assets/`, et `_config.yml`. Les fichiers du même nom remplacent les anciens.
3. Vérifier dans Settings → Pages que la source est **« Deploy from a branch »** (c'est ce mode qui lance Jekyll).
4. Attendre la fin du déploiement (onglet Actions, 1 à 2 min), puis contrôler : menu, switch EN/FR, bannière cookies, nav mobile sur une page EN et une page FR.
5. Ne pas toucher à `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt`, `404.html`, images : ils sont copiés tels quels.

## Langues

- `_data/langues.yml` : les langues du site. `complet: true` = EN, FR, NL (menu et pied de page traduits). AR (arabe, de droite à gauche) a les pages principales, générées depuis l'anglais par /i18n/make_ar.py ; DE, ES, IT, PT, SV, NO, DA, FI n'ont que la page Partenaire local ; sur les autres pages, le menu de langue les propose dans un groupe « Page partenaire local ».
- `_data/i18n.yml` : tous les textes du menu, du pied de page, de la barre mobile et de la bannière cookies, par langue.
- Menu de langue (`_includes/nav.html`) : pour chaque langue, il cherche la même page dans le dossier de la langue (`/nl/stock.html`…). Si elle n'existe pas, il renvoie vers l'accueil de cette langue.
- `{% include hreflang.html %}` dans le `<head>` de chaque page écrit le canonical et tous les hreflang tout seul : traduire une page = créer le fichier au même nom dans le dossier de la langue, rien d'autre à retoucher (penser au `sitemap.xml`).
- Liens du menu et du pied de page : `{% include lien.html f="stock.html" %}` donne la page dans la langue du menu, ou la version anglaise si elle n'est pas encore traduite.
- Pages NL : accueil, stock, expansion, accueillir une machine, newsletter, confidentialité, rachat, presse, partenaire local. Les pages propres à Genève renvoient vers l'anglais.
- Page Partenaire local : un seul gabarit (`_layouts/partenaire.html`), textes et pays dans `_data/partenaire.yml`. Ajouter un pays = une entrée dans `pays`.

## Belgique

- Les machines (Carrefour) sont dans `_data/machines.yml` (`pays: be`) : adresse FR/NL, coordonnées, textes propres à chaque lieu.
- Dans `_data/belgique.yml`, le nombre de machines et la liste des villes ne sont plus écrits à la main : `%n%` (« 5 »), `%m%` et `%N%` (« cinq », « Cinq ») et `%villes%` sont remplacés par `_includes/be-texte.html` d'après les machines en service. Au-delà de 5 machines, la description de `distributeurs-belgique.html` passe à `liste_desc_long`, qui cite les régions plutôt que les villes. Les annonces « 5 nouvelles machines » (`accueil_plus`, `ensuite_txt`) restent écrites à la main.
- Pages générées par `_layouts/belgique.html` (textes : `_data/belgique.yml`) en FR, NL et EN : une page par machine (`distributeur-….html`) et `distributeurs-belgique.html`.
- L'accueil (onglet Belgique de la carte), Stock Live, Expansion, le pied de page et l'encart « où acheter » du blog lisent les mêmes données : ajouter une machine belge = une entrée dans `machines.yml` + ses 3 petits fichiers de page.
- Le menu « Locaties » de la version NL mène à la page Belgique (`nav_emplacements_f` dans `_data/i18n.yml`).
- **Stock en direct.** Les machines belges sont sur un autre compte zhongdacloud que la Suisse ; le même Worker lit les deux (secrets `ZHONGDA_USER_BE` et `ZHONGDA_PASS_BE`). Index du Worker : `8` Korbeek-Lo (4236), `9` Mechelen/Zemst (4237), `10` Tomberg (4255), `11` Gosselies (4256), `12` La Louvière (4257). Le champ `worker` de `machines.yml` suffit : la page de la machine (`_layouts/belgique.html`), l'onglet Belgique de Stock Live (`_includes/stock-be.html` et `stock-be-script.html`) et le relevé du matin le lisent. Sans `worker`, la machine affiche « Stock live bientôt ». Prix en euros.
- **Horaires.** Le champ `ouverture` de `machines.yml` (lundi à dimanche, horaires habituels du magasin) remplit le tableau des pages machines et colore les pastilles de la carte de l'accueil (vert = ouvert, heure de Bruxelles). Les jours fériés légaux belges ne sont jamais affichés « ouvert ». Logique : `_includes/be-ouverture.html`. Depuis décembre 2026, ces horaires s'affichent aussi en résumé sur les cartes de `distributeurs-belgique.html` (avec « Ouvert maintenant »), sur la page Distributeurs, dans la liste de l'accueil, sous la machine choisie de Stock Live et dans `llms.txt` (mise en forme : `_includes/horaires.html`).
- L'onglet Belgique de Stock Live a sa carte (`#beMap`), créée quand l'onglet s'affiche.
- Lien direct vers une machine belge sur Stock Live : `stock.html?pays=be&machine=be-gosselies` (id de `machines.yml`).
- Novembre 2026 : la machine de Zandhoven est passée au Carrefour Gosselies. `distributeur-zandhoven.html` (EN, FR, NL) redirige vers `distributeur-gosselies.html`.

## Newsletter (une par pays)

- Gabarit unique `_layouts/newsletter.html`, textes et pays dans `_data/newsletter.yml`. Le formulaire (jeux, email, consentement, profil facultatif) et son script sont dans `_includes/newsletter-form.html` et `_includes/newsletter-script.html` : la landing Suisse les appelle aussi, avec `fixe="ch"`, donc une modification vaut pour les deux pages. `newsletter.html`, `fr/`, `nl/` et `ar/newsletter.html` ne contiennent que leur front matter (`layout: newsletter`). Ne plus les régénérer avec make_ar.py : l'arabe est dans `_data/newsletter.yml`.
- Le visiteur choisit **un seul pays** (Suisse, Belgique, Émirats « bientôt »). La page affiche l'offre de ce pays et envoie l'inscription avec `pays` (CH, BE, AE), `liste` (newsletter-ch, newsletter-be, newsletter-ae), le texte exact du consentement et un sujet « [BoosterStop BE] … ».
- Chaque pays a son `endpoint` Formspree : un formulaire par pays = une liste Brevo par pays = un email de bienvenue (et donc un code) par pays. Le code n'est jamais écrit sur la page.
- Lien direct vers un pays : `/newsletter.html#be` (ou `?pays=be`). Sans lien, la page présélectionne selon le fuseau horaire (Zurich, Bruxelles, Dubaï), puis la langue (NL → Belgique, AR → Émirats).
- Après l'inscription, un bloc **facultatif** « Personnalisez votre newsletter » demande prénom, distributeur habituel (liste lue dans `_data/machines.yml` selon le pays, masquée s'il n'y en a pas) et anniversaire (jour et mois, jamais l'année). Il part au même endpoint avec `type: profil`, la même adresse email, `distributeur` (id de machines.yml), `distributeur_nom` et `anniversaire` au format JJ-MM. L'inscription elle-même ne demande toujours que pays, jeux, email et consentement.
- Dans Brevo : attributs PRENOM, DISTRIBUTEUR et ANNIVERSAIRE (texte JJ-MM) à mettre à jour sur le contact existant (même email).
- Ajouter un pays = une entrée dans `pays:` de `_data/newsletter.yml`, avec sa couleur dans le gabarit (`[data-pays="xx"]`).

## Landings Suisse et Belgique (publicités sur les réseaux sociaux)

- Suisse : `fr/suisse.html` (adresse `boosterstop.com/fr/suisse`) et `suisse.html` (`boosterstop.com/suisse`, en anglais). Belgique : `fr/belgique.html` (`boosterstop.com/fr/belgique`), `nl/belgique.html` (`boosterstop.com/nl/belgique`) et `belgique.html` (`boosterstop.com/belgique`, en anglais). Ces pages ne contiennent que leur front matter (`layout: landing`, `pays: ch` ou `be`). Un seul gabarit pour les deux pays, `_layouts/landing.html` ; textes `_data/landing.yml` (blocs `suisse` et `belgique`), style `assets/landing.css`. `_layouts/landing-suisse.html` n'est plus utilisé : il ne reste qu'un renvoi vers le gabarit commun et peut être supprimé du dépôt.
- Ce qui change en Belgique : les boutons de la carte sont les régions (Bruxelles, Wallonie, Flandre, lues dans `region` de `machines.yml`), les horaires et l'état ouvert / fermé / jour férié viennent de `_includes/be-ouverture.html`, les prix sont en euros, le lien de stock ouvre `stock.html?pays=be`, la newsletter est celle de la Belgique (`newsletter-be`), et aucun moyen de paiement n'est annoncé (le site n'en dit rien pour la Belgique).
- Écrite pour le téléphone : pas de menu du site, un bouton principal (« Trouver ma machine »), puis une barre d'actions en bas d'écran (Machines, Stock, Code) qui apparaît quand ce bouton a quitté l'écran et s'efface pendant la saisie de l'email.
- **Rien n'est recopié** : machines, adresses, horaires, ouvert / fermé et mise en service viennent de `_data/machines.yml` ; la newsletter est le formulaire de la page Newsletter lui-même (`_includes/newsletter-form.html` et `newsletter-script.html`, pays fixé sur celui de la page) : choix des jeux, email, consentement, puis le profil facultatif ; seul l'habillage change, dans `assets/landing.css` ; le bloc « Les meilleures ventes » affiche, dans l'ordre de la liste `meilleures_ventes` du pays dans `_data/landing.yml`, les 6 premiers produits en stock au relevé quotidien (`_data/stock.json`), avec leur prix : pour changer la sélection, modifier cette liste en reprenant les noms exacts des produits ; « Prochaines sorties » lit `_data/sorties.yml`. Ajouter une machine suisse ou belge dans `machines.yml` suffit à la faire apparaître ici. En Belgique ce bloc s'intitule « Dans les machines en ce moment » : sa liste est provisoire (calquée sur le classement suisse), à remplacer par les vraies meilleures ventes belges.
- **Liens de campagne** : `?canton=ge` (ou `vd`, `fr`, `ne`) ouvre la carte sur ce canton, en Belgique `?region=bruxelles` (ou `wallonie`, `flandre` ; `brussel`, `vlaanderen`, `wallonië` sont compris) ; `?machine=<id>` ouvre la fiche d'une machine (id de `machines.yml`, ex. `king-jouet-lausanne`) ; les paramètres `utm_source`, `utm_medium`, `utm_campaign`, `utm_content` et `utm_term` sont joints à l'inscription newsletter, avec `source: landing-suisse` ou `landing-belgique`. L'objet des emails reçus commence par `[BoosterStop CH] [LANDING]` ou `[BoosterStop BE] [LANDING]`, alors que ceux de la page Newsletter (QR code des machines, menu du site) restent `[BoosterStop CH] Newsletter CH` et `[BoosterStop BE] Newsletter BE`. Exemples : `https://boosterstop.com/fr/suisse?canton=vd&utm_source=instagram&utm_medium=paid&utm_campaign=vaud-janvier`, `https://boosterstop.com/nl/belgique?region=vlaanderen&utm_source=tiktok&utm_medium=paid&utm_campaign=vlaanderen-januari`.
- **Mesure** (GA4, selon le choix du visiteur dans le bandeau cookies) : `lp_cta`, `lp_autour` (`resultat` : ok, refus, echec, absent), `lp_canton`, `lp_machine`, `lp_itineraire`, `lp_stock`, `lp_barre`, et `sign_up` avec `source: landing-suisse` ou `landing-belgique`. Tout passe par la fonction `ev()` du gabarit : c'est le seul endroit à compléter le jour où un pixel Meta ou TikTok est installé (le bandeau cookies devra alors le couvrir).
- La carte Google n'est téléchargée qu'au premier geste du visiteur (défilement, toucher) : la page s'affiche sans l'attendre. En Suisse elle regroupe les machines proches sous un point numéroté ; en Belgique elle se cadre sur les machines de la région choisie. Si la carte ne se charge pas, la liste et les fiches fonctionnent quand même.
- « Autour de moi » : la position reste dans le navigateur, elle n'est ni envoyée ni mesurée (voir la page Confidentialité). La machine proposée est la plus proche **parmi celles en service**.
- Le bloc « Les meilleures ventes » disparaît si le relevé a plus de trois jours, ou si aucun produit de la liste n'est en stock.
- Le bandeau jaune du haut de page (« -10%, votre code par email ») mène au formulaire de la newsletter ; la remise affichée est celle de `_data/newsletter.yml`.
- La page est en `noindex` et absente de `sitemap.xml` : c'est une page de campagne, proche de l'accueil. Pour la faire référencer, changer la balise robots du gabarit et l'ajouter au sitemap.
- Les jeux en raccourcis et ceux de « Prochaines sorties » sont les listes `jeux` (une par pays) et `sorties_jeux`, en tête de `_data/landing.yml`.
- Ajouter une langue : un bloc de textes dans `_data/landing.yml` et un fichier `<dossier>/suisse.html` ou `<dossier>/belgique.html` avec le même front matter.

## Relevé du stock (SEO)

- `.github/workflows/stock-releve.yml` lance chaque matin `.github/scripts/stock_releve.py`, qui interroge le Worker pour chaque machine ayant un `worker` dans `machines.yml` et écrit `_data/stock.json`.
- Les pages machines (`{% include stock-releve.html %}`) et Stock Live (`{% include stock-liste.html %}`) affichent ce relevé en texte, lisible par Google. Le navigateur le remplace par le stock en direct ; si la machine ne répond pas, le relevé reste affiché.
- Lancer un relevé à la main : onglet Actions > « Relevé du stock » > Run workflow.
- Brancher une machine belge sur le stock en direct : l'ajouter à la fin du tableau `MACHINES` du Worker (compte `be`), puis lui donner cet index dans le champ `worker` de `machines.yml`.
