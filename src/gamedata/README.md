# Game Data

Each yaml file in this directory corresponds to a single game.
Each py file is paired with the matching yaml file.

## File Names

File names should be capitalized consistent with the most common references to the game. Punctuation should be stripped unless it represents something other than punctuation in the name, or the name would be significantly less unique or recognizable without the punctuation. The full punctuated name of the game will be found inside the file.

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

### Python Files

Occasionally a game requires custom logic, and this will be found in the python file and referenced in the yaml file. See [Team Fortress 2](Team%20Fortress%202.py) for an example.

#### Functions

Each python file is loaded as a module, and should contain top level functions. Each function should take the following arguments:

* **config** *Config* global configuration, including `gamedata` and `steam_library_paths`
* **args** *argparse.Namespace* parsed command line arguments from the original vgm-extractor invocation
* **gameconfig** *GameConfig* per-game configuration, including `gamename`, `game_folder` (path to the installed game folder), and `output_game_path` (path to the base folder where extracted files for this game should go)

Each function may return a subprocess.CompletedProcess
