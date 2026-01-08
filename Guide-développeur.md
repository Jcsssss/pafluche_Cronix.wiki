## Vue d'ensemble du projet

Ce programme est un analyseur et gestionnaire d'emplois du temps au format CRU (Course Resource Usage). Il s'agit d'une application en ligne de commande (CLI) développée en Node.js qui permet de parser, analyser et manipuler des fichiers d'emplois du temps.

## Architecture du projet

### Structure des fichiers
```
GL02_pafluche/
├── caporalCli.js           # Point d'entrée de l'application CLI
├── Cours.js                # Classe représentant un cours
├── CreneauEnseignement.js  # Classe représentant un créneau d'enseignement
├── CruParser.js            # Analyseur syntaxique pour le format CRU
├── FileManager.js          # Gestionnaire de fichiers
├── HeureMinute.js          # Classe pour manipuler les heures
├── testCruParser.js        # Script de test du parser
├── package.json            # Configuration npm et dépendances
├── package-lock.json       # Verrouillage des versions de dépendances
├── README.md               # Documentation utilisateur
│
├── node_modules/           # Dépendances npm (généré)
│
├── SujetA_data/            # Données de test organisées par ordre alphabétique
│   ├── AB/
│   │   └── edt.cru        # Cours commençant par A ou B
│   ├── CD/
│   │   └── edt.cru        # Cours commençant par C ou D
│   ├── EF/
│   │   └── edt.cru        # Cours commençant par E ou F
│   ├── GH/
│   │   └── edt.cru        # Cours commençant par G ou H
│   ├── IJ/
│   │   └── edt.cru        # Cours commençant par I ou J
│   ├── KL/
│   │   └── edt.cru        # Cours commençant par K ou L
│   ├── MN/
│   │   └── edt.cru        # Cours commençant par M ou N
│   ├── OP/
│   │   └── edt.cru        # Cours commençant par O ou P
│   ├── QR/
│   │   └── edt.cru        # Cours commençant par Q ou R
│   └── ST/
│       └── edt.cru        # Cours commençant par S ou T
│
├── overlappedData/         # Données de test avec chevauchements
│   └── [même structure que SujetA_data]
│
└── spec/                   # Tests unitaires Jasmine
    ├── support/            # Configuration Jasmine
    ├── Cours_spec.js       # Tests de la classe Cours
    ├── CreneauEnseignement_spec.js  # Tests de la classe CreneauEnseignement
    ├── FileManager_spec.js # Tests du gestionnaire de fichiers
    └── HeureMinute_spec.js # Tests de la classe HeureMinute
```
## Classes principales

### 1. HeureMinute

**Fichier:** `HeureMinute.js`

Représente une heure au format heure:minute.

**Constructeur:**
```javascript
new HeureMinute(heure, minute)
```

**Méthodes:**
- `isValidHour()` : Vérifie que l'heure est valide (0-23h, 0-59min)
- `isEqual(compHeureMin)` : Compare l'égalité avec une autre heure
- `isBeforeEqual(compHeureMin)` : Vérifie si l'heure est antérieure ou égale
- `isAfterEqual(compHeureMin)` : Vérifie si l'heure est postérieure ou égale
- `toString()` : Retourne une représentation en chaîne de caractères

**Exemple d'utilisation:**
```javascript
const debut = new HeureMinute(9, 0);
const fin = new HeureMinute(11, 0);

if (debut.isBeforeEqual(fin)) {
    console.log("L'heure de début est valide");
}
```

### 2. CreneauEnseignement

**Fichier:** `CreneauEnseignement.js`

Représente un créneau d'enseignement avec toutes ses caractéristiques.

**Constructeur:**
```javascript
new CreneauEnseignement(type, capacity, day, hourStart, hourEnd, subgroup, room)
```

**Paramètres:**
- `type` : Type d'enseignement (ex: "C1" pour Cours)
- `capacity` : Capacité en nombre d'étudiants
- `day` : Jour de la semaine ("L", "MA", "ME", "J", "V", "S")
- `hourStart` : HeureMinute de début
- `hourEnd` : HeureMinute de fin
- `subgroup` : Sous-groupe concerné
- `room` : Salle où se déroule le cours

