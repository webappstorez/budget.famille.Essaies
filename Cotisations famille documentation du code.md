# Cotisations famille : documentation du code

Outil de suivi des cotisations familiales (charges mensuelles, charges non courantes, régularisation annuelle). Document rédigé le 29 novembre 2026, d’après le fichier `index.html` (environ 3 000 lignes).

## 1. Vue d’ensemble

- **Un seul fichier** `index.html` : HTML, CSS et JavaScript « pur », sans framework ni étape de compilation. Il est publié sur GitHub Pages.
- **Fichiers associés** : `apple-touch-icon.png` (icône de l’écran d’accueil iPhone). Le logo de la page de connexion et la petite icône d’onglet sont intégrés au fichier.
- **Services externes** : Google Fonts (polices), Firebase (authentification et base Firestore, SDK chargé à la demande, version 10.12.2), EmailJS (envoi du mot de passe provisoire), Raccourcis iOS (rappels).
- **Principe** : un objet `state` unique contient toutes les données. Chaque modification met à jour `state`, recalcule les résultats avec `compute()`, puis redessine les onglets. L’état complet est enregistré dans le navigateur (localStorage) et synchronisé dans un document Firestore.

## 2. Organisation du fichier

Le script suit cet ordre :

1. **Utilitaires** : formats monétaires (`eur0`, `eur2`), pourcentages (`pc`), échappement HTML (`esc`), conversion de nombres (`num`), calendrier du budget (`BM`, `yStart`, `mLab`, `idxLabel`).
2. **Données initiales** (`defaults()`) : membres, charges, projets, versements d’origine.
3. **Calcul** (`memberBase`, `compute`, `planMember`, `edf`, `dueSchedule`, `estimNet`, `impotParts`).
4. **Rendu des formulaires et onglets** (`renderRev`, `renderCC`, `renderNC`, `renderSuivi`, `refreshGuide`).
5. **Rendu des résultats** (`refresh`, `renderSuiviOut`, `renderReg`, `renderSyn`).
6. **Comptes, journal et événements** (`pbkdf2`, `addLog`, `renderAll`).
7. **Statistiques et conseils** (graphiques SVG, `buildAdvice`).
8. **Historique des versions**, **profils**, **mot de passe oublié**.
9. **Synchronisation Firebase**, **info-bulles**, **démarrage** (`boot`).

## 3. Modèle de données (`state`)

| Clé | Contenu |
| --- | --- |
| `year` | Année de suivi en cours (les versements couvrent janvier à décembre de cette année) |
| `rules` | Paramètres : seuils d’alerte, délais, effort, nombre de parts fiscales, année de départ de la régularisation |
| `members` | Un objet par membre : salaire, déductions (automatiques ou manuelles), revenus annexes, BNC, abattement, déductions personnelles, plafonds éventuels |
| `cc` | Charges mensuelles récurrentes : liste de lignes, chacune avec un tableau de 12 montants (mai à avril) |
| `projects` | Charges non courantes : projets contenant des lignes (libellé, date, montant, parts par membre, état payé) |
| `suivi` | Versements réels par membre, 12 mois |
| `janApr` | Versements de janvier à avril saisis avant le budget en cours |
| `est` | Estimés modifiés à la main pour les mois à venir |
| `prev` | Données de l’année précédente servant à la régularisation (payé, appliqué, total non courant) |
| `users` | Profils de connexion (voir section 6) |
| `log`, `versions` | Journal chaîné et historique des modifications |

Le calendrier est volontairement double : le **budget** court de mai à avril (tableau `BM`), le **suivi des versements** suit l’année civile de janvier à décembre. Seuls les taux de cotisation changent au 1er mai.

## 4. Moteur de calcul

- **`memberBase(m)`** : calcule la base de chaque membre = salaire net de déduction + autres revenus + BNC net d’abattement, moins les déductions personnelles.
- **`compute(S)`** : produit l’objet résultat `R`. Il calcule :
  - la **part de chacun** (`pct` = base du membre / somme des bases) ;
  - l’**estimation du net et de l’impôt** (`estimNet`, barème par tranches `BAREME`, `impotParts`) ;
  - la **régularisation** de l’année précédente (malus ou bonus) avec quatre états : `zero`, `missing`, `pending`, `ok`, lissée sur 12 mois ;
  - les **charges mensuelles récurrentes** par mois, la part de chacun (`dueM`) et la couverture du total familial ;
  - les **charges non courantes** : chaque ligne est répartie selon les parts, puis planifiée.
