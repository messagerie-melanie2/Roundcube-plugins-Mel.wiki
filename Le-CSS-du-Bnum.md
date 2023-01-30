# Les variables
Vous trouverez la liste des variables dans les fichier [root.css](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/root.css).  
Il n'y pas encore de variables pour le mode sombre.
# Les boutons
![buttons](https://user-images.githubusercontent.com/28726532/215428217-f7fa408e-f200-42fa-a9cc-9200b0c95ca9.PNG)

Le Bnum alterne entre 3 boutons : 
* Le principal (le premier bouton sur l'image, fond bleu).
* Le secondaire (Le second bouton, fond blanc bord bleu).
* Les boutons spéciaux (Le troisième bouton, fond jaune).  

Dans tout les modes, les boutons ont un `border-radius` de `50px`.
## Le bouton principal
* Normal  
Fond : `#363a5b`/`var(--main-bckg-color)`  
Texte : `white`/`var(--secondary-text-color)`  
* Survol  
Fond : `#484d7a`/`var(--tierciary-bckg-color)`  
Texte : `white`/`var(--secondary-text-color)`  
## Le bouton secondaire
* Normal  
Fond : `transparent`/`var(--invisible)`  
Texte : `#363a5b`/`var(--main-text-color)`  
* Survol  
Fond : `#484d7a`/`var(--tierciary-bckg-color)`  
Texte : `white`/`var(--secondary-text-color)`  
## Le bouton spéciaux  
* Normal  
Fond : `#FDCF42`/N'importe quel couleur  
Texte : `#363a5b`/`var(--main-text-color)`  
* Survol  
Fond : `#484d7a`/`var(--tierciary-bckg-color)`  
Texte : `#FDCF42`/Fond normal
## Mode sombre
![image](https://user-images.githubusercontent.com/28726532/215434842-07b4f3d4-1a34-4991-9e62-2fdd1d54f923.png)
### Le bouton principal
Tout les boutons en mode sombre suivent ce modèle :   
* Normal
Fond : `transparent`/`var(--invisible)`   
Texte : `#E1C58F`  
Bordure : `#E1C58F`  
* Survol
Fond : `#2E2E2E`  
Texte : `#E1C58F`  
Bordure : `#E1C58F` 
* Actif
Fond : `#E1C58F`  
Texte : `black`  
Bordure : `#2E2E2E` 
  



