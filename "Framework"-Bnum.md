Le Bnum tourne autour de différentes classes php et javascript.

# Php
## bnum_plugin
La classe `bnum_plugin` hérite de `rcube_plugin`, elle possède donc les même propriétés que celle-ci mais fournit quelques fonctions utiles :  
`load_script_module` qui permet de charger un module javascript.  
Elle prend en argument le nom du fichier, le chemin du fichier ainsi que la sauvegarde ou non de l'objet en mémoire.

[Exemple](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/4e230658b79c8348b777a6955cc9123a22016f34/plugins/mel_metapage/mel_metapage.php#L568) : 
```
    function load_js_modules_actions() {
        $save_in_memory = true;
        //$not_save_in_memory = true;
        $this->load_metapage_script_module('notes.js', $save_in_memory);
        $this->load_metapage_script_module('calendar');
    }

    protected function load_metapage_script_module($name, $save_in_memory = false) {
        return $this->load_script_module($name, '/js/lib/metapages_actions/', $save_in_memory);
    }
```

`setup_module` charge le fichier js [load_module](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/dwp-refonte-bnum/plugins/mel_metapage/js/always_load/load_module.js) qui permet de faire appel au module js dans des fichiers javascript simple (sans import/export) ou dans des balises `script`.  
Cette fonction est toujours appelé dans la fonction [load_script_module](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/4e230658b79c8348b777a6955cc9123a22016f34/plugins/mel_metapage/bnum_plugin.php#L10)
 
# Javascript
## Charger un module js
En javascript, les fichier avec `import`/`export` ne peuvent pas être charger par une balise `<script>`.
Pour pouvoir charger ces fichiers, il y a plusieurs fonctions qui vont permettre cela : 
### loadJsModule
Fonction asynchrone, elle va charger le fichier js, récupérer les objets exportés puis les retournés.  
Elle stocke le module en mémoire pendant 5 minutes et le supprime si il n'a pas été utiliser depuis.  
Elle demande en argument : le nom du plugin, le nom du fichier, le chemin (format : `/js/(...)/`).  
### runModule
Encore une fonction asynchrone, elle va charger le module puis construire le premier objet exporter (avec `new`). Il vaut donc mieux ne récupérer que les fichiers js qui n’exportent qu'une seule classe. Se combine bien avec les classes qui héritent de `MelObject`.
Prend les mêmes arguments que `loadJsModule` avec `save_in_memory`. Si cet argument est vrai, l'objet sera sauvegardé en mémoire.

### loadAction
Cette fonction asynchrone permet de récupérer un module sauvegardé avec `runModule`.
Prend les mêmes arguments que `loadJsModule` avec `waiting` en plus. Il s'agit du temps d'attente en seconde que le module soit chargé.
### Exemple
```
async function m_mp_create_note()
{
    if (window.create_popUp !== undefined) {
        window.create_popUp.close();
        window.create_popUp = undefined;
    }

//Charge le module "Sticker" du plugin "mel_metapage" qui se trouve dans "/js/lib/metapages_actions/notes/"
    const Sticker = (await loadJsModule('mel_metapage', 'sticker', '/js/lib/metapages_actions/notes/')).Sticker;

    await Sticker.new();

//Charge le module 'note' qui a été sauvegarder à partir d'un "runModule" précédent
    let notes = await loadAction('mel_metapage', 'notes.js', '/js/lib/metapages_actions/');

    if (!!notes) {
        notes.show();

        $('.mel-note').last().find("textarea")[0].focus();
    }
}
```
## MelObject
Charger le module : 
```
const MelObject = (await loadJsModule('mel_metapage', 'mel_object')).MelObject
// ou
import { MelObject } from path/to/mel/object;
```

Cette classe donne énormément de fonctions utiles aux classes qui hérites de celles-ci.
Les classes enfant devront écrire leurs code dans la fonction `main`, exemple avec [MelCalendar](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/4e230658b79c8348b777a6955cc9123a22016f34/plugins/mel_metapage/js/lib/calendar/main.js#L10) : 
```
    main() {
        super.main();
        BnumLog.info('MelCalendar/main', 'Starting calendar module');
        this._add_on_load();
        MelCalendar.rerender();
    }
```
`MelObject` donne accès un système d'évènement qui, contrairement à celui de roundcube, appelle et sauvegarde les évènements uniquement dans le contexte le plus haut.
La fonction `add_event_listener` ajout un évènement tandis que `trigger_event` l'appelle, exemple :  
[ModuleMyDay](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/4e230658b79c8348b777a6955cc9123a22016f34/plugins/mel_portal/modules/my_day/js/module_my_day.js#L35)
```
        this.add_event_listener(LISTENER_KEY, () => {
            this.clear_timeout().generate();
        }, {callback_key:TOP_KEY});
```
[ModuleMail](https://github.com/messagerie-melanie2/Roundcube-plugins-Mel/blob/4e230658b79c8348b777a6955cc9123a22016f34/plugins/mel_portal/modules/mails/js/module_mail.js#LL38C14-L38C14)
```
        this._set_listeners().trigger_event('portal.mails.after', {module:this}, {top:true});
```

