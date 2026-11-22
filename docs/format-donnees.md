# Contrat de données — prototype, schéma 7

Ce document décrit l'implémentation actuelle. Le cadrage fonctionnel reste la
cible ; tous ses modèles et mécanismes ne sont pas encore réalisés.

## Projet autonome

Un projet JSON contient :

| Champ | Sens |
| --- | --- |
| `schema_version` | Version du format, actuellement `7` |
| `id` | UUID stable du projet |
| `root_version` | UUID de la version initiale |
| `root` | Réseau initial, incluant tous les paramètres disponibles |
| `changes` | Historique ordonné des lots depuis la racine |

La version courante est la version du dernier lot ou `root_version` si
l'historique est vide. Le réseau courant est reconstruit en appliquant les lots.
Les exports JSON suppriment les espaces superflus et les propriétés inchangées
ne sont pas retransmises dans les opérations de modification. Il n'y a pas encore
de compression ni de format binaire.

Le réseau contient `name`, `frequency_hz`, `coordinate_reference` et une table `objects`, indexée par
UUID. Chaque objet porte le même `id`, un `name`, un état `in_service` et un
`equipment` dont le champ `type` précise le modèle : `station`, `hypernode`,
`source`, `line`, `transformer`, `load`, `generator` ou
`switch`.

Le schéma 5 ajoute au réseau la table optionnelle `technologies`. Chaque entrée
est une révision immuable avec `id`, `family_id`, `revision`, `designation`,
`provenance`, `domain`, des paramètres typés et éventuellement un modèle
électrique détaillé. Un ouvrage peut porter `technology` avec l'identifiant de
révision et `locally_modified`. Les paramètres résolus restent toujours dans
`equipment` et `electrical`, ce qui rend le projet autonome.

Chaque objet porte également un champ `geometry`. Les coordonnées sont des
couples `[x, y]` en mètres, X vers l'est et Y vers le nord. Le référentiel commun
au réseau est `local_meters` (repère local) ou `lambert93` (EPSG:2154).

Le schéma 6 ajoute les mondes internes. Un objet `station` porte le point
géographique du poste. Ses équipements internes portent `container`, égal à
l'UUID du poste, et `diagram_position`, exprimée dans le repère graphique local
du schéma. Leur `geometry` reste `unlocated` : ces coordonnées locales ne sont
jamais interprétées comme des mètres géographiques. Une borne interne reste un
véritable `bus` et peut donc être l'extrémité électrique d'une ligne extérieure.
Un interrupteur interne utilise `installation: "station_internal"` et doit
relier deux bornes de même tension appartenant au même poste.

Le schéma 7 remplace le type sérialisé `bus` par `hypernode`. Chaque champ
terminal `bus`, `from` ou `to` d'un ouvrage contient obligatoirement l'UUID d'un
hypernœud : deux ouvrages ne sont donc jamais raccordés directement. Les noms de
champs restent compacts et décrivent le rôle de la borne sur l'ouvrage. Un ancien
type `bus` est accepté à la lecture comme alias puis réexporté en `hypernode`.
Un hypernœud frontière peut exceptionnellement porter à la fois `geometry` pour
la carte et `container`/`diagram_position` pour le monde interne ; ces deux
représentations partagent le même UUID et la même connectivité.
L'identification Lambert-93 reprend un code encore largement utilisé, décrit
par l'[IGN](https://geodesie.ign.fr/actualites/evolution-venir-des-codes-epsg-du-rgf93).
Le logiciel ne réalise pas de conversion entre référentiels ; changer une étiquette
de référentiel n'est pas une reprojection.

```json
{"type":"point","coordinates":[700000.0,6600000.0]}
```

```json
{"type":"polyline","coordinates":[[700000.0,6600000.0],[700030.0,6600040.0],[700090.0,6600040.0]]}
```

Un tronçon utilise une polyligne d'au moins deux sommets, les autres équipements
un point. Les sommets consécutifs identiques, coordonnées non finies et coordonnées
hors du domaine métrique pris en charge (±10⁹ m sur chaque axe) sont refusés.
`{"type":"unlocated"}` exprime l'absence de localisation ; les objets concernés
sont comptés dans la vue et ne sont pas placés arbitrairement à l'origine.
Les géométries absentes sont lues comme non localisées, notamment à l'import ancien.

