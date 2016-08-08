Ce rôle est systématiquement appliqué sur tous les serveurs lors de l'exécution du playbook principal.

Il contient les tâches suivantes :

| Tâche  | Fonction |
| ------------- | ------------- |
| def_env | Complète les facts avec certaines valeurs calculées, notamment la zone serveur (LAN ou DMZ). Doit être la première tâche du rôle common. |
| logrotate | Assure la configuration de logrotate et des fichiers de rotation standards |
| motd | Dépose le fichier motd normalisé |