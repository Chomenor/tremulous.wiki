# Pk3 manifest overview

Two cvars, "fs_download_manifest" and "fs_pure_manifest", are supported to allow customizing which pk3s are added to the download and pure lists when running a server. Both cvars use a space-seperated list of selector rules that can be either specific pk3s in ```<mod>/<name>``` format or one of the following keywords:

- ```#mod_paks``` - Selects all paks from the current active mod.
- ```#base_paks``` - Selects all paks from base directories.
- ```#inactivemod_paks``` - Selects all paks in inactive mod directories that are enabled by the fs_read_inactive_mods setting on the server. In Tremulous, under the default fs_read_inactive_mods setting of 1 this won't select anything.
- ```#currentmap_pak``` - Selects the pak containing the bsp of the current running map.
- ```#cgame_pak``` - Selects the pak containing the preferred cgame.qvm file.
- ```#ui_pak``` - Selects the pak containing the preferred ui.qvm file.
- ```#referenced_paks``` - Selects paks accessed during the loading process on the server.

## Default download manifest

The default download manifest selects all the paks from the current mod directory, as well as the current cgame and ui paks, and the current map pak. The #referenced_paks rule is currently added for consistency with original filesystem behavior, but in virtually all cases is redundant to the other rules and can be dropped without issue.
```
set fs_download_manifest #mod_paks #cgame_pak #ui_pak #currentmap_pak #referenced_paks
```
## Default pure manifest

The default pure manifest selects every pak normally available to the game.
```
set fs_pure_manifest #mod_paks #base_paks #inactivemod_paks
```
## Block command

The "&block" command can be used to exclude certain pk3s that would otherwise be selected by one or more rules within a manifest. It is used by adding "&block" command to the manifest followed by a normal selector rule. All pk3s selected by the rule will be blocked, based on hash, from being selected by any subsequent rules. In this example, the "mod/somemap.pk3" file can be selected by the #currentmap_pak rule, but not subsequent rules such as #mod_paks because they come after the block command.
```
set fs_download_manifest #currentmap_pak &block mod/somemap #mod_paks #cgame_pak #ui_pak #referenced_paks
```
It is also possible to clear the block list during manifest processing by using the "&block_reset" command.

## Pk3 specifier wildcards

Pk3 specifiers can contain wildcards to select a range of pk3s. Currently supported wildcards are '*' (matches 0 or more characters) and '?' (matches 1 character). This example shows adding all the pk3s from a certain hypothetical mod directory starting with the strings "vm-" or "data-" to the download manifest. Warning: If your specifier happens to contain the character sequence ```/*``` you will need to enclose the manifest in quotes as shown here, or the set command will parse it as a comment.
```
set fs_download_manifest "somemod/vm-* somemod/data-* #currentmap_pak"
```
## Cvar importing

Manifests can import other cvars using the "&cvar_import" command followed by a cvar name. The contents of the specified cvar are parsed the same as if they were entered in the place of the &cvar_import command. This can be helpful for organization or to load certain commands in both the pure and download manifests. As a simple example the following commands are equivalent to the default pure manifest.
```
set custom_cvar #base_paks
set fs_pure_manifest #mod_paks &cvar_import custom_cvar #inactivemod_paks
```

# Tremulous versioned commands

Several commands are supported to adjust the pure and download lists depending on the version of the client. This system replaces the fs_pk3PrefixPairs setting from previous versions. The commands are as follows:

- ```&select_version <version-selector> <selector>``` - Applies the selector rule for clients that match the version specifier. See below for an explanation of version selectors. For clients that match the version selector this command is equivalent to just ```<selector>```, and for other clients is ignored.
- ```&allow_version <version-selector> <selector>``` - Blocks selected paks from being selected by later selectors for clients that do NOT match the version selector. For clients that do NOT match the version selector this command is equivalent to ```&block <selector>```, and for other clients is ignored.
- ```&block_version <version-selector> <selector>``` - Blocks selected paks from being selected by later selectors for clients that DO match the version selector. For clients that DO match the version selector this command is equivalent to ```&block <selector>```, and for other clients is ignored.

## Version selectors

The following are some of the tokens that can be used for the ```<version-selector>``` field.

- ```v1_1``` - Selects Tremulous v1.1
- ```gpp``` - Selects Tremulous gpp
- ```gpp-``` - Selects Tremulous gpp and below
- ```gpp+``` - Selects Tremulous gpp and above
- ```v1_3``` - Selects Tremulous v1.3
- ```v1_3-``` - Selects Tremulous v1.3 and below
- ```v1_3+``` - Selects Tremulous v1.3 and above

Version selectors can also be combined with a comma. For example ```v1_1,v1_3``` selects versions 1.1 and 1.3 specifically.

# Examples

The following example shows how to replace an fs_pk3PrefixPairs config with versioned manifests.

```
set fs_pk3PrefixPairs "&vms-1.1.0|vms-gpp1&"
```

is equivalent to

```
set version_manifest "&allow_version v1_1 */vms-1.1.0* &allow_version gpp+ */vms-gpp1*"
set fs_pure_manifest "&cvar_import version_manifest #mod_paks #base_paks #inactivemod_paks"
set fs_download_manifest "&cvar_import version_manifest #mod_paks #cgame_pak #ui_pak #currentmap_pak #referenced_paks"
```

In both cases the meaning is to determine pure/download pk3s normally, except that pk3s starting with ```vms-1.1.0``` are restricted to 1.1 only and names starting with ```vms-gpp1``` are restricted to gpp and above only.