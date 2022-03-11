# Utilisation de l'outil de vérification testContenuCDA

## Procédure pour vérifier un document CDA

**ÉTAPE 1 :	Préparer son environnement de vérification**

- Extraire le zip ***testContenuCDA.zip*** sur *votre bureau*.

**ÉTAPE 2 : 	Se positionner sur le bon répertoire pour lancer la vérification**

- Aller sur ***testContenuCDA\schematrons\moteur\gui***

**ÉTAPE 3 : 	Lancer la vérification**

- Lancer l’utilitaire ***TCC-GUI.exe***

### Sélection du fichier CDA à tester et du schématron correspondant
Dans la fenêtre suivante, vous devez sélectionner le fichier CDA à vérifier et le schématron correspondant : 

![](https://user-images.githubusercontent.com/6953007/150141728-0fd93a13-8c9a-49f5-bf8c-bd80cafe1944.png)

Pour sélectionner le fichier CDA à vérifier, cliquez sur la première icône : ![](https://user-images.githubusercontent.com/6953007/150141727-acb543d5-d516-4468-b499-5996ab3ed885.png)

Pour sélectionner le schématron à utiliser, cliquez sur la seconde icone : ![](https://user-images.githubusercontent.com/6953007/150141727-acb543d5-d516-4468-b499-5996ab3ed885.png) 

*Si vous ne sélectionnez aucun schématron, seule la conformité du fichier CDA au Volet Structuration minimale des documents de santé sera vérifiée.*


### Lancement de la procédure de vérification de conformité du fichier CDA
Pour lancer la vérification de la conformité du fichier CDA et la création des rapports de conformité,
cliquez sur le bouton « Création des rapports » dans la fenêtre suivante : 

![](https://user-images.githubusercontent.com/6953007/150141729-477b4c64-17f4-4c90-bbd8-5c27823ceab7.png)



Une fenêtre DOS s’ouvre et affiche les logs de l’exécution du contrôle de conformité.

![](https://user-images.githubusercontent.com/6953007/150141731-414c66b1-fee8-41db-8738-2f87a45648a4.png)

Il s’agit d’une fenêtre modale qui interdit l’accès à l’outil TCC-GUI durant toute son exécution.

Une fois le traitement terminé, la fenêtre DOS se ferme.

Les rapports de conformité ont été créés.

### Visualisation des rapports de conformité
La liste des rapports produits s’affiche sur la partie gauche de la fenêtre suivante :

![](https://user-images.githubusercontent.com/6953007/150141732-84137cda-687b-4425-8c20-ba7f2b832132.png)


En cliquant sur le nom d’un rapport, on affiche le détail du rapport sur l’écran de visualisation situé à droite de la fenêtre.

***Exemple 1 : Rapport sans erreur :***

![](https://user-images.githubusercontent.com/6953007/150141734-180fc9b3-1d31-4cde-aacb-8ccac4dfc7c3.png)



***Exemple 2 : Rapport faisant état d’une non-conformité au schéma CDA :***

![](https://user-images.githubusercontent.com/6953007/150141737-55ed01f2-8982-4b2c-bbe3-5c692c884f94.png)



***Exemple 3 : Rapport faisant état d’erreurs :***

![](https://user-images.githubusercontent.com/6953007/150141739-ac6b2603-266c-4d73-9bd9-1b90471d4669.png)