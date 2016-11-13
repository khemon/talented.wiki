# AWS Management Console
* https://us-west-2.console.aws.amazon.com/console/home?region=us-west-2#
* Url dev : http://sample-env.2m3tkdyiiy.us-west-2.elasticbeanstalk.com/talented/web/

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
