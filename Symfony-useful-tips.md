# Mode PROD / Mode DEV
Pour basculer du mode PROD au mode DEV, il suffit d'inserer app_dev.php après la racine du site pour pouvoir changer de mode et avoir la barre de debug en bas de la page. (limité en local pour plus de sécurité)

# Routes
Les routes sont précisée en haut de chaque action des controlleurs, plusieurs stratégies existent pour pouvoir mapper la fonction du Controller => L'Action avec l'URL saisie dans le navigateur

    /**
    * @Route("<URL>",name="<route_name>")
    */
    function inscriptionAction()
    {
    }

Ici l'URL <URL> (Exemple : localhost:8888/\<URL\>) appellera cette fonction inscriptionAction.
Il y a des possibilités de configurer les routes pour récupérer les paramètres ou même utiliser des morceaux de l'url (via les placeholders {}) comme des paramètres.

Doc en ligne : http://symfony.com/doc/current/routing.html

# Controller
Toutes les fonctions d'un controller doivent retourner un objet *Response*.
L'objet *Response* permet de configurer le type de données retournées par l'action du controller, HTML, JSON, etc...

Doc en ligne : http://symfony.com/doc/current/controller.html