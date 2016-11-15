# Mode PROD / Mode DEV
Pour basculer du mode PROD au mode DEV, il suffit d'inserer app_dev.php après la racine du site pour pouvoir changer de mode et avoir la barre de debug en bas de la page. (limité en local pour plus de sécurité)

    http://localhost:8888/talented/web/             *Mode Prod*
    http://localhost:8888/talented/web/app_dev.php/ *Mode Debug*

# Routes
Les routes sont précisée en haut de chaque action des controlleurs, plusieurs stratégies existent pour pouvoir mapper la fonction du Controller => L'Action avec l'URL saisie dans le navigateur

    /**
    * @Route("<URL>",name="<route_name>/{routeVal}")
    */
    function inscriptionAction($routeVal)
    {
    }

Ici l'URL <URL> (Exemple : localhost:8888/\<URL\>/15) appellera cette fonction inscriptionAction et le parametre routeVal est égal a 15.
Il y a des possibilités de configurer les routes pour récupérer les paramètres ou même utiliser des morceaux de l'url (via les placeholders {}) comme des paramètres.

Doc en ligne : http://symfony.com/doc/current/routing.html

# Controller
Toutes les fonctions d'un controller doivent retourner un objet *Response*.
L'objet *Response* permet de configurer le type de données retournées par l'action du controller, HTML, JSON, etc...

Il est possible d'accéder a des objets appellés *Services* depuis les controllers. Ces *Services* permettent d'effectuer de nombreuses actions simplement (envois de mails, configuration de templates, ORM, etc...). La syntaxe a utiliser pour instancier les services est la suivante : 

    $mailer = $this->get('mailer');

Depuis Unix, dans le répertoire du projet, la liste des services disponible s'obtient via la commande suivante 
    
    php bin/console debug:container

Doc en ligne : http://symfony.com/doc/current/controller.html

# Databases / ORM Doctrine

Configuration de la connexion a la base de données dans le fichier *app/config/parameters.yml*
Syntaxe :

    parameters:
        database_host:      localhost
        database_name:      test_project
        database_user:      root
        database_password:  password

Données référencées dans les fichiers de configuration : 

*PHP* : app/config/config.php

    $configuration->loadFromExtension('doctrine', array(
        'dbal' => array(
            'driver'   => 'pdo_mysql',
            'host'     => '%database_host%',
            'dbname'   => '%database_name%',
            'user'     => '%database_user%',
            'password' => '%database_password%',
            'charset'  => 'utf8mb4',
            'default_table_options' => array(
                'charset' => 'utf8mb4',
                'collate' => 'utf8mb4_unicode_ci'
            )
        ),
    ));

*YAML* : app/config/config.yml

    doctrine:
        dbal:
            driver:   pdo_mysql
            host:     '%database_host%'
            dbname:   '%database_name%'
            user:     '%database_user%'
            password: '%database_password%'
            charset:  utf8mb4
            default_table_options:
                charset: utf8mb4
                collate: utf8mb4_unicode_ci

Doc en ligne : https://symfony.com/doc/current/doctrine.html