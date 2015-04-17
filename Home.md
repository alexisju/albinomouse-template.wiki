Welcome to the albinomouse-template wiki!

### Changing template

 * Find the template you'd like to install. See the list of available templates (TODO). Find it's git clone URL or download the zip archive for the template.
 * In your Shaarli `tpl/` directory, run `git clone https://url/of/my-template/` or unpack the zip archive. There should now be a `my-template/` directory under the `tpl/` dir, containing directly all the template files.
 * Edit `data/options.php` to have Shaarli use this template. Eg.

`$GLOBALS['config']['RAINTPL_TPL'] = 'tpl/my-template/' ;`

You can find a list of compatible templates in [Related Software](#related-software)


### Subtilités du template AlbinoMouse

- l'heure de l'ajout des liens n'apparaît que si vous êtes connectés;
- le numéro de version du Shaarli s'affiche en pied de page lorsque vous êtes connecté;
- les liens sur les éléments du mur d'image (picwall) renvoient aux permaliens;

### Info / contact

[Alexis J](http://effingo.be/contact/)