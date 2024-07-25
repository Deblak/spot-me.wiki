_Le chef d'oeuvre n'est pas un concours de start-up [...]. C'est un prototype._

# Projet Spot-me

Le projet Spot-me permet de géolocaliser des événements, des bons plans, des bonnes tables pour les partager avec une communauté. l'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable. Cependant, l'application sera utilisable avec un ordinateur de bureau.

## Principales fonctionnalités
 - Créer un compte (visiteur)
 - S'authentifier (anonyme)
 - Modifier son mot de passe (spoter)

 - Ajouter des spots (spoter)
 - Modifier des spots (spoter)
 - Supprimer des spots (spoter)

 - Consulter ses propres spots (spoter)
 - Accéder au spot des autres utilisateurs (tout le monde)
 - Ajouter des spots en favoris (spoter)
 - Retrouver ses spots favoris (spoter)

## Acteurs du projet (rôles)
 - Visiteur (utilisateur non enregistré) : un futur utilisateur qui n'a pas encore créé de compte
 - Anonyme (utilisateur enregistré) : un utilisateur enregistré qui n'est pas authentifié
 - Spoter (enregistré) : un utilisateur authentifié et qui partage ses spots

## Divers
 - Persona : utilisateur idéal avec son identité, culture, objectifs et frustrations
 - Benchmark, SWOT, MOSCOW
 - Gestion de projet
 - À partir du moment où des fonctionalités sont détaillées : maquettage, charte graphique (couleurs, icônographie, police)

## Conception et modélisation de la base de données

### Dictionnaire des données

#### Entité : spot

| Attribut    | Type     | Longueur/Précision | Obligatoire | Exemple |
|-------------|----------|--------------------|-------------|---------|
| **Nom**     | Texte    | 200                | Oui         | Bowling des Dunes |
| Description | Texte    | 2000               | Non         | Un super bowling en famille |
| Image       | Texte    | 41                 | Non         | aze-123-sdfr-456.jpg |
| **Latitude** | Décimal | 9,6    à vérifier  | Oui         | 48.8575475 |
|**Longitude**| Texte    | 9,6    à vérifier  | Oui         | 2.3513765 |

#### Entité : catégorie

| Attribut    | Type     | Longueur/Précision | Obligatoire | Exemples |
|-------------|----------|--------------------|-------------|----------|
| **Nom**     | Texte    | 100                | Oui         | Restaurant, Cinéma, Bar |


### Modèle Conceptuel des Données (MCD)
![mcd2](https://github.com/user-attachments/assets/773a06c6-18a6-4413-b9fb-d7eaf6b5f892)


### Modèle Logique des Données Relationnel (MLD-R)
![mld-r-2](https://github.com/user-attachments/assets/8c9e46e9-7dd4-4d3c-99c2-6595c867afe2)


### Modèle Physique des Données (MPD)
```sql

CREATE TABLE t_categories(
   category_name VARCHAR(200),
   CONSTRAINT t_categories_pkey PRIMARY KEY(category_name) 
);

CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   category_name VARCHAR(100),
   CONSTRAINT t_spots_pkey PRIMARY KEY (spot_name, spot_lat, spot_lng), 
   CONSTRAINT t_spots_fkey FOREIGN KEY (category_name) REFERENCES t_categories (category_name)
);

```
## Implémentation de la base de données
### Script DDL de mise en place de la base de donnée
```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;

CREATE TABLE t_categories(
    id_category INT GENERATED ALWAYS AS IDENTITY,
	category_name VARCHAR(100) NOT NULL,
        CONSTRAINT id_category_pkey PRIMARY KEY(id_category),
	CONSTRAINT t_category_name_ukey UNIQUE (category_name)
);

CREATE TABLE t_spots(
	id_spot INT GENERATED ALWAYS AS IDENTITY,
	spot_name VARCHAR(200) NOT null,
	spot_lat DECIMAL(9,6) NOT null,
	spot_lng DECIMAL(9,6) NOT null,
	spot_desc VARCHAR(2000),
	spot_img VARCHAR(41),
        category_name VARCHAR(100),

	CONSTRAINT t_id_spot_pkey PRIMARY KEY(id_spot),
	CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng),
	CONSTRAINT t_spots_fkey FOREIGN KEY (category_name) REFERENCES t_categories (category_name)
);
```

### Script DML d'initialisation des données
```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng, spot_desc) VALUES 
('Yann Couvreur', 48.8481804, 2.4340378, 'Patisserie en click and collect'),
('Chicken Story', 48.8555617, 2.4779655, 'Restauration rapide');
```