- **Planification des charges non courantes** : soit paiement unique à l’échéance (`dueSchedule`), soit étalement (`edf` : échéance la plus proche d’abord, et `planMember`, qui cherche par dichotomie le plus petit plafond mensuel permettant de tout payer à temps).
- **Niveaux d’alerte** : `late`, `red`, `orange`, `yellow` (`LEVEL_RANK`).

## 5. Onglets et fonctions de rendu

| Onglet | Fonctions principales |
| --- | --- |
| Synthèse | `renderSyn` |
| Suivi versements mensuels | `renderSuivi` (structure), `renderSuiviOut` (remplissage) |
| Charges mensuelles récurrentes | `renderCC` |
| Suivi versements autres charges | `renderNC`, rappels iPhone (`remPlan`, `remGo`) |
| Revenus N-1 | `renderRev` |
| Régularisation | `renderReg`, `renderRegOut`, `regulHtml` |
| Statistiques | `renderStats`, `renderStatsInner`, graphiques `lineChart`, `colChart`, `hbarChart`, `stackH` |
| Paramètres Profils | `renderProfils`, `profilsHtml`, `addMemberHtml` |
| Historique et accès | `renderHist`, `cloudHtml` |
| Comment ça marche | `renderRegles`, `refreshGuide` |

**Mécanisme des champs** : la fonction `IN(chemin, options)` fabrique un champ lié à `state` par un chemin (par exemple `suivi.m1.3`). Les fonctions `getPath` et `setPath` lisent et écrivent la valeur. À chaque changement, l’outil enregistre une entrée de journal (`logChange`), une version (`recordVersion`), puis appelle `renderAll()` ou `refresh()`.

**Suivi mensuel, colonnes** : le tableau compte 16 colonnes, janvier à avril (saisis dans `janApr`), puis mai à avril suivant. Chaque colonne affiche le **mois du versement** (fin de mois) et, en petit, le mois de charges couvert, par exemple « nov. 2026 (pour les charges de déc. 2026) ». Cet affichage est produit par la fonction `vlab`. Les montants eux-mêmes ne changent pas : seul le titre indique le mois de versement.

## 6. Comptes et profils

- Chaque profil est un objet `{pseudo, salt, hash, created, by, m, email, temp}`. Le mot de passe n’est jamais conservé : seul son **hachage PBKDF2** (`pbkdf2`) avec un sel aléatoire (`newSalt`) est stocké.
- `ensureAccounts` crée un profil pour chaque membre, avec le mot de passe par défaut (`DEFAULT_PW`). `syncPseudo` renomme le profil quand le membre est renommé.
- **Deux niveaux de connexion** : d’abord la connexion famille (Firebase, e-mail et mot de passe, une fois par appareil, `renderGateCloud`), puis le choix du profil (`renderGate`, par nom ou par e-mail). Le dernier profil utilisé est présélectionné.
- `enter()` ouvre l’application, `lock()` et `doLogout()` la verrouillent.
- Le gestionnaire de clics central traite les actions des boutons (`data-act`) : changement de mot de passe, remise à 1234, suppression de profil, saisie d’e-mail (`setMail`), « mot de passe oublié ».

## 7. Mot de passe oublié

- **Connexion famille** : `forgotFamily` appelle `sendPasswordResetEmail` de Firebase, qui envoie un lien de réinitialisation.
- **Profil** : `forgotPw` génère un mot de passe provisoire (`tempPw`, 10 caractères sans ambiguïté), l’envoie par e-mail via l’API REST d’EmailJS (`sendMail`, paramètres dans `EMAILJS_CFG`), puis remplace le hachage. Une seule demande par minute. Le mot de passe d’origine est introuvable (hachage irréversible) : le mot de passe envoyé devient le nouveau mot de passe du profil.
- Le champ `temp` du profil déclenche un message invitant à garder ou changer le mot de passe reçu.

