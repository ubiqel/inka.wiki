## Options

- `defaults.profile` - Anki profile to which cards will be added. If you haven't provided value for this option and you have multiple profiles, inka will ask you which profile should it use at startup. This option doesn't have value by default. 
- `defaults.deck` - Anki deck to use, if you didn't specify deck for the section. Default value is `Default`.
- `defaults.folder` -
- `anki.note_type` -
- `anki.front_field` -
- `anki.back_field` -
- `anki_connect.port` -


## Interaction with config

You can interact with the config via the `config` command.

To list all config options, use the `-l/--list` flag:

```commandline
inka config -l
```

*Example output*:

```commandline
defaults.profile = 
defaults.deck = Default
defaults.folder = 
anki.note_type = Basic
anki.front_field = Front
anki.back_field = Back
anki_connect.port = 
```


