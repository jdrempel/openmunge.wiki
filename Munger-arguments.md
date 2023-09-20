If an option is written as `option_name`, it can be used at any layer of configuration (with any exceptions noted). If it is written as `--option-name`, it can only be used on the command-line.

## Base
_These are common to all mungers._

| Name | Short | Type | Default |
|------|-------|------|---------|
| source_dir | -s | Path | N/A |
| output_dir | -o | Path | N/A |
| --input-files | -i | List[Glob] | N/A |
| --hash-strings | -H | bool | False |

## ConfigMunge

| Name | Short | Type | Default |
|------|-------|------|---------|
| output_file | N/A | str | N/A |
| extension | -ext | str | N/A |
| chunk_id | N/A | List[Glob] | N/A |

## ModelMunge

| Name | Type | Default |
|------|------|---------|
| keep | List[str] | N/A |
| keep_all | bool | False |
| keep_material | List[str] | N/A |
| right_handed | bool | False |
| left_handed | bool | False |
| scale | num | 1.0 |
| max_bones | num | 16 |
| lod_group | str | "model" |
| lod_bias | num | 1.0 |
| no_collision | bool | False |
| no_game_model | bool | N/A |
| hi_res_shadow | num/bool* | 0/False |
| soft_skin_shadow | bool | False |
| hard_skin_only | bool | False |
| soft_skin | List[Glob] | False |
| do_not_merge_skins | bool | False |
| vertex_lighting | bool | False |
| additive_emissive | bool | False |
| bump | List[str] | N/A |
| bounding_box_scale | num | 1.0 |
| bounding_box_offset_x | num | 0.0 |
| bounding_box_offset_y | num | 0.0 |
| bounding_box_offset_z | num | 0.0 |
| bounding_box_offset_nz | num | 0.0 |
| k_collision | bool | False |
| do_not_merge_collision | bool | False |
| remove_vertices_on_merge | bool | False |

\* _hi_res_shadow can have a number as an argument or not; if no argument is given, it defaults to 0_