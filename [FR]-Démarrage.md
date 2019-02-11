Bienvenue sur le Wiki POSH-REST-API !

Ici vous trouverez les merveilleuses explications des idées se trouvant dans ma tête lorsque j'ai développé ce projet.

# Qu'est-ce qu'une API?
Vous êtes un sysadmin, ou un développeur fun qui souhaite découvrir Powershell.
Ce type d'outil, les API, va vous aider à construire des fonctions Powershell en arrière-plan utilisables sans aucune connaissance en Powershell.
En example:
1. Premièrement, vous créez une fonction fun pour déployer une machine Hyper-V, avec un certain nombre de paramètres.
1. Deuxièmement, vous ajoutez cette fonction dans le répertoire Modules de l'API.
1. Troisièmement vous tapez l'URL avec la méthode POST et TADAA, la VM est créée.
Exemple en Powershell:
> Invoke-RestMethod -Method POST -Uri  "http://localhost:8000/createnewvm/ \<nom>/\<nbrproc>/\<nbrRAM>/\<vswitch>"
Mais ceci est également possible depuis une page PHP.

Démarrerz l'API sur un serveur ou un ordinateur pouvant accéder aux autres postes souhaités et accédez-y via l'URL paramétrée. Cela fonctionne également en local.