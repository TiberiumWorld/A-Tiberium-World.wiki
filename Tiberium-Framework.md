# Implement
The minimal used files are the following
```
  common/
  common/dynamic_modifiers/*
  common/game_rules/*
  common/modifiers/*
  common/scripted_effects/*
  common/scripted_triggers/*
  common/weather.txt
  events/tiberium_core.txt
  gfx/*
  interface/*
  localisation/
  localisation/tiberium_core_i_english.yml
  localisation/tiberium_rule_i_english.yml
```

## Triggers

| Triggers                            | scope | Usage                                                  | Description |
|-------------------------------------|-------|--------------------------------------------------------|-------------|
| has_tiberium_infestation            | state | `limit = { has_tiberium_infestation = yes }`           | |
| has_tiberium_infestation_country    | country | `limit = { has_tiberium_infestation_country = yes }` | |

## Effects 
| Effects                             | scope | Usage                                                  | Description |
|-------------------------------------|-------|--------------------------------------------------------|-------------|
| add_tiberium_infestation_0          | state | `123 = { add_tiberium_infestation_0 = yes }`           | Add tiberium infestation to a given state|
| add_tiberium_infestation_1          | state | `123 = { add_tiberium_infestation_1 = yes }`           | Add tiberium infestation to a given state|
| add_tiberium_infestation_2          | state | `123 = { add_tiberium_infestation_2 = yes }`           | Add tiberium infestation to a given state|
| add_tiberium_infestation_3          | state | `123 = { add_tiberium_infestation_3 = yes }`           | Add tiberium infestation to a given state|
| add_tiberium_infestation_4          | state | `123 = { add_tiberium_infestation_4 = yes }`           | Add tiberium infestation to a given state|
| clr_tiberium_infestation            | state | `123 = { clr_tiberium_infestation = yes }`             | Clear all infestations in a given state |
| set_tiberium_infestation_0          | state | `123 = { set_tiberium_infestation_0 = yes }`           | Clear and set tiberium infestation level |
| set_tiberium_infestation_1          | state | `123 = { set_tiberium_infestation_1 = yes }`           | Clear and set tiberium infestation level |
| set_tiberium_infestation_2          | state | `123 = { set_tiberium_infestation_2 = yes }`           | Clear and set tiberium infestation level |
| set_tiberium_infestation_3          | state | `123 = { set_tiberium_infestation_3 = yes }`           | Clear and set tiberium infestation level |
| set_tiberium_infestation_4          | state | `123 = { set_tiberium_infestation_4 = yes }`           | Clear and set tiberium infestation level |
| increase_tiberium_infestation_level | state | `123 = { increase_tiberium_infestation_level = yes }`  | Increase the tiberium infestation level in the given state |
| decrease_tiberium_infestation_level | state | `123 = { decrease_tiberium_infestation_level = yes }`  | Decrease the tiberium infestation level in the given state |