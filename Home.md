# FAQ

[Will be the used filament also subtracted for canceled and failed prints?](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki/Home/_edit#will-be-the-used-filament-also-subtracted-for-canceled-and-failed-prints)<br>
[The used filament won't be subtracted when printing from SD](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki/Home/_edit#the-used-filament-wont-be-subtracted-when-printing-from-sd)<br>
[Are multi-color prints supported?](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki/Home/_edit#are-multi-color-prints-supported)<br>
[My profiles/spools will not be loaded](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki#my-profilesspools-will-not-be-loaded)<br>
[Is it possible to change the location of the plugin in the sidebar?](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki#is-it-possible-to-change-the-location-of-the-plugin-in-the-sidebar)<br>
[How do I install the latest development version?](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki#how-do-i-install-the-latest-development-version)<br>
[How do I enable debug logging?](https://github.com/malnvenshorn/OctoPrint-FilamentManager/wiki#how-do-i-enable-debug-logging)

---

#### Will be the used filament also subtracted for canceled and failed prints?

Yes. The software odometer sums up the required filament for each command OctoPrint sends to your printer. Therefor it makes no difference whether the print finishes, fails or getting canceled.

#### The used filament won't be subtracted when printing from SD

Due to how this feature works it is not possible to count the used filament in this case. (See the question above.)

#### Are multi-color prints supported?

Yes. The filament manager supports multiple hotends and the manual change of the filament during the print. In the latter case you can either pause your print manually or by inserting the `M0` command in your gcode file. The `M600` is not supported at the moment.

#### My profiles/spools will not be loaded

This can happen after updating the filament manager and the browser still uses the files from the cache. If you encounter this issue try to clear your browser cache and reload the page.

#### Is it possible to change the location of the plugin in the sidebar?

You can reorder the items in the sidebar in the [config.yaml](http://docs.octoprint.org/en/master/configuration/config_yaml.html#appearance). E.g. to put the filament selection below the printer state add the following to your config:

```
appearance:
  components:
    order:
      sidebar:
      - connection
      - state
      - plugin_filamentmanager
```

#### How do I install the latest development version?

You can install it using the folowing link 

`https://github.com/malnvenshorn/OctoPrint-FilamentManager/archive/develop.zip`

#### How do I enable debug logging?

The loglevel can be defined in the [logging.yaml](http://docs.octoprint.org/en/master/configuration/logging_yaml.html). To enable debug logging for this plugin add the following:

```
loggers:
  octoprint.plugins.filamentmanager:
    level: DEBUG
```
