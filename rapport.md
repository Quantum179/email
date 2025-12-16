# Etapes d'installation

- Avoir Node.js et npm installés
- se rendre dans le dossier email-vuetify
- lancer la commande "npm install"
- lancer la commande "npm run dev"
- définir la date du jour dans les options du node Gmail dans n8n
- placer le fichier json "mails-today.json" dans le dossier "/src/assets"

# Architecture choisie

L'architecture se base sur du Vue.js ainsi que l'UI Framework Vuetify. Le projet a été généré automatiquement avec la commande create-vuetify.

# Difficultés rencontrées

- application Google : l'application Google pour activer le node Gmail est en mode test et ne comprend qu'un seul utilisateur : moi
- node Gmail : il n'y avait pas moyen de récupérer les emails de la journée active dans le node Gmail. Il faut entrer la date dans les options du node
- outil de résumé des emails : le node faisant le résumé des emails effectue un résumé par email et non pas un résumé pour tous les emails;

# Résultats obtenus

- liste des emails reçus avec détails d'un email au clic