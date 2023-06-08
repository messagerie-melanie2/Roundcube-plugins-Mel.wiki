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
