# UniShop – Évaluation 1 : Déploiement

Lokmen Hajji – Architecture logicielle

## Contenu
- `Compte_rendu_Evaluation_1.pdf` : compte rendu et captures
- `UniShop-corrige.war` : application à déployer
- `src/`, `pom.xml` : code source corrigé
- `database/unishop_db.sql` : script de la base

## Correction par rapport à la version fournie
- `CommandeServlet.java` : antislashs doublés (le code ne compilait pas)
- Classes recompilées (le WAR d'origine donnait `NoSuchMethodError`)

## Déploiement
1. Exécuter le script SQL et créer l'utilisateur de la base.
2. Copier MySQL Connector/J 9.4.0 dans `lib` de Tomcat 11.
3. Copier `UniShop-corrige.war` dans `webapps` sous le nom `UniShop.war`.
4. Renseigner `WEB-INF/classes/db.properties`, puis redémarrer Tomcat.
5. Ouvrir http://localhost:8080/UniShop/produits
