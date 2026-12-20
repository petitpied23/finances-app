# Mes Finances

Appli web installable pour gérer un budget par cycle de paie et suivre ses investissements, avec les mêmes données sur le téléphone et le PC.

- **Budget** : cycle de paie ou mois calendaire (jour de paie réglable, avancé ou reculé si le jour tombe un week-end ou un jour férié, exceptions, primes et 13e mois), enveloppes, dépenses et entrées d'argent, reste par jour, comptes d'épargne et patrimoine.
- **Calendrier** : la semaine dans le bloc Charges de l'Accueil, le mois entier en la touchant (paies, charges à cocher, échéances, dépenses prévues, rappels), avec le solde prévu du compte courant et son point le plus bas.
- **Provisions** : budgets annuels (entretien, assurances, cadeaux…) ou dépense unique pour une date (dépôt de garantie…), avec une cotisation à chaque cycle qui ne demande que ce qui manque, et une cagnotte qui paie les grosses dépenses sans toucher au montant par jour.
- **Patrimoine** : liquidités, placements et biens (immobilier, véhicule…) nets des crédits, avec tableau d'amortissement, jauge des mensualités et simulateur de remboursement anticipé. **Achat d'un bien** : apport, frais et travaux reliés au bien, crédit relié, vente avec crédit soldé.
- **Bilan** : revenus, dépenses et épargne sur 12 cycles, une année ou tout l'historique, avec le détail par enveloppe et par projet ; courbe du patrimoine depuis la première donnée et projection à 1–40 ans (placements réels ou simulés, plafonds, fiscalité, frais, événements, objectif, deux scénarios comparés).
- **Avec une IA** : copiez un résumé de votre budget pour n'importe quelle IA (Claude, ChatGPT, Gemini…), collez sa réponse et l'appli applique les changements après un aperçu.
- **Import d'historique** : vos anciennes dépenses depuis Excel ou CSV (export d'une autre appli de budget, tableau personnel, relevé bancaire).
- **Investissements** : journal des opérations (achats, ventes, dividendes, frais) par compte, import des exports DEGIRO et des relevés de courtier, plus-values réalisées et latentes, rééquilibrage à 25 % par classe, apport, historique.
- **Cours en direct** : la valeur de chaque ligne suit le marché (Google Finance via un Google Sheets à vous, différé d'environ 20 minutes), convertie en euros au taux de la BCE.
- **Conjoncture** (Bourse › Marchés) : régime économique (boom ou récession, inflationniste ou déflationniste) par pays, à partir des derniers chiffres de l'OCDE (PIB et inflation), relié au rééquilibrage.
- **Synchronisation** avec votre propre projet Firebase (gratuit). Sans Firebase, l'appli marche en local sur un seul appareil.
- Fonctionne **hors ligne** une fois installée, avec mode discret, verrouillage Face ID / empreinte, corbeille et sauvegardes automatiques.

Installation : environ 15 minutes, à faire de préférence depuis un ordinateur.

---

## 1. Mettre l'appli en ligne (GitHub Pages, gratuit)

1. Créez un compte sur <https://github.com>.
2. Bouton **New** (nouveau dépôt) → nom : `finances` → **Public** → **Create repository**.
3. Sur la page du dépôt, cliquez sur **uploading an existing file**, puis glissez **tous les fichiers** de ce dossier (pas le dossier lui-même) → **Commit changes**.
4. **Settings** → **Pages** → *Source* : **Deploy from a branch** → *Branch* : `main` et `/ (root)` → **Save**.
5. Après une ou deux minutes, l'adresse s'affiche en haut de la page Pages, du type `https://VOTRE-PSEUDO.github.io/finances/`.

> Le dépôt est public : le **code** est visible, mais **pas vos données**. Elles restent sur vos appareils et dans votre base Firebase, protégée par votre mot de passe.

## 2. Créer la base Firebase (gratuit)

Les intitulés de la console peuvent varier légèrement.

1. Allez sur <https://console.firebase.google.com> → **Créer un projet** (Google Analytics n'est pas utile).
2. Dans le projet : **Ajouter une application** → icône **Web** `</>` → surnom « Mes Finances » → ne cochez pas Hosting → **Enregistrer**.
   Copiez le bloc qui s'affiche :
   ```js
   const firebaseConfig = {
     apiKey: "…",
     authDomain: "…",
     projectId: "…",
     …
   };
   ```
   Vous pourrez le retrouver plus tard dans ⚙️ **Paramètres du projet** → **Vos applications**.
3. **Authentication** → **Commencer** → onglet **Méthode de connexion** → **Adresse e-mail/Mot de passe** → **Activer** → Enregistrer.
4. **Authentication** → **Paramètres** → **Domaines autorisés** → **Ajouter un domaine** → `VOTRE-PSEUDO.github.io`.
5. **Firestore Database** → **Créer une base de données** → édition *Standard* si on vous la demande → emplacement en Europe (par exemple `europe-west9`, Paris) → **mode production**.
6. Dans Firestore, onglet **Règles** → remplacez le contenu par celui du fichier `firestore.rules` → **Publier**.

## 3. Relier l'appli à Firebase

1. Sur le PC, ouvrez l'adresse GitHub Pages → **Réglages** (menu de gauche, ou roue ⚙ en haut sur téléphone) → **Synchronisation**.
2. Collez le bloc `firebaseConfig` → **Enregistrer**.
3. Saisissez votre e-mail et un mot de passe → **Créer mon compte**.
4. Sur le téléphone, ouvrez la même adresse, collez la même configuration, puis **Se connecter** avec le même compte.

Si un appareil contient déjà des données au moment de la première connexion, l'appli demande lesquelles garder : celles en ligne, ou celles de l'appareil.

## 4. Installer l'appli sur le téléphone

- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
- **Android (Chrome)** : menu ⋮ → **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
- **PC (Chrome ou Edge)** : icône d'installation dans la barre d'adresse (facultatif).

## 5. Sécurité renforcée (recommandé)

La configuration Firebase (`apiKey`, etc.) n'est pas un secret : la protection vient des règles Firestore et de votre mot de passe. Pour qu'**aucun autre compte** ne puisse utiliser votre base :

1. Dans l'appli : **Réglages** → **Copier l'identifiant**.
2. Dans Firestore → **Règles**, remplacez la ligne `allow` par la version ci-dessous, avec votre identifiant :
   ```
   allow read, write: if request.auth != null && request.auth.uid == uid && uid == "VOTRE_IDENTIFIANT";
   ```
3. **Publier**.

---

## Utilisation

**Navigation**
- **Téléphone** : barre du bas **Accueil** (page de départ), **Budget**, **Comptes**, **Bourse**, **Bilan** ; la roue **⚙** en haut à droite ouvre les **Réglages**. **PC** : menu toujours affiché à gauche, avec le patrimoine suivi et l'état de la synchronisation. Personnalisation › Menu masque ou range les rubriques.
- **Sous-onglets** en haut des pages chargées (le dernier ouvert est retenu) : Budget (**Enveloppes / Provisions / Épargne**), Comptes (**Comptes / Mouvements / Crédits**), Bourse (**Positions / Opérations / Rendement / Marchés**), Bilan (**Cycle / Dépenses / Trajectoire**).
- **Comptes en direct** : un compte titres, PEA ou crypto peut suivre des **lignes** (symbole, quantité, montant investi), saisies dans sa fiche (**+ Ligne**), arrivées par l'onglet Portefeuille du tableau (colonne Compte) ou créées par un achat du journal. Sa valeur = lignes au cours du moment + **reste du compte** (liquidités et lignes non détaillées). Les virements font bouger le reste, les achats et ventes les lignes et le reste, la bourse les lignes (actualisation toutes les 5 minutes, ou en tirant vers le bas dans Portefeuille). Saisir une valeur totale dans la fiche, ou recevoir un solde par l'onglet Soldes, recale le reste.
- Les symboles des lignes de tous les comptes sont repris dans **Copier les lignes pour Google Sheets** (Réglages › Cours en direct) : recollez-les dans le tableau des cours pour qu'ils aient un cours.
- **Retour en glissant** : sur la page d'une enveloppe ou dans une rubrique des Réglages, glisser le doigt depuis le bord gauche fait suivre la page au doigt et ramène à l'écran précédent (un glissé trop court la remet en place). Le bouton **‹** en haut de ces pages fait de même.
- Sur Android, le bouton Retour revient aussi à l'écran précédent. Sur iPhone, changer de rubrique ne remplit pas l'historique (pas de page en double).
- Couleurs : **vert** pour les revenus, **orange** pour les dépenses, **bleu** pour l'épargne (barres du résumé et du Bilan). Chaque enveloppe a sa propre couleur (logo, jauge, pastille de ses mouvements, graphiques) ; une enveloppe dépassée est hachurée en rouge, avec ⚠.
- Les montants s'affichent dans la police du texte, avec des chiffres de même largeur pour que les colonnes restent alignées.

**Accueil**
- **Résumé** : à gauche, un **anneau** montre la part du budget déjà dépensée ; le point sur l'anneau marque le temps écoulé de la période. Anneau orange quand on dépense plus vite que le temps ne passe, rouge une fois le budget atteint. À droite, le grand chiffre (disponible ou reste) et la ligne jours avant la paie / montant par jour.
- Sur le cycle en cours, deux **pastilles** donnent ce qui reste **aujourd'hui** et **cette semaine** ; touchez-en une pour passer en vue Jour ou Semaine.
- En faisant défiler la page (Accueil et Bilan), une **barre ‹ période ›** reste sous le titre : flèches pour changer de période, toucher le nom pour remonter.
- **Tirer vers le bas** en haut de l'Accueil récupère le tableau Google Sheets (comme ↻ Google Sheets) ; dans Portefeuille, cela actualise les cours.
- **Balayer un mouvement** : vers la gauche pour le **supprimer**, vers la droite pour le **dupliquer** à la date du jour. Un message propose **Annuler** pendant quelques secondes.
- En haut, choisissez la **période** : **Jour**, **Semaine**, **Cycle** (d'une paie à la suivante) ou **Plusieurs** cycles (2, 3, 6 ou 12, ou **Dates…** pour choisir le premier et le dernier jour sur un calendrier), puis ‹ › pour avancer ou reculer. Ce choix est mémorisé sur l'appareil.
- **Jour** : le budget du jour = ce qui reste à dépenser sur le cycle au matin de ce jour ÷ nombre de jours jusqu'à la paie ; le grand chiffre est ce qui reste pour la journée. **Semaine** : même calcul sur 7 jours (lundi → dimanche). Les enveloppes sont ramenées à la période, au prorata des jours du cycle.
- **Plusieurs** : revenus, dépenses et épargne cumulés, budget des enveloppes multiplié par le nombre de cycles. Avec **Dates…** : salaires des paies tombées dans la période, budget des enveloppes au prorata des jours ; ‹ › décale d'une période de même durée.
- Sous le grand chiffre, trois barres : **Revenus** (vert), **Dépenses** (orange, rouge une fois le budget prévu atteint) et **Épargne** (bleu, pleine quand l'objectif est atteint), avec le montant et le prévu (« / 1 000,00 € »). Puis les jours avant la paie / le montant par jour, le compte courant et le revenu du cycle, sans phrases. Le détail des entrées par catégorie se trouve dans le Bilan.
- **Charges** (vue Cycle) : rubrique entre le résumé et les enveloppes, avec une jauge payé / prévu. Touchez-la pour ouvrir la page des charges : en haut, **À passer d'ici la paie**, une case par charge pas encore payée (loyer, abonnements…), dans l'ordre des dates (jour prévu, ou à défaut celui du dernier paiement, affiché « vers le »), avec le total restant. Cochée, la charge devient une dépense datée du jour (montant modifiable avant de valider) : elle quitte la liste et rejoint le détail **semaine par semaine** en dessous. Une charge ne compte dans le disponible qu'une fois cochée. Avec un **jour prévu**, la ligne passe en orange si elle est en retard. Tout repart décoché le jour de la paie. **+ Ajouter une charge** ; touchez le nom d'une charge pour la modifier ou la supprimer ; pour décocher, touchez la dépense dans le détail et supprimez-la. Une dépense de l'enveloppe Charges dont le libellé contient le nom d'une charge la coche aussi (import, tableau de Claude). L'ancienne enveloppe « Paiement régulier » est devenue « Charges » (l'ancien nom reste reconnu) ; son prévu est la somme des charges.
- **Objectifs** (bloc Épargne & placements) : un montant à atteindre pour une date, indépendant des comptes. Cochez les comptes qui l'alimentent, ajoutez si besoin un montant hors comptes ; l'appli affiche la progression et ce qu'il faut mettre de côté par cycle jusqu'à l'échéance.
- **Recherche** (loupe à côté de « Mouvements ») : dans tout l'historique, par libellé, enveloppe, catégorie, compte, montant (42, 42,5) ou date (12/11, nov).
- Les enveloppes d'épargne ont leur propre bloc **Épargne & placements**. Les **mouvements** se classent **par date** ou **par enveloppe** (avec le total de chaque enveloppe).
- **Disponible** (cycle en cours, avec un solde de compte courant) = compte courant − épargne encore à virer ce cycle − charges pas encore passées. C'est ce qui reste vraiment sur le compte courant jusqu'à la paie. Les grosses opérations ponctuelles (vente, remboursement de crédit, argent mis sur un livret) ne jouent que sur le solde du compte courant. Épargner plus que prévu fait baisser le disponible, épargner moins le fait remonter. Sans solde de compte courant, et pour les cycles passés : revenus − dépenses − objectif d'épargne.
- **Par jour** : fixé le jour de la paie (disponible ÷ jours du cycle), puis suivi jour par jour. Dépenser moins un jour ne le fait **pas monter** : la différence est mise de côté et s'affiche en « X d'avance ». Une dépense en trop est prise d'abord sur cette avance, puis fait baisser le montant des jours suivants. Une entrée d'argent (vente, remboursement) le fait monter, sauf si elle est virée sur l'épargne le jour même ou le lendemain. Une épargne en plus de celle prévue est prise sur l'avance, puis fait baisser le montant. Dans la journée, chaque dépense « libre » fait baisser le **reste aujourd'hui** (qui peut passer en négatif) ; les charges cochées et les virements prévus vers l'épargne ne le font pas baisser.
- **Vue Jour** : reste aujourd'hui. **Vue Semaine** : budget = montant par jour du lundi × 7, moins les dépenses libres de la semaine (un jour négatif peut être compensé sur la semaine).
- **Sur le compte courant** : solde estimé du compte courant (voir Comptes), avec la part encore à virer vers l'épargne sur ce cycle.
- Le bouton **+** ouvre la **saisie** : trois volets, **Dépense**, **Entrée** et **Virement**, avec les onglets en bas ; glissez le doigt vers la gauche ou la droite pour passer de l'un à l'autre (le volet suit le doigt). Tapez le montant sur le pavé, puis touchez une tuile : c'est enregistré, avec **Annuler**.
  - **Dépense** : la puce du compte (« Courant » par défaut, ou Livret A, espèces…) puis les 5 enveloppes les plus utilisées ; **Autre…** les affiche toutes.
  - **Entrée** : Salaire puis les catégories les plus utilisées. Pour un **salaire**, l'appli demande s'il revient à ce cycle ou au **cycle suivant** (paie reçue en avance).
  - **Virement** : la puce du compte de départ, puis les comptes, biens et crédits d'arrivée.
  - En haut : la **date** (Aujourd'hui, touchez pour la changer) et un **libellé** facultatif. **Détails** ouvre le formulaire complet déjà rempli. Sur ordinateur, le clavier marche (chiffres, virgule, effacement, flèches pour changer de volet).
- **Appui long sur +** : formulaire complet, pour une **dépense**, une **entrée d'argent** ou un **virement** (onglets en bas avec les boutons, ou glissez le doigt vers la gauche / la droite). Glissez la fenêtre vers le bas pour la fermer.
- **Payée depuis un autre compte** : une dépense payée avec le Livret A (ou un autre compte d'épargne) fait baisser ce compte tout de suite, **hors budget** : elle ne compte ni dans les enveloppes ni dans le montant par jour. L'interrupteur **Compte dans l'objectif d'épargne** (activé par défaut, à couper pour un achat déjà prévu comme le PC) la déduit de l'épargne du cycle (« Pris sur l'épargne » dans l'Accueil). Elle apparaît dans les mouvements avec le compte d'origine, dans le Bilan avec une teinte à part dans son enveloppe, et dans l'historique du compte. Payée en **espèces**, elle compte dans le budget comme une dépense du compte courant, et le solde des espèces baisse.
- **Saisir sur un autre cycle** : depuis un cycle qui n'est pas le cycle en cours (‹ › dans l'Accueil), le **+** enregistre le mouvement **dans ce cycle**, avec l'étiquette « Cycle du … » (touchez-la pour la retirer). Sa date reste celle du jour : le compte courant et les livrets bougent au bon moment. Exemple : la **paie de décembre reçue le 15** se saisit sur le cycle suivant (ou Salaire › Cycle suivant) : le compte courant monte tout de suite, elle devient le revenu de ce cycle (« reçue le 15/12 »), et le disponible du cycle en cours ne bouge pas (« … pour le cycle suivant » sous le compte courant). L'épargne virée dessus avant le 25 compte aussi dans le cycle suivant.
- Une **vibration** courte confirme un enregistrement, une charge cochée ou un geste (téléphones Android ; iPhone avec iOS 18 ou plus récent).
- Enveloppes, catégories et comptes s'affichent en grille de logos. **Appui long** sur un logo : les logos bougent, faites-les glisser pour changer l'ordre (enregistré aussitôt, valable partout), puis **Terminé**.
- **Appui long dans les listes** : sur une enveloppe (Accueil ou Budget) ou un compte (Comptes), la ligne se soulève ; faites-la glisser puis relâchez. Dans Catégories d'entrées, attrapez la poignée ⠿.
- Logos : plus de 100 logos classés par thème, avec recherche (resto, loyer, livret…). Le logo et la **couleur** d'une enveloppe (logo, jauge, mouvements et graphiques) se changent dans Budget en touchant son logo ; ceux d'une catégorie d'entrée dans Réglages ; ceux d'un compte dans sa fiche (**Plus de logos…**).
- **Virement** : choisissez le compte de départ et d'arrivée. Du compte courant vers un livret ou DEGIRO, c'est de l'épargne du cycle (enveloppe Épargne ou Investissements) ; d'un livret vers le compte courant, de l'épargne reprise ; entre deux comptes d'épargne, seuls les soldes changent.
- **⚠ orange sur le compte courant** : le disponible du cycle dépasse ce qui est vraiment libre sur le compte (mouvement oublié ou solde à mettre à jour).
- Une entrée a une **catégorie** (remboursement mutuelle, remboursement d'un proche, vente, prime, cadeau…) pour savoir d'où vient l'argent. Elle peut aussi être **déduite d'une enveloppe** : un remboursement de mutuelle redonne le montant à l'enveloppe Santé, et un ami qui rembourse sa part du resto le redonne à Restaurants. Sans enveloppe, l'argent s'ajoute simplement au reste du cycle (vente, prime…).
- Les catégories d'entrées et leur enveloppe par défaut se règlent dans **Réglages › Catégories d'entrées**.
- Touchez un mouvement pour le modifier ou le supprimer.
- **Page d'une enveloppe** : touchez une enveloppe (dépenses ou épargne) pour ouvrir sa page, sur la période choisie dans l'Accueil (‹ › pour changer de période) : la jauge (dépensé / prévu / remboursé, reste et reste par jour sur le cycle en cours), le bouton **+ Dépense** (ou **+ Versement** pour l'épargne) avec l'enveloppe déjà choisie, puis le détail **jour par jour** : une barre par jour, le trait pointillé indiquant le rythme prévu, et les mouvements regroupés par jour (total net de chaque jour). Touchez une barre pour aller à ce jour. Au-delà de 62 jours (vue Plusieurs), le détail passe semaine par semaine.
- **Provisions** (Budget › **+ Provision**, ou Type « Provision » sur une enveloppe existante) : pour les dépenses annuelles prévues (entretien de la voiture ou de la moto, assurances, cadeaux, vacances, santé, maison…).
  - Un **budget par an** ; la cotisation de chaque cycle (budget ÷ 12) est réservée dès le début du cycle et prise en compte dans le montant par jour, comme une charge, mais pas dans l'objectif d'épargne.
  - La **cagnotte** grossit à chaque cycle. Les dépenses de la provision y sont prises : elles ne touchent ni au budget du cycle ni au montant par jour. Si une dépense dépasse la cagnotte, elle passe en négatif et remonte avec les cotisations suivantes.
  - **Où est l'argent**, au choix pour chaque provision : réservé sur le **compte courant**, ou sur un **livret** (l'Accueil propose alors « Virer … » chaque cycle, et les dépenses de la provision sont payées depuis ce livret).
  - L'année va de **janvier à décembre**. Au 1er janvier, ce qui reste est reporté jusqu'au **plafond** saisi ; le surplus est à virer en épargne. Champ facultatif **Déjà de côté** pour démarrer la cagnotte.
  - **Échéances** connues (assurance en mars, contrôle technique…), chaque année à la même date : une alerte prévient si la cagnotte ne suffira pas.
  - **Modèles** à la création (Entretien véhicule, Assurances annuelles, Cadeaux, Vacances, Santé, Maison). Une enveloppe existante passée en provision garde tout son historique, et l'appli propose un budget d'après les 12 derniers mois.
  - Accueil : bloc **Provisions** (cagnotte, dépensé dans l'année sur le budget, alerte d'échéance) ; touchez une provision pour sa page (dépenses, cagnotte, échéances, Réglages). Un nouveau budget s'applique à partir des cycles suivants, sans réécrire les cotisations passées.
  - **Bilan de janvier** (Budget, jusqu'à fin février) : dépensé l'an dernier dans chaque provision, nouveau budget proposé (« Mettre … », « Tout appliquer »).
- Le **revenu du cycle** reprend le revenu habituel défini dans **Budget**. Modifiez-le sur un cycle (vue Cycle, case « Revenu du cycle ») pour une prime, un salaire différent, etc. Une paie saisie dans **Salaire** devient le revenu de son cycle, à sa date.
- Les enveloppes de type **Épargne** (virements vers l'épargne ou les placements) comptent dans les sorties, mais pas dans le « reste par jour ». Mettre plus que prévu y est une bonne nouvelle : la barre reste bleue, avec ✓.
- Une dépense saisie dans une enveloppe **Épargne** propose **Vers le compte** (Livret A, PEL, PEA…) : elle devient un virement depuis le compte courant, comptée dans cette enveloppe, et le solde du compte monte aussitôt. Choisir « Aucun compte suivi » la garde comme dépense d'épargne.

**Budget (montants prévus)**
- Fixez le **revenu habituel** et le montant prévu de chaque enveloppe ; en haut : total prévu, part de dépenses et d'épargne, et ce qui reste **non affecté**.
- Sous chaque enveloppe, la **moyenne** de ce que vous y avez mis sur les 12 derniers cycles terminés (remboursements déduits). **Mettre X €** reprend cette moyenne arrondie à 5 €, **Remplir avec les moyennes** le fait pour toutes les enveloppes.
- Par défaut, les dépenses exceptionnelles (900 € et plus) sont ignorées dans les moyennes, sauf pour l'épargne.
- **Budget proposé** : une enveloppe dépassée au moins 3 cycles sur 4 reçoit une proposition (la moyenne arrondie), une enveloppe vide depuis 3 cycles une proposition à 0 € ; **Appliquer** ou ✕ pour ne plus la proposer.
- **Avec une IA** (ouvert à toutes les IA) :
  - **Copier pour une IA** : un résumé en texte simple (cycle, revenu, disponible, enveloppes avec la moyenne des 3 derniers cycles, provisions, charges, comptes, objectifs, crédits), suivi d'une consigne de format de réponse.
  - **Modèle pour une IA** : la consigne seule, à coller avec sa demande (« fais-moi un budget pour 2 000 € de salaire »). Au premier lancement, l'Accueil propose **Créer mon budget avec une IA**.
  - **Coller depuis une IA**, puis **Lire** : l'appli reconnaît les lignes `SALAIRE: 2400`, `JOUR DE PAIE: 25`, `ENVELOPPE: Courses = 250`, `ÉPARGNE: Livret A = 300`, `PROVISION: Entretien voiture = 600 par an`, `CHARGE: Netflix = 13,49 le 5`, `SOLDE: Livret A = 6652`, `OBJECTIF: Apport = 20000 pour 2028-06`, `DÉPENSE: 2026-11-18 | 12,50 | Courses | Boulangerie` (et, à défaut, `Courses : 230 €` comme une enveloppe). Un aperçu montre chaque changement (« Courses 230 → 250 € »), à décocher si besoin, puis **Appliquer** ; une dépense déjà présente n'est pas ajoutée deux fois ; **Annuler** rétablit tout.

**Comptes**
- En haut : le **patrimoine suivi** (net des crédits) et trois niveaux : **Liquidités** (compte courant, espèces, livrets disponibles), **Placements** (PEL, PEA, comptes titres, crypto, DEGIRO) et **Biens** nets des crédits. Les liquidités passent en rouge sous le **seuil de sécurité** (Réglages › Patrimoine & épargne ; 3 mois de dépenses proposés).
- Comptes **classés par nature** (compte courant, épargne, épargne logement, comptes titres & PEA, trading & crypto, espèces) avec un sous-total par groupe, et un **camembert** de la répartition, par nature ou par compte.
- Touchez un compte pour modifier son solde (et sa date), sa nature, son niveau (**Liquidités** ou **Placements**, d'après sa nature par défaut), son objectif, sa **couleur** et son **logo**. Sa fiche montre aussi son **historique** : virements et dépenses payées depuis ce compte (touchez une ligne pour la modifier).
- **Biens** (**+ Bien**) : immobilier, véhicule, objet… avec prix d'achat, date, **valeur estimée** et évolution par an (+1 % proposé pour l'immobilier, −12 % pour un véhicule). La valeur du jour et la plus ou moins-value s'affichent ; corrigez l'estimation quand vous voulez. L'argent mis dans un bien (virement vers le bien) compte comme un placement, pas comme une dépense ; les frais de notaire et d'agence restent des dépenses.
- **Crédits** (**+ Crédit**, ou Réglages › Crédits) : montant emprunté, taux, durée, première mensualité, assurance (€ par mois ou % par an), charge à cocher (créée automatiquement), compte prélevé, bien financé. La page Comptes affiche pour chacun le restant dû et une **jauge** du capital remboursé, qui avance à chaque mensualité cochée dans les charges, ainsi que le **taux d'endettement** (repère de 35 %). À chaque mensualité cochée, le **capital** compte comme de l'épargne (« Capital remboursé ») et les **intérêts et l'assurance** comme des dépenses.
- Fiche d'un crédit : restant dû, mensualité, mensualités restantes, date de fin, intérêts restants ; **simulateur de remboursement anticipé** (montant, réduire la durée ou la mensualité → nouvelle fin ou nouvelle mensualité, intérêts économisés). **Enregistrer** crée le virement depuis le compte choisi ; la charge suit la nouvelle mensualité. Un virement vers le crédit depuis la saisie est aussi un remboursement anticipé (durée réduite).
- **Compte courant** : recopiez de temps en temps le solde affiché par votre banque, avec sa date. Entre deux mises à jour, l'appli l'estime : solde enregistré + salaires (au jour de paie) et entrées − dépenses et virements saisis depuis. Une dépense oubliée crée un écart, corrigé à la mise à jour suivante.
- Le portefeuille DEGIRO (positions + marge libre) apparaît dans les comptes titres. Le patrimoine suivi additionne tout.
- **Mouvements des comptes** (en bas de la page) : tous les virements entre comptes et les dépenses payées depuis un compte, du plus récent au plus ancien, groupés par mois, y compris les virements d'épargne arrivés par l'import bancaire (« Virement vers Livret A »). Les pastilles filtrent sur un compte : entrées en + , sorties en −, avec le total. Touchez une ligne pour la modifier.

**Marge libre DEGIRO**
- Dans Portefeuille, la ligne « Marge libre » indique l'argent posé sur DEGIRO mais pas encore investi. Elle compte dans le patrimoine, pas dans la performance, et le bouton « Répartir ma marge libre » la propose comme apport à répartir.
- Mise à jour par l'import DEGIRO (ligne de liquidités), par une ligne « MARGE LIBRE » dans l'onglet Portefeuille du tableau privé (montant en colonne Montant investi), ou à la main.

**Apparence** : Réglages › Apparence, thème automatique (suit l'appareil), clair ou sombre.

**Bilan**
- Choisissez la période comme sur l'Accueil : **Jour**, **Semaine**, **Cycle** ou **Plusieurs** (3, 6, 12 cycles, **Tout**, ou **Dates…** sur un calendrier), puis ‹ ›.
- **Jour**, **Semaine**, **Cycle** : une barre par période (14 derniers jours, 12 dernières semaines, 12 derniers cycles), la période choisie surlignée ; ‹ › ou toucher une barre change la période choisie. Les chiffres, les enveloppes et les entrées sont ceux de la période choisie ; les moyennes portent sur les périodes du graphique.
- **Plusieurs** : une barre par cycle ; **Dates…** : par jour, par semaine ou par cycle selon la durée.
- Toucher une enveloppe (liste, ou « Détail › » sous la répartition) ou une catégorie d'entrées ouvre son détail sur la même période ; ‹ (ou glisser depuis le bord gauche) ramène au Bilan. Dans Budget, « Détail › » sous chaque enveloppe.
- **Dépenses** = sorties hors virements vers l'épargne et les placements. **Épargne** = revenus − dépenses sur un cycle ou plus ; sur un jour ou une semaine, c'est l'épargne virée. Revenus = salaires des paies tombées dans la période + autres entrées.
- Les moyennes s'écrivent « Moyenne : montant / cycle » (ou / jour).
- **Touchez une barre** : une bulle affiche les montants exacts, avec **Voir ›** qui ouvre ce jour, cette semaine ou ce cycle dans l'Accueil. **Chiffres** affiche les mêmes montants en tableau.
- **Trajectoire** (bas de la page) : le patrimoine (tous les comptes) depuis votre premier mouvement, puis sa projection.
  - **Passé** : patrimoine d'aujourd'hui moins ce que le budget a ajouté depuis chaque date (salaires + entrées − dépenses ; virements et épargne ne changent rien) et moins les gains du portefeuille (historique des valeurs).
  - **Prévu** (pointillés) : où vous devriez être d'après l'épargne prévue et le scénario médian, depuis le départ. « Prévu à ce jour » donne l'avance ou le retard.
  - **Projection** : chaque mois, chaque famille (livrets réglementés, livrets bancaires, épargne logement, PEA, compte-titres, assurance vie, crypto) rapporte son rendement et reçoit sa part de l'épargne. Ligne = scénario médian, zone = prudent → optimiste.
  - **Impôts** : déduits chaque année pour les livrets et le PEL ; sur les gains, à la sortie, pour PEA, compte-titres, assurance vie et crypto. Les montants sont nets.
  - **€ courants / € d'aujourd'hui** : bascule pour retirer l'inflation (passé réévalué, futur ramené au pouvoir d'achat d'aujourd'hui). Curseur : horizon de 1 à 40 ans.
  - **Hypothèses** : épargne par mois (prévue, réelle = médiane des 6 derniers cycles, ou autre), inflation, et pour chaque famille : part de l'épargne (d'après vos virements des 6 derniers cycles, modifiable), rendements prudent / médian / optimiste, impôt. Valeurs par défaut au 24/11/2026 : Livret A et LDDS 1,7 %, PEL 2 % brut (ouvert en 2026), flat tax 31,4 %, PEA après 5 ans 18,6 %, PEL et assurance vie 17,2 %, inflation 2 % par an (long terme ; l'Insee mesurait 3,4 % sur un an en octobre 2026), actions 2 / 5 / 8 %. Ce sont des repères, pas des prévisions.

**Importer un historique (Excel / CSV)**
1. **Réglages** → **Importer un historique** → **Choisir le fichier**.
2. L'appli reconnaît les colonnes (date, catégorie, montant, commentaire) et les feuilles **Dépenses**, **Revenus** et **Transferts**. Tout reste modifiable.
3. Pour chaque catégorie du fichier, choisissez une enveloppe existante, créez-en une du même nom, ou « Ne pas importer ». Les transferts depuis le compte courant deviennent des virements vers l'épargne ou les placements ; les retraits viennent en déduction. Les salaires deviennent le revenu de leur cycle.
4. **Importer**. Les mouvements sont ajoutés sans rien écraser ; ceux déjà présents sont ignorés (importer deux fois le même fichier ne crée pas de doublons).
5. Par défaut, seuls les mouvements **antérieurs** à votre premier mouvement saisi dans l'appli sont importés, pour éviter les doubles saisies. Videz la case « Importer jusqu'au » pour tout importer.
6. En cas d'erreur : **Annuler cet import** retire tout ce que le dernier import a ajouté.

Vos choix de catégories sont mémorisés pour les imports suivants. Les enveloppes sans budget ni mouvement sur un cycle sont masquées dans l'Accueil.

**Investissements (DEGIRO)**
1. Sur le site DEGIRO : **Portefeuille** → **Exporter** → **CSV**.
2. Pour le montant investi et les plus-values : export des **Transactions** en CSV, sur une période qui part de l'ouverture du compte.
3. Dans l'appli, **Choisir les fichiers** : un aperçu s'affiche, avec la classe de chaque ligne modifiable avant validation.
4. Pour actualiser les valeurs, réimportez l'export Portefeuille. Les lignes sont reconnues par leur ISIN.
5. L'export Transactions alimente aussi le **journal des opérations** (aperçu dans **Opérations**, ajouté à la validation).

**Journal des opérations (Portefeuille › Opérations)**
- Une opération : date, compte (DEGIRO = les lignes du portefeuille ; PEA, Trade Republic, Kraken… = vos comptes titres et crypto), type (Achat, Vente, Dividende, Intérêts, Frais, Versement, Retrait), titre, symbole, ISIN, quantité, prix, montant, frais.
- **Mise à jour automatique** : une opération plus récente que le dernier état connu d'une ligne (import, onglet Portefeuille, quantité corrigée à la main) met à jour la ligne : achat = quantité et prix de revient en plus (nouvelle ligne si le titre est nouveau), vente = quantité en moins et sa part du coût. Pour DEGIRO, la marge libre suit (achat −, vente +, dividende +, frais −). Pour les autres comptes, les achats et ventes mettent à jour les **lignes du compte** et son reste ; dividendes, intérêts et frais changent le reste. Les versements et retraits passent déjà par les virements.
- Une opération plus ancienne que cet état ne change rien : elle sert à l'historique et aux calculs (plus-values réalisées, dividendes).
- **Plus-values réalisées** : prix de revient moyen pondéré, frais d'achat compris ; la vente retire sa part du coût. Chiffres : plus-values réalisées, dividendes et intérêts, frais, montant versé, depuis le début et sur l'année.
- **Positions** des autres comptes d'après le journal : quantité, prix de revient (PRU), valeur au cours en direct si le symbole est dans le tableau des cours, plus-value latente.
- **Importer un relevé** : choisissez le compte puis un CSV ou Excel du courtier. Colonnes reconnues par leur titre (date, type ou description, titre, ISIN, symbole, quantité, cours, montant ou total, frais, devise). Aperçu avant ajout ; une opération déjà présente est ignorée.
- Modifier ou supprimer une opération annule d'abord son effet sur la ligne, la marge libre ou le solde.

**Cours en direct (Google Sheets)**

Les services de cours gratuits ne couvrent que les actions américaines. L'appli passe donc par la fonction `GOOGLEFINANCE` de Google Sheets, gratuite et valable pour toutes les places (New York, Paris, Varsovie, Londres…), avec un différé d'environ 20 minutes.

1. Rubrique **Portefeuille** : pour chaque ligne, indiquez la **quantité** (remplie automatiquement par l'import DEGIRO) et le **symbole** Google Finance, au format `PLACE:CODE` :

   | Exemple | Symbole |
   |---|---|
   | Apple (Nasdaq) | `NASDAQ:AAPL` |
   | LVMH (Paris) | `EPA:MC` |
   | Siemens (Francfort Xetra) | `ETR:SIE` |
   | PKO BP (Varsovie) | `WSE:PKO` |

   Pour trouver un symbole, cherchez la valeur sur <https://www.google.com/finance> : il s'affiche à côté du nom (par exemple `MC · EPA`, à écrire `EPA:MC`).
2. **Réglages** → **Cours en direct** → **Copier les lignes pour Google Sheets**.
3. Ouvrez un nouveau tableau (<https://sheets.new>), cliquez sur la case **A1** et collez. La colonne « Cours » se remplit toute seule.
4. Dans Google Sheets : **Fichier** → **Partager** → **Publier sur le Web** → choisissez la feuille et le format **Valeurs séparées par des virgules (.csv)** → **Publier**. Copiez le lien.
5. Dans l'appli, collez ce lien dans **Lien du tableau publié**.

Les cours s'actualisent à l'ouverture de l'appli, puis toutes les 5 minutes tant qu'elle est ouverte (bouton **Actualiser** dans Portefeuille). Une ligne passe « en direct » quand elle a une quantité et un cours ; sinon, elle garde sa valeur saisie ou importée.

- **Nouvelle valeur plus tard** : indiquez son symbole, recopiez les lignes et recollez-les en A1 du même tableau. Le lien publié ne change pas.
- La colonne **Devise** est devinée d'après la place (`NASDAQ` donne USD, `EPA` EUR, `WSE` PLN, `LON` pence…). Corrigez-la dans le tableau si besoin.
- Si une case affiche `#N/A` dans le tableau, le symbole n'est pas reconnu par Google Finance.
- Lors des imports DEGIRO suivants, le symbole est retrouvé automatiquement grâce à l'ISIN présent dans le tableau.

**Conjoncture (OCDE)**
- Le PIB réel (variation sur un trimestre) et l'inflation (sur un an) de 10 pays sont lus directement auprès de l'OCDE, une fois par jour ou avec le bouton **Actualiser**.
- **Tendance** compare au chiffre précédent (accélération ou ralentissement) ; **Absolu** regarde si la croissance ou l'inflation sont positives.
- Le pays choisi sert aussi au rééquilibrage (classes historiquement favorisées) et au calcul « après inflation » du portefeuille. C'est un repère, pas un conseil en investissement.
- Les données publiées ont souvent 1 à 3 mois de décalage avec l'actualité.

**Google Sheets privé (rempli par Claude)**

Un tableau de votre Google Drive, avec cinq onglets, que Claude remplit à partir de vos captures (relevé bancaire, ticket, confirmation DEGIRO, Trade Republic…) :

| Onglet | Colonnes | Effet dans l'appli |
|---|---|---|
| Mouvements | ID, Date, Type (Dépense / Entrée / Virement), Montant, Enveloppe, Catégorie (entrées), Libellé, De, Vers (virements), Compte, Cycle (facultatifs) | Ajout des mouvements, sans doublons grâce à l'ID. Un virement (ou une dépense « Virement vers Livret A ») devient un vrai virement : le solde du compte d'arrivée suit, sauf s'il a été relevé après. **Compte** : compte d'où part une dépense (Livret A, Espèces… ; vide = compte courant). **Cycle** (AAAA-MM ou une date du cycle) : cycle où le mouvement compte, par exemple une paie (catégorie Salaire) reçue en avance. Une ligne corrigée dans le tableau est corrigée dans l'appli ; une modification faite dans l'appli est gardée. |
| Budget | Enveloppe, Prévu, Type (Dépense / Épargne / Provision) | Montants prévus. Pour une provision, « Prévu » est la cotisation par cycle (budget annuel ÷ 12) ; une provision reste une provision même si la ligne dit « Dépense ». La première fois, l'appli demande votre accord ; ensuite, chaque changement du tableau s'applique avec « Annuler ». |
| Portefeuille | Symbole, Quantité, Montant investi, Classe, ISIN, Nom, Compte (facultatif) | Sans compte (ou DEGIRO) : quantités et coût des lignes DEGIRO du même symbole ou ISIN ; une valeur absente est ajoutée dans la classe indiquée. Avec un compte (PEA, Trade Republic…) : les lignes de ce compte, remplacées en bloc ; une ligne « LIQUIDITES » donne son reste. |
| Soldes | Compte, Solde, Date, Couleur, Icône, Remarque, Nature | « Compte courant » (ou CCP) met à jour le solde réel du compte courant ; « Degiro », la couleur du portefeuille ; les autres lignes, les comptes du même nom (créés s'ils manquent), avec leur nature, couleur et logo. Nature **Bien** : valeur estimée du bien du même nom (créé s'il manque). Un solde plus ancien que celui saisi dans l'appli est ignoré. |
| Crédits (facultatif) | Nom, Emprunté, Taux, Durée (mois), Première mensualité, Assurance (€/mois), Charge | Crédit du même nom créé ou mis à jour (la charge à cocher est reconnue par son nom). |
| Transactions | ID, Date, Compte (DEGIRO, PEA, Trade Republic…), Type (Achat / Vente / Dividende / Intérêts / Frais / Versement / Retrait), Nom, Symbole, ISIN, Quantité, Prix, Montant (€), Frais (€) | Ajout au journal des opérations, sans doublons grâce à l'ID ; une opération plus récente que l'état du portefeuille met la ligne à jour. Avec cet onglet, ne pas modifier aussi la quantité dans l'onglet Portefeuille (l'appli s'en charge). Dividende : montant net, négatif pour une retenue d'impôt. |

L'appli lit ces cinq onglets avec votre compte Google et n'y écrit jamais. Le tableau n'est pas publié et reste visible par vous seul. Les cours, eux, viennent toujours du tableau « Cours en direct ».

*Copie des données de l'appli (pour que Claude voie vos saisies)*

L'appli recopie aussi ses propres données dans six onglets qu'elle crée et réécrit entièrement à chaque envoi :

| Onglet | Contenu |
|---|---|
| Appli · Infos | Date et appareil du dernier envoi, version, cycle en cours, jour de paie, revenu habituel |
| Appli · Mouvements | Tous les mouvements (dépenses, entrées, virements), du plus récent au plus ancien, avec enveloppe, catégorie, comptes (dont le compte d'une dépense), cycle où le mouvement compte, origine (Appli, Tableau (Claude), Import bancaire) et note (dépense sur l'épargne, remboursement anticipé) |
| Appli · Budget | Budget du cycle en cours : prévu, dépensé, remboursé et reste par enveloppe, puis les totaux |
| Appli · Comptes | Compte courant (estimé), comptes d'épargne avec objectif et niveau, marge libre DEGIRO, valeur du portefeuille, biens (valeur du jour), crédits (restant dû), puis patrimoine, liquidités, placements et biens nets |
| Appli · Portefeuille | Chaque ligne : quantité, montant investi, valeur, cours, plus-value |
| Appli · Opérations | Journal des opérations (compte, type, titre, quantité, prix, montant, frais, plus-value réalisée, origine), puis les positions des autres comptes |

- L'envoi est automatique quelques secondes après chaque changement, tant que la connexion Google est active (environ une heure après **↻ Google Sheets**).
- Ensuite, un **point orange** sur **↻ Google Sheets** signale des changements pas encore envoyés : touchez-le avant d'écrire à Claude, il récupère et envoie.
- Inutile de modifier ces onglets à la main : ils sont réécrits au prochain envoi.
- À désactiver dans **Réglages** → **Google Sheets privé** → **Copier mes données dans le tableau**.

*Mise en place (une seule fois)*
1. Sur <https://console.cloud.google.com>, choisissez le projet de votre Firebase (menu en haut de la page).
2. **API et services** → **Bibliothèque** → **Google Sheets API** → **Activer**.
3. **Google Auth Platform** (ou **Écran de consentement OAuth**) → **Commencer** : nom de l'appli, votre e-mail, public **Externe** → Créer. Puis **Audience** → **Utilisateurs test** → ajoutez votre adresse Gmail.
4. **Clients** → **Créer un client** → type **Application Web** → **Origines JavaScript autorisées** : l'adresse de l'appli sans le chemin (par exemple `https://votre-nom.github.io`) → **Créer**. Copiez l'**ID client**.
5. Dans l'appli : **Réglages** → **Google Sheets privé** → collez l'ID client et le lien du tableau → **Se connecter et synchroniser**. Choisissez le compte Google qui possède le tableau. Google affiche « Google n'a pas validé cette application » : c'est normal pour une appli personnelle, touchez **Continuer**.

*Au quotidien*
- Le bouton **↻ Google Sheets** (Accueil, en face de « Mouvements ») récupère les nouveautés et envoie vos données. La connexion dure environ une heure ; pendant ce temps, l'appli vérifie aussi toute seule toutes les 5 minutes.
- Une récupération sur un seul appareil suffit : les autres reçoivent les données par la synchronisation Firebase. Si la fenêtre de connexion Google ne s'ouvre pas sur le téléphone, faites-le depuis le PC.
- L'appli n'écrit que dans les onglets « Appli · … », jamais dans ceux que remplit Claude.

**Sauvegarde**
Réglages → **Exporter** crée un fichier `.json`. Gardez-en une copie de temps en temps, même avec la synchronisation.
- **Sauvegardes automatiques** : une copie par semaine sur l'appareil (les 4 dernières) ; **Revenir** rétablit l'état de ce jour-là.
- **Corbeille** : un mouvement supprimé (fiche, balayage ou sélection) y reste 30 jours ; ↺ le remet, avec ses effets sur les soldes des comptes.

**Cycle de paie (Réglages › Cycle de paie)**
- **D'une paie à l'autre** ou **Mois (1er → fin)**. En mois calendaire, indiquez le jour de paie et si la paie du mois est versée **le mois d'avant** (ex. le 25 pour le mois suivant : elle est réservée au mois suivant dès son arrivée) ou **dans le mois** (avant son arrivée, elle compte déjà dans le disponible).
- **Week-end ou jour férié** : **Avancer** au jour ouvré d'avant, **Reculer** au jour ouvré d'après, ou **Rien**. Les jours fériés français sont pris en compte, y compris lundi de Pâques, Ascension et lundi de Pentecôte. Les trois prochaines paies sont affichées.
- **Exceptions** : **Une fois** (ex. paie de décembre 2026 le 15 : le cycle d'avant finit le 14) ou **Chaque année** (ex. chaque décembre le 18, avancé ou reculé si besoin). Depuis l'Accueil, **Modifier** à côté des dates du cycle ouvre l'exception de ce cycle.
- **Primes** (13e mois…) : nom, mois et montant, chaque année. La prime s'ajoute au revenu du cycle ; à son arrivée, l'Accueil demande **reçue ?** (**Oui**, ou un autre montant, 0 si elle n'est pas venue). **Budget du cycle** : elle augmente le disponible ; **Épargne** : elle s'ajoute à l'épargne à virer, le disponible ne change pas.

**Calendrier (Accueil, bloc Charges ; le mois entier en touchant la semaine)**
- Les jours avec des pastilles : paie (vert), charges (orange), échéances des provisions (violet), mensualités (bleu), rappels (jaune), dépenses prévues (rose) ; jours fériés et week-ends en gris.
- Sur le cycle en cours, une barre de couleur sous chaque jour donne le **solde du compte courant** : réel les jours passés, puis prévu (montant par jour, charges et échéances déduits, épargne encore à virer comptée aujourd'hui). Vert, orange si bas, rouge sous zéro. En haut : **point bas** et sa date. Touchez un jour pour le solde prévu et ce qui passe.
- Dans le calendrier du mois, toucher un jour : **+ Dépense prévue** ou **+ Rappel** (fin d'essai gratuit, fin de garantie ou autre), avec une alerte 7 jours avant sur l'Accueil.
- **Charges** : coût de toutes les charges sur l'année, et **↑** quand une charge a coûté plus cher que la fois d'avant (aussi sur l'Accueil). Un solde du compte courant vieux de plus de 14 jours est signalé ; le toucher ouvre sa fiche.

**Saisie plus rapide**
- L'appli **devine l'enveloppe** d'après le libellé (vos dépenses passées au libellé proche) : en saisie rapide, elle passe en premier, entourée ; dans le formulaire complet, elle est choisie tant que vous n'en touchez pas une autre.
- **Une phrase** dans le libellé, puis Entrée : `12,50 boulangerie hier`, `50 $ resto samedi`, `pain 3,20 12/11`, `45 resto #Vacances` (montant, date, devise et projet sont lus). Si l'enveloppe est devinée, la dépense est enregistrée tout de suite.
- **Dépense en devise** : dans le formulaire complet, choisissez la devise à côté du montant ; elle est convertie au taux de la BCE du jour, le montant d'origine reste affiché.
- **Projets** : champ **Projet** (ex. Vacances) ou `#Vacances` dans la phrase ; le Bilan donne le total de chaque projet sur toutes les enveloppes, et la recherche `#vacances` les retrouve.
- **Sélection** (case cochée en haut des mouvements) : cochez plusieurs mouvements pour changer l'enveloppe des dépenses ou les supprimer, avec Annuler.
- **Recherche** : filtres par enveloppe, période et montant minimum, avec le total des résultats.
- **Raccourcis** : appui long sur l'icône (Android) pour Nouvelle dépense / entrée / virement. Sur iPhone, un raccourci Siri « Ouvrir l'URL » vers `…/finances-app/?add=exp` ouvre la saisie, et `?q=12,50 boulangerie hier` lit directement une phrase.

**Comprendre**
- **Récap** à chaque paie (pendant 10 jours) : épargné par rapport à l'objectif, dépensé par rapport au cycle d'avant, enveloppes tenues et dépassées. En janvier et février, **Ton année** : revenus, dépenses, épargne et part des revenus, plus grosses enveloppes.
- **Projets** (bloc Épargne & placements, **+ Projet** ; les envies d'avant la 1.20 sont converties) : une provision « une fois » avec son prix, une date ou un montant par cycle, et l'argent déjà de côté ; voir Nouveautés 1.20.
- **On me doit** (Comptes) : les avances faites aux amis ; **Remboursé** enregistre l'entrée d'argent, déduite de l'enveloppe choisie.

**Comptes et placements**
- Dans la fiche d'un compte : **Verser** et **Retirer** ouvrent le virement déjà rempli ; sur un compte de placement (trading, crypto, PEA, compte-titres), **Gain / Perte** note un résultat : la valeur du compte et le patrimoine bougent, ni dépense ni revenu, visible dans l'historique et le Bilan.
- Un retrait vers le compte courant est une **reprise d'épargne** (à remettre de côté, le disponible ne bouge pas) ou, avec **Compter en revenu**, une entrée du cycle (le disponible augmente).
- **Rendement annualisé** (fiche du compte et Portefeuille › Performance) : TRI depuis le plus ancien solde connu, versements, retraits et gains compris (90 jours de recul au moins). L'ancien solde est gardé à chaque mise à jour.
- **Comparer avec un indice** : choisissez un symbole du tableau des cours (ex. un ETF MSCI World) ; son cours est noté chaque jour avec la valeur de vos placements, et la comparaison s'affiche après 30 jours.
- **Dividendes et intérêts** par mois sur 12 mois (Portefeuille › Opérations), avec ce qui est attendu d'ici 3 mois d'après l'an dernier.
- **Capacité d'emprunt** (Comptes et Réglages › Crédits) : revenus nets (moyenne de 6 mois), apport (épargne au-delà du seuil de sécurité), durée, taux (moyennes de novembre 2026 : 3,7 % sur 20 ans, 3,8 % sur 25 ans), assurance, 35 % d'endettement et frais de notaire, tous modifiables : budget d'achat, prêt possible, mensualité, crédits en cours, reste à vivre. **Fiche pour la banque** : revenus, charges, crédits, reste à vivre, épargne, patrimoine et projet sur une page, **Exporter en PDF**.

**Confort**
- **Mode discret** : toucher deux fois le titre en haut (ou Réglages › Apparence) floute tous les montants ; l'œil barré en haut les réaffiche.
- **Verrouillage** (Réglages › Apparence) : Face ID, empreinte ou code de l'appareil à l'ouverture et après une minute en arrière-plan. Propre à chaque appareil ; les données restent sur l'appareil comme avant, le verrou évite seulement qu'on ouvre l'appli à votre place.
- **Sur PC** (écran large), l'Accueil passe en deux colonnes.
- Un chiffre n'est jamais séparé de son unité (€, k€, %, j, ans) en fin de ligne, et les bulles des graphiques prennent la largeur de leur texte.

**Bilan : répartition des dépenses**
- Sur la période choisie, la part de chaque enveloppe de dépenses en **camembert** ou en **barres** : les 7 plus grosses, le reste regroupé dans « Autres ». Touchez une enveloppe pour voir son montant et sa moyenne par cycle. Les dépenses payées depuis l'épargne y sont à part, dans une teinte plus claire de l'enveloppe (« + … sur l'épargne » sous les dépenses).
- **Trajectoire du patrimoine** : l'épargne par mois vient de l'**objectif d'épargne** fixe (Réglages › Patrimoine & épargne, ou directement en touchant la case « Épargne / mois » sous le graphique) ; sans objectif, du total des enveloppes d'épargne. « Réelle » et « Autre » restent possibles. Les biens suivent leur évolution, les crédits sont déduits.

**Réglages et personnalisation**
- Les Réglages sont une liste de rubriques ; chacune s'ouvre sur sa page (‹ Réglages pour revenir).
- **Réglages › Personnalisation** : ordre des blocs de l'Accueil, ordre du menu, ordre des enveloppes, et blocs ou rubriques à masquer (👁). Rien ne change avant **Enregistrer** ; **Annuler** abandonne, **Réinitialiser** remet l'ordre d'origine (à enregistrer ensuite). Accueil et Réglages restent toujours dans le menu.

**Nouveautés 1.22**
- **Charges annuelles** : dans la fiche d'une charge, **Chaque mois** (par défaut) ou **Chaque année** avec le mois et le jour. Une charge annuelle ne compte que dans le cycle qui contient sa date : elle y est réservée dans le disponible, se coche comme les autres et s'ajoute au « Prévu » de l'enveloppe Charges de ce cycle (le 29 février tombe le 28 les autres années).
- **Page Charges** : date de chaque charge (« 15 déc. »), badge « annuelle », annuelles des autres cycles listées avec leur date ; en bas, total mensuel, annuelles ramenées au mois et vrai coût par mois.
- **Onglet « Appli · Budget »** du tableau : colonne Fréquence, et liste des charges annuelles (date, montant, par mois).
- **Accueil** : la ligne « Compte courant » ne montre que le montant ; il passe en orange quand le solde date de plus de 14 jours (un toucher pour le mettre à jour).
- Les charges mensuelles déjà saisies ne changent pas.

**Nouveautés 1.21.2**
- **Remboursement d'un proche** (ou d'un achat, de la mutuelle) : dans + › Entrée, toucher la catégorie demande « Déduire de » : les enveloppes (devinée d'après le libellé ou dernière utilisée en premier) ou « Aucune : argent en plus ». Dans le formulaire complet, « Effet sur le budget » est affiché directement.
- **Solde d'un compte** : la fiche montre la valeur d'aujourd'hui, mouvements compris, à la date du jour ; taper le vrai solde donne le bon montant (l'écart va dans l'historique : ajustement, gain / perte…). Choisir une autre date affiche la valeur à cette date.
- **Onglet Budget du tableau** : la colonne **Cycle** (D) est lue ; changer seulement le cycle d'une ligne est pris en compte.
- **Réglages › Personnalisation** sur téléphone : Enregistrer / Annuler au-dessus de la barre du bas.

**Nouveautés 1.21.1**
- **Provisions** (Budget › Provisions et Accueil) : à droite de chaque projet, ce qu'il reste à mettre de côté **par cycle** pour être prêt à la date (« 1 250 €/cycle », « dès 15/12 » quand la cotisation commence au prochain cycle) ; ✓ quand l'objectif est atteint. En tête : « X € ce cycle / Y € ensuite ».

**Nouveautés 1.21**
- **Montant prévu « ce cycle seulement »** : Budget › une enveloppe › **Tous les cycles / Ce cycle seulement**. Un nouveau montant « tous les cycles » vaut à partir du cycle en cours : les cycles passés gardent leur montant. Dans l'onglet Budget du tableau Google, une colonne **Cycle** (« ce cycle », ou une date / AAAA-MM) fait de même ; vide = tous les cycles.
- **Projet compté dans l'épargne** (interrupteur, activé par défaut) : la cotisation fait partie de l'objectif d'épargne du cycle (pas en plus) et le virement de cotisation vers le livret compte dans l'épargne du cycle ; plus de double retrait sur le disponible.
- **Projet : cotisation à partir de ce cycle ou du prochain** ; « Prochain cycle » par défaut quand le projet est créé en cours de cycle. Les projets créés en cours de cycle avant la 1.21 passent au prochain cycle.
- **Date de l'acte facultative** : sans date, un bien est « à venir » et vaut ce qui a déjà été versé (plus de date du jour par défaut).
- **Reste libre** (Comptes) : pour chaque compte, solde − réservé (cagnottes des projets et provisions, reste à verser pour un bien en cours d'achat) − prévu (dépenses prévues du calendrier) ; en bas, les liquidités libres comparées au seuil de sécurité. Reste à verser pour un bien : apport à faire (coût total − crédit, ou apport choisi dans le simulateur) − déjà versé, sur le compte des derniers versements (sinon le plus gros livret).
- **Plus de couleurs** au choix pour les enveloppes, les comptes et les catégories.

**Nouveautés 1.20**
- **Montant par jour corrigé** : un retrait de l'épargne vers le compte courant (ex. clôture d'un PEL) reste « à revirer » en entier, sans se compenser avec l'épargne déjà faite en plus de l'objectif ; le disponible ne gonfle plus pendant que l'argent transite. Le reste du jour ne dépasse jamais disponible ÷ jours restants, même après un gros virement dans la journée.
- **Charges selon leurs vraies dates** : une charge compte dans le cycle autant de fois que sa date y tombe (0, 1 ou 2 fois, ex. paie de décembre avancée au 15). La page Charges indique « Pas ce cycle : … ».
- **Accueil : Charges + calendrier** dans un seul bloc. Toucher la ligne des charges : les cases à cocher. Toucher la semaine : le **calendrier du mois**, avec le détail de chaque jour (solde prévu, charges à cocher, dépenses prévues, rappels).
- **Dépenses prévues** : dans le calendrier du mois, un jour › « + Dépense prévue » (libellé, montant, compte). Réservée sur le disponible (compte courant), comptée dans le solde prévu, alerte sur l'Accueil 7 jours avant ; le jour venu, « Payée » l'enregistre.
- **Rappels** (fin d'essai, de garantie) : depuis le détail d'un jour du calendrier du mois.
- **Pastille Liq. / Plac.** en haut de l'Accueil (à la place de la date du cycle) ; la toucher ouvre le volet du patrimoine.
- **Projets** (anciennes envies) : une provision « une fois » avec un prix, une date ou un montant par cycle, et l'argent déjà de côté (compte courant ou livret). « + Projet » dans Épargne & placements ; visibles dans Budget › Provisions et sur l'Accueil ; « Acheté » quand le projet est prêt. Les envies existantes sont converties. Comptes : « dont X € réservés » sur le livret qui garde la cagnotte.
- **Camembert de Comptes** sans les biens par défaut ; « Avec les biens » pour le patrimoine entier.
- **Glisser entre les pages du bas en suivant le doigt** : la page voisine arrive à côté ; on change de page au-delà d'un tiers de l'écran ou sur un geste rapide, sinon tout revient en place.
- **Compte supprimé** : Comptes › Clôturés › « Ne plus compter » (ou dans la fiche du virement) ; « Compter à nouveau » pour revenir en arrière.
- **Simulateur de crédit** : Capacité d'emprunt › **Mon projet** (ou « Simuler » dans la fiche d'un bien). Prix, frais, apport, montant emprunté (liés), durée, taux, assurance, revenus : tout se modifie. Mensualité, coût du crédit, endettement, reste à vivre, comparatif 15 / 20 / 25 ans, mensualité visée → montant empruntable, « Créer le crédit » (fiche du crédit préremplie).
- **Trajectoire** : le crédit baisse au fil des mensualités (capital remboursé) ; la mensualité d'un crédit pas encore commencé est prise sur l'épargne du mois.

**Nouveautés 1.19.2**
- **Payer l'apport d'un bien** : + › **Virement**, choisissez le compte de départ (ex. Livret A), tapez le montant, puis touchez le bien dans **Mes biens** : c'est un apport. Frais (notaire, courtier) ou travaux : formulaire Virement (Détails), bien choisi dans **Mes biens** sous « Vers », puis Apport / Frais / Travaux.
- **Fiche d'un bien** : « Date de l'acte » (une date à venir = bien en cours d'achat). Une fois le crédit commencé : **Capital remboursé** et **À toi** (apport + capital remboursé). Le capital de chaque mensualité compte en épargne du cycle, les intérêts et l'assurance en dépenses.

**Nouveautés 1.19.1**
- **Coût total du projet** (fiche d'un bien) : prix + frais d'achat. Immobilier : **notaire** (vide = 8 % du prix dans l'ancien, 2,5 % dans le **neuf**, affiché « ≈ »), **garantie** (vide = 1 % du prêt), **dossier / courtier**, **travaux** ; autre bien : **frais** et travaux. Financement : apport versé + crédit, « Apport + crédit = coût total ✓ » ou ce qu'il manque. **+ Crédit** propose ce qui manque et une 1re échéance un mois après l'acte.
- **Avant l'acte** : la fiche affiche « Achat le … », le bien vaut ce qui a été versé et son crédit n'est pas encore une dette (Comptes › Crédits : « à l'acte le … ») : le patrimoine ne bouge pas. À la date de l'acte, le bien prend sa valeur et le crédit compte ; la trajectoire du Bilan montre cette marche (le patrimoine baisse des frais).
- **Mensualité** : la charge créée avec le crédit commence à la 1re échéance (avant, elle n'apparaît que dans la page des charges, « à partir du … »).
- **Glisser** à gauche ou à droite sur une page du bas : page suivante ou précédente (pas depuis un mouvement, une liste qui défile de côté, un graphique ou un champ). Le retour en glissant depuis le bord gauche marche aussi depuis les Réglages.

**Nouveautés 1.19**
- **Accueil en résumé** : touchez le titre d'un bloc pour le replier (retenu sur l'appareil) ; **›** ouvre la page détaillée. Enveloppes : seulement celles à 80 % et plus, **✓ N OK** montre les autres ; en haut, ce qui reste dans les enveloppes. Mouvements : les 5 derniers, **Tout afficher** pour le reste. Calendrier : la semaine du jour, **Tout le cycle** pour le reste.
- **Disponible** : la ligne **Enveloppes / Libre** dessous. Enveloppes = ce qui reste prévu dans les enveloppes de dépense ce cycle (les charges sont déjà retirées du disponible) ; Libre = l'argent prévu nulle part, en rouge s'il manque.
- **Budget** : une ligne par enveloppe (logo, nom, moyenne, montant modifiable) ; touchez-la pour ses réglages (nom, type, logo, « Mettre … », Détail, Supprimer), une seule ouverte à la fois. Barre **Non affecté** en haut, rouge au-dessus du revenu. La case des dépenses de 900 € est derrière **i** ; **Avec une IA** est replié en bas.
- **Provisions** : **Une fois** (montant et date, ex. dépôt de garantie) : la cotisation = ce qui manque ÷ cycles jusqu'à la date, **Prête ✓** quand tout est là, rangée une fois payée. **Chaque année** : la cotisation ne demande que ce qui manque pour couvrir le budget annuel (rien si la cagnotte le couvre déjà). Carte : « 7 500 € / 7 500 € pour le 11/12 ✓ » ou « dépensé 150 € / 600 € en 2026 ».
- **Saisie** : 4e volet **Placement** dans l'écran + (dernier compte utilisé en premier) : Gain, Perte, Versement, Retrait, Dividende, Frais ; Achat et Vente ouvrent le journal pour les comptes à lignes. Sous chaque compte, son solde ; dès qu'un montant est tapé, **avant → après** (rouge sous zéro). Dans le formulaire complet, devise, projet, effet sur le budget, « compter en revenu » et « pour un bien » sont derrière **Plus** (affichés d'office s'ils sont remplis).
- **Comptes** : un compte avec des mouvements se **clôture** (hors listes et patrimoine, nom et historique gardés, **Rouvrir** dans **Clôturés**). Un compte supprimé avant la 1.19 s'affiche « Compte supprimé » avec un champ pour lui redonner son nom. Toucher un gain ou une perte ouvre sa fiche (montant, date, type, compte, Supprimer). Changer un solde à la main ajoute une ligne **Ajustement** (ou Gain / Perte, Intérêts, Frais) dans l'historique, hors budget.
- **Achat d'un bien** : une dépense « Pour un bien » (proposé si le libellé parle de dépôt de garantie, apport, notaire, compromis, travaux…) devient un paiement du bien : **Apport**, **Frais** ou **Travaux**. Il ne compte pas comme une dépense du cycle, et avant la date d'achat le bien vaut ce qui a été versé (patrimoine inchangé). Fiche du bien : prix, frais, apport, crédit, « Apport + crédit = prix + frais ✓ » ou ce qu'il manque, paiements ; **+ Paiement**, **+ Crédit** (montant = ce qui manque), **Vendre** (prix encaissé, plus ou moins-value, crédit soldé). Pareil pour un véhicule ou un objet de valeur.

## Comment marche la synchronisation

- Il y a un seul document par compte. C'est le **dernier appareil qui enregistre** qui l'emporte : si vous modifiez sur deux appareils en même temps sans réseau, c'est la dernière version envoyée qui reste.
- Hors ligne, l'appli fonctionne normalement et envoie les modifications au retour du réseau.

## Mettre à jour l'appli

1. Dans GitHub : **Add file** → **Upload files** → déposez les fichiers modifiés (versions 1.2 à 1.17 : `index.html`, et `README.md` si vous voulez le guide à jour ; versions 1.18 à 1.22 : `index.html`, `manifest.webmanifest`, `sw.js` et `README.md` ; version 1.1 : `index.html`, `sw.js` et `README.md`) → **Commit changes**. GitHub remplace les anciens fichiers du même nom.
2. Attendez une minute, puis dans l'appli : **Réglages** → **Recharger l'appli**. La version affichée en bas des Réglages doit changer.
3. Si vous changez aussi les icônes ou le manifeste, augmentez le numéro `CACHE` en haut de `sw.js` (`finances-v3`, etc.).

Vos données ne sont pas touchées par une mise à jour.

## Historique des versions

- **1.22** : charges annuelles (mois et jour, comptées dans le cycle de leur date) ; ligne Compte courant de l'Accueil allégée.
- **1.21.2** : remboursement déduit d'une enveloppe depuis + › Entrée ; solde d'un compte à la date du jour ; colonne Cycle de l'onglet Budget lue ; barre de Personnalisation visible sur téléphone.
- **1.21.1** : montant à mettre de côté par cycle pour chaque projet (Budget › Provisions, Accueil).
- **1.21** : montant prévu **ce cycle seulement** (et colonne Cycle dans le tableau) ; **projet compté dans l'épargne** ; projet à partir du **prochain cycle** ; date de l'acte facultative ; **Reste libre** par compte ; plus de couleurs.
- **1.20** : montant par jour corrigé (retrait de l'épargne à revirer, plafond du jour) ; charges comptées selon leurs vraies dates ; bloc Charges + calendrier et **calendrier du mois** (charges à cocher, **dépenses prévues**, rappels) ; pastille Liq. / Plac. ; **projets** (envies converties en provisions « une fois ») ; camembert sans les biens ; glisser en suivant le doigt ; « Ne plus compter » ; **simulateur de crédit** (Mon projet) ; crédit qui baisse dans la trajectoire.
- **1.19.2** : partie **Mes biens** dans + › Virement (un toucher = apport) et sous « Vers » dans le formulaire Virement (Apport / Frais / Travaux) ; « Date de l'acte » dans la fiche d'un bien ; **capital remboursé** et **à toi** (apport + capital) dans la fiche une fois le crédit commencé.
- **1.19.1** : **coût total du projet** dans la fiche d'un bien (prix, notaire estimé à 8 % dans l'ancien ou 2,5 % dans le neuf, garantie, dossier / courtier, travaux) ; crédit d'un bien pas encore acheté compté à la date de l'acte (« à l'acte le … ») ; mensualité à partir de la 1re échéance ; « Achat le … » avant l'achat ; la trajectoire fait entrer le bien et le crédit à la date de l'acte ; **glisser** à gauche ou à droite pour changer de page du bas, retour en glissant aussi depuis les Réglages.
- **1.19** : **navigation** : barre du bas Accueil / Budget / Comptes / Bourse / Bilan, roue ⚙ pour les réglages, sous-onglets sur Budget, Comptes, Bourse et Bilan, Conjoncture dans Bourse, réglages en 4 groupes ; **Accueil en résumé** (enveloppes en alerte, 5 derniers mouvements, semaine du calendrier, blocs repliables, › vers la page détaillée) ; **Budget** en lignes courtes ; **Disponible** partagé en enveloppes / libre ; **provisions** une fois avec date, cotisation qui ne demande que ce qui manque ; **saisie** : volet Placement (gain, perte, versement, retrait, dividende, frais, achat, vente), soldes avant → après, champs rares derrière « Plus » ; **comptes** clôturés au lieu de supprimés, comptes supprimés renommables, gains et pertes modifiables, ajustement de solde dans l'historique ; **achat d'un bien** (apport, frais, travaux, crédit relié, contrôle, vente).
- **1.18** : **cycle de paie** au choix (d'une paie à l'autre ou mois calendaire), paie avancée, reculée ou inchangée un week-end ou un jour férié (fériés français, Pâques compris), exceptions pour un cycle ou chaque année, **primes** avec « reçue ? » et choix budget / épargne ; **calendrier** avec solde prévu et point bas, rappels de fin d'essai et de garantie, hausses des charges et coût par an ; **trajectoire** refaite (cartes par placement, placements simulés : assurance vie, PER, LEP, épargne salariale, SCPI, or…, périmètre liquidités / placements / biens, profils, répartition en € ou %, plafonds, vraie fiscalité, frais, événements datés, objectif, scénario B, bandeau en direct avec Annuler) ; **saisie** : enveloppe devinée, phrase, devise, projets, sélection multiple, recherche filtrée avec total, raccourcis ; **récap** de paie et de l'année, budget proposé, **envies**, **on me doit** ; **comptes** : verser / retirer, gain / perte, retrait compté en revenu, TRI, comparaison avec un indice, dividendes par mois, **capacité d'emprunt** et **fiche pour la banque** ; **avec une IA** (copier, modèle, coller avec aperçu) ; mode discret, verrouillage, corbeille, sauvegardes automatiques, Accueil en deux colonnes sur PC ; unités jamais coupées de leur chiffre.

- **1.17** : **provisions** : budget annuel, cotisation à chaque cycle réservée dans le montant par jour, cagnotte (sur le compte courant ou sur un livret) qui paie les dépenses de la provision sans toucher au budget, cagnotte négative rattrapée par les cotisations, report au 1er janvier jusqu'à un plafond, déjà de côté, échéances avec alerte, modèles, conversion d'une enveloppe existante avec budget proposé, bilan de janvier ; type « Provision » dans l'onglet Budget du tableau.
- **1.16** : **nouvel écran de saisie** (dépense, entrée, virement dans le style de la saisie express, glissé qui suit le doigt, onglets en bas, date et libellé en haut, formulaire complet remis au propre) ; **compte de la dépense** (épargne hors budget avec choix « compte dans l'objectif d'épargne », espèces dans le budget, historique du compte) ; **saisie sur le cycle affiché** et **paie reçue en avance** ; **biens** (valeur estimée, décote ou revalorisation) ; **crédits** (tableau d'amortissement, jauge liée aux mensualités cochées, capital en épargne, taux d'endettement, simulateur et remboursements anticipés) ; **patrimoine en trois niveaux** (liquidités, placements, biens) avec seuil de sécurité et menu allégé ; **objectif d'épargne fixe** pour la trajectoire ; colonnes Compte et Cycle, biens et onglet Crédits dans le tableau Google.
- **1.15** : style de la maquette dans toute l'appli (gris chauds, terre cuite pour les dépenses, indigo pour les actions, titres sans majuscules, double anneau dépensé / jours avec « avant paie », pastilles Aujourd'hui / Semaine, enveloppes en carrés pastel avec jauge fine, période dans l'en-tête) ; **comptes en direct** (lignes au cours de bourse pour PEA, Trade Republic, crypto…, mises à jour par les virements, le journal et la bourse) ; épargne saisie = virement vers le compte choisi ; fenêtres qui défilent d'un bloc avec les boutons toujours visibles ; plus de sélection de texte au toucher ; textes inutiles retirés (hypothèses, « relevé du » du compte courant) ; charges à cocher classées par date (jour prévu, sinon celui du dernier paiement).
- **1.14** : nouveau style : chiffres dans la police du texte (chiffres de même largeur), cartes plus douces, boutons et lignes plus grands ; **anneau** dépensé / temps écoulé et **pastilles Aujourd'hui / Semaine** dans l'Accueil ; **barre de période** qui reste en haut en faisant défiler ; **couleur propre à chaque enveloppe** ; **balayer un mouvement** pour le supprimer ou le dupliquer (avec Annuler) ; **tirer pour actualiser** ; **saisie express** (pavé + 4 enveloppes) ; animations légères et vibration.
- **1.13** : **journal des opérations** de placement par compte (saisie, export Transactions DEGIRO, relevés CSV ou Excel des courtiers, onglet « Transactions » du tableau rempli par Claude), qui met à jour les lignes du portefeuille, la marge libre et les soldes, avec plus-values réalisées, dividendes, frais et positions des autres comptes ; onglet « Appli · Opérations » ; **trajectoire du patrimoine** dans le Bilan (passé reconstitué depuis le premier mouvement, « Prévu à ce jour », projection à 1–40 ans en 3 scénarios, inflation, impôts, € courants ou € d'aujourd'hui, hypothèses modifiables).
- **1.12.1** : le **montant par jour ne monte plus** quand on dépense moins que prévu (l'écart est mis de côté, « X d'avance ») ; **historique des virements** entre comptes dans la page Comptes, avec un filtre par compte (virements d'épargne importés compris).
- **1.12** : **disponible et montant par jour calculés à partir du compte courant** (épargne à virer et charges à passer déduites ; montant du jour fixé le matin, reste du jour qui baisse avec les dépenses, semaine = lundi × 7) ; « Disponible » tout court ; virements d'épargne affichés en épargne et, à l'import ou depuis le tableau, créés comme de vrais virements vers le bon compte ; **détail des enveloppes et des catégories d'entrées depuis le Bilan et le Budget**, sur la même période, avec retour à l'écran d'origine ; **Bilan : une barre par période** (14 jours, 12 semaines, 12 cycles) avec la période choisie surlignée ; plus de « gros carré » dans le détail en vue Jour.
- **1.11** : **page d'une enveloppe** en touchant sa jauge (détail jour par jour avec graphique, mouvements regroupés par jour, **+ Dépense** avec l'enveloppe déjà choisie) ; **page des charges** avec les cases **À passer d'ici la paie** et le détail semaine par semaine ; **retour en glissant** depuis le bord gauche sur ces pages et dans les rubriques des Réglages ; « Disponible à dépenser » devient **Disponible** ; la ligne du détail des entrées sous le résumé est retirée.
- **1.10** : rubrique **Charges** à cocher (jauge, détail, date de paiement, montant modifiable, retard en orange, remise à zéro à la paie) ; **objectifs d'épargne datés** ; **recherche** dans les mouvements ; **calendrier** pour choisir ses dates (Accueil › Plusieurs et Bilan) ; Bilan en jour / semaine / cycle / plusieurs ; **appui long** pour réordonner enveloppes, comptes, catégories et charges dans les listes ; retour **‹ Dépense** dans Entrée et Virement ; textes raccourcis partout (séparés par des /, explications derrière **i**) ; correction de la page en double à l'ouverture du menu sur iPhone. Les charges et objectifs sont aussi recopiés dans l'onglet « Appli · Budget ».
- **1.9** : l'appli recopie ses données (mouvements, budget du cycle, comptes, portefeuille) dans des onglets « Appli · … » du Google Sheets privé, pour que Claude voie vos saisies ; envoi automatique tant que la connexion Google est active, point orange quand des changements restent à envoyer. La connexion Google demande désormais l'accès en modification.
- **1.8** : période Jour / Semaine / Cycle / Plusieurs cycles dans l'Accueil (budget du jour), trois barres revenus / dépenses / épargne, bloc Épargne & placements, mouvements par date ou par enveloppe ; répartition des dépenses en camembert ou barres dans le Bilan ; plus de 100 logos avec recherche et couleur par enveloppe ; appui long pour réorganiser les logos ; fenêtre de saisie au glissé (fermer, changer de type) ; Réglages en rubriques avec page Personnalisation ; boutons plus grands.
- **1.7** : saisie en grille de logos, virements entre comptes, comptes classés par nature avec camembert, couleurs et logos des comptes, marge libre DEGIRO, alerte disponible / compte courant, menu au glissé, thème clair / sombre.
- **1.6** : « Disponible à dépenser » (objectif d'épargne déduit) à la place de « Reste sur le cycle » ; solde du compte courant (solde réel + mouvements saisis depuis) dans l'Accueil, les Comptes et le patrimoine ; onglet Soldes dans le Google Sheets privé.
- **1.5** : Google Sheets privé (lecture seule avec votre compte Google) pour les mouvements, le budget et les quantités du portefeuille remplis par Claude.
- **1.4** : menu latéral (patrimoine, rubriques, heure de synchronisation), rubriques Bilan, Comptes et Budget séparées ; page Budget avec moyennes des derniers cycles et budget à coller ; couleurs par type (revenus, dépenses, épargne), épargne au-dessus de l'objectif en bleu ; Bilan en barres groupées avec bulle des montants exacts au toucher ; plus de zoom au double-tap.
- **1.3** : vue Bilan (période, revenus, dépenses, épargne, graphique par cycle, totaux par enveloppe et par catégorie d'entrée) ; import d'historique Excel / CSV (feuilles dépenses, revenus et transferts, catégories → enveloppes, salaires → revenu du cycle, doublons ignorés, annulation).
- **1.2** : entrées d'argent avec catégories (remboursements, ventes, primes…), déductibles d'une enveloppe ; liste « Mouvements » ; détail des entrées dans le résumé du cycle.
- **1.1** : cours en direct (Google Sheets), colonnes Quantité / Symbole / Cours, rubrique Conjoncture (OCDE), classes favorisées dans le rééquilibrage, inflation réelle du pays dans le calcul « après inflation ».
- **1.0** : budget par cycle de paie, portefeuille et import DEGIRO, synchronisation Firebase, mode hors ligne.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli (interface, calculs, import DEGIRO, cours, conjoncture, synchronisation) |
| `manifest.webmanifest` | Nom, icônes et couleurs pour l'installation |
| `sw.js` | Fonctionnement hors ligne |
| `icon-*.png`, `apple-touch-icon.png` | Icônes |
| `firestore.rules` | Règles de sécurité à coller dans Firebase |
