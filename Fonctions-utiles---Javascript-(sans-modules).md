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
* `window.MEL_ELASTIC_UI.css_rules.add(key, rule)`