La géométrie est indépendante des identifiants de raccordement : deux équipements
superposés ou deux tracés qui se croisent ne sont pas automatiquement connectés.
Les jeux de barres HTA et BT d'un poste peuvent partager le même point. La longueur
plane d'une polyligne est informative et ne remplace pas `length_m` électrique.
La disposition du schéma topologique reste calculée séparément.

Les références entre objets sont des UUID. Les quantités sont en unités SI
explicites dans les noms de champs : V, A, W, var, m et ohm/km pour les paramètres
linéiques. La tension nominale d'un jeu de barres triphasé est composée.
`voltage_pu` est sans dimension et `uk_percent` est exprimé en pourcentage.
`phase` vaut `Abc`, `A`, `B` ou `C` pour une charge ou une production.
La consommation et la production ont chacune P positive ; leur type détermine
le sens physique. Aucune équivalence numérique des modèles incomplets n'est supposée.

Depuis la V0.19, un `switch` porte aussi `installation`. La valeur
`aerial_hta` désigne un ouvrage cartographique externe et impose deux bornes de
tension nominale identique supérieure ou égale à 1 kV. Le champ absent est lu
comme `generic` afin de préserver les anciens projets ; il ne désigne jamais
implicitement un interrupteur interne de poste.

## Lot de modifications

Exemple illustratif, avec identifiants à remplacer par ceux du projet concerné :

```json
{
  "schema_version": 7,
  "project_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "base_version": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
  "version": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
  "author": "Études réseau",
  "message": "Évolution de la consommation",
  "operations": [
    {
      "op": "set_power",
      "id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
      "p_w": 12500.0,
      "q_var": 2000.0
    }
  ]
}
```

Opérations disponibles :

| `op` | Champs spécifiques |
| --- | --- |
| `create` | `object` : objet complet |
| `delete` | `id` |
| `rename` | `id`, `name` |
| `set_service` | `id`, `in_service` |
| `set_power` | `id`, `p_w`, `q_var` pour charge ou producteur |
| `set_switch` | `id`, `closed` pour interrupteur |
| `set_geometry` | `id`, `geometry` : nouveau point ou nouveau tracé complet |
| `set_internal_placement` | `id`, `container`, `diagram_position` : rattachement et position dans le schéma local |
| `set_equipment` | `id`, `equipment` : paramètres électriques et bornes, à type d'équipement inchangé |
| `set_electrical` | `id`, `electrical` : modèle détaillé typé, ou `null` pour le retirer |
| `put_technology` | `technology` : ajoute une nouvelle révision immuable au catalogue embarqué |
| `remove_technology` | `id` : retire une révision inutilisée ; refus si un ouvrage la référence |
| `set_technology` | `id`, `technology` : rattache explicitement un ouvrage à une révision ou retire le rattachement |

Le champ optionnel `electrical` conserve conducteurs, matrices, enroulements,
prises, mises à la terre et paramètres de défaut. Son absence signifie que ces
données ne sont pas renseignées. Il ne remplace pas `equipment` ; leurs références
et phases doivent rester cohérentes. Voir le [modèle détaillé](modele-electrique.md).

`set_equipment` remplace uniquement les paramètres métier de l'objet ciblé,
sans retransmettre son nom, son état ou sa géométrie. Les éditions de puissance
seule continuent d'utiliser `set_power`. Les changements de bornes sont explicites
et indépendants des positions géographiques.

Les commandes de toolbox utilisent les mêmes opérations. Un poste HTA/BT est
créé par quatre `create` (conteneur, bornes HTA/BT et transformateur) dans un lot atomique. Annuler/rétablir produit un nouveau
lot de compensation, sans effacer les lots précédents ni changer les identifiants.
Les piles locales d'annulation ne sont pas sérialisées et ne s'appliquent qu'à
la version attendue de la session.

Une modification du tracé transmet la géométrie de l'objet concerné, sans
retransmettre ses paramètres électriques ou les autres objets. Les différences
sommet par sommet ne sont pas encore implémentées.

