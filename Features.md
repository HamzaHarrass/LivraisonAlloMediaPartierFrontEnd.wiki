### Inscription :
***
 

* Nous avons développé une page d'inscription en React où les utilisateurs non enregistrés peuvent saisir leurs informations, notamment leur nom, leur adresse e-mail, leur mot de passe et leur rôle.

* Une validation côté client garantit que les champs sont correctement remplis, que les adresses e-mail sont dans le bon format et que les mots de passe répondent aux normes de sécurité.

* Lorsque l'utilisateur soumet le formulaire d'inscription, une requête POST est envoyée au backend pour créer un nouvel utilisateur.

* Les réponses du backend, y compris la gestion des erreurs, comme lorsque l'adresse e-mail est déjà utilisée, sont gérées.

### Connexion : 

***

* Nous avons créé une page de connexion en React où les utilisateurs enregistrés peuvent se connecter en fournissant leur adresse e-mail et leur mot de passe.

* Une requête POST est envoyée au backend pour l'authentification de l'utilisateur.

* Les réponses du backend, y compris la réception du jeton JWT en cas d'authentification réussie, sont gérées.

* Le jeton JWT est stocké dans les cookies ou le stockage local du navigateur pour une utilisation ultérieure.

### Réinitialisation de mot de passe :

***

* Nous avons créé une page de connexion en React où les utilisateurs enregistrés peuvent se connecter en 
   fournissant leur adresse e-mail et leur mot de passe.
* Une requête POST est envoyée au backend pour l'authentification de l'utilisateur.
* Les réponses du backend, y compris la réception du jeton JWT en cas d'authentification réussie, sont 
   gérées.
* Le jeton JWT est stocké dans les cookies ou le stockage local du navigateur pour une utilisation 
   ultérieure.

### Déconnexion :
***
* Les utilisateurs peuvent se déconnecter en cliquant sur un bouton de déconnexion dans l'interface 
   utilisateur.
* Lors de la déconnexion, le jeton JWT stocké dans les cookies ou le stockage local du navigateur est 
   effacé.
