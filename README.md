# Projet BDD – Plateforme CTF

Groupe 3 : Ariles, Phat, Kilyan

## 1. Choix du sujet

Nous avons choisi le sujet n°1 : la plateforme de CTF (Capture The Flag) d'une association étudiante de cybersécurité.

## 2. Capture du MCD

MCD réalisé avec Looping (fichier source : MCD/MCD_CTF.loo ).

![MCD](MCD/MCD_CTF.png)

## 3. Participants et équipes (Ariles)

Un participant est soit un joueur, soit un organisateur. On a donc utilisé un héritage (PARTICIPANT, avec JOUEUR et ORGANISATEUR en dessous). On aurait pu mettre un simple attribut "role" dans PARTICIPANT, mais dans ce cas rien n'empêcherait un organisateur de rejoindre une équipe ou de soumettre un flag. Avec l'héritage, seuls les joueurs sont reliés aux équipes et seuls les organisateurs créent des événements.

On a gardé un identifiant numérique pour PARTICIPANT, même si le pseudo et l'email sont uniques : ils peuvent être modifiés par l'utilisateur, alors que l'identifiant ne change jamais. Le mot de passe n'est pas stocké, seulement son hash (chaîne de taille fixe). Le pays est facultatif.

Pour les équipes, on a séparé deux associations :

- APPARTENIR, qui relie un joueur à son équipe, avec la date à laquelle il l'a rejointe. Un joueur a 0 ou 1 équipe, et une équipe a au moins 1 membre.
- DIRIGER, qui indique le capitaine. Un booléen "est_capitaine" dans JOUEUR aurait permis d'avoir 0 ou 2 capitaines dans la même équipe. Avec la cardinalité 1,1 côté EQUIPE, il y en a forcément un seul.

## 4. Événements et épreuves (Phat)
Un événement est créé par un seul organisateur, d'où la cardinalité 1,1 côté EVENEMENT dans CREER_EVT. Un joueur ou une équipe ne peuvent donc pas créer d'événement, car seuls les organisateurs sont reliés à cette association. Une équipe peut s'inscrire à plusieurs événements et un événement accueille plusieurs équipes : S_INSCRIRE est donc une association 0,n - 0,n, qui porte la date d'inscription.

Pour la disqualification, on aurait pu ajouter un simple booléen "est_disqualifie" dans S_INSCRIRE. On a préféré une association DISQUALIFIER entre ORGANISATEUR, EQUIPE et EVENEMENT, car elle conserve la date et le motif, et permet de savoir quel organisateur a pris la décision. L'inscription reste conservée dans l'historique et l'équipe est simplement retirée du classement de l'événement.

Pour les épreuves, on a séparé deux associations :

-PROPOSER, qui relie une épreuve à son événement. Une épreuve appartient à un seul événement (1,1) et un événement propose au moins une épreuve (1,n).
-CREER_EPR, qui indique l'organisateur auteur de l'épreuve. La cardinalité 1,1 côté EPREUVE garantit qu'elle a toujours un créateur.

La difficulté est un attribut d'EPREUVE plutôt qu'une entité, car c'est une simple valeur (facile, moyen ou difficile) qui n'a pas d'informations propres. Une entité n'aurait de l'intérêt que si on devait lui associer une description ou un barème. Cette limite à trois valeurs est une contrainte qu'un MCD ne peut pas représenter : elle est donc précisée dans la section 7. Le flag est stocké sous forme hachée (hash_flag), comme le mot de passe, pour qu'il ne soit jamais conservé en clair.
## 5. Soumissions et indices (Kilyan)

Pour les soumissions, on a utilisé une entité SOUMISSION plutôt qu'une association entre JOUEUR et EPREUVE. Avec une association, l'identifiant aurait été le couple (joueur, épreuve), donc un joueur n'aurait pu tenter une épreuve qu'une seule fois, alors que le sujet dit qu'il peut faire plusieurs tentatives. Avec son propre identifiant (id_soumission), chaque tentative est gardée à part avec sa date et heure, le flag proposé et le résultat (est_valide).

SOUMISSION est reliée à JOUEUR par SOUMETTRE et à EPREUVE par CONCERNER, avec 1,1 côté SOUMISSION à chaque fois : une tentative est faite par un seul joueur et porte sur une seule épreuve. On ne l'a pas reliée à EQUIPE ni à EVENEMENT, l'équipe se retrouve à partir du joueur (APPARTENIR) et l'événement à partir de l'épreuve (PROPOSER).