Le lot est validé sur une copie du réseau avant ajout à l'historique. Les
opérations sont ordonnées ; les références sont contrôlées sur l'état final,
ce qui permet de supprimer un objet et ses dépendances dans un même lot.
Un échec annule le lot entier. Il n'y a pas de suppression implicite en cascade.

La base et le projet doivent correspondre exactement à la version courante.
Les identifiants de lot et de version ne peuvent pas être réutilisés. La réception
répétée d'un lot identique est sans effet ; un contenu différent sous le même
identifiant provoque un conflit. Les schémas non supportés et champs inconnus
sont refusés. L'auteur est une déclaration, sans authentification.

## Base SQLite

L'adaptateur local conserve la racine dans `projects` et les lots dans `changes`,
avec leur ordre et leur identifiant. Il reconstruit le même objet `Project` que
l'import JSON. Les enregistrements successifs ajoutent uniquement les nouveaux
lots après vérification que l'historique existant est un préfixe identique.

L'écriture utilise une transaction immédiate : deux connexions concurrentes ne
peuvent pas remplacer silencieusement leurs historiques. Une base plus récente
ou une branche divergente provoque un conflit. L'interface peut lister et
recharger les projets présents dans une base existante.

La table `study_results` ajoutée en V0.21 conserve des enveloppes de résultats
immuables. Chacune porte un UUID, un nom, le projet, la version exacte du réseau,
le type d'étude, la version du moteur et le JSON complet. Une sauvegarde identique
est idempotente ; réutiliser le même UUID avec un autre contenu est un conflit.
Les résultats d'anciennes versions restent archivés mais ne sont pas présentés
comme résultats du réseau courant.

## Migration depuis les schémas 1 à 6

Les projets JSON de schémas 1 à 6 et leurs lots sont convertis explicitement vers
le schéma 7 à la lecture. Les identifiants d'objets, projets, lots et versions
restent inchangés. Les anciennes données sans coordonnées deviennent
`unlocated`, dans un repère `local_meters`. Aucune localisation n'est inventée.
Un ancien lot de schéma 1 reste importable, avec les mêmes règles de conflit
et de réception répétée, et ne peut pas prétendre contenir des géométries.
Les coordonnées existantes du schéma 2 sont conservées. `set_equipment` exige
un lot de schéma 3 au minimum ; un lot de schéma 1 ou 2 contenant cette opération est refusé.
Le schéma 4 ajoute `electrical` et `set_electrical`. Aucun modèle détaillé n'est
inventé lors de la migration. Ces champs ou opérations sont refusés dans les
racines et lots portant une ancienne version de schéma.
Le schéma 5 ajoute le catalogue et les rattachements de technologie. Aucun type
n'est inventé pour un ancien projet : son catalogue reste vide jusqu'à un import
explicite. Les opérations technologiques sont refusées dans un lot antérieur au
schéma 5.
Le schéma 6 ajoute `station`, `container`, `diagram_position`, l'installation
`station_internal` et l'opération `set_internal_placement`. La migration ne
regroupe jamais automatiquement des objets co-localisés dans un poste : seuls
les nouveaux objets explicitement créés comme tels possèdent un monde interne.

Les anciennes bases SQLite restent lisibles. Leur représentation est migrée
dans la transaction lors de l'enregistrement d'un projet migré, après contrôle
de son historique. Les exports suivants sont au schéma 7 et nécessitent cette
version de l'application ; les anciennes versions de l'application ne peuvent
pas les ouvrir. Les autres versions de schéma restent refusées.

## Limites et évolutions prévues

