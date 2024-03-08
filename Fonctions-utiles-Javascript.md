Voici les fonctions utiles, si vous voulez avoir une documentation plus complète, c'est [ici](https://messagerie-melanie2.github.io/Bnum/Documentation/#la-synchronisation-caldavcarddav-bas%C3%A9e-sur-sabredav) !

# La skin `mel_elastic`

On peut accéder à la classe via `window.MEL_ELASTIC_UI`.

## Les thèmes
* `window.MEL_ELASTIC_UI.color_mode()` récupère si on est en thème clair `light` ou sombre `dark`.
* `window.MEL_ELASTIC_UI.switch_color()` bascule entre le thème clair et sombre. Active l'évènement roundcube `switch_color_theme` avant.
* `window.MEL_ELASTIC_UI.get_themes()` récupère la liste des thèmes.
* `window.MEL_ELASTIC_UI.get_current_theme()` récupère le nom du thème courant
* `window.MEL_ELASTIC_UI.get_current_theme_picture()` récupère diverses infos sur le thème courant

## html
* `window.MEL_ELASTIC_UI.create_loader(id, absoluteCentered = true, generate = true)` génère le loader du bnum.  
si `generate` vaut `true`, on le récupèrera sous forme jquery, sinon, sous forme `mel_html`.

![bnumloader](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/assets/28726532/a105c4aa-9eee-4de5-bfa1-887b598736c4)

## css
`window.MEL_ELASTIC_UI.css_rules` donne accès à une classe qui permet d'ajouter ou non du css dans le bnum.
* `window.MEL_ELASTIC_UI.css_rules.add(key, rule)` avec `key` un string qui permet de récupérer la règle plus tard si on en a besoin pour la supprimer par exemple, et `rule` qui est la règle à ajouter.  
Cette fonction ajoute dynamiquement un style css.
  
Exemple : 
```
window.MEL_ELASTIC_UI.css_rules.add('paragraphe_rouge', 'p{color:red;}');
```
* `window.MEL_ELASTIC_UI.css_rules.addAdvanced(key, selector, ...rules)` avec `key` un string qui permet de récupérer la règle plus tard, `selector` qui est le sélecteur (ex : `.maclass.success span:before`) et `rules` qui est une liste de règle.  
  
Exemple : 
```
window.MEL_ELASTIC_UI.css_rules.addAdvanced('paragraphe_rouge_back_bleu', 'p', 'color:red', 'background-color:blue');
```
* `window.MEL_ELASTIC_UI.css_rules.remove(key)` supprime une règle
* `window.MEL_ELASTIC_UI.css_rules.removeRules(...keys)` supprime plusieurs règles
* `window.MEL_ELASTIC_UI.css_rules.ruleExist(keys)` vérifie si une règle existe
* `window.MEL_ELASTIC_UI.css_rules.getStyleSheet()` récupère la feuille de style "dynamique"
* `window.MEL_ELASTIC_UI.css_rules.reset()` remet à zéro la feuille de style "dynamique"

# `mel_metapage_utils`
`mel_metapage_utils` est un fichiers js qui contient de nombreuses constantes et de nombreuses fonctions utiles.
## Les fonctions accessible sans passer par l'objet `mel_metapage`
* `delay(ms)` => Met en pause la fonction pendant x millisecondes, est asynchrone
* `isAsync(function)`=> Vérifie si une fonction est asynchrone ou non
* `wait(callback, waitTime = 500)` attend qu'une valeur soit fausse, `waitTime` en ms.
* `ping(url, useSSl = true)` vérifie qu'une url distante est accessible
* `mceToRcId(txt)` convertit un texte non lisible par une bdd en texte lisible par un bdd
* `decode_imap_utf7`
* `melSetCookie`
* `getCookie`
* `removeCookie`
## Les fonctions importantes
Ces fonctions nécessitent de passer par `mel_metapage.Functions`
* `copy(text)` copie un texte dans le presse papier
* `url(task, action = '', params = null)` récupère une url du bnum
* `change_frame(frame, changepage = true, waiting = false, args = null, actions = [])` change de frame (asynchrone)
* `change_page(task, action = null, params = {}, update = true, force = false)` change de frame, permet de forcer le changement de source de l'iframe (asynchrone)
* `frame_back(wait = true, default_frame = null)` revient à la frame d'avant (asynchrone)
* `title(url)` change l'url du navigateur
* `updateRichText(html)` nettoie le html d'un texte
* `get(url, datas = {}, success = (datas) => {}, failed = (xhr, ajaxOptions, thrownError) => {console.error(xhr, ajaxOptions, thrownError)})` effectue un appel ajax "get" (asynchrone)
   
Exemple : 
```
mel_metapage.Functions.get(
 mel_metapage.Functions.url('calendar', 'load_events'),
 {src:'default'},
 (datas) => { //success
   calendar.show(JSON.parse(datas));
 },
 (...args) => {//error
   console.error(...args);
 }
);
```
* `ajax`
```
mel_metapage.Functions.ajax(
 mel_metapage.Functions.url('calendar', 'load_events'),
 {src:'default'},
 (datas) => { //success
   calendar.show(JSON.parse(datas));
 },
 (...args) => {//error
   console.error(...args);
 },
 'PUT' //ou POST, GET ou peu importe
);
```
* `post`
```
mel_metapage.Functions.post(
 mel_metapage.Functions.url('calendar', 'load_events'),
 {src:'default'},
 (datas) => { //success
   calendar.show(JSON.parse(datas));
 },
 (...args) => {//error
   console.error(...args);
 }
);
```
## Le stockage
Toutes les fonctions nécessitent de passer par `mel_metapage.Storage`
* `get(key, _default = null)` récupère une donnée du stockage local
* `set(key, item)` met une donnée dans le stockage local
* `remove(key)` supprime une donnée dans le stockage local
   
