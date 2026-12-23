# 🔐 Mini-projet Web : conception, sécurisation et déploiement
 
3e année ingénieur informatique, spécialité sécurité · Module Web · Équipes de 6
 
---

---
![Tableau de bord](assets/Banière.PNG)
 
## 📅 Date limite de remise
 
**08 janvier 2027** 🕛 à minuit (23h59)
 
---
 
## 1️⃣ 🌍 Contexte et objectifs
 
Une application Web peut répondre à tous ses besoins fonctionnels et rester vulnérable : données divulguées ou modifiées, comptes usurpés, service indisponible. Dans ce projet, vous concevez une application, vous l’attaquez, vous la corrigez, puis vous la faites évoluer vers des services distribués et la déployez.
 
À l’issue du projet, chaque étudiant doit savoir :
 
- concevoir et développer une application Web avec HTML, CSS, JavaScript, PHP et MySQL, en maîtrisant les échanges HTTP ;
- identifier, démontrer, corriger et vérifier des vulnérabilités ;
- concevoir des services REST et en contrôler l’accès ;
- déployer une application en HTTPS sur un serveur Linux ;
- justifier ses choix et reconnaître les limites de sa solution.
 
---
 
## 2️⃣ 💡 Sujet
 
Chaque équipe propose une application originale répondant à un besoin réel, dans le domaine de son choix (santé, éducation, commerce, administration, réservation, etc.). Deux équipes ne peuvent pas traiter le même sujet.

**Les sujet devront être soumis à validation par les chargés de TP**.

L’application respecte les contraintes suivantes :
 
- **Deux modules interdépendants.** Le module A gère les entités E1, le module B les entités E2. A a besoin des données de B pour fonctionner.
- **Au moins deux type de profils** aux droits distincts (ex: profil administrateur)
- **Au moins une opération impliquant les deux modules** et modifiant des données, avec un comportement défini en cas d’échec.
- **Données fictives** uniquement.
 
---
 
## 3️⃣ 🛠️ Travail demandé
 
### 🧱 Phase 1 : application monolithique
 
Développez une application PHP/MySQL unique contenant les modules A et B : authentification, gestion des droits d’accès (par type de profils), opérations métier et interface en HTML, CSS et JavaScript.
 
### 🛡️ Phase 2 : analyse et sécurisation
 
Démontrez et corrigez les quatre vulnérabilités suivantes. Appliquez aussi, le hachage des mots de passe, la limitation des essais de connexion et la protection des sessions (cookies et expiration).
 
1. Injection SQL.
2. Cross-Site Scripting (XSS).
3. Cross-Site Request Forgery (CSRF).
4. Contrôle d’accès défaillant, dont l’accès direct à un objet d’autrui (IDOR).
 
Pour chacun, suivez la démarche : **identifier** le risque, **démontrer** ses conséquences, **analyser** son origine, **corriger**, puis **vérifier** en rejouant la même attaque.
 
Une version volontairement vulnérable est conservée pour les démonstrations.
 
### 🔗 Phase 3 : architecture distribuée
 
Transformez les modules A et B en deux services Web indépendants :
 
- chaque service possède sa propre base de données et n’accède jamais à celle de l’autre ;
- les services communiquent par des API REST documentées (méthodes, paramètres, codes d’état) ;
- l’authentification repose sur des jetons JWT, avec vérification de la signature, de l’expiration et de l’audience ;
- certains utilisateurs accèdent seulement à A, d’autres seulement à B, d’autres aux deux ;
- les appels entre services sont authentifiés, et A n’obtient de B que les données nécessaires ;
- la panne d’un service est gérée (délai maximal, message d’erreur, cohérence des données).

### ⭐ Bonus 1 : exploitation et déploiement
 
- Déploiement sur une machine virtuelle Linux avec Apache ou Nginx.
- HTTPS avec un certificat d’une autorité de certification locale.
- Comptes à privilèges minimaux et messages d’erreur sans détails techniques.
- Journalisation des événements de sécurité.
- Un script de sauvegarde des bases et une restauration testée.
 
### ⭐ Bonus 2 : gestion avancée des autorisation/authentification
 
- Autorisation déléguée avec OAuth 2.0,
- authentification avec OpenID Connect,
- authentification multifacteur,
- conteneurisation ou tests de sécurité automatisés. 

**Un bonus n’est noté que si le travail obligatoire est réalisé.**
 
---
 
## 4️⃣ 🧑‍🤝‍🧑 Règles de travail
 
- **Git.** Clonez le dépôt du mini-projet (sans le forker), utilisez le compte de l’équipe et poussez régulièrement. Chaque membre valide ses contributions sous son propre nom d’auteur.
- **Outils.** Les frameworks PHP sont interdits. Les bibliothèques spécialisées (JWT, journalisation) sont autorisées si elles sont citées et comprises.
- **Assistants IA.** Les prompts IA utilisés doivent obligatoirement se trouver dans un dossier nommé "prompts", en mentionnant le nom et la version du LLM utilisé.
- **Éthique.** Les tests d’attaque portent uniquement sur votre application, dans votre environnement de laboratoire. Tout test sur les systèmes de l’établissement, d’une autre équipe ou d’un tiers est interdit et sanctionné.
- **Participation.** Chaque membre contribue au développement, à l’analyse des risques, aux tests et à la documentation.
 
---
 
## 5️⃣ 📁 Livrables
 
- 💻 **Code source (Git, 20 Mo maximum).** Les deux architectures, les scripts de base de données avec des données fictives et les fichiers de configuration et de déploiement.
 
- 📖 **README.md (à la racine).** Problématique, noms des étudiants et répartition du travail, modules, profils et droits, entités, architectures, technologies, principaux risques et protections, instructions d’installation et comptes de test fictifs.
 
- 📓 **Carnet de sécurité.** Une fiche courte (une à deux pages) par vulnérabilité : risque et contexte, démonstration et observations, analyse, solution et justification, tests après correction, références (OWASP notamment).
 
- 📝 **Rapport (8 pages maximum).** Choix architecturaux, passage au distribué, difficultés, limites et améliorations. Il renvoie au README et au carnet sans les recopier.
 
- 🎬 **Vidéo (5 minutes maximum).** Fonctionnalités, deux architectures, attaques avant et après correction, déploiement.
 
- 🖥️ **Démonstration.** la démonstration se fera en présentiel ou en ligne. Prévoir la démonstration de l'Application fonctionnelle avec droits d’accès vérifiables et restauration d’une sauvegarde.
 
---
 
> 💡 La sécurité ne s’ajoute pas à la fin du développement : elle se construit dès la conception.
 
