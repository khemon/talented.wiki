### Usefull Bundle
* JMSSerializerBundle => Permet la serialisation automatique des Entity
* NelmioCorsBundle => Utilité a définir
* FOSRestBundle => Permet de transformer l'application en API

https://www.cloudways.com/blog/rest-api-in-symfony-3-1/

NB : L'activation du CORS doit s'effectuer via la configuration du serveur : 
* Pour Apache, le code ci-dessous doit être ajouté au fichier httpd.conf 	

     #####Adding CORS configuration
     Header set Access-Control-Allow-Origin "*" 

* Pour AWS => A étudier