Un premier export de résultats de régime permanent existe séparément du projet.
Il inclut les identifiants du projet et de sa version, la version du moteur,
les options, les hypothèses et les grandeurs calculées. Il ne modifie pas le
schéma du réseau et n'est pas encore persisté dans SQLite. Voir le
[contrat du moteur équilibré](calcul-regime-permanent.md).
Le résultat du [moteur déséquilibré](calcul-desequilibre.md) utilise la même
traçabilité avec ses propres options et son `solver_version`. Il exporte des
phaseurs et des tableaux A/B/C/N, des tensions phase-neutre et composées,
le potentiel du neutre et U2/U1. La version de moteur `radial-four-wire-0.2`
ajoute les prises de terre (`groundings`) et sépare pertes des lignes et des terres.
La version `radial-four-wire-0.3` ajoute les conducteurs présents sur chaque bus,
les courants amont/aval de branche et les pertes propres aux transformateurs.
La version `radial-four-wire-0.4` conserve ces champs et étend leur sémantique
aux zones de terre séparées par les Dyn : chaque ancrage publie son courant de
compensation, opposé à la somme des électrodes de sa zone.
La version `radial-four-wire-0.5` exploite l'impédance de terre du neutre source
déjà présente au schéma 4. L'ancrage source peut donc publier une tension et des
pertes non nulles ; sa déclaration doit être identique sur la source et son bus.
La version `radial-four-wire-0.6` ajoute le groupe Yzn au même contrat de résultat :
son secondaire zigzag mis à la terre définit une zone galvanique, tandis que le
primaire étoile isolé ne transmet pas le courant homopolaire aux conducteurs HTA.
La version `meshed-four-wire-0.7` conserve le schéma de résultat et accepte les
branches de fermeture ligne/interrupteur dans une même zone galvanique. Les
branches de l'arbre couvrant restent orientées depuis la source ; une fermeture
est orientée selon les bornes `from` et `to` de l'objet. L'hypothèse publiée dans
le résultat indique explicitement le nombre de fermetures actives.
Le champ historique `currents_a` conserve le courant côté aval. Les lecteurs de
résultats doivent tenir compte de la version du moteur : le type 0.3 et les
suivants exigent les nouveaux champs, sans valeur inventée à la lecture d'un
ancien rapport. Le schéma
de réseau reste inchangé pour ces résultats ; les anciennes déclarations de terres,
auparavant refusées au calcul, sont maintenant exploitées dans le domaine pris
en charge.

Les scénarios de charge et production sont des documents d'étude séparés du
schéma 7. Leur identifiant, leur type, deux coefficients globaux et leurs rares
exceptions P/Q/état forment un format compact. La table `equipment`, absente
des anciens fichiers, ajoute des modifications clairsemées `in_service` et
`tap_position`, indexées par UUID d'ouvrage. Une surcharge
`source` peut fixer la tension en pu et Z1/Z2/Z0 en ohms pour les scénarios de
puissance de court-circuit. L'application produit une copie
de calcul sans ajouter de lot à l'historique du réseau. `switch_closed` n'est
pas accepté dans ce format : l'état d'un interrupteur est une donnée versionnée
du réseau, modifiée par l'opération `set_switch`. Le résultat contient le
scénario complet, `project_id` et `network_version`, ce qui interdit d'attribuer
silencieusement un résultat à une autre version. Voir
[le contrat des scénarios](scenarios-etude.md).
Une collection regroupe ces documents avec `schema_version`, `project_id` et
`network_version`. SQLite la stocke dans `scenario_collections` et la met à jour
dans la même transaction que le réseau lors d'un enregistrement d'espace de
travail. Elle ne modifie toujours pas les identifiants de versions électriques.

Le résultat `radial-sequence-fault-0.2` reste lui aussi séparé du projet. Il
enregistre options, version du moteur, impédances de séquence, IccBmin, Icc3
minimal/maximal, 3I0
optionnel et contrôles de seuil. Un contrôle résiduel distingue explicitement
`minimum_detection` de `maximum_admissible` ; une valeur non calculable est
`null`, jamais zéro. Voir [le contrat du calcul de défaut](calcul-court-circuit.md).

- Pas encore d'empreinte cryptographique, de signature ou d'authentification :
  les UUID identifient les versions mais ne certifient pas leur contenu.
- Les migrations futures devront être explicites, comme les migrations 1/2/3/4 → 5.
- Historique linéaire par document/projet stocké ; pas encore de graphe de
  branches persistant, de fusion, d'export d'une plage de lots ni de points de reprise.
- Pas de serveur partagé ; le contrat de données est indépendant de SQLite,
  mais un adaptateur distant et son protocole restent à implémenter.
- Pas encore de disposition graphique persistée, de catalogue ni de résultats
  de simulation dans ce schéma initial. Les scénarios et leur collection restent
  des documents liés, sans migration du schéma électrique du réseau.
- Avant de figer le format V1, compléter le modèle électrique et mesurer les
  tailles, les coûts de reconstruction et les besoins de compression.
