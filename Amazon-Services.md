# AWS Management Console
* https://console.aws.amazon.com/elasticbeanstalk/home?region=us-east-1#
* Url dev : http://sample-env.mjzcx3ctig.us-east-1.elasticbeanstalk.com/talented/web/

# Infos BDD : Dev
* username : **admin**
* password : **talented!123**

# Accès serveur : 
    #Connexion au serveur linux
    eb ssh
    #Repertoire des sources /var/www/html
    cd $WORK_DIR/talented
    #MAJ des sources depuis le git
    sudo git pull
    #Changement de l'owner des sources pour pouvoir utiliser le site (rustine a corriger)
    sudo chown -R webapp $WORK_DIR/talented
