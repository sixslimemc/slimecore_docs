# API Reference

## General Info

### Rebuilding

### Loading

### Datapack Paths

### Safe Mode

## Configuration

The following sections describe keys within NBT storage location `slimecore:config` which can be modified to configure SlimeCore behavior. These values are intended to be decided by users/world-admins, not by any datapack.

### `path_overrides`

**Type:** `struct`

**Default Value:** `{}`

Sets the world's [path overrides](../admin_guide/key_concepts.md#path-overriding).

A path override *overrides* the [standard datapack path](../admin_guide/key_concepts.md#datapack-paths) search behavior of SlimeCore for a given pack ID, instead explicitly providing a fixed datapack path for that pack ID.

Each key-value pair in this struct represents one override, where the key is the pack ID of a datapack, and the value is the fixed datapack path.

### `explicit_rebuild_only`

**Type:** `bool`

**Default Value:** `false`

If set to true, SlimeCore will only rebuild explicitly and will not rebuild automatically on reload.

### `build_time_gamerules`

**Type:** `struct`

**Default Value:** *(See below)*

SlimeCore will temporarily set gamerules to these values during a rebuild.

This struct supports following keys:
| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `max_command_forks` | `Int` | Value for `max_command_forks` gamerule. | `2147483647` |
| `max_command_sequence_length` | `Int` | Value for `max_command_sequence_length` gamerule. | `2147483647` |

## Hooks

The following sections describe function tags matching format `#slimecore:hook/.../<base name>` referred to as **hooks** that are called automatically during key events. Datapacks may freely add their own functions to hook tags, but **MUST NOT** call the hook tags themselves.

### Hook Input

Some hooks have input data that includes further details about events; such input data is stored in NBT storage location `slimecore:hook` `<base name>` as a struct with specified keys--to be read by functions added to the hook tag. Hook inputs are set by SlimeCore just before the hook is called and **MUST NOT** be modified.

hook inputs are described on this page with tables like so:

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `baz` | String | Example description for baz. |
| `qux` | String | Example description for qux. |

For functions added to hook `#slimecore:hook/foo/bar` for instance, you could read inputs like so:

```mcfunction
data get storage slimecore:hook bar.<key>
```

---

### Rebuild

#### `#slimecore:hook/rebuild/start`

**Call Time:** just before a rebuild starts.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `explicit` | *(matches input of [`slimecore:rebuild`](#slimecorerebuild))* (or none) | Matches the input of explicit rebuild, or not present if rebuild was triggered automatically via reload. |

#### `#slimecore:hook/rebuild/end`

**Call Time:** just after a rebuild finishes.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `result` | *(matches `result` output key of [`slimecore:rebuild`](#slimecorerebuild))* | The result of the rebuild. |

---

### Load Process

#### `#slimecore:hook/load/start`

**Call Time:** just before a load starts.

*No input.*

#### `#slimecore:hook/load/preload_entrypoints`

**Call Time:** just before preload entrypoint tags start getting called.

*No input.*

#### `#slimecore:hook/load/loads`

**Call Time:** just before load tags start getting called.

*No input.*

#### `#slimecore:hook/load/entrypoints`

**Call Time:** just before entrypoint tags start getting called.

*No input.*

#### `#slimecore:hook/load/entrypoints`

**Call Time:** just after a load ends.

*No input.*

---

### Individual Tag Calls

*Each of these hooks have a `pre` and `post` variant that are called just before or after the relavent pack tag is called, respectively.*

#### `#slimecore:hook/call/<pre|post>/load`

**Call Time:** just before/after a datapack's load tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the tag belongs to. |

#### `#slimecore:hook/call/<pre|post>/disable`

**Call Time:** just before/after a datapack's disable tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the tag belongs to. |

#### `#slimecore:hook/call/<pre|post>/uninstall`

**Call Time:** just before/after a datapack's uninstall tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the tag belongs to. |

#### `#slimecore:hook/call/<pre|post>/safe_mode`

**Call Time:** just before/after a datapack's safe mode tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the tag belongs to. |

#### `#slimecore:hook/call/<pre|post>/entrypoint`

**Call Time:** just before/after an entrypoint's tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the entrypoint belongs to. |
| `id` | String (entrypoint ID) | The ID of the entrypoint. |

#### `#slimecore:hook/call/<pre|post>/preload_entrypoint`

**Call Time:** just before/after a preload entrypoint's tag is called.

**Input:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID of the datapack that the preload entrypoint belongs to. |
| `id` | String (preload entrypoint ID) | The ID of the preload entrypoint. |

---

### Safe Mode (Reload)

#### `#slimecore:hook/safe_mode/start`

**Call Time:** just after a world reload if safe mode is enabled/triggered, before safe mode tags are called.

*No input; see `safe_mode` key in [world data](#world-data).*

#### `#slimecore:hook/safe_mode/end`

**Call Time:** just after a world reload if safe mode is enabled/triggered, after safe mode tags are called.

*No input; see `safe_mode` key in [world data](#world-data).*

---

### Other

#### `#slimecore:hook/uninstall_slimecore`

**Call Time:** just before SlimeCore is uninstalled (and all SlimeCore-loaded datapacks disabled).

*No input.*

---

## Data

The following sections describe the NBT storage location `slimecore:data`. SlimeCore automatically updates the data in this location. Datapacks are free to read data from this location but **MUST NOT** modify it--it is **read only**.

---

### Build Data

Data containing the world's current build (enabled SlimeCore-loaded datapacks)--directly represents how a [load](#loading) will execute.

This data is only dependent on enabled SlimeCore-loaded datapacks; worlds with identical enabled datapacks (by manifest) will have identical build data.

**Path:** `build`

```mcfunction
data get storage slimecore:data build.<key>
```

**Update Time:** on successful rebuild.

**Keys:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `packs` | List of `PackManifest` | Manifests of the datapacks in the build, matching the datapack loading order. |
| `order.load` | List of `{index: int, pack_ref: PackId}` | Represents the datapack loading order. Each element represents a datapack, where `pack_ref` is it's pack ID (`#<pack_ref>:load`). `index` is an auxilary key that matches the element's list index. |
| `order.entrypoints` | List of `{index: int, pack_ref: PackId, id: EntrypointId}` | Represents the entrypoint calling order. Each element represents an entrypoint, where `pack_ref` is the pack ID of it's source and `id` is it's ID (`#<pack_ref>:entrypoint/<id>`). `index` is an auxilary key that matches the element's list index. |
| `order.preload_entrypoints` | List of `{index: int, pack_ref: PackId, id: PreloadEntrypointId}` | Represents the preload entrypoint calling order. Each element represents a preload entrypoint, where `pack_ref` is the pack ID of it's source and `id` is it's ID (`#<pack_ref>:preload_entrypoint/<id>`). `index` is an auxilary key that matches the element's list index. |
| `aux.pack_map` | `{<PackId...>: PackManifest}` | (Auxilary) struct where path `<pack id>` is the respective manifest for that pack ID. |
| `aux.contract_map` | `{<PackId...>: {<ContractId...>: PackManifest}}` | (Auxilary) struct where path `<contract's pack id>.<contract id>` is the manifest of the datapack that satisfies that contract. |
| `aux.dependent_map` | `{<PackId...>: [PackManifest]}` | (Auxilary) struct where path `<pack id>` is the list of manifests of datapacks that depend on that datapack (given it's pack ID). |
| `aux.contracts` | List of `{contract: {pack_ref: PackId, id: ContractId}, satisfier: PackManifest}` | (Auxilary) list of all contracts in the build (`contract.pack_ref` is the contract's source pack ID, `contract.id` is the contract ID) as well as their satisfying datapack's manifest (`satisfier`). |

---

### World Data

Data representing the world's status.

This data is world-specific; it may differ between worlds regardless of if they have the same datapacks installed/enabled.

**Path:** `world`

```mcfunction
data get storage slimecore:data world.<key>
```

**Update Time:** on world reload.

| Key | Type | Description |
| :-- | :-- | :-- |
| `installed` | List of `{pack: PackManifest, path: string, disabled: boolean}` | All tracked/installed SlimeCore-loaded datapacks, each element representing a datapack, where `pack` is its manifest, `path` is it's path, and `disabled` indicating if it is disabled. A datapack is only tracked once it has been part of a successful build. |
| `safe_mode` | *(matches [Safe Mode Data](#safe-mode-data))* (or none) | Contains information about the current safe mode state--only present when safe mode is enabled.
| `raw_manifests` | List of `PackManifest` | All datapack manifests collected (by function tag `#slimecore:manifest`) on reload, unverified and unprocessed. |
| `installed_map` | `{<PackId...>: {pack: PackManifest, path: string, disabled: boolean}}` | (Auxilary) struct where path `<pack id>` is the respective element in `installed` for that pack ID. |

---

### Safe Mode Data

This data is only present when safe mode is enabled.

**Path:** `world.safe_mode`

```mcfunction
data get storage slimecore:data world.safe_mode.<key>
```

**Update Time:** on world reload.

| Key | Type | Description |
| :-- | :-- | :-- |
| `calls` | List of `{pack_ref: PackId}` | Represents the safe-mode tags that are called on reload in the order that they are called. Each element represents `#<pack_ref>:safe_mode`. |
| `reason` | *(see below)* | The reason why safe mode is currently enabled. |

`reason` will have *one* of the following keys depending on the reason safe mode is enabled:

#### `duplicate_installed_pack_ids`

Will be present if there are multiple datapacks installed with the same pack ID. SlimeCore-loaded datapacks must be unique by pack ID within the same world in order to load properly.

The value of this key is a **list**, where each element represents a pack ID that is shared between multiple datapacks. Each element is a struct with the following keys:

| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The pack ID that is shared between datapacks. |
| `packs` | List of `PackManifest` | The manifests of the datapacks that share the pack ID. |

#### `misloaded_datapacks_missing_path`

Will be present if SlimeCore cannot find the path for some enabled datapacks, thus cannot load them correctly.

The value of this key is a **list**, where each element represents a datapack that has a missing path. Each element is a struct with the following keys:

| Key | Type | Description |
| :-- | :-- | :-- |
| `pack` | `PackManifest` | The manifest of the datapack. |
| `path_override` | String (or none) | The path override for the datapack as specified in NBT storage location `slimecore:config` `path_overrides`. Only present if a path override is specified. |

---

### SlimeCore Manifest

The (pseudo-)manifest of SlimeCore itself.

This manifest is informational and does not actually function within builds.

**Path:** `slimecore`

```mcfunction
data get storage slimecore:data slimecore
```

---

## Functions

The following sections describe functions matching format `slimecore:.../<base name>`, excluding those that match `slimecore:_/...` (private/internal functions) or `slimecore:-/...` (user functions). Datapacks may freely call these functions.

### Function Input & Output

Some functions take input via NBT storage location `slimecore:in` `<base name>` as a struct with specified keys--to be set before the function is called. All input keys without a default value **MUST** be set before calling the corresponding function. Function input is automatically cleared after its corresponding function is called.

Function inputs are described on this page with tables like so:

| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `baz` | String | Example description for baz. | *(required)* |
| `qux` | Int | Example description for qux. | `1` |

Some functions provide output via NBT storage location `slimecore:out` `<base name>` as a struct with specified keys--to be read after the function is called.

Function outputs are described on this page with tables like so:

| Key | Type | Description |
| :-- | :-- | :-- |
| `baz` | String | Example description for baz. |
| `qux` | Int | Example description for qux. |

For using function `slimecore:foo/bar` for instance, the calling process would be like so:

```mcfunction
# set input(s)
data modify storage slimecore:in bar.<key> set value <value>
# call function
function slimecore:foo/bar
# read output(s)
data get storage slimecore:out bar.<key>
```

### Endpoints

Functions that interface directly with and/or trigger actions within SlimeCore when called.

---

#### `slimecore:rebuild`

Initiates an [explicit rebuild](../admin_guide/key_concepts.md#managing-datapacks-explicit-rebuilding).

This function internally calls [`slimecore:eval/build`](#slimecoreevalbuild) on the proposed input build; if this "pure" evaluation fails, the error will be stored in the `result.error.build_error` output key. "Impure" errors (evaluation succeeds but there is some other--likely datapack-path related--error) will be stored in other `result.error` output keys.

*Should not be called more than once in a single tick.*

**Input:**
| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `disable` | List of `{pack_ref: PackId}` | Datapacks to disable. Each element represents a datapack, where `pack_ref` is its pack ID. | `[]` |
| `uninstall` | List of `{pack_ref: PackId}` | Datapacks to uninstall. Each element represents a datapack, where `pack_ref` is its pack ID. | `[]` |
| `wipe_memory` | Boolean | If true, SlimeCore's memory state will be wiped before attempting to rebuild (wipe rebuild). | `false` |

**Output:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `result.success` | *(See below)* | Present only if the rebuild succeeded. |
| `result.error` | *(See below)* | Present only if the rebuild failed. |

##### `result.success`

Contains information about the successful rebuild.

| Key | Type | Description |
| :-- | :-- | :-- |
| `uninstall_paths` | List of String (datapack path) | The paths of the successfully uninstalled datapacks (specified by the `uninstall` input). The user is to remove these from the world's `/datapacks` folder to complete uninstallation.  |

##### `result.error`

Contains information on why the rebuild failed.

| Key | Type | Description |
| :-- | :-- | :-- |
| `build_error` | *(matches `error` output key of [`slimecore:eval/build`](#slimecoreevalbuild))* (or none) | Only present if a (pure) build evaluation error occurred; contains the build error. |
| `safe_mode_activated` | *(matches `reason` key of [safe mode data](#safe-mode-data))* | Only present if safe mode was activated from this rebuild; contains the safe mode reason. |
| `disabled_datapacks_missing_path` | List of `{pack: PackManifest, path_override: DatapackPath}` | Only present if [disabled datapack(s) have missing paths](../admin_guide/troubleshooting.md#missing-path-for-disabled-datapacks). For each element, `pack` contains the manifest of the pack, `path_override` contains the [path override](../admin_guide/key_concepts.md#path-overriding) for the pack (or nothing if no path override exists). |

---

### Eval Functions

Functions that do pure input-to-output evaluation (does not trigger SlimeCore events or change SlimeCore data), intended as utilities.

---

#### `slimecore:eval/build`

Evaluates a [build](#build-data) from a set of pack manifests.

**Input:**
| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `packs` | List of (pack manifest) | The pack manifests that would be in the build. | *(Required)* |

**Output:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `result.success` | *(matches [build data](#build-data))* (or none) | Present only if the input packs result in a valid build; contains the build. |
| `result.error` | *(See below)* | Present only if the input packs result in an invalid build. |

##### `result.error`

`result.error` can have any of the following keys based on the type of build error, containing information about the error (`result.error.<key>`).

###### `invalid_packs`

If present, one or more input pack manifests were invalid.

**Type:** List of structs; each element represents an invalid pack and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack` | (Invalid pack manifest) | The invalid pack manifest. |
| `error` | *(matches `result.error` output key of [`slimecore:eval/pack`](#slimecoreevalpack))* | The manifest evaluation error. |

###### `packs_with_invalid_references`

If present, there was at least one instance where a pack referenced an artifact (entrypoint, preload entrypoint, or contract) that would not have existed within the build.

**Type:** List of structs; each element represents a pack manifest with invalid references and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack` | (Pack manifest) | The pack manifest with invalid references. |
| `invalid_references` | List of `{type: int, key: String}` | Each element represents an invalid reference; where `type` indicates the type of artifact referenced (see below), and `key` is the location of the invalid reference within `pack` (`pack.$(key)` is the invalid reference). |

Artifact `type` codes:
- `1` - Entrypoint
- `2` - Preload entrypoint
- `3` - Contract

###### `duplicate_pack_ids`

If present, there was at least one instance of multiple packs sharing the same `pack_id`.

**Type:** List of structs; each element represents a pack ID that was shared between multiple manifests and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_id` | String (pack ID) | The shared pack ID. |
| `packs` | List of (pack manifest) | The pack manifests that share the pack ID. |

###### `unfulfilled_dependencies`

If present, there was at least one instance where a dependency was not fulfilled.

**Type:** List of structs; each element represents an unfulfilled dependency and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `from` | (Pack manifest) | The pack that specified the dependency. |
| `dependency` | *(matches element of [`dependencies`](../dev_guide/full_guide.md#dependencies-1) manifest key)* | The dependency. |
| `reason` | *(See below)* | Information about the reason why the dependency is unfulfilled. |

`reason` can have the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `not_present` | String (pack ID) | Present only if there was no input pack that matched `dependency.pack_id`. Contains the same value as `dependency.pack_id`. |
| `incompatible_version` | *(matches `result.error` output key of [`slimecore:eval/version_req`](#slimecoreevalversion_req))* | Present only if there was an input pack that would otherwise satisfy the dependency, but had an incompatible version. |
| `author_mismatch` | `{expected: String, got: String}` | Present only if there was an input pack that matched the `pack_id` of the dependency, but not the `author_id`. `expected` contains the same value as `dependency.author_id`, `got` contains the `author_id` of the mismatched input pack. |

###### `oversatisfied_contracts`

If present, there was at least one instance where a contract was satisfied by multiple packs.

**Type:** List of structs; each element represents an oversatisfied contract and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `contract` | `{pack_ref: PackID, id: ContractID}` | The oversatisfied contract, where `pack_ref` is the pack ID that declared the contract and `id` is the contract's ID. |
| `satisfiers` | List of `{pack_ref: PackID}` | The packs that satisfy the contract. Each element represents a pack, where `pack_ref` is the pack ID. |

###### `unsatisfied_contracts`

If present, there was at least one instance where a contract was not satisfied by any pack.

**Type:** List of structs; each element represents an unsatisfied contract and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `pack_ref` | String (pack ID) | The pack ID of the pack that declared the contract. |
| `id` | String (contract ID) | The ID of the contract. |

###### `dependency_cycles`

If present, there was at least one dependency cycle within input packs (e.g. A depends on B, B depends on C, C depends A, creating a cycle).

**Type:** List of structs; each element represents a dependency cycle and has the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `cycle` | List of `{pack_ref: PackID}` | The dependency cycle. Each element represents a pack; where `pack_ref` is the pack ID of the pack. Index `N` depends on index `(N+1) % len`; index `0` is arbitrary. |

###### `entrypoint_order_conflicts`

If present, there was at least one instance where a group of entrypoints had ordering specifications that were impossible to fulfill.

**Type:** List of structs; where each element represents a group of conflicting entrypoints and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `conflicting_group` | List of `{pack_ref: PackID, id: EntrypointID}` | The conflicting group; each element represents an entrypoint; where `pack_ref` is the pack ID of the pack that declared the entrypoint, and `id` is the entrypoint's ID. |

###### `preload_entrypoint_order_conflicts`

*The same as [`entrypoint_order_conflicts`](#entrypoint_order_conflicts), but for preload entrypoints.*

---

#### `slimecore:eval/pack`

Evaluates the validity of a pack manifest.

**Input:**
| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `pack` | (Pack manifest) | The pack manifest to evaluate. | *(Required)* |

**Output:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `result.success` | `true` | Present only if the input pack manifest is valid. |
| `result.error` | *(See below)* | Present only if the input pack manifest is invalid. |

##### `result.error`

`result.error` can have any of the following keys based on the type of evaluation error, containing information about the error (`result.error.<key>`).

###### `invalid_pack_references`

If present, the manifest contains at least one reference to another pack that is not specified as a dependency.

**Type:** List of structs; each element represents an invalid reference and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `reference` | `{pack_ref: PackID, id: ArtifactID}` | The invalid reference, where `pack_ref` is is the pack ID of the referenced pack, and `id` is the artifact's ID, if referencing an artifact (entrypoint, preload entrypoint, contract). |
| `key` | String | The location of the invalid reference within the input manifest (`pack.$(key)`). |

###### `duplicate_ids`

If present, the manifest contained at least one instance where a list's elements was supposed to be unique by some key/ID, but they were not.

**Type:** List of structs; each element represents a list that had duplicated elements and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `id` | String | The key that the list's elements were supposed to be unique by (`<element>.$(id)`). |
| `in` | String | The location of the list within the input manifest (`pack.$(in)`). |

###### `invalid_urls`

If present, the manifest contained at least one invalid URL where a valid URL was expected.

**Type:** List of structs; each element represents an invalid URL and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `key` | String | The location of the invalid URL within the input manifest (`pack.$(key)`). |

###### `invalid_dependencies`

If present, the manifest has at least one invalid element in its [`dependencies`](../dev_guide/full_guide.md#dependencies-1).

**Type:** List of structs; each element represents an invalid element within `dependencies` and has keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `index` | Int | The index within `pack.dependencies` this entry represents (`pack.dependencies[<index>]`). |
| `reason` | *(See below)* | The reason this dependency is invalid. |

`reason` can have the keys:
| Key | Type | Description |
| :-- | :-- | :-- |
| `invalid_download_url` | `true` | Present only if the dependency did not have a valid URL in its `download.url`. |
| `invalid_download_version` | *(matches `result.error` output key of [`slimecore:eval/version_req`](#slimecoreevalversion_req))* | Present only if the dependency's `download.version` did not fulfill the version requirement specified by its `version`. Contains the version evaluation error. |

###### `incompatible_loader_version`

If present, the installed SlimeCore version does not fulfill the manifest's `loader_version` requirement. Contains the version requirement evaluation error.

**Type:** *(matches `result.error` output key of [`slimecore:eval/version_req`](#slimecoreevalversion_req))*

---

#### `slimecore:eval/version_req`

Evaluates whether a version fulfills a version requirement.

*Follows [semantic versioning](https://semver.org).*

**Input:**
| Key | Type | Description | Default Value |
| :-- | :-- | :-- | :-- |
| `version` | `{major: Int, minor: Int, patch: Int}` | The version. | *(required)* |
| `requirement` | `{major: Int, minor: Int}` | The version requirement. | *(required)* |

**Output:**
| Key | Type | Description |
| :-- | :-- | :-- |
| `result.success` | `true` | Present only if the version fulfills the version requirement. |
| `result.error` | *(See below)* | Present only if the version does not fulfill the version requirement. |

##### `result.error`

`result.error` can have any of the following keys based on the evalution error, containing information about the error (`result.error.<key>`).

###### `major_not_equal_to`

If present, `version.major` was not equal to `requirement.major`. Contains the same value as `requirement.major`.

**Type:** Int

###### `minor_less_than`

If present, `version.minor` was less than `requirement.minor`. Contains the same value as `requirement.minor`.

**Type:** Int

###### `dev_minor_not_equal_to`

If present, `version.major` and `requirement.major` are `0`, but `version.minor` was not equal to `requirement.minor`. Contains the same value as `requirement.minor`.

**Type:** Int

---
