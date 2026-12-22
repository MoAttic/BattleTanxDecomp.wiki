<!-- cakeunbake:generated, do not edit by hand -->

[Prev](include--game--saved_settings) | [Up](Home) | [Next](include--game--sys_8011c210)

# sys_80076000

Source: `include/game/sys_80076000.h`

## Data

### struct DmaRegion

```c
struct DmaRegion
```

No docblock yet.

### struct Obj80137A3C

```c
struct Obj80137A3C
```

No docblock yet.

### struct FrameVertexSource

```c
struct FrameVertexSource
```

No docblock yet.

## Functions

### sceneQueueModelPartsForViews

```c
extern void sceneQueueModelPartsForViews(void *table, s32 model, s32 view, s32 fixed, s32 layer, s32 frame, s32 source, s32 count, s32 mask);
```

Queue the parts of a model for the views its mask selects.

Behavior:

- Walk the scene views chosen by the mask and queue the model parts of each one for drawing.

### tableInsertDefaultLimit

```c
void tableInsertDefaultLimit(void *table, s32 model, s32 view, s32 fixed, s32 layer, s32 frame, s32 source, s32 count);
```

Queue model parts for every view with the default view mask.

Behavior:

- Forward the arguments to sceneQueueModelPartsForViews with the mask 0xF.

---

## Related

