Le module **command** est un des rares modules d'ansible qui ne soit pas *idempotent*.

C'est logique car Ansible n'a pas capacité à savoir à l'avance si le résultat d'une commande remote sera ou non conforme au résultat attendu, et donc si on peu ou non éviter de la lancer.

Donc le module command retourne systématiquement ou "changed", ou "failed".

C'est plutôt embêtant si l'on souhaite se servir du résultat d'une commande - de type lecture seule, qui ne fait que consulter le système distant - comme condition pour d'autres modules. Le résultat "changed" faussera forcément les rapports.

Voilà la structure à utiliser pour éviter cela : 

    - name: commande remote de test
      command: ...
      register: result
      changed_when: False
      always_run: yes
      ignore_errors: True
    
    - name: module si resultat ok
      ...
      when: result|succeeded
    
    - name: module si résultat ko
      ...
      when: result|failed

Les explications : 
* **register: result** => stocke dans la variable result le résultat de la commande
* **changed_when: False** => désactive les retour "changed" pour le module. Ca sera "ok" ou "failed".
* **always_run: yes** => permet de lancer la tâche même en mode de test ('dry run'). C'est nécessaire pour avoir une idée de ce qui se déroulera en mode réel, et comme la commande n'est pas censée modifier le remote, ça ne pose pas de problèmes.
* **ignore_errors: True** => en temps normal l'exécution du playbook s'arrête quand il rencontre une erreur. Ici on veut juste se servir de la réussite ou de l'erreur pour savoir quoi faire ensuite. On demande donc à Ansible de continuer l'exécution du playbook.
* **when: result|failed** ou **result|succeeded** => méthode pour réagir au code retour contenu dans la variable objet result. 