## 8. Journal et historique

- **Journal** (`addLog`) : chaque action est inscrite avec date, auteur et détail. Les entrées sont **chaînées par SHA-256** (`entryStr`, `sha256`) : modifier une ancienne ligne casserait la chaîne.
- **Versions** : chaque modification est conservée sous forme de différences avant/après (`verDiff`, `verPush`, `recordVersion`), dans la limite `VER_MAX`. `restoreVersion` permet de revenir à une version, entièrement ou en partie.
- Seules les versions de l’année en cours et de l’année précédente sont gardées dans la base.

## 9. Synchronisation Firebase

- Toutes les données sont dans un seul document Firestore (`familles/cotisations`).
- `firebaseApi(cfg)` charge le SDK Firebase, puis expose la connexion, la déconnexion, la réinitialisation de mot de passe et la lecture/écriture du document.
- `cloudPush`, `cloudSync` et `cloudApply` envoient et reçoivent l’état en tenant compte d’un numéro de révision (`rev`) pour éviter d’écraser des modifications plus récentes.
- `cloudInd` affiche l’état de la synchronisation. `cloudBoot` et `cloudConnect` gèrent le démarrage.
- La configuration est conservée dans le navigateur (`CLOUD_KEY`), avec une configuration par défaut (`FB_DEFAULT_CFG`).

## 10. Rappels iPhone

Pour les charges non courantes, l’outil prépare des rappels via l’application Raccourcis : deux raccourcis, « Ajouter rappel » et « Supprimer rappel » (`SHORTCUT_ADD`, `SHORTCUT_DEL`), appelés par un lien `shortcuts://x-callback-url/run-shortcut` (`remHref`). Les fonctions `remPlan`, `remStep`, `remCommit` et `remGo` construisent la liste des rappels et gèrent le suivi.

## 11. Statistiques et conseils

- Les graphiques sont dessinés à la main en SVG (`lineChart`, `colChart`, `hbarChart`, `stackH`, `yAxis`), avec info-bulle au survol.
- `buildAdvice` produit des conseils automatiques par catégorie : projets, marge du compte, équilibre de l’effort, postes de charges, mois chargés, ajustements, suivi des versements, régularisation. `adjAnalysis` et `seasonHTML` analysent les tendances et la saisonnalité.

## 12. Installation sur iPhone

La balise `apple-touch-icon` pointe vers `apple-touch-icon.png`, à placer à côté de `index.html`. Le nom affiché est « Cotisations » (`apple-mobile-web-app-title`). L’outil s’ouvre dans Safari, pas en mode plein écran.

## 13. Points d’attention

1. **Données personnelles dans le code** : la fonction `defaults()` contient des revenus et montants de départ. Comme le fichier est public sur GitHub Pages, quiconque connaît l’adresse peut les lire. Il est recommandé de les remplacer par des valeurs vides ou fictives, puisque les vraies données sont dans Firebase.
2. **Clé Firebase** : elle est publique par conception. La vraie protection repose sur les **règles Firestore** (accès réservé aux utilisateurs connectés) : à vérifier dans la console Firebase.
3. **Clé EmailJS** : publique aussi. Limitez les domaines autorisés dans les paramètres de sécurité d’EmailJS.
4. **Mots de passe des profils** : la vérification se fait dans le navigateur. Elle distingue les profils entre eux, mais la sécurité réelle vient de la connexion famille et des règles Firestore.
5. **Mot de passe par défaut 1234** : à changer pour chaque profil.
6. **Adresses e-mail des profils** : stockées dans l’état synchronisé, donc dans Firestore.
7. **Sauvegarde** : conservez une copie de `index.html` à chaque version publiée.

## 14. Pour modifier l’outil

Cherchez le nom de fonction concerné (par exemple `renderSuivi` pour les colonnes du suivi) dans `index.html`, modifiez-le, puis rechargez la page. Après toute modification, testez la connexion, la saisie d’un versement et la synchronisation avant de publier sur GitHub.