**Méthodes:**
- `whichIsFirst(compCreneauEnseignement)` : Retourne le créneau qui commence en premier
- `whichIsLast(compCreneauEnseignement)` : Retourne le créneau qui commence en dernier
- `doesntOverlap(compCreneauEnseignement)` : Vérifie qu'il n'y a pas de chevauchement
- `toString()` : Retourne une description complète du créneau
- `dayToNumber()` : Convertit le jour en nombre (0-5)

**Exemple d'utilisation:**
```javascript
const creneau1 = new CreneauEnseignement(
    "C1", "25", "L",
    new HeureMinute(9, 0),
    new HeureMinute(11, 0),
    "F1", "M500"
);

const creneau2 = new CreneauEnseignement(
    "C2", "30", "L",
    new HeureMinute(11, 0),
    new HeureMinute(13, 0),
    "F1", "M500"
);

if (creneau1.doesntOverlap(creneau2)) {
    console.log("Pas de conflit");
}
```

### 3. Cours

**Fichier:** `Cours.js`

Représente un cours avec l'ensemble de ses créneaux d'enseignement.

**Constructeur:**
```javascript
new Cours(nomCours)
```

**Méthodes:**
- `addCreneauEnseignement(creneauEnseignement)` : Ajoute un créneau au cours
- `isNamed(nom)` : Vérifie si le cours a un nom donné

**Exemple d'utilisation:**
```javascript
const cours = new Cours("GL02");
cours.addCreneauEnseignement(creneau1);
cours.addCreneauEnseignement(creneau2);
```

### 4. FileManager

**Fichier:** `FileManager.js`

Classe statique pour gérer les fichiers CRU organisés par ordre alphabétique.

**Propriétés statiques:**
- `folders` : Liste des dossiers (AB, CD, EF, etc.)
- `index` : Index courant pour la navigation
- `root` : Répertoire racine (par défaut ".")

**Méthodes statiques:**
- `findFileWithCourse(nomCours)` : Trouve le fichier contenant un cours donné
- `initialize()` : Initialise l'index à 0
- `next()` : Retourne le chemin du fichier suivant
- `hasNext()` : Vérifie s'il reste des fichiers
- `dataConsistency(showValue)` : Vérifie la cohérence de la base de données

**Exemple d'utilisation:**
```javascript
FileManager.initialize();
while (FileManager.hasNext()) {
    const filePath = FileManager.next();
    // Traiter le fichier
}

// Vérifier la cohérence
if (FileManager.dataConsistency(true)) {
    console.log("Aucun chevauchement détecté");
}
```

### 5. CruParser

**Fichier:** `CruParser.js`

Analyseur syntaxique pour le format CRU basé sur une grammaire de descente récursive.

**Constructeur:**
```javascript
new CruParser(showTokenize, showParsedSymbols)
```

**Méthodes principales:**
- `tokenize(data)` : Transforme les données en tokens
- `parse(data)` : Parse les données et remplit `parsedCours`
- `listCours(input)` : Parse une liste de cours
- `cours(input)` : Parse un cours
- `crenEns(input, curCours)` : Parse un créneau d'enseignement

**Grammaire:**
```
<liste_cours> = *(<cours>)
<cours> = "+" <nomCours> <eol> *(<CreneauEnseignement>)
<CreneauEnseignement> = "1," <type> ",P=" <capacity> ",H=" <day> " " <hourStart> "-" <hourEnd> ",F" <subgroup> ",S=" <room> "//" <eol>
```

**Exemple d'utilisation:**
```javascript
const fs = require('fs');
const CruParser = require('./CruParser');

fs.readFile('./SujetA_data/AB/edt.cru', 'utf8', (err, data) => {
    const analyzer = new CruParser(false, false);
    analyzer.parse(data);
    
    if (analyzer.errorCount === 0) {
        console.log("Fichier valide");
        console.log(analyzer.parsedCours);
    }
});
```

## Interface CLI

### Commandes disponibles

L'application utilise le framework **@caporal/core** pour gérer l'interface en ligne de commande.

#### 1. check
Vérifie la validité d'un fichier CRU.
```bash
node caporalCli.js check <file> [-s] [-t]
```

