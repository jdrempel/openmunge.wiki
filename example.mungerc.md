```ini
# Comments are allowed on their own line
[global]
log_level = DEBUG
platform = pc
swbf2_path = /home/user/swbf2/GameData
project_dir = /home/user/projects/data_ABC

[worldmunge]
# Don't worry, this doesn't have to be specified, by default it will find the right location in the project
output_dir = /home/user/projects/data_ABC/_BUILD/Worlds/ABC/MUNGED/PC

[modelmunge]
# You probably don't want to specify the source dir in a config file, that would be weird, but this is just an example :)
source_dir = /home/user/projects/data_ABC/Worlds/ABC/msh
hi_res_shadow = True
keep = hp_fire1,hp_fire2