On peut ajouter un écouteur sur `rcmail` avec la clé `storage.change` pour faire des actions en fonctions des données du stockage.

## Les autres fonctions
Ces fonctions nécessitent de passer par `mel_metapage.Functions`
* `public_url(path, args = null)` récupère l'url publique ex : `https://mon-rc/public/visio/?_key=YOLOKEY5454545`
* `remove_accents(string)` supprime les accents d'une chaîne
* `replace_special_char(string, rep = '')` remplace les caractères spéciaux par `rep`
# Fonctions et classes utiles
## La visio
* `window.webconf_helper.go(key = null, wsp = null, ariane = null, show_config_popup = false, locks = null, pass = null)` permet de créer une visio (asynchrone)
* `window.webconf_helper.go_ex` idem que `window.webconf_helper.go` mais les paramètres sont déstructurés.
ex : 
```
await window.webconf_helper.go_ex({key:my_key, show_config_popup:true});
```
* `window.webconf_helper.already()` renvoie vrai si une visio est déjà en cours
* `window.webconf_helper.notify(key, wsp_uid)` notifie tout les utilisateurs d'un espace de travail qu'une visio a commencé
* `window.webconf_helper.phone.get(webconf_room_key)` récupère le numéro de téléphone qui permettra de rejoindre la visio (async)
* `window.webconf_helper.phone.pin(webconf_room_key)` récupère le code pin qui permettra de rejoindre la visio par téléphone (async)
* `window.webconf_helper.phone.getAll(webconf_room_key)` récupère le numéro de téléphone et le code pin pour rejoindre la visio. (async).   
Format de retour : 
```
{
    number:string, //numéro de tél
    pin:string //Code pin
}
```
## Le clavardage
Toutes les fonctions sont asynchrones
* `ChatHelper.Manager()` récupère le ChatManager. Cette classe permet de gérer ce qu'il y a autours du chat.
* `ChatHelper.Chat()` récupère la classe de Chat. Elle contient toutes les données lié au tchat et fait le lien avec l'application.  
ex : 
```
const ChatManager = await ChatHelper.Manager();
let $frame = ChatManager. get_frame();
if (false === ChatManager.chat().lastRoom.isValide()) $frame.hide();
else $frame.show();

//Note : (await ChatHelper.Manager()).chat() === (await ChatHelper.Chat())
```

# Les commandes Bnum
Les fonctions sont appelés par `rcmail.command`
## Thèmes
* `switch_theme` - Pas d'arguments => switch entre le thème clair et le thème sombre
## Frames
* `open_suggestion` - Pas d'arguments => Ouvre la frame des paramètres sur le module de suggestion
* `custom_taskbar` - Pas d'arguments => Ouvre la frame des paramètres sur ceux lié à la barre de navigation principale
* `change_page` - `{task:string, action:string, params:{}}` => Ouvre la frame voulue
* `manage_mailbox_folders` - Pas d'arguments => Ouvre la gestion des dossiers dans la frame des paramètres
* `mel_metapage_manage_mail_box` - Pas d'arguments => Ouvre la gestion de la bal dans la frame des paramètres
* `calendar-setting-resource` - Pas d'arguments => Ouvre la gestion des agendas dans les paramètres
* `mel.search.global` - `event:domElement` => Ouvre la frame de recherche globale avec un mot de recherche
* `mel.search.global.show` - `event:domElement` => Ouvre la frame de recherche globale 
* `refreshFrame` - Pas d'arguments => Refresh la frame en cours
## Ouverture de modales
* `open_help` - pas d'arguments => Ouvre la modale de l'aide
## Mails
* `use_as_new` - / => Ouvre un message comme un nouveau mail
* `edit_model` - / => Ouvre la fenêtre d'édition d'un modèle
* `gestion_labels` - Pas d'arguments => Ouvre la gestion des étiquettes
* `mail-force-refresh` - Pas d'arguments => Force le refresh des dossiers des mails
* `new-mail-from` - Pas d'arguments => Ouvre un nouveau mail
*  `mel-comment-mail` - Pas d'arguments => Ouvre le formulaire pour commenter un mail
## Espaces de travails
* `mel_metapage_change_wsp_picture` - `img:string //source de l'image` => Change visuellement l'affiche de l'avatar d'un espace de travail
## Visioconférences
* `start_webconf` - `{key:string|null, wsp:string|null, ariane:string|null}` => Lance une visioconférence
## Agenda
* `event-compose` - Pas d'arguments => Ouvre la fenêtre d’envoi de mail à tout les participants d'un évènement
* `event-self-invitation` - Pas d'arguments => S'invite à un évènement
*  `event-self-copy` - Pas d'arguments => Duplique un évènement, sans les participants
## Clavardage
* `toggleChat` - Pas d'arguments => Affiche ou ferme la popup de chat

