# Lexique: #

Le nom des fonctions doit être précédé du nom de module

    Tree::Nom_fonction
   
Vous devez inclure le module dans votre project avant son utilisation


    XIncludeFile "Tree.pbi"

## Initialisation ##

#### Create(id,X.i,Y.i,W.i,H.i) 
> _Création d'un nouvelle arbre, noter bien que vous pouvez créer plusieurs arbres sur la même fenêtre ou sur des fenêtre différentes_ 

>+ **Id** Numéro d'identifiant ou #Pb_Any
+ **X,Y,W,H** position du TreeVieew dans la fenêtre
+ **VALEUR DE RETOUR** 
  + L’identifiant du nouvelle arbre
  + `-1` en cas d'échec 

## Ajout d'éléments ##

#### AddItem(idTree,Position,Text$,Image=0,Nivels=0)
> _Ajout d'un nouvel élément à l'arbre_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
 + **Position** nom utilisé actuellement renseigné `-1` 
 + **Text$** le texte du noeud
 + **Image** l'adresse d'un image qui servira d'icone ou 0 si pas d'icone
    + Remarque: _L'image doit être précédemment chargé avec **IncludeBinary** elle passée à la procédure comme suit_         
      `?LabelImage`
 + **Nivels** Le niveau de parenté (Ex:0 pas de Parent) (Ex: 1 fils du parent 0) etc...

## Paramétrage de l'arbre ##

> _L'arbre peut-être personnalisé suivant vos envies, vous pouvez modifié la couleur les icones etc..._

#### SetIconeImage(idTree,IcoEpande,IcoCollapse,IcoCheckOn,IcoCheckOf)
> _Modifie les icones de l'arbre_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **IcoEpande** L'icone quand le noeud est ouvert
>+ **IcoCollapse** L'icone quand le noeud est fermé
>+ **IcoCheckOn** L'icone quand la case à cocher est chochée
>+ **IcoCheckOf** L'icone quand la case à cocher est décochée

#### SetIconSize(idTree,expandSize,checkboxSize,iconeSize)
> _Modifie la taille des icones de l'arbre_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **expandSize** La taille de l'icone quant le noeud est ouvert ou fermé
>+ **checkboxSize** La taille de l'icone de la case à cocher
>+ **iconeSize** La taille de l'icone de l'élément

#### SetGeneralSize(idTree,HeightLine,LeftMargin,UpMargin,marginLineH,ItemOffset)
> _Modifié les tailles générales de l'arbre_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **HeightLine** La hauteur de ligne
>+ **LeftMargin** La marge de gauche
>+ **UpMargin** La marge du haut
>+ **marginLineH** La marge de la ligne suppérieur
>+ **ItemOffset** La taille du retrait des enfants
>+ **Remarque:** Si vous ne voulez pas modifié une taille spécifique, vous pouvez renseigner #Pb_Ignore

#### SetColor(idTree,BgColor,FgColor,SelectBgColor,SelectFgColor,LineColor)
> _Modifier les couleurs de l'arbre_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **BgColor** La couleur de fond
>+ **FgColor** La couleur des textes
>+ **SelectBgColor** La couleur de fond quand l'élément est sélectionné
>+ **SelectFgColor** La couleur de texte quand l'élément est sélectionné
>+ **LineColor** La couleur des lignes de liaison entre les éléments

## Paramétrage des éléments ##

> _Les élément peuvent être personnalisé suivant vos divers besoins, on peut leurs affectés une valeur, un type, désactivé la casse à cocher, désactivé la sélection etc..._ 

#### SetData(idTree,item,type,value)
> _Fixe une valeur et type de votre choix à un élément_ 
> _**Remarque:** Le type et la valeur seront renvoyé par des procédures callback ou uns fonction spécifique._

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
 
>+ **Item** Le numéro d'élément (suivant le nombre d'élément ajouté le première élément commence à 0)
>+ **type** Le type d'élément 
>    + peut être par exemple une constante ou n'importe quel valeur numérique (Ex: 0 si ne voulez pas utiliser cette fonction)
>+ **value** Une valeur numérique de votre choix

#### DisableCheckBox(idTree,item,State.b)
> _Active ou désactive la case à cocher devant l'élément_


>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **Item** Le numéro d'élément (suivant le nombre d'élément ajouté le première élément commence à 0)
>+ **State** l'état de la case à cocher (désolé mais inversé par rapport à Pb)
     + #True la case à cocher sera activée
     + #False la case à cocher sera désactivée

#### DisableModeSelect(idTree)
> _Désactive la sélection de tous les éléments de l'arbre, cette fonction peut être utile si vous désirez n'utiliser que les cases à cocher_

#### DisableItemSelected(idTree,item,State.b)
> _Active ou désactive la sélection pour un élément spécifique_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **Item** Le numéro d'élément (suivant le nombre d'élément ajouté le première élément commence à 0)
>+ **State** l'état du mode de sélection (désolé mais inversé par rapport à Pb)
     + #True la sélection sera activée
     + #False la sélection sera désactivée

## Ajout de boutons de contrôle

#### AddItemButton(idTree,item,icone,size,*callBack,HelpMsg.s="")
> _Ajouter un bouton de contrôle_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **Item** Le numéro d'élément (suivant le nombre d'élément ajouté le première élément commence à 0)
>+ **icone** Un icone qui représentera le bouton.
     + L'icone doit être précédemment chargé avec IncludeBinary, il est passé avec son label comme suit
      ?Label
>+ **size** La taille de l'icone (ex: 32,24,...)
>+ **callBack** Procédure callback qui sera appelée après un clique gauche sur le bouton
   + **La procédure** doit être renseignée comme suit
     + **Procedure**(Type,Value)
          + **Type** renseigné avec **SetData**
          + **Value** renseigné avec **SetData**
>+ **HelpMsg** Message d'aide qui sera affiché au survol du bouton, pas d'aide si vide.

#### **ChangeBtItem**(idTree,item,button,icone,size,*callBack)
>_Modifier l'icone et la procédure callback d'un bouton_

>+ **idTree** L'identifiant précédemment renseigné ou récupère avec **Create**
>+ **Item** Le numéro d'élément (suivant le nombre d'élément ajouté le première élément commence à 0)
>+ **button** Suivant le nombre de boutons ajouté à l'élément (le premier bouton commence à 0)
>+ **icone** Un icone qui représentera le bouton.
     + L'icone doit être précédemment chargé avec IncludeBinary, il est passé avec son label comme suit
      ?Label
>+ **size** La taille de l'icone (ex: 32,24,...)
>+ **callBack** Procédure callback qui sera appelée après un clique gauche sur le bouton
   + **La procédure** doit être renseignée comme suit
     + **Procedure**(Type,Value)
          + **Type** renseigné avec **SetData**
          + **Value** renseigné avec **SetData**
