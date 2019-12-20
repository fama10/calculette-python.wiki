Apres avoir écrit les fonctions d'addition, soustraction, division, multiplication on s'est lancé dans l'écriture des programmes serveur et client.
Le programme serveur est défini par la création du serveur
On fait appel au constructeur socket.
On crée la connexion dans ce cas on fait la connexion avec le TCP, il prend les deux paramètres suivants, dans l'ordre :
socket.AF_INET : la famille d'adresses, ici ce sont des adresses Internet ;
socket.SOCK_STREAM : le type du socket, SOCK_STREAM pour le protocole TCP.
Je connecte le socket qui va attendre la connexion du client qui utilise la méthode bind qui prend un paramètre : le tuple (nom_hôte, port).
On précise le nombre de client(5) par exemple qu'il va écouter avec la méthode listen(5).
La méthode accepte() permet de bloquer la connexion le temps de recevoir un client.
Le programme client va faire à peu prés pareil en important le socket pour faire sa connexion avec le serveur.
Pour faire communiquer le serveur avec le client on utilise les méthodes send() et revc() pour envoyer et recevoir une requête.