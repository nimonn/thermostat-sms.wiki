## Contrôle chaudière à distance (via "serveur" GSM)

    * techno : Arduino / C++
    * fonctionnalités :
        * Affichage température + taux d'humidité pièce principale
            * Via LCD si appuie sur bouton1 est détecté
            * Via sms si un sms demandant l'état est recu
        * Contrôle du mode "hors gel" via un relais 
            * si appuie sur bouton2 est détecté
            * si un sms demandant le changement d'état est recu
        * Détection coupure de courant via un capteur de tension
            * Affichage diode d'alerte et envoie sms d'alerte
            * Un UPS (alimentation sans interruption) installé sur le système
