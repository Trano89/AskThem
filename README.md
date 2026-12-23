# AskThem

Utilitaire Windows (C# / .NET 8 / WinForms) qui prépare une **demande d'offre** ou une
**demande de fabrication** à partir d'une liste de numéros d'article :
recherche des fichiers SolidWorks dans le coffre PDM, export **STEP AP203** (3D) et
**PDF + DXF** (2D), puis ouverture d'un **email Outlook pré-rempli**.

L'email n'est **jamais envoyé automatiquement** : il s'ouvre pour relecture.

---

## Installation

Téléchargez `AskThem.exe` depuis la [dernière version publiée](https://github.com/trano89/AskThem/releases/latest)
et placez-le où vous voulez : clé USB, partage réseau, bureau. Aucun installateur,
aucun droit administrateur, aucun .NET à installer.

## Mises à jour

Au démarrage, l'application interroge les publications du dépôt. Si une version plus
récente existe, un bouton **Mettre à jour** apparaît en bas de la fenêtre : un clic
télécharge la nouvelle version, remplace l'exécutable et redémarre l'application.
Le comportement se désactive avec `CheckUpdatesOnStartup` dans `config.json`.

### Publier une nouvelle version

Le numéro de version vient de l'étiquette Git. Pousser une étiquette déclenche la
compilation et la publication automatiques :

```bat
git tag v1.1.0
git push origin v1.1.0
```

Le workflow `.github/workflows/release.yml` compile l'exécutable portable et le joint
à une publication GitHub. Pensez à décrire le changement dans `CHANGELOG.md`.

---

## Prérequis

| Élément | Détail |
|---|---|
| Windows | Windows 11 x64 |
| SDK .NET | .NET 8 SDK (pour compiler) |
| SolidWorks | Installé sur le poste, avec les DLL d'interopérabilité dans `C:\Program Files\SOLIDWORKS Corp\SOLIDWORKS\api\redist\` |
| Coffre PDM | Vue locale montée sur `C:\00_LynceeTec\` |
| Outlook | **Outlook Classic** (l'application de bureau, pas la nouvelle version Store) |

Les deux DLL référencées par le projet sont :

- `SolidWorks.Interop.sldworks.dll`
- `SolidWorks.Interop.swconst.dll`

Si SolidWorks est installé ailleurs, corrigez les balises `HintPath` dans `AskThem.csproj`.

---

## Création du projet et compilation

```bat
dotnet new winforms -n AskThem -f net8.0
cd AskThem
```

Remplacez ensuite les fichiers générés par ceux de ce dépôt
(supprimez `Form1.cs` et `Form1.Designer.cs` créés par le modèle).

Publication de l'exécutable portable :

```bat
dotnet publish -c Release
```

Le résultat est **un fichier unique** : `dist\AskThem.exe` (environ 72 Mo).
Le RID, le mode auto-contenu, le mono-fichier et la compression sont déjà dans le `.csproj`.

### Portabilité

`AskThem.exe` se suffit à lui-même : copiez-le sur une clé USB, un partage réseau ou un
autre poste, il s'exécute depuis n'importe quel dossier. .NET **n'a pas besoin** d'être
installé sur la machine cible : le runtime est embarqué dans l'exe.

- `config.json` est **créé automatiquement** à côté de l'exe au premier lancement.
  Ajustez-y ensuite le chemin du coffre PDM propre au poste.
- Les textes des emails sont intégrés à l'exe. Chaque utilisateur peut les adapter dans
  **Préférences…** ; ses textes sont enregistrés dans son profil Windows
  (`%APPDATA%\AskThem\textes-email.json`), survivent aux mises à jour, et un bouton les
  ramène au texte d'origine.
- **Suivi des demandes.** Chaque message préparé porte une marque invisible. Une demande
  n'est archivée sur le réseau et suivie qu'une fois ce message retrouvé dans les éléments
  envoyés d'Outlook — c'est le message tel qu'il est parti, retouches comprises, qui est
  archivé. Elle est alors inscrite dans `Suivi des demandes AskThem.xlsx`, à la racine de
  l'archive des demandes : un onglet par type (offres, fabrications, commandes) avec un Gantt
  des semaines d'attente, construit à partir d'onglets de données masqués. Tout est protégé :
  on lit et on filtre, seul AskThem écrit. Une semaine après l'envoi, AskThem demande au
  demandeur s'il a reçu la réponse : « oui » clôt la demande, « pas encore » repose la
  question une semaine plus tard. Le délai se règle dans `config.json` (`RappelJours`).
- **Seuls prérequis sur le poste cible** : SolidWorks et Outlook Classic installés,
  puisque l'application les pilote en COM.

Pour publier ailleurs que dans `dist\` :

```bat
dotnet publish -c Release -o "D:\chemin\de\votre\choix"
```

---

## Demande d'offre sur des articles de catalogue (X20)

Un article dont le type est `X20` s'achète au catalogue : il n'a ni plan, ni modèle 3D, ni
contrôle de fabrication. Quand **toutes** les lignes sont des X20, AskThem bascule seul en
mode catalogue et **n'ouvre ni SolidWorks ni le coffre PDM** — tout ce qu'il faut est dans
l'inventaire. Le traitement est immédiat.

Une demande ne mélange jamais catalogue et sur mesure : les deux n'appellent ni les mêmes
fichiers ni la même façon de choisir le fournisseur. Un panier mixte est refusé, en nommant
les articles des deux camps.

### Un article est refusé s'il n'est pas vendu par le destinataire

L'inventaire déclare **plusieurs fournisseurs par article**, chacun avec sa propre référence.
Dès qu'un article de catalogue est saisi dans la grille, AskThem vérifie que le destinataire
choisi le vend. Sinon, **la ligne est refusée sur-le-champ**, avec le nom des fournisseurs
qui le vendent réellement — plutôt que de laisser constituer une demande impossible.

Le contrôle ne s'applique qu'aux achats catalogue, et seulement quand un destinataire est
choisi et l'inventaire joignable. L'inventaire est chargé au démarrage pour que ce soit
instantané.

### Rechercher un article, à fabriquer ou au catalogue

Le bouton **Rechercher…** cherche dans les deux sources à la fois, qui ne se recouvrent pas :
le **coffre** connaît les pièces dessinées mais pas leur désignation, l'**inventaire** connaît
désignations, fournisseurs et références, y compris pour des articles sans aucun fichier.
Les réunir évite d'avoir à savoir d'avance dans lequel des deux chercher.

Quatre filtres, combinables :

| Filtre | Ce qu'il fait |
|---|---|
| Texte libre | numéro, désignation, ancienne référence, référence fournisseur ou fabricant, nom du fournisseur |
| Type d'article | les types déclarés dans `config.json` — pièce de détail, article catalogue, assemblage… |
| Vendus par le destinataire | ne garde que ce que le fournisseur choisi vend réellement |
| Avec un plan dans le coffre | ne garde que les articles dessinés |

Chaque ligne montre le type, la désignation, votre référence chez le destinataire, la
référence fabricant, l'ancienne référence, les fournisseurs déclarés, ce que le coffre
contient (3D, 2D ou les deux), le prix unitaire et le stock. On coche — ou on double-clique
la ligne — et on ajoute à la demande. Les articles déjà présents dans la grille sont ignorés,
et la première ligne vide est réutilisée.

### Comment le fournisseur est reconnu

Par son nom, et de façon indulgente : casse, accents, ponctuation et formes juridiques
finales sont ignorés, et un nom abrégé reconnaît son nom complet. `Thorlabs` vaut
`Thorlabs GmbH`, `Oritage` vaut `ORITAGE Sàrl`, `Mitutoyo` vaut `Mitutoyo (Schweiz) AG`.

Pour lever toute ambiguïté, un fournisseur peut être **lié à sa fiche d'inventaire** :
bouton **Fournisseurs…**, ligne *Inventaire*, bouton **Lier…**. La fenêtre propose les
fiches dont le nom correspond, et les présente toutes quand elles se confondent — l'inventaire
contient de vrais doublons, comme `Idex Health & Science` et `Idex Health & Science, LLC`.
Une fois le lien fait, c'est **l'identifiant** qui sert et le nom n'a plus d'importance.

Les fiches d'inventaire ne portent pas d'adresse email : les destinataires restent saisis
dans AskThem.

### Ce qui est signalé avant l'envoi

Rien n'est bloqué, tout est nommé :

| Statut | Ce qu'il veut dire |
|---|---|
| `OK` | l'article est vendu par ce fournisseur, sa référence est reprise |
| `Autre fournisseur` | il est vendu, mais pas par le destinataire choisi — le journal dit par qui |
| `Sans fournisseur` | aucun fournisseur déclaré dans l'inventaire |
| `Sans référence` | le fournisseur le vend, mais sans référence enregistrée |
| `Hors inventaire` | l'article n'existe pas dans l'inventaire |

Le tableau de l'email est réduit à ce qui a un sens : n° d'article, ancienne référence,
désignation, votre référence, référence fabricant, quantités, remarque. Ni révision, ni date
de réalisé, ni matière, ni finitions. La colonne *Réf. fabricant* n'apparaît que si au moins
un article en porte une — elle n'est renseignée que sur une minorité d'entre eux.

---

## config.json

| Clé | Type | Rôle |
|---|---|---|
| `PdmRoot` | texte | Racine de la vue locale du coffre PDM à explorer. |
| `OutputRoot` | texte | Dossier racine des exports. **Vide = dossier Téléchargements de l'utilisateur.** |
| `ZipThresholdMb` | entier | Poids maximal, en Mo, des pièces jointes d'un message. Au-delà, la demande est répartie sur plusieurs emails. |
| `MaxAttachments` | entier | Nombre maximal de pièces jointes d'un message. Au-delà, la demande est répartie sur plusieurs emails. |
| `ArchiveRoot` | texte | Racine où chaque demande est archivée, un dossier par demande nommé `date_destinataire_OFFRE|FAB`. Vide = pas d'archivage. Un réseau indisponible n'interrompt jamais le traitement. |
| `PartNumberPatterns` | liste | Format imposé, décrit par les longueurs de groupes. `["3-5-2"]` = `XYZ-AAAAA-BB` : tout numéro non conforme est refusé. Le premier motif sert aussi à insérer les tirets automatiquement. |
| `ReleasedStates` | liste | Valeurs d'état PDM considérées comme libérées (« Libéré »). L'état est lu dans la propriété `Status` des fichiers, que le coffre met à jour à chaque transition. Un article n'est publié dans l'inventaire que si son plan **et** son modèle sont libérés ; un état absent ou illisible compte comme non libéré. Exception : un article **obsolète** (`ObsoleteStates`) est publié si sa révision est différente et plus grande que celle de la base. Un article **en modification** (`ModificationStates`) garde dans la base sa dernière révision libérée. |
| `Properties` | objet | Noms des propriétés SolidWorks à lire pour la désignation, la révision, la date, la matière et les finitions. Plusieurs noms par donnée : le premier trouvé non vide gagne. Adaptez cette liste si vos cartes de données évoluent. |
| `DefaultSender` | texte | Expéditeur par défaut (réservé, non utilisé actuellement). |
| `SupplierListPath` | texte | Dossier réseau de la liste des fournisseurs (`fournisseurs.json`). Relue à chaque démarrage, réenregistrée à chaque modification. |
| `Export3D` | booléen | État initial de la case « Exporter 3D (STEP AP203) ». |
| `Export2D` | booléen | État initial de la case « Exporter 2D (PDF + DXF) ». |
| `ZipCompression` | texte | Niveau de compression des archives : `Aucune`, `Rapide`, `Optimal` ou `Maximale`. Réglable dans le bandeau d'options, le choix s'y enregistre. |

`ZipThresholdMb`, `MaxAttachments` et `ZipCompression` se règlent aussi dans le bandeau
d'options de la vue complète, et le choix y est enregistré. Les journaux de plus de soixante
jours sont effacés automatiquement.

### Contrôle de fabrication (bêta)

Un second fichier, `config\controle-fabrication.json`, règle le module de contrôle de fabrication :
noms de propriétés à lire pour la matière, le traitement et la peinture, valeur écrite quand
aucune n'est trouvée, exigence d'aspect et marge de détection des repères de cadre.
Il est recréé avec ses valeurs d'origine s'il manque. Voir [docs/ControleFabrication.md](docs/ControleFabrication.md).

Le journal d'exécution est écrit dans `%LOCALAPPDATA%\AskThem\logs\askthem_AAAAMMJJ.log`.

---

## L'assistant pas à pas

AskThem s'ouvre sur un assistant. Une question par écran, de grands boutons, et rien ne part
sans passer par le récapitulatif.

| Étape | Ce qu'on y fait |
|---|---|
| 1. Que voulez-vous faire ? | **Demande d'offre**, **Demande de fabrication** ou **Commande catalogue**. Tout le reste s'y adapte. |
| 2. À qui l'envoyez-vous ? | Le destinataire, et l'état de son lien avec l'inventaire. Les fournisseurs se gèrent depuis là. |
| 3. Quels articles ? | Saisie directe, collage depuis Excel, ou recherche filtrée dans le coffre et l'inventaire. |
| 4. Détails | Référence commande, délai, document joint, commentaire. Les options de fichiers sont repliées sous *Options avancées*. |
| 5. Vérifiez avant d'envoyer | Le récapitulatif complet, puis **Générer la demande**. |

L'assistant refuse d'avancer tant qu'il manque quelque chose, et dit quoi : pas de
destinataire, pas d'article, un article dont la nature ne correspond pas au type choisi, ou
un bon de commande absent sur une fabrication.

### Vue complète

Une **bascule en haut à gauche** passe du mode guidé à la vue complète, où tous les réglages
tiennent sur une page — plus dense, plus rapide quand on enchaîne les demandes. Ce sont deux
vues de la même fenêtre, pas deux fenêtres : ce qui est saisi d'un côté se retrouve de l'autre.

Les deux écrans ne font que remplir les mêmes champs : le traitement, lui, n'existe qu'à un
seul endroit.

### Les trois natures de demande

| | Ce qu'elle fait | Fichiers joints |
|---|---|---|
| **Demande d'offre** | Consulter sur le prix, avec jusqu'à trois paliers de quantité. Pièces sur mesure **ou** articles de catalogue. | 3D, plan — rien sur du catalogue |
| **Demande de fabrication** | Confier la fabrication. Bon de commande PDF obligatoire. | 3D, plan, contrôle de fabrication |
| **Commande catalogue** | Commander des articles de catalogue sur leur référence chez le fournisseur. | aucun |

Une demande ne mélange jamais les deux mondes. Une offre accepte l'un ou l'autre, mais pas
les deux à la fois ; une fabrication ne porte que du sur mesure ; une commande catalogue que
du catalogue.

## Mettre l'inventaire à jour : documents et nomenclatures (BOM)

**Outils › Mettre l'inventaire à jour…** compare le coffre à l'inventaire dès l'ouverture, sans
rien écrire, et affiche ce qui a changé. Il n'y a aucun niveau à choisir : pièces,
sous-ensembles et assemblages sont toujours tous examinés.

| Commande | Effet |
|---|---|
| **Mettre à jour l'inventaire** | envoie les nomenclatures, puis exporte et publie les documents (PDF, DXF, STEP) qui ont changé |
| **Nomenclatures seulement** | envoie les nomenclatures, sans exporter de documents |
| **Interrompre** | s'arrête après l'article en cours ; le reste sera retrouvé à l'analyse suivante |

SolidWorks ne s'ouvre que pour les documents à exporter, après confirmation. Les références de
projet (`#`) et les articles non gérés sont toujours exclus.

### Comment une nomenclature est lue

- **Un premier niveau par ensemble.** Chaque ensemble — caractère Y de la référence à `0`
  (assemblage complet) ou `1` (sous-ensemble) — a sa propre nomenclature : ses composants
  directs, une ligne par sous-ensemble et non ses pièces. C'est ce que montre l'onglet
  **Nomenclature** du PDM en « Premier niveau uniquement ».
- **Lue dans le coffre, sans SolidWorks.** PDM Standard refuse l'accès à son API. AskThem lit
  donc l'arbre des composants enregistré dans le `.SLDASM`. Les pièces n'ont pas besoin d'être
  présentes sur le poste.
- **Configuration** : `Default` / `Défaut`, sinon la plus récente. Si les configurations donnent
  des premiers niveaux différents sans qu'aucune soit celle par défaut, rien n'est deviné :
  l'ensemble est lu avec SolidWorks.
- **Écartés** : composants exclus de la nomenclature ou supprimés. Les instances d'une même
  référence sont additionnées.
- **Incomplète** : composant virtuel du premier niveau, ou référence sans numéro valide. Aucune
  référence n'est devinée ; les noms partent dans `client_missing`, le motif reste court.
- **Repli.** Un ensemble dont l'arbre est absent ou illisible est lu avec SolidWorks : tableau de
  nomenclature du plan d'abord, assemblage ensuite.

### Ce qui est envoyé

- **Libéré seulement**, et si la révision du plan est renseignée. La révision et la date du plan
  font foi ; celles du modèle ne servent qu'à un ensemble sans plan.
- **Le contenu est toujours comparé** à celui de l'inventaire. Même révision et même contenu :
  rien à faire. Même révision qu'une saisie manuelle, contenu différent : la version du PDM la
  remplace. Même révision AskThem, contenu différent : rien n'est envoyé, il faut libérer une
  nouvelle révision. Révision antérieure à la courante : rien n'est envoyé. Nouvelle révision :
  envoyée.
- **À corriger.** Les nomenclatures qui ne peuvent pas partir sont listées dans la fenêtre, avec
  le motif et un bouton « Copier ». Une nomenclature refusée faute d'article repart d'elle-même
  dès que l'article existe dans l'inventaire.
- **Droits** : `articles.bom_import` pour les nomenclatures, le dépôt de documents pour le reste.
  Sans l'un des deux, l'autre fonctionne.
- **Fichiers absents.** L'export STEP d'un ensemble demande tous ses fichiers sur le poste. S'il
  en manque, faire « Obtenir la dernière version » sur le coffre, puis relancer.
- **Retrait des publiés à tort** : la commande n'apparaît que s'il y en a. La confirmation liste
  chaque article avec son état PDM, relu juste avant le retrait. Aucun autre chemin ne supprime
  de document.

### Tests manuels

| Cas | Attendu |
|---|---|
| Ensemble libéré, tous les composants existent, jamais déposé | 200 `ok`, `changes: null`, BOM activée et visible dans l'inventaire |
| Ensemble non libéré (état « En cours ») | ni documents ni BOM ; rien envoyé |
| Ensemble avec état vide | ni documents (un état illisible n'est pas libéré) ni BOM |
| Un composant absent de l'inventaire | 422 `incomplete`, rien intégré, récapitulatif |
| Ensemble dont l'arbre se lit | même contenu que l'onglet Nomenclature du PDM (`B13-00011-12` : 2 lignes), sans SolidWorks |
| Repli, plan avec tableau « indenté » | seules les lignes sans point (1, 2, 3) ; 2.1, 2.2 ignorées |
| Repli, plan avec tableau « pièces seulement » | non utilisé, repli sur l'assemblage |
| Repli, plan sans tableau, composants allégés | lus (`A13-00000-01` : 6 lignes) |
| Composant supprimé, exclu de la nomenclature ou enveloppe | ignoré |
| 3 instances de la même vis | une ligne, quantité 3 |
| Sous-ensemble au premier niveau | une ligne pour lui, pas ses pièces |
| Composant virtuel du premier niveau | incomplète, motif « composant virtuel : Pièce3 » |
| Composant virtuel d'un sous-ensemble (`Corps^A10-00000-00`) | ignoré : ni absent, ni incomplet |
| Composant virtuel exclu de la nomenclature | écarté, comme tout composant exclu : ni virtuel, ni absent |
| Rien à nomenclaturer (tableau vide, composants tous exclus, supprimés ou enveloppes) | envoyée vide et complète ; une nouvelle révision la remplacera |
| Ensemble incomplet, rien n'a changé | non redéposé, toujours listé dans « à corriger » |
| Article manquant créé depuis dans l'inventaire | la nomenclature repart à la mise à jour suivante |
| Nouvelle révision libérée (pièce ajoutée / retirée / quantité) | 200 `ok`, nouvelle version, écart affiché ; l'ancienne visible dans l'historique de la fiche |
| Nouvelle révision sans changement de composants | 200 `ok` (nouvelle version, écart vide) |
| Même révision réenregistrée sans changement | `unchanged`, rien réécrit |
| Même révision, composants changés, version AskThem | non envoyée, récapitulatif « libérer une nouvelle révision » |
| Même révision qu'une saisie manuelle, contenu différent | 200 `ok`, la version du PDM remplace la saisie |
| Même révision qu'une saisie manuelle, même contenu | `unchanged`, la version devient `askthem` |
| Révision antérieure dans le PDM | non envoyée |
| Plan et modèle à des révisions différentes | la révision du plan fait foi, pour les documents comme pour la BOM |
| Plan sans révision | ni documents ni BOM ; la révision du modèle n'est jamais empruntée |
| BOM désactivée dans l'inventaire | ignorée, sans erreur |
| « Redemander l'extraction » dans l'inventaire | relu même si l'empreinte n'a pas bougé |
| Même révision, même contenu, pas de relance | rien envoyé |

## Dossier de sortie

```
<Archive>\Offres\2026-10-07_Fournisseur_OFFRE\
├── ZIP_par_article\     (une archive par numéro d'article : STEP, PDF et DXF)
├── ControleFabrication\ (formulaires de contrôle, en fabrication)
└── Message envoyé.msg   (l'email tel qu'il est parti, retouches comprises)
```

Ce sont les **archives par article** qui sont jointes à l'email : le destinataire reçoit
un fichier par article, contenant son STEP, son PDF et son DXF. Les plans et modèles sont
exportés dans un dossier de travail du poste, puis effacés une fois zippés : la demande ne
les garde qu'une fois, dans les archives.

Le message archivé est repris dans les **éléments envoyés** d'Outlook, pas sur le brouillon
préparé par AskThem : ce que l'utilisateur a modifié avant d'envoyer — texte, destinataires,
pièces jointes — est ce qui est conservé. Si Outlook n'a pas pu l'enregistrer au moment où
l'envoi est constaté, AskThem réessaie aux passages suivants.

**Nouvel Outlook.** Le nouvel Outlook ne se pilote pas : AskThem prépare ses messages avec
Outlook Classic, installé à côté, et c'est encore lui qui lit les éléments envoyés. Quand
seul le nouvel Outlook est ouvert, AskThem démarre Outlook Classic sans fenêtre le temps de
la recherche, au plus une fois par quart d'heure, et expédie au passage ce qui serait resté
dans sa boîte d'envoi.

### Quand la demande ne tient pas dans un seul email

Un message ne porte jamais plus de `ZipThresholdMb` mégaoctets ni plus de `MaxAttachments`
pièces jointes. Au-delà, **la demande part en plusieurs emails** : le sujet est suffixé
`(1/3)`, `(2/3)`…, et chaque message ne décrit dans son tableau que les articles qu'il
transporte. L'ordre de la grille est conservé. Le bon de commande n'est joint qu'au premier.

Une archive à elle seule plus lourde que la limite ne peut pas être coupée : elle part dans
un message à part et un avertissement le signale dans le journal.

Le **niveau de compression** se règle dans le bandeau d'options et se conserve d'une session
à l'autre. Mesuré sur les exports du coffre, `Maximale` ne gagne qu'environ trois pour cent
de plus qu'`Optimal` pour quatre fois le temps : les DXF sont déjà bien compressés, c'est le
découpage en plusieurs messages qui règle vraiment le problème de volume.

Les fichiers portent le **numéro d'article** seul. La révision n'est pas ajoutée au nom :
elle figure dans le tableau de l'email, colonne *Rév. plan*.
