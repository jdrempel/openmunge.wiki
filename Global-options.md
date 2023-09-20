**platform**<br>
Short: `-p`<br>
Type: string<br>
Choices: `pc|ps2|xbox`*<br>
Default: `pc`<br>
Notes: N/A

**project_dir**<br>
Short: `-P`<br>
Type: Path<br>
Default: N/A, this option is required to be given explicitly<br>
Notes: This should point to `data_ABC/` where ABC is the three-letter code for your map/mod project

**log_level**<br>
Short: `-ll`<br>
Type: string<br>
Choices: `DEBUG|INFO|WARNING|ERROR|CRITICAL`<br>
Default: `INFO`<br>
Notes: Messages of this level and higher (more severe) will be logged, those lower will not

**swbf2_path**<br>
Type: Path<br>
Default: N/A, this option is required to be given explicitly<br>
Notes: This should point to `GameData` in your SWBF2 installation path

**max_concurrent_jobs**<br>
Type: number<br>
Default: Number of available CPUs<br>
Notes: Set appropriately for your machine's setup

\* _despite appearing here, OpenMunge does not aim to support munging for XBOX/PS2 as platforms_