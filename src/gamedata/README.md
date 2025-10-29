# Game Data

Each yaml file in this directory corresponds to a single game.
Each py file is paired with the matching yaml file.

## File Names

File names should be capitalized consistent with the most common references to the game. Punctuation should be stripped unless it represents something other than punctuation in the name, or the name would be significantly less unique or recognizable without the punctuation. When it differs, the full punctuated name of the game will be found inside the file.

## File Contents

### YAML Files

YAML files describe how to extract music from the game, using a variety of common tools such as file paths, extensions, archive extractors, etc. Additionally data may describe how to extract a suitable "cover art" image representing the game, as if the music were an album.

#### Data

* **game_name** *string* The full name of the game, suitable for metadata tagging. Optional, defaults to filename
* **game_folder** *string or [string,...]* The name of the game directory under steamapps/common or Program Files or similar, or a list of names from which the first one found will be used. Optional, defaults to filename
* **extract_steps** *[]* Steps to be taken in order to extract music from the game folder
  * **filespec** *string or [string,...]* A glob pattern (like "music/*.mp3") of files to copy, or a list of patterns which will all be used (with `--format`, only those with that extension and any matches)
  * **strip_glob_path** *string* Disable the default behavior of putting all the files in the same directory, stripping only the directory(s) specified in this option
  * **python** *string* The name of a function in the matching python module to be run
  * **tag_filespec** *string* A glob pattern of files to apply id3 album tags to based on the game name
  * **xwb_file** *string* XACT Wave Bank archive to be unpacked with unxwb
  * **xsb_file** *string* XACT Sound Bank archive containing file names for the matching XWB file
  * **xsb_offset** *int* Byte offset into the XSB file where file names start
  * **zipfile** *string* A zip file to be unzipped
  * **zipfilespec** *string or [string,...]* A glob pattern of files to extract from the zip file in the same step, or a list of patterns
  * **zipexcludespec** *string or [string,...]* A glob pattern of files in the zip file not to extract, or a list of patterns
  * **assetsfile** *string or [string,...]* A Unity `.assets` file from which to extract audio clips and textures, or a list of files
  * **assetsfilespec** *string or [string,...]* A glob pattern of asset names to extract, or a list of patterns
  * **assetsexcludespec** *string or [string,...]* A glob pattern of asset names not to extract, or a list of patterns
  * **quickbmsscript** *string* The name of a quickbms script in [src/scripts](../scripts) to run
  * **quickbmsarchive** *string* The archive file to be processed by the quickbms script
  * **quickbmsfilespec** *string or [string,...]* A glob pattern of files to extract from the archive, or a list of patterns. Extracted files shorter than `--minduration` are removed
  * **filterfilespec** *string or [string,...]* A glob pattern of already extracted files to filter, removing those shorter than `--minduration`, not matching `filterincludespec`, or matching `filterexcludespec`, or a list of patterns
  * **filterincludespec** *string or [string,...]* A pattern, matched against paths relative to the game's output folder, of `filterfilespec` files to keep, or a list of patterns. Optional, defaults to all files
  * **filterexcludespec** *string or [string,...]* A pattern, matched against paths relative to the game's output folder, of `filterfilespec` files to remove, or a list of patterns
  * **flattenfilespec** *string* A glob pattern of already extracted files to move to the top of the game's output folder. Matching directories are removed once empty
  * **icoextract** *string or {filename: string, index: int}* An exe file from which to extract an icon with icoextract, or the exe file and the index of the icon within it
  * **bsafile** *string* A Bethesda `.bsa` archive to be unpacked with BSAFileExtractor.py
  * **bsafilespec** *string or [string,...]* The path of a file or folder (like "music/") to extract from the BSA archive, or a list of paths. Wildcards are not supported
  * **bankfile** *string* An FMOD `.bank` file to be unpacked with FModBankParser.Demo

All paths in gamedata are relative to the `game_folder`, so you don't have to specify it repeatedly in fields like `zipfile` or `filespec`.

### Python Files

Occasionally a game requires custom logic, and this will be found in the python file and referenced in the yaml file. See [Team Fortress 2](Team%20Fortress%202.py) for an example.

#### Functions

Each python file is loaded as a module, and should contain top level functions. Each function should take the following arguments:

* **config** *Config* global configuration, including `gamedata` and `steam_library_paths`
* **args** *argparse.Namespace* parsed command line arguments from the original vgm-extractor invocation
* **gameconfig** *GameConfig* per-game configuration, including `gamename`, `game_folder` (path to the installed game folder), and `output_game_path` (path to the base folder where extracted files for this game should go)

Each function may return a subprocess.CompletedProcess

## Tips

This section is meant to help you find music files in games so you can create and share new gamedata files.

### General

Regardless of how the music is stored, you'll probably eventually be looking at some labels or names of some sort. Here are some keywords you might search for if the list is too long to read thoroughly:

* "Soundtrack" and "OST" are almost always exactly what we're looking for
* "Music" is usually what we're looking for
* "ogg" and "mp3" file extensions are music more often than short sound effects
* "wav" file extensions are short sound effects more often than music
* "mus" and "bgm" are common prefixes or suffixes for music files
* "amb" is hit or miss, some games use it exclusively for music, others for more "background noise" things like water or traffic or static
* "intro" is often musical, but also often short

Music files are often much larger than sound effect files. For a compressed format like `ogg` or `mp3` a short sound effect might be a few kilobytes, while a music file that is a minute or longer will be at least a few hundred kilobytes, likely multiple megabytes. For an uncompressed format like `wav` the ratios are similar but everything is larger.

### Unity Assets

A unity `.assets` file will be handled by an `extract_steps` entry with at least an `assetsfile` field pointing to the `.assets` file, and possibly an `assetsfilespec` and/or `assetsexcludespec` to limit the files extracted from the assets file.

There are many GUI and CLI tools available for exploring assets files (Unity Asset Explorer, Asset Ripper, UnityPy, etc). Choose one that works in your OS and is comfortable for you. Extract or browse the `AudioClip` assets in one or more `.assets` files and look for some combination of large sizes and/or relevant asset names (see [general tips](#general)). Once you've found the relevant files, you can create a new file describing them. Look at other game data files containing `assetsfile` for examples.

#### Example

Here are the steps I might take for the game Slipways:
```
$ cd steamapps/common/Slipways
$ ls *.assets
globalgamemanagers.assets  resources.assets  sharedassets0.assets  sharedassets1.assets  sharedassets2.assets  sharedassets3.assets
$ AssetRipper -o /tmp/assets --logFile /tmp/AssetRipper.log -v -q sharedassets0.assets
[long output listing every asset, but no AudioClip assets]
$ AssetRipper -o /tmp/assets --logFile /tmp/AssetRipper.log -v -q resources.assets
[long output listing every asset]
$ cd /tmp/assets/ExportedProject/Assets/AudioClip/
$ ls -lSr
[list of AudioClip assets and metadata files]
[look for keywords, listen to some, confirm which are the real music files]
[discover that Music_* are the right files]
$ cd
$ rm -rf /tmp/assets
```

Then I created [Slipways.yaml](Slipways.yaml) describing these findings.