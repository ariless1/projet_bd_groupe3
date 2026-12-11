\# Projet BDD – Plateforme CTF



Groupe 3 : Ariles, Phat, Kylian



\## 1. Choix du sujet

Nous avons choisi le sujet n°1 : la plateforme de CTF (Capture The Flag) d'une

association étudiante de cybersécurité.



\## 2. Capture du MCD

MCD réalisé avec Looping (fichier source : `MCD/MCD\_CTF.loo`).



\## 3. Participants et équipes (Ariles)



Un participant est soit un joueur, soit un organisateur. On a donc utilisé un

héritage (PARTICIPANT, avec JOUEUR et ORGANISATEUR en dessous). On aurait pu

mettre un simple attribut "role" dans PARTICIPANT, mais dans ce cas rien

n'empêcherait un organisateur de rejoindre une équipe ou de soumettre un flag.

Avec l'héritage, seuls les joueurs sont reliés aux équipes et seuls les

organisateurs créent des événements.



On a gardé un identifiant numérique pour PARTICIPANT, même si le pseudo et

l'email sont uniques : ils peuvent être modifiés par l'utilisateur, alors que

l'identifiant ne change jamais. Le mot de passe n'est pas stocké, seulement son

hash (chaîne de taille fixe). Le pays est facultatif.



Pour les équipes, on a séparé deux associations :

\- APPARTENIR, qui relie un joueur à son équipe, avec la date à laquelle il l'a

&#x20; rejointe. Un joueur a 0 ou 1 équipe, et une équipe a au moins 1 membre.

\- DIRIGER, qui indique le capitaine. Un booléen "est\_capitaine" dans JOUEUR

&#x20; aurait permis d'avoir 0 ou 2 capitaines dans la même équipe. Avec la

&#x20; cardinalité 1,1 côté EQUIPE, il y en a forcément un seul.



\## 4. Événements et épreuves (Phat)



\## 5. Soumissions et indices (Kylian)



\## 6. Respect de la 3FN



\## 7. Contraintes non représentables dans le MCD



\## 8. Améliorations (bonus)