Le flag proposé est gardé tel quel parce que le sujet le demande. Du coup, pour une soumission valide, le vrai flag se retrouve en clair dans la base alors que celui de l'épreuve est haché. Sur une vraie plateforme il faudrait le hacher lui aussi.

Les indices sont une entité INDICE (texte et coût) reliée à EPREUVE par COMPORTER : une épreuve a de 0 à n indices et un indice appartient à une seule épreuve. Le déblocage est une association DEBLOQUER entre EQUIPE et INDICE, avec la date de déblocage. Ici une association suffit, contrairement aux soumissions : une équipe ne débloque un indice qu'une fois, donc le couple (équipe, indice) identifie bien un déblocage. On l'a mise sur EQUIPE et pas sur JOUEUR car c'est le score de l'équipe qui perd le coût de l'indice.

Pour le domaine, un simple attribut texte dans EPREUVE aurait pu suffire. On a préféré une entité DOMAINE identifiée par son nom, vu que le sujet dit que les domaines ont un nom unique. Elle est reliée à EPREUVE par RELEVER (1,1 côté épreuve, 0,n côté domaine). Comme ça la liste des domaines est fixe, on n'a pas "Crypto" sur une épreuve et "Cryptographie" sur une autre, et on peut créer un domaine avant d'avoir des épreuves dedans.

## 6. Respect de la 3FN

On a vérifié les trois formes normales sur l'ensemble du MCD.

- 1FN : chaque attribut ne contient qu'une valeur. Par exemple les membres d'une équipe ne sont pas une liste dans EQUIPE, ils passent par APPARTENIR.
- 2FN : dans S_INSCRIRE et DEBLOQUER, l'attribut dépend des deux entités reliées et pas d'une seule. date_inscription_evt dépend de l'équipe et de l'événement, date_deblocage de l'équipe et de l'indice.
- 3FN : aucun attribut ne dépend d'un autre attribut qui n'est pas l'identifiant. C'est pour ça que SOUMISSION ne contient ni l'événement (il se déduit de l'épreuve) ni l'équipe (elle se déduit du joueur). Même chose pour INDICE qui ne contient pas l'événement.

Le score et le classement ne sont pas stockés. Ils se calculent avec les soumissions valides, les points des épreuves et le coût des indices débloqués. Si on les stockait il faudrait les mettre à jour à chaque soumission ou déblocage, et ils pourraient devenir faux, par exemple si un organisateur change les points d'une épreuve.

Par contre on garde est_valide dans SOUMISSION, même si on pourrait le retrouver en comparant le hash du flag proposé avec hash_flag. C'est le résultat au moment de la tentative : si le flag d'une épreuve est corrigé plus tard, les anciennes tentatives gardent leur résultat. En plus le sujet demande de le conserver.

## 7. Contraintes non représentables dans le MCD

Certaines règles du sujet ne peuvent pas être représentées avec les cardinalités. Elles seront à gérer dans la base (contraintes SQL) ou dans l'application :

- une équipe a 5 membres maximum. Sur APPARTENIR on a 1,n côté EQUIPE, le maximum de 5 n'apparaît pas.
- le capitaine doit faire partie de l'équipe qu'il dirige. DIRIGER et APPARTENIR sont deux associations séparées, rien ne les lie dans le MCD.
- un joueur ne peut soumettre que pour les épreuves d'un événement auquel son équipe est inscrite (S_INSCRIRE).
- une soumission doit être faite pendant l'événement, entre date_heure_debut et date_heure_fin.
- une épreuve n'est comptée qu'une fois dans le score d'une équipe, même si plusieurs membres la valident.
- une équipe ne peut débloquer que des indices d'épreuves d'un événement où elle est inscrite.
- une équipe disqualifiée n'apparaît plus dans le classement de l'événement.
- en cas d'égalité, l'équipe qui a atteint son score en premier est devant. Ça se calcule avec les dates des soumissions et des déblocages.
- la difficulté ne peut valoir que facile, moyen ou difficile, et la fin d'un événement doit être après son début.
- le pseudo, l'email et le nom d'équipe sont uniques, ça ne se voit pas sur le schéma.

## 8. Améliorations (bonus)
