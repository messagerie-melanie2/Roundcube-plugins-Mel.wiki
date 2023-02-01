# Les variables
Vous trouverez la liste des variables dans les fichier [root.css](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/root.css).  
Il n'y pas encore de variables pour le mode sombre.
# Le mode sombre, en général
Le mode sombre utilise ces couleurs de fonds : 
Base : `#1F2933`  
Fond 1 : `#323F4B`  
Fond 2 : `#3e4c59`   
Fond 3 : `#181C28` => Barre de navigation secondaire  
Fond 4 : `#1f2933` => Barre de navigation principale  
Comme couleur de texte, on utilise : 
Texte pour fond sombre : `#96b9e7`   
Texte pour fond "clair" : `#c7dfff`  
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
## CSS
Vous pouvez trouver le css dans le fichier [style.less](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/6e781b49766b111c432b4d5382957b3707f5b8df/skins/mel_elastic/styles/less/style.less#L2326).  

```
.mel-button { /*principal*/
  transition: all 0.1s ease-in;
  color: var(--secondary-text-color);
  background-color: var(--main-bckg-color);
  border-color: var(--mel-button-border-color);
  display: inline-block;
  width: -moz-fit-content;
  width: fit-content;
  border-radius: 50px;
  padding: 5px 10px;
  cursor: pointer;
}

.mel-button.secondary{ /*secondaire*/
    1. background-color: var(--invisible);
    2. color: unset;
    3. border-style: solid;
    4. border-width: thin;
    5. border-color: var(--mel-button-border-color);
}


.mel-button:hover,
.mel-button.secondary:hover{
  background-color: var(--tierciary-bckg-color);
  border-color: var(--mel-button-border-color-alt);
}

.my_favorites{ /*Spécial*/
    border-radius: 50px;
    background-color: #FDCF42;
    color:#363A5B;
    padding: 5px 10px;
    cursor: pointer;
    border: solid;
    border-color: #FDCF42;
    border-width: thin;
    transition: all 0.1s ease-in;
}

.my_favorites:hover
{
      background-color: #484D7A;
      border-color: #484D7A;
      color: #FDCF42;  
}

```
### Mode sombre
```
html.dark-mode .my_favorites,
html.dark-mode .mel-button {
	background-color: transparent;
	color: #E1C58F;
	border-color: #E1C58F;
        border-width: thin;
}

html.dark-mode .my_favorites:hover
html.dark-mode .mel-button:hover {
	background-color: #2E2E2E!important;
        color: #E1C58F!important;
}

html.dark-mode .my_favorites:active
html.dark-mode .mel-button:active {
	background-color: #E1C58F!important;
        color:black!important;
        border-color: #2E2E2E!important;
}

```

# Le corps
![image](https://user-images.githubusercontent.com/28726532/215438545-4d4534c6-f712-4052-85ea-3a3bcd639467.png)
Le fond de la page est blanche : `white`.  
Le texte est de couleur : `#363a5b`/`var(--main-text-color)`.  
La page est découpée en 3 colonnes : 
## La colonne de gauche
Il s'agit de la colonne qui va gérer l'affichage de la colonne centrale.  
Fond : `#363a5b`  
Texte: `white`  
## La colonne centrale
Il s'agit de la colonne qui va gérer le contenu de la colonne de droite.  
Fond : `#484d7a`  
Texte: `white`  
## La colonne de droite
"Le fond de la page est blanche : `white`.  
Le texte est de couleur : `#363a5b`/`var(--main-text-color)`. "
## Mode sombre
![image](https://user-images.githubusercontent.com/28726532/215440349-a2846de4-fa84-4da3-8f48-df91d73399a2.png)
### La colonne de gauche
Il s'agit de la colonne qui va gérer l'affichage de la colonne centrale.  
Fond : `#323F4B`  
Texte: `#c7dfff`  
### La colonne centrale
Il s'agit de la colonne qui va gérer le contenu de la colonne de droite.  
Fond : `#3e4c59`  
Texte: `#c7dfff`  
### La colonne de droite
Fond : `#323F4B`    
## Gestion des listes
Au survol, un item de la liste prend la couleur de l'autre colonne et vice-versa.
## Panneaux
![image](https://user-images.githubusercontent.com/28726532/215490209-05f27081-59a4-49a1-aab7-59f347b4b6ab.png)
![image](https://user-images.githubusercontent.com/28726532/215490505-3359f698-556a-45d5-b4e4-954bd62b7ed8.png)  
Pour ce genre de panneaux/de cadres, il faut utiliser la couler de fond `#F0F0F0` en mode clair et `#323F4B` en mode sombre.  
# Les onglets
Il existe 2 types d'onglets : 
## Principaux
![image](https://user-images.githubusercontent.com/28726532/215490826-617bacb1-4f25-4e3a-bc3e-4521674915f5.png)
Les onglets ont la couleur de l’arrière plan, l’actif et le survolé est souligné avec une couleur de texte `#5069bc`.  
Les onglets principaux ont les classes « mel-tab » et « mel-tabheader ».
## "Cadres"
![image](https://user-images.githubusercontent.com/28726532/215490955-4f24c993-96ab-4b5f-a25b-622b5829cffd.png)   
border-radius-top de `5px`, fond de couleur `#F0F0F0` et pas de fond de survol pour les actifs.  
Pour les inactifs, survol de couleur `#F0F0F0` et fond de couleur `#DBDBDB`.  
Dans les 2 cas, le texte possède la couleur du texte, soit `#3A3E5E`.  
## Mode Sombre
### Principaux
![image](https://user-images.githubusercontent.com/28726532/215506782-8d1e3af6-554c-4075-ab64-8054e35eb483.png)  
Le style change du mode clair pour être plus visible.  
Il y a une bordure en bas et à gauche de couleur `E1C58F`, texte de même couleur et fond transparent.  
Au survol et actif, la couleur de fond devient `E1C58F` et celle du texte `#2E2E2E`.
### "Cadre"
![image](https://user-images.githubusercontent.com/28726532/215509198-07d57f74-762e-413b-a8a3-376dc2f83fa0.png)  
border-radius-top de `5px`, fond de couleur `#323F4B` et pas de fond de survol pour les actifs. Texte de couleur `#c7dfff`.   
Pour les inactifs, survol de couleur `#2E2E2E` et texte de couleur `#E1C58F`.    
Pour les inactifs, sans changements, fond de couleur `#3e4c59` et texte de couleur `#c7dfff`. 

## CSS
Le css se trouve ici pour les [principaux](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/6e781b49766b111c432b4d5382957b3707f5b8df/skins/mel_elastic/styles/less/style.less#L2880) et ici pour les [secondaires](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/6e781b49766b111c432b4d5382957b3707f5b8df/plugins/mel_portal/skins/elastic/mel-portal.css#L46).
```
/*principaux*/
.mel-tabheader {
  font-size: larger;
  white-space: nowrap;
  border-color: transparent!important;
  border-right-style: solid!important;
  border-width: 1px!important;
  border-right-color: var(--tab-header-right-border-color) !important;
  border-radius: 0px!important;
}
.mel-tabheader.last {
  border: none!important;
}
.mel-tab {
  cursor: pointer;
  padding: 0 15px;
  display: inline-block;
}
.mel-tab:hover {
  color: var(--mel-tab-text-color) !important;
  text-decoration: underline;
}
.mel-tab.active {
  color: #5069bc !important;
  text-decoration: underline;
  cursor: initial;
}

/*Autres*/
.tablinks
{
  /* font-size: 18px; */
  background-color:#DBDBDB;
  color:#3A3E5E;
  border-bottom-left-radius: 0px;
  border-bottom-right-radius: 0px;
  border:0px;
  /* width: 50%; */
}

.tablinks:hover
{
  background-color:#F0F0F0;
  color:#3A3E5E;
  border-bottom-left-radius: 0px;
  border-bottom-right-radius: 0px;
  border:0px;
}

.tablinks.selected
{
  background-color:#F0F0F0;
  color:#3A3E5E;
  border-bottom-left-radius: 0px;
  border-bottom-right-radius: 0px;
  border:0px;
}
```
### Mode sombre
```
/* Principaux */
html.dark-mode .mel-responsive-tabheader.mel-responsive-tab,
html.dark-mode .mel-tab.mel-tabheader{
    color:#E1C58F!important;
	border-color: #E1C58F!important;
    border-left: solid thin!important;
    border-bottom: solid thin!important;
    border-top: none!important;
    border-right: none!important;
    border-top-left-radius: 0!important;
    text-decoration: none!important;
}

html.dark-mode .mel-responsive-tabheader.mel-responsive-tab:hover,
html.dark-mode .mel-tab.mel-tabheader:hover
{
    background-color: #2E2E2E!important;
}

html.dark-mode .mel-responsive-tabheader.mel-responsive-tab.selected,
html.dark-mode .mel-tab.mel-tabheader.active
{
    background-color: #E1C58F!important;
    color:#2E2E2E!important;
	border-color: #2E2E2E!important;
}

/* Autres */
html.dark-mode .tablinks{
    background-color: #3e4c59;
    color:#c7dfff;
}

html.dark-mode .tablinks:hover{
    background-color: #2E2E2E;
    color: #E1C58F;
}

html.dark-mode .tablinks.selected
{
    background-color: #323F4B;
}

```
# Navigation principale
![image](https://user-images.githubusercontent.com/28726532/215989077-7b3dba14-f6ee-4109-afd3-b05625aee51c.png)  
La navigation principale est un menu à position fixe à gauche de `60px` au "repos" dont la hauteur fais l'écran.  
Pour les écrans plus petit, les boutons vont dans "plus d'application" pour ne pas avoir à scroller :  
![image](https://user-images.githubusercontent.com/28726532/215989747-cd104467-cee3-4f9a-bcc0-3e21a058cf93.png)  
Position : `absolute`/`top:0`,`left:0`  
Texte : `white`  
Fond : `#2C3054`  
Fond Survol : `#484D7A`  
Fond Actif : `#484D7A`   
## Fonctionnement
Au survol, la barre change de forme, elle s’agrandit et affiche le nom des applications.  
Au focus, seul l'application "focus" est déployé :    
![image](https://user-images.githubusercontent.com/28726532/215990541-582de38a-6814-4689-8ee5-a65310bd8f7a.png)    

## Mode Sombre
![image](https://user-images.githubusercontent.com/28726532/216014103-0ee47b82-b079-419e-a301-67d6e4c9121c.png)  
En mode sombre, la couleur change et une bordure droite est ajoutée. Le fonctionnement reste identique.  
Texte : `white`  
Fond : `#1f2933`  
Fond Survol : `#323F4B`  
Fond Actif : `#323F4B`  
Bordure de droite : `1px solid #4d6066`

## CSS
Vous pouvez trouver les css du mode clair [ici](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/taskbar.css), ou, voici un aperçut ci-dessous.  
```
#layout-menu {
    background-color:#2C3054;
    position: fixed;
    height: 100%;
    z-index: 999;
}

#taskmenu{
    display: flex;
    flex-direction: column;
    max-height: 100%;
}

#taskmenu a.selected, #taskmenu a:hover, #taskmenu a.selected:hover, #taskmenu .action-buttons a:hover,
#otherapps a.selected, #otherapps a:hover, #otherapps a.selected:hover, #otherapps .action-buttons a:hover,
#otherapps a:hover span
{
    background-color: #484D7A;     
}
```

### Mode sombre 
C'est [ici](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/style.dark.css#L22), ou, voici un aperçut ci-dessous.
```
/******** Navigation principale ********/

html.dark-mode nav.otherapps,
html.dark-mode #layout-menu {
    background-color:#1f2933;
    color:#c7dfff;
}

html.dark-mode #frame-mel-history
{
    background-color:#1f2933;
}

html.dark-mode nav.otherapps
{
    border-right: 1px solid rgb(77, 96, 102);
}

html.dark-mode #otherapps a
{
    background-color:#1f2933!important;
    color:#c7dfff!important;
}

html.dark-mode #otherapps a:focus
{
    background-color: #181C28!important;
}

html.dark-mode #otherapps a:hover,
html.dark-mode #otherapps a.selected,
html.dark-mode #taskmenu a.selected, 
html.dark-mode #taskmenu a:hover, 
html.dark-mode #taskmenu a.selected:hover, 
html.dark-mode #taskmenu .action-buttons a:hover, 
html.dark-mode #otherapps a.selected, #otherapps a:hover, 
html.dark-mode #otherapps a.selected:hover, 
html.dark-mode #otherapps .action-buttons a:hover, 
html.dark-mode #otherapps a:hover span,
html.dark-mode #layout-menu:hover a:hover > span.inner, 
html.dark-mode #layout-menu.force-open a.force-hover > span.inner,
html.dark-mode #layout-menu:hover a.selected > span.inner, 
html.dark-mode #layout-menu.force-open a.selected > span.inner,
html.dark-mode #taskmenu a:focus,
html.dark-mode #layout-menu a:focus > span.inner, 
html.dark-mode #layout-menu span > a:focus > span.inner,
html.dark-mode .barup > .wrapper > .user
{
    background-color: #323F4B !important;
    color:#c7dfff;
}

html.touch.dark-mode #layout-menu a > span.inner, 
html.touch.dark-mode #layout-menu span > a > span.inner, 
html.dark-mode #layout-menu:hover a > span.inner, 
html.dark-mode #layout-menu:hover span > a > span.inner, 
html.dark-mode #layout-menu.force-open a > span.inner, #layout-menu.force-open span > a > span.inner, 
html.dark-mode #layout-menu a:focus > span.inner, 
html.dark-mode #layout-menu span > a:focus > span.inner
{
    border-color:#4e5051; 
}

```

# Formulaires
## "Inputs" classiques, "textareas" & "selects"
Il existe 2 types de champs :  
Ceux qu'on trouve quasiment partout et sur fond blanc uniquement.  
![image](https://user-images.githubusercontent.com/28726532/216016580-6a63fd86-6921-4c05-810c-a4c87e7378e8.png)  
![image](https://user-images.githubusercontent.com/28726532/216017004-3c99fe3a-cb6d-4b72-96d5-82afef25cb0b.png)  
Ces champs ont des bordures arrondies, une couleur de fond `#F0F0F0`, une bordure fine de couleur `#F0F0F0`.
Au focus, la bordure prend une couleur `#484D7A` et une ombre est ajouté au champ : `0 0 0 0.2rem #c8cdfc59`

Normal :  
Fond : `#F0F0F0` 
Bordure : `solid thin #F0F0F0`  
Bordure arrondie : `60px`  

Au focus :   
Couleur de la bordure : `#484D7A`  
Ombre (box-shadow) : `0 0 0 0.2rem #c8cdfc59`  

### Mode Sombre
![image](https://user-images.githubusercontent.com/28726532/216018404-3b27b68e-76f3-4741-9b30-06baf90b2ab1.png)  
![image](https://user-images.githubusercontent.com/28726532/216018444-cc8d1ee0-61d9-4ba2-a509-93dbfed37beb.png)  
Normal :  
Fond : `transparent`  
Texte : `#E1C58F`  
Bordure : `solid thin #E1C58F`  
Bordure arrondie : `60px`  

Au focus :   
Texte : `#e2e7e9`  
Ombre (box-shadow) : `0 0 0 0.2rem #c8cdfc59`  

### CSS
C'est [ici](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/forms.css#L102).
```
textarea.input-mel,
select.input-mel,
input.input-mel {
	border-radius: 60px;
	background-color: #F0F0F0;
	border-color: #F0F0F0;
}

textarea.input-mel:focus,
select.input-mel:focus,
input.input-mel:focus {
	background-color: #F0F0F0;
	border-color: #484D7A;
	box-shadow: 0 0 0 .2rem #C8CDFC59;
}

```

#### Mode Sombre
C'est [ici](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-23.2/skins/mel_elastic/styles/style.dark.css#L939).
```
html.dark-mode textarea.input-mel
html.dark-mode select.input-mel, 
html.dark-mode input.input-mel,
{
    background-color: transparent!important;
    color:#E1C58F!important;
    border-color: #E1C58F!important;  
}
```

## Champs recherche
![image](https://user-images.githubusercontent.com/28726532/216021417-03cf552f-9309-4232-97d2-0a8eeb94b6d2.png)  
Il s'agit d'un "input-group" qui contient l'input et un symbole en forme de loupe.
```
<div class="input-group">
  <label class="sr-only" for="barup-search-input">Rechercher</label>
  <input id="barup-search-input" value="" type="text" onmousedown="" onclick="rcmail.command('mel.search.global.show', this)" title="Recherche globale : recherche dans les contacts, les mails ansi que l'agenda." onchange="rcmail.command('mel.search.global', this)" placeholder="Recherche globale..." class="form-control mel-focus">
  <div class="input-group-append">
    <span class="icofont-search input-group-text"></span>
  </div>
</div>
```

Normal :  
Fond : `white`  
Bordure : `solid thin #424665`  
Arrondie de la bordure : `60px`  
Pas de bordure à droite.  

Focus :  
Ombre : `0 0 0 0.2rem #484d7a69`  

### Mode Sombre
![image](https://user-images.githubusercontent.com/28726532/216022785-e9ed7bcc-41cb-454d-8a86-200de6091314.png)  
Normal :  
Fond : `transparent`  
Bordure : `solid thin #E1C58F`  
Arrondie de la bordure : `60px`  
Pas de bordure arrondie à droite.

Focus :  
Ombre : `0 0 0 0.2rem #e1c58f69`  

Pour l'icône : 
Fond : `transparent`  
Bordure : `solid thin #E1C58F`  
Arrondie de la bordure : `60px`  
Pas de bordure arrondie à gauche.

### CSS
```
.search > .input-group >.form-control
{
    border-right: none;
    border-color:#424665;
    border-bottom-left-radius: 15px;
    border-top-left-radius: 15px;
}

.search > .input-group > .input-group-append > .input-group-text
{
    background-color: white;
    border-bottom-right-radius: 15px;
    border-top-right-radius: 15px;
    border-color:#424665;
}

.mel-focus:focus {
    box-shadow: 0 0 0 0.2rem #484D7A69;
}
```
#### Mode Sombre
```
html.dark-mode #eventedit .edit-alarm-value, 
html.dark-mode #eventedit .edit-alarm-offset, 
html.dark-mode #eventedit .edit-alarm-related,
html.dark-mode .input-group-append > button.input-group-text.mel-text,
html.dark-mode #wspf.form-control.input-mel,
html.dark-mode .search > .input-group > .form-control,
html.dark-mode .search > .input-group > .input-group-append > .input-group-text,
html.dark-mode .mel-input-container.form-control.input-mel,
html.dark-mode body.task-calendar select.mel-input.calendar,
html.dark-mode #wsp-search-input,
html.dark-mode .mel-search-group > .input-group-append > .input-group-text,
html.dark-mode .searchbar.menu
{
	background-color: transparent;
        color:#E1C58F;
	border-color: #E1C58F;
}

html.dark-mode .btn-secondary:focus, html.dark-mode .tiny-rocket-chat:focus, html.dark-mode .mel-focus:focus, html.dark-mode .mel-focus.focused, html.dark-mode .input-child-mel-focus input:focus, html.dark-mode .a-child-mel-focus a:focus, html.dark-mode .mel-button:focus {
    box-shadow: 0 0 0 .2rem #E1C58F69;
}
```