# Cyril Baussart

Ingénieur cybersécurité et IA générative, diplômé de CY Tech en 2026 après trois ans d'alternance chez Stellantis.

Je conçois des logiciels que des agents IA développent. J'écris les spécifications et les règles qu'ils suivent. Avant chaque livraison je vérifie leur travail avec des tests et dans des environnements confinés.

## Projets

### garde-cles, un proxy pour agents IA

Mes agents IA avaient besoin de la clé de mon GitHub pour travailler. Un agent piégé aurait pu l'envoyer à un inconnu. J'ai donc fait développer un programme qui la garde à leur place : ils travaillent comme avant sans jamais l'avoir. Il bloque aussi les actions les plus dangereuses. En trois jours il a traité 924 demandes sans les gêner.

J'ai fixé le besoin et validé les limites. Claude a proposé les mécanismes puis des agents IA ont écrit le code en Go. Deux IA qui n'avaient pas écrit ce code ont ensuite cherché à contourner le proxy : elles ont trouvé quatre points faibles, tous corrigés le jour même. Le code est public sous licence MIT : [garde-cles](https://github.com/cycy958/garde-cles).

### Lunero

Projet d'édition logicielle que j'ai cofondé : un logiciel de gestion de cabinet pour la médecine esthétique, qui garde les données chez le médecin (Rust, Tauri, React, SQLite). Le site : [lunero.fr](https://lunero.fr).

J'ai d'abord livré un logiciel sur mesure à un cabinet médical qui s'en sert chaque jour depuis fin août 2026. Je l'ai fait tester par trois agents IA aux droits séparés. L'application tourne dans une VM coupée d'internet et aucun d'eux ne voit le code. Pour les mettre à l'épreuve j'ai caché 25 défauts. Ils ont tous été détectés. La recette a aussi trouvé 11 vrais défauts sur des versions livrées que les 1 500 tests par scripts n'avaient pas vus.

### Stellantis

Équipe CISO sur la plateforme SASE Netskope qui couvre plus de 250 000 utilisateurs.

- J'ai conçu et mis en production un service web qui publie chaque jour les adresses IP à autoriser pour une centaine de partenaires.
- Les demandes de dérogation passaient par mail. Je les ai remplacées par un circuit ServiceNow entièrement automatisé via API.
- De ma propre initiative j'ai proposé puis prototypé un agent IA qui pré-traite les tickets de l'équipe cyber. Il ne visite aucun site pour éviter l'injection de prompt et l'analyste valide chaque réponse.

### Clarveo

Bêta publique de mai à décembre 2026. Une fois par mois Claude et GPT débattent pour produire des plans d'allocation. Pour chaque profil le débat est lancé trois fois et un vote à majorité stricte tranche. Sans majorité le plan reste neutre. Chaque plan est scellé par OpenTimestamps puis publié avec un mois de décalage dans [clarveo-track-record](https://github.com/cycy958/clarveo-track-record).

## Me joindre

Le plus simple est de m'écrire sur [LinkedIn](https://www.linkedin.com/in/cyril-baussart).

---

English: cybersecurity and generative AI engineer based near Paris. I design software that AI agents build, and I verify every release with tests and isolated environments.
