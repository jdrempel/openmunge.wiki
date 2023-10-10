OpenMunge is designed to be highly configurable, and since there are many options available to the user, one major design goal was to allow common options to be easily reused to avoid repetition and overly verbose invocations to simply run the tool a certain way. For this reason, there are 4 layers of configuration for every tool in OpenMunge:
1. `.option` files
2. Command-line arguments
3. Configuration file
4. Environment variables

These four layers are used in descending order. In other words, if an option is present in a command-line arg, the value given there would take precedence over any value given to the same option in a configuration file.

**Note:** The default configuration file location is a file called `.mungerc` in your $HOME (Linux/macOS) or User dir (Windows). If you wish to specify a different location, set `MUNGE_CONFIG_FILE=<path_to_config>` in your environment before running the tool, or pass `--config-file <path_to_config>` on the command-line.

## .option Files
These files reside alongside the unmunged input files that are to be munged. They behave exactly as they did for the original munge tools, which is as a list of directory/platform/file-specific tool options. These take precedence over all of the other layers of config. _Note: As of 2023-10-09, this functionality has not yet been implemented._

## Command-line Arguments
When calling a tool from the command line, provide these options in the usual way, i.e. `-o DIR` or `--output-dir DIR`. Use the `-h/--help` for a given tool to learn more about the available options and their purposes.

## Configuration File
The config file (`.mungerc` by default) contains an INI-like list of key-value pairs in sections denoted by headers wrapped in square brackets. For example:
```ini
[global]
project_dir = /path/to/data_ABC
[misc]
some_other_option = True
```
The names of these keys/options here are the same as on the command-line but with the `-` characters stripped from the start and replaced with `_` in the middle. For instance, `--output-dir` becomes `output_dir`. Section names are important as it is possible (and even common) for options with the same name to have different values between different types of munge tools. There is a section called `[global]` which contains global options such as the project dir and path to SWBF2 install, and the remaining sections follow the naming convention `<type>(batch|munge)`, all lowercase. Some examples:
```
[worldbatch]
[commonbatch]
[configmunge]
[planningmunge]
```

An example `.mungerc` file can be viewed here: [example.mungerc](example.mungerc)

## Environment Variables
Environment variables can be used to configure global settings only (for now). They are named in the following way: `MUNGE_<uppercase_option_name>`. For example, the option `swbf2_path` can be set in the environment by `MUNGE_SWBF2_PATH=/path/to/swbf2/GameData`.