- Uses: [depth_samples](include--game--depth_samples), [bt_ai_team](include--shared--bt_ai_team), [bt_common_types_d507c48987bb](include--shared--bt_common_types_d507c48987bb), [bt_gfx](include--shared--bt_gfx), [bt_records](include--shared--bt_records), [bt_span_1000_code_8007a470](include--shared--bt_span_1000_code_8007a470), [bt_span_1000_code_8007c700](include--shared--bt_span_1000_code_8007c700), [bt_span_1000_code_800824e4](include--shared--bt_span_1000_code_800824e4), [bt_span_1000_code_8008b1f0](include--shared--bt_span_1000_code_8008b1f0), [bt_span_1000_code_80091a60](include--shared--bt_span_1000_code_80091a60), [bt_span_1000_code_800a9fc4](include--shared--bt_span_1000_code_800a9fc4), [bt_span_1000_code_800d1ad0](include--shared--bt_span_1000_code_800d1ad0), [bt_span_1000_code_800dad5c](include--shared--bt_span_1000_code_800dad5c), [bt_span_1000_code_800e21e4](include--shared--bt_span_1000_code_800e21e4), [bt_span_1000_code_800e5328](include--shared--bt_span_1000_code_800e5328), [bt_span_1000_code_800ec380](include--shared--bt_span_1000_code_800ec380), [bt_unit](include--shared--bt_unit), [code_8007a470](include--span_1000--code_8007a470), [code_800a6864](include--span_1000--code_800a6864), [code_800e9538](include--span_1000--code_800e9538)
- Used By: [ai_context_init](src--game--sys_80076000--ai_context_init), [ai_health](src--game--sys_80076000--ai_health), [ai_max_health](src--game--sys_80076000--ai_max_health), [ai_objective](src--game--sys_80076000--ai_objective), [ai_op_context_routine](src--game--sys_80076000--ai_op_context_routine), [ai_op_flag_player](src--game--sys_80076000--ai_op_flag_player), [ai_op_unit_routine](src--game--sys_80076000--ai_op_unit_routine), [ai_op_unit_status](src--game--sys_80076000--ai_op_unit_status), [ai_pairings](src--game--sys_80076000--ai_pairings), [ai_param_push](src--game--sys_80076000--ai_param_push), [ai_parameters](src--game--sys_80076000--ai_parameters), [ai_player_dispatch](src--game--sys_80076000--ai_player_dispatch), [ai_queue_run](src--game--sys_80076000--ai_queue_run), [ai_rule_ops](src--game--sys_80076000--ai_rule_ops), [ai_score_elapsed](src--game--sys_80076000--ai_score_elapsed), [ai_score_linked_player](src--game--sys_80076000--ai_score_linked_player), [ai_score_member_kind](src--game--sys_80076000--ai_score_member_kind), [ai_score_objective_high](src--game--sys_80076000--ai_score_objective_high), [ai_score_objective_low](src--game--sys_80076000--ai_score_objective_low), [ai_score_unit_check](src--game--sys_80076000--ai_score_unit_check), [ai_score_unit_kind](src--game--sys_80076000--ai_score_unit_kind), [ai_score_visibility](src--game--sys_80076000--ai_score_visibility), [ai_status](src--game--sys_80076000--ai_status), [angle_tables](src--game--sys_80076000--angle_tables), [arith_decode](src--game--sys_80076000--arith_decode), [audio_dma_reclaim](src--game--sys_80076000--audio_dma_reclaim), [audio_dma_state](src--game--sys_80076000--audio_dma_state), [audio_driver_init](src--game--sys_80076000--audio_driver_init), [audio_frame_length](src--game--sys_80076000--audio_frame_length), [audio_frame_task](src--game--sys_80076000--audio_frame_task), [audio_messages](src--game--sys_80076000--audio_messages), [audio_slots_enable](src--game--sys_80076000--audio_slots_enable), [audio_synth_init](src--game--sys_80076000--audio_synth_init), [audio_thread](src--game--sys_80076000--audio_thread), [audio_thread_main](src--game--sys_80076000--audio_thread_main), [audio_thread_start](src--game--sys_80076000--audio_thread_start), [camera_effect_mode](src--game--sys_80076000--camera_effect_mode), [camera_view](src--game--sys_80076000--camera_view), [cart_boot](src--game--sys_80076000--cart_boot), [cart_commands](src--game--sys_80076000--cart_commands), [cart_transfer](src--game--sys_80076000--cart_transfer), [controller_buttons_held](src--game--sys_80076000--controller_buttons_held), [controller_preset](src--game--sys_80076000--controller_preset), [controller_setup_screen](src--game--sys_80076000--controller_setup_screen), [controller_system](src--game--sys_80076000--controller_system), [credits_image_screen](src--game--sys_80076000--credits_image_screen), [credits_screen_state](src--game--sys_80076000--credits_screen_state), [credits_scroll](src--game--sys_80076000--credits_scroll), [demo_camera_arith](src--game--sys_80076000--demo_camera_arith), [depth_samples_clip_test](src--game--sys_80076000--depth_samples_clip_test), [depth_samples_span](src--game--sys_80076000--depth_samples_span), [digit_screen](src--game--sys_80076000--digit_screen), [display_list_end](src--game--sys_80076000--display_list_end), [drive_command](src--game--sys_80076000--drive_command), [effect_allocate](src--game--sys_80076000--effect_allocate), [effect_barrage](src--game--sys_80076000--effect_barrage), [effect_child_release](src--game--sys_80076000--effect_child_release), [effect_contact](src--game--sys_80076000--effect_contact), [effect_debris_burst](src--game--sys_80076000--effect_debris_burst), [effect_falling_debris](src--game--sys_80076000--effect_falling_debris), [effect_gate_events](src--game--sys_80076000--effect_gate_events), [effect_gate_kind21](src--game--sys_80076000--effect_gate_kind21), [effect_grenade](src--game--sys_80076000--effect_grenade), [effect_kind06](src--game--sys_80076000--effect_kind06), [effect_kind10](src--game--sys_80076000--effect_kind10), [effect_kind1b_target](src--game--sys_80076000--effect_kind1b_target), [effect_kind1d_marker](src--game--sys_80076000--effect_kind1d_marker), [effect_kind2b_spawn](src--game--sys_80076000--effect_kind2b_spawn), [effect_kind2d_lines](src--game--sys_80076000--effect_kind2d_lines), [effect_overlay_quad](src--game--sys_80076000--effect_overlay_quad), [effect_profile39](src--game--sys_80076000--effect_profile39), [effect_profile40](src--game--sys_80076000--effect_profile40), [effect_profile41](src--game--sys_80076000--effect_profile41), [effect_profile42](src--game--sys_80076000--effect_profile42), [effect_profile_sprite](src--game--sys_80076000--effect_profile_sprite), [effect_slot_lists](src--game--sys_80076000--effect_slot_lists), [effect_wall](src--game--sys_80076000--effect_wall), [font_init_table](src--game--sys_80076000--font_init_table), [format_zero_padded](src--game--sys_80076000--format_zero_padded), [frame_alpha_dither](src--game--sys_80076000--frame_alpha_dither), [frame_blend_color](src--game--sys_80076000--frame_blend_color), [frame_commands](src--game--sys_80076000--frame_commands), [frame_env_color](src--game--sys_80076000--frame_env_color), [frame_matrix_lists](src--game--sys_80076000--frame_matrix_lists), [frame_prim_color](src--game--sys_80076000--frame_prim_color), [frame_submit](src--game--sys_80076000--frame_submit), [frame_system_init](src--game--sys_80076000--frame_system_init), [frame_texture_load](src--game--sys_80076000--frame_texture_load), [frame_timing](src--game--sys_80076000--frame_timing), [frame_vertex_add](src--game--sys_80076000--frame_vertex_add), [frame_vertex_array](src--game--sys_80076000--frame_vertex_array), [frame_vertex_batch](src--game--sys_80076000--frame_vertex_batch), [frame_vertex_overlay](src--game--sys_80076000--frame_vertex_overlay), [game_audio_init](src--game--sys_80076000--game_audio_init), [game_frame_steps](src--game--sys_80076000--game_frame_steps), [game_mode_table](src--game--sys_80076000--game_mode_table), [game_music_stop](src--game--sys_80076000--game_music_stop), [game_state_machine](src--game--sys_80076000--game_state_machine), [game_state_resolve](src--game--sys_80076000--game_state_resolve), [game_timers_init](src--game--sys_80076000--game_timers_init), [history_queue](src--game--sys_80076000--history_queue), [hud_level_results](src--game--sys_80076000--hud_level_results), [image_screen_four](src--game--sys_80076000--image_screen_four), [image_screen_one](src--game--sys_80076000--image_screen_one), [impact_marker](src--game--sys_80076000--impact_marker), [index_screen](src--game--sys_80076000--index_screen), [intro_screen_draw](src--game--sys_80076000--intro_screen_draw), [intro_screen_overlay](src--game--sys_80076000--intro_screen_overlay), [intro_screen_run](src--game--sys_80076000--intro_screen_run), [key_lookup_store](src--game--sys_80076000--key_lookup_store), [legal_screen_overlay](src--game--sys_80076000--legal_screen_overlay), [legal_screen_run](src--game--sys_80076000--legal_screen_run), [legal_screen_state](src--game--sys_80076000--legal_screen_state), [level_asset_ranges](src--game--sys_80076000--level_asset_ranges), [level_load_init](src--game--sys_80076000--level_load_init), [list_node_unlink](src--game--sys_80076000--list_node_unlink), [matrix_euler](src--game--sys_80076000--matrix_euler), [matrix_identity](src--game--sys_80076000--matrix_identity), [matrix_rotate_axis](src--game--sys_80076000--matrix_rotate_axis), [matrix_transform](src--game--sys_80076000--matrix_transform), [menu_labels](src--game--sys_80076000--menu_labels), [menu_scenes](src--game--sys_80076000--menu_scenes), [mesh_edges](src--game--sys_80076000--mesh_edges), [mesh_load_level](src--game--sys_80076000--mesh_load_level), [model_vertex_blend](src--game--sys_80076000--model_vertex_blend), [music_screen_select](src--game--sys_80076000--music_screen_select), [music_start](src--game--sys_80076000--music_start), [music_stop](src--game--sys_80076000--music_stop), [path_history](src--game--sys_80076000--path_history), [path_tree](src--game--sys_80076000--path_tree), [pickup_effect](src--game--sys_80076000--pickup_effect), [player_camera](src--game--sys_80076000--player_camera), [player_index_tables](src--game--sys_80076000--player_index_tables), [player_records](src--game--sys_80076000--player_records), [random_float](src--game--sys_80076000--random_float), [random_seed](src--game--sys_80076000--random_seed), [save_screen](src--game--sys_80076000--save_screen), [scene_visibility](src--game--sys_80076000--scene_visibility), [scheduler_loop](src--game--sys_80076000--scheduler_loop), [screen_transition](src--game--sys_80076000--screen_transition), [segment_intersect](src--game--sys_80076000--segment_intersect), [segment_intersect_point](src--game--sys_80076000--segment_intersect_point), [settings_selection](src--game--sys_80076000--settings_selection), [shot_effect](src--game--sys_80076000--shot_effect), [sound_player_select](src--game--sys_80076000--sound_player_select), [sound_stop](src--game--sys_80076000--sound_stop), [sound_volume](src--game--sys_80076000--sound_volume), [spatial_grid](src--game--sys_80076000--spatial_grid), [squad_routes](src--game--sys_80076000--squad_routes), [table_lookup_clamped](src--game--sys_80076000--table_lookup_clamped), [team_ref_counts](src--game--sys_80076000--team_ref_counts), [text_draw_basic](src--game--sys_80076000--text_draw_basic), [text_draw_lines_centered](src--game--sys_80076000--text_draw_lines_centered), [text_draw_lines_left](src--game--sys_80076000--text_draw_lines_left), [text_draw_numbers](src--game--sys_80076000--text_draw_numbers), [text_table_select](src--game--sys_80076000--text_table_select), [texture_table](src--game--sys_80076000--texture_table), [unit_ai_state](src--game--sys_80076000--unit_ai_state), [unit_damage_events](src--game--sys_80076000--unit_damage_events), [unit_drive_steering](src--game--sys_80076000--unit_drive_steering), [unit_heading](src--game--sys_80076000--unit_heading), [unit_heading_errors](src--game--sys_80076000--unit_heading_errors), [unit_motion_damage](src--game--sys_80076000--unit_motion_damage), [unit_nearest_search](src--game--sys_80076000--unit_nearest_search), [unit_sound_stop](src--game--sys_80076000--unit_sound_stop), [vector_distance](src--game--sys_80076000--vector_distance), [vertex_color_scale](src--game--sys_80076000--vertex_color_scale), [video_features](src--game--sys_80076000--video_features), [view_cone](src--game--sys_80076000--view_cone), [view_quad_culling](src--game--sys_80076000--view_quad_culling), [warning_screen_overlay](src--game--sys_80076000--warning_screen_overlay), [warning_screen_state](src--game--sys_80076000--warning_screen_state)
- Related Blobs: none