Options:
- `-s, --showSymbols` : Affiche les symboles analysés
- `-t, --showTokenize` : Affiche les résultats de la tokenisation

#### 2. find_room (alias: fdrm)
Trouve toutes les salles utilisées par un cours.
```bash
node caporalCli.js find_room <courseName>
```

#### 3. find_room_size (alias: fdrmsz)
Trouve la capacité maximale d'une salle.
```bash
node caporalCli.js find_room_size <room>
```

#### 4. check_consistency (alias: ckcstc)
Vérifie qu'aucun créneau ne se chevauche.
```bash
node caporalCli.js check_consistency [-s]
```

Option:
- `-s, --showOverlapped` : Affiche les créneaux qui se chevauchent

#### 5. check_availability_room (alias: ckavlbr)
Vérifie les disponibilités d'une salle.
```bash
node caporalCli.js check_availability_room <room>
```

#### 6. check_availability_time_range (alias: ckavlbtr)
Vérifie quelles salles sont libres pour un créneau donné.
```bash
node caporalCli.js check_availability_time_range <day> <timeRange>
```

Exemple:
```bash
node caporalCli.js check_availability_time_range MA 10:00-12:00
```

#### 7. generate_iCalendar (alias: gric)
Génère un fichier iCalendar (.ics) pour un emploi du temps personnalisé.
```bash
node caporalCli.js generate_iCalendar
```

La commande est interactive et demande:
1. Le nombre de cours
2. Pour chaque cours : nom et groupe
3. Dates de début et fin (format JJ/MM/AAAA)

#### 8. visualize_occupation (alias: vloc)
Visualise le taux d'occupation des salles sous forme de tableau.
```bash
node caporalCli.js visualize_occupation
```

#### 9. sort_capacity (alias: sc)
Trie les salles par capacité décroissante.
```bash
node caporalCli.js sort_capacity
```

## Format des données

### Format CRU

Structure d'un fichier CRU:
```
+NOM_DU_COURS
1,TYPE,P=CAPACITE,H=JOUR HEURE_DEBUT-HEURE_FIN,FSOUS_GROUPE,S=SALLE//
1,TYPE,P=CAPACITE,H=JOUR HEURE_DEBUT-HEURE_FIN,FSOUS_GROUPE,S=SALLE//
+AUTRE_COURS
...
```

**Exemple concret:**
```
+GL02
1,C1,P=25,H=L 9:00-11:00,FF1,S=M500//
1,T1,P=20,H=MA 14:00-16:00,FF2,S=N101//
+NF16
1,C1,P=30,H=ME 10:00-12:00,FF1,S=M500//
```

### Organisation des fichiers

Les fichiers sont organisés alphabétiquement:
```
SujetA_data/
├── AB/edt.cru    # Cours commençant par A ou B
├── CD/edt.cru    # Cours commençant par C ou D
├── EF/edt.cru    # Cours commençant par E ou F
├── ...
└── ST/edt.cru    # Cours commençant par S ou T
```

## Tests

### Framework de test

Le projet utilise **Jasmine** pour les tests unitaires.

### Exécution des tests
```bash
npm test
```

### Structure des tests
```
spec/
├── Cours_spec.js
├── CreneauEnseignement_spec.js
├── HeureMinute_spec.js
└── FileManager_spec.js
```

### Exemple de test
```javascript
describe("Test of HeureMinute class", function() {
    beforeAll(function() {
        this.hm1 = new HeureMinute(9, 15);
    });
    
    it("can create a new HeureMinute", function() {
        expect(this.hm1).toBeDefined();
        expect(this.hm1.heure).toBe(9);
        expect(this.hm1.minute).toBe(15);
    });
    
    it("can check if valid hour minute", function() {
        expect(this.hm1.isValidHour()).toBeTrue();
        
        let hm2 = new HeureMinute(25, 0);
        expect(hm2.isValidHour()).toBeFalse();
    });
});
```

## Dépendances

### Dépendances de production

- **@caporal/core** (^2.0.7) : Framework CLI
- **colors** (^1.4.0) : Coloration de la sortie console
- **vega** (^6.2.0) : Visualisation de données
- **vega-lite** (^6.4.1) : Spécification de visualisation

