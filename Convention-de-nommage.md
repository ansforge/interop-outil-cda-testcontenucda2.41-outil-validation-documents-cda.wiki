Afin de faciliter la gestion des schématrons, la convention de nommage des schématrons suivante a été définie : 

*Type\_NomModèle\_Domaine.sch*


- ***Type* (obligatoire)** :
- **S** : pour les schématrons de section,
- **E** : pour les schématrons d’entrée,
- **JDV** : pour les schématrons de jeu de valeurs.



- ***NomModèle* (obligatoire) :** Le nom du modèle correspond au nom de la section, de l’entrée ou du JDV qui doit être testé. Le nom suivra la logique de l’UpperCamelCase, qui signifie que la première lettre de chaque mot sera en majuscule.** 

Les extensions **\_ANS** des sections et des entrées permettent d’identifier celles créées par l’ANS.

Les noms des JDV contiennent une extension **\_CISIS**.

- ***Domaine* (sous condition) :**
  - **\_int** : pour les contrôles aux spécifications internationales IHE (**pour les entrées uniquement** car il n’y a pas de spécificités FR pour les sections)
  - **\_fr :** pour les contrôles aux spécifications françaises du CI-SIS (**pour les entrées uniquement** car il n’y a pas de spécificités FR pour les sections)
  - **\_NomDuDocument** : pour les contrôles spécifiques à un modèle de document du CI-SIS français. Les schématrons spécifiques à un document du CI-SIS français peuvent porter sur un élément de l’en-tête, une section ou une entrée. Dans ce cas, il n’y a pas d’extension \_fr ni \_int.

Exemples :

- Le fichier *S\_CodedCarePlan.sch* est le schématron qui vérifie la **conformité aux** **spécifications IHE de la section** « Coded Care Plan ».

- Le fichier *S\_codedPhysicalExam\_CSE-CS24.sch* est le schématron qui vérifie la conformité aux **spécifications** du modèle CSE-CS24 **de la section «** *Coded Physical Exam »*.

- Le fichier *E\_concernEntry\_int.sch* est le schématron qui vérifie la **conformité aux** **spécifications IHE de l’entrée** « Concern Entry ».

- Le fichier *E\_concernEntry\_fr.sch* est le schématron qui vérifie la **conformité aux** **spécifications françaises de l’entrée** « Concern Entry ».