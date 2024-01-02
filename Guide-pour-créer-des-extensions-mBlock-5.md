# Guide pour créer des extensions mBlock 5

## Introduction

Ce guide explique comment créer des extensions pour mBlock 5, en se concentrant sur l'utilisation de la plateforme [mBlock Extension Builder](https://ext.mblock.cc/), la création de blocs, et la configuration des paramètres de ces blocs.


## Commencer la création d'une extension

### Accéder à mBlock Extension Builder

-   Rendez-vous sur [mBlock Extension Builder](https://ext.mblock.cc/).
-   Créez un compte ou connectez-vous si vous en avez déjà un.

### Créer une nouvelle extension

-   Cliquez sur "My Plugin" > "My Extension".
-   Sélectionnez "Add extension".
-   Choisissez le modèle approprié, tel que "Default Arduino Template" pour les extensions Arduino.

### Configurer les informations de base

-   Nommez votre extension.
-   Ajoutez une description, une image de couverture, et d'autres informations de base.

## Types de blocs

Les blocs dans mBlock sont classés en plusieurs catégories selon leur fonction :

1.  **Command** : Exécute des actions ou des commandes.
2.  **String** : Renvoie ou manipule des chaînes de caractères.
3.  **Number** : Gère les valeurs numériques.
4.  **Boolean** : Utilisé pour des conditions logiques.
5.  **Events** : Blocs déclencheurs d'actions.
6.  **Conditional** : Exécute des blocs basés sur des conditions.

## Types de Paramètres et Configurations

Chaque type de paramètre a des options de configuration spécifiques :

### Types de Paramètres

1.  **String** :
    
    -   Permet l'entrée de texte ou de blocs textuels.
    -   **Configuration** : Nom, valeur par défaut, option de priorité numérique.
2.  **Number** :
    
    -   Accepte uniquement des valeurs numériques.
    -   **Configuration** : Nom, valeur par défaut.
3.  **Boolean** :
    
    -   Pour des valeurs vraies/fausses.
    -   **Configuration** : Nom, valeur par défaut.
4.  **Dropdown** :
    
    -   Liste déroulante avec des options prédéfinies.
    -   **Configuration** : Nom, valeur par défaut, contenu et valeurs de la liste déroulante.
5.  **Color, Angle, Image, Custom widget** :
    
    -   Paramètres spécifiques pour les couleurs, angles, images et widgets personnalisés.
6.  **Variable dropdown, Variable input dropdown** :
    
    -   Pour sélectionner ou entrer des variables.
    -   **Configuration** : Nom, valeur par défaut, option de priorité numérique.

### Attributs supplémentaires

-   Options pour agrandir l'espace entre les blocs, ajouter une case à cocher pour lire la valeur, et définir le transcodage par défaut.

## Conseils et bonnes pratiques

-   **Clarté et simplicité** : Les blocs doivent être clairs et concentrés sur une fonctionnalité unique.
-   **Documentation complète** : Fournissez des descriptions et des exemples pour chaque bloc et paramètre.
-   **Test et validation** : Testez soigneusement vos blocs dans divers scénarios pour assurer leur fonctionnement correct.

[Source](https://www.yuque.com/makeblock-help-center-en/extension-builder/extension-configuration)