### Dépendances de développement

- **jasmine** (^5.12.0) : Framework de tests unitaires

## Installation et configuration

### Prérequis

- Node.js >= 10
- npm

### Installation
```bash
# Cloner le dépôt
git clone <repository-url>
cd GL02_pafluche

# Installer les dépendances
npm install
```

### Configuration

Le projet utilise les fichiers de configuration suivants:

- `package.json` : Configuration npm et scripts
- `jasmine.mjs` : Configuration de Jasmine pour les tests

## Bonnes pratiques de développement

### 1. Ajout d'une nouvelle commande CLI

Pour ajouter une nouvelle commande dans `caporalCli.js`:
```javascript
cli
    .command('ma_commande', 'Description de ma commande')
    .alias('mc', 'alias de ma commande')
    .argument('<arg1>', 'Description de l\'argument')
    .option('-o, --option', 'Description de l\'option', { 
        validator: cli.BOOLEAN, 
        default: false 
    })
    .action(({args, options, logger}) => {
        // Votre logique ici
        logger.info("Résultat de la commande");
    });
```

### 2. Gestion des erreurs

Le parser utilise un compteur d'erreurs:
```javascript
CruParser.prototype.errMsg = function(msg, input) {
    this.errorCount++;
    console.log("Parsing Error ! on " + input + " -- msg : " + msg);
}
```

Toujours vérifier `analyzer.errorCount` après le parsing.

### 3. Manipulation des fichiers

Utiliser `FileManager` pour parcourir tous les fichiers:
```javascript
FileManager.initialize();
let allCourses = [];

while (FileManager.hasNext()) {
    let data = fs.readFileSync(FileManager.next(), 'utf8');
    let analyzer = new CruParser(false, false);
    analyzer.parse(data);
    if (Array.isArray(analyzer.parsedCours)) {
        allCourses.push(...analyzer.parsedCours);
    }
}
```

### 4. Algorithme de détection de chevauchements

L'algorithme dans `CreneauEnseignement.doesntOverlap()` vérifie:
1. Les créneaux sont dans la même salle (sauf EXT1)
2. Les créneaux sont le même jour
3. Les heures ne se chevauchent pas

**Note importante:** Un créneau finissant à 11:00 et un autre commençant à 11:00 ne se chevauchent PAS.

### 5. Génération du fichier iCalendar

Le format iCalendar généré respecte la RFC 5545:
```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//GL02 CRU Parser//FR
BEGIN:VEVENT
UID:unique-id@glpafluche
DTSTART:20260105T090000
DTEND:20260105T110000
SUMMARY:GL02 (C1)
LOCATION:M500
DESCRIPTION:Groupe: F1
END:VEVENT
END:VCALENDAR
```

## Évolutions futures possibles

1. Support d'une interface web
2. Export vers d'autres formats (PDF, Excel...)
3. Algorithmes d'optimisation d'emploi du temps
4. Gestion des contraintes d'enseignants
5. Détection de conflits d'étudiants
7. Système de notifications
8. Support multilingue

## Contribution

Pour contribuer au projet:

1. Fork le projet
2. Créer une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Écrire des tests pour votre code
4. Commiter vos changements (`git commit -m 'Add some AmazingFeature'`)
5. Pousser vers la branche (`git push origin feature/AmazingFeature`)
6. Ouvrir une Pull Request

### Standards de code

- Utiliser des noms de variables explicites
- Commenter les sections complexes
- Respecter l'indentation (4 espaces)
- Écrire des tests pour toute nouvelle fonctionnalité
- Documenter les nouvelles méthodes

## Ressources

- [Documentation Caporal.js](https://github.com/mattallty/Caporal.js)
- [RFC 5545 - iCalendar](https://datatracker.ietf.org/doc/html/rfc5545)
- [Jasmine Documentation](https://jasmine.github.io/)
- [Vega Documentation](https://vega.github.io/vega/)

## Support

Pour toute question ou problème:
- Ouvrir une issue sur GitHub
- Consulter la documentation dans le Wiki
- Vérifier les tests existants pour des exemples d'utilisation


