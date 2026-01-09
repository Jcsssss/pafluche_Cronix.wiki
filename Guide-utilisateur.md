## Utilisation

Avant d’utiliser le logiciel, il est nécessaire d’effectuer quelques installations.
Se placer dans le dossier « GL02_pafluche » pour exécuter les commandes.

## Installations

Pour que le logiciel fonctionne, il est nécessaire d’installer npm, Vega, Vega-Lite, et Canvas.
Voici la liste des commandes à saisir une fois que l’on se trouve dans le bon répertoire :
 
`npm install`

`npm install vega vega-lite canvas`

## Comment utiliser le logiciel après l’installation ?

Pour utiliser le logiciel, il suffit d’exécuter les commandes du logiciel correspondant aux actions que l’on veut effectuer. Pour cela, il faut connaître les commandes et leur syntaxe. 

## Fonctions du logiciel

Les principales fonctions du logiciel sont les suivantes : 
* Vérifier si un fichier est au format CRU
* Trouver toutes salles utilisées pour un cours donné
* Afficher la capacité maximale d’une salle en terme de places
* Afficher les créneaux pour lesquels une salle est disponible
* Afficher quelles salles sont disponibles pour un créneau et un jour donnés
* Générer un fichier iCalendar dans lequel est écrit l’emploi du temps de l’utilisateur
* Visualiser le taux d’occupation des salles
* Trier les salles par capacité maximale

## Syntaxe des commandes

### Syntaxe générale : 

caporalCli.js <command> [ARGUMENTS] [OPTIONS]

### Syntaxe des commandes et explications :

    find_room                            Find all the rooms used by <courseName>
        argument: <courseName>           The course's name

    find_room_size                       Find the maximum capacity of <room>
        argument: <room>                 The room's name

    check_consistency                    Check if no timeslots overlap
        option: -s, --showOverlapped     log the overlapped data

    check_availability_room              Check when <room> is available
        argument: <room>                 The room's name

    check_availability_time_range        Check which rooms are free for a given <day> and <timeRange>
        argument: <day>                  The day of the time range to check with day abbreviation: L (Monday), MA (Tuesday), ME (Wednesday), J (Thursday), V (Friday), S (Saturday)
                  <timeRange>            The time range to check (e.g. 10:00-12:00)

    generate_iCalendar                   generate iCalendar file from your timetable

    visualize_occupation                 visualize occupation rate of rooms

    sort_capacity                        sort rooms by capacity

