Every changed line in a PR should be attributable: maintainers merging from upstream/wizden need to tell our code from inherited code at a glance, and readers need to know whose copyright a file carries. Here is what each kind of change gets.

## Licensing

Everything contributed after the cutoff commit named in `LEGAL.md` is AGPL-3.0-or-later. Do not mark your files with a license header unless that license differs from the default. Be wary of ported files that declare their own license in a header.

## Editing a file from another fork

Anything not under a `_Triad/` path is from another fork. Mark your edits so upstream/wizden merges surface conflicts instead of silently overwriting them:

```csharp
// Triad: hold placement to the construction-menu twin
var recipe = _protoManager.Index(component.SelectedRecipe);
SnapToGrid(recipe, args.Location);
// End Triad
```

```csharp
MaxDocks = 5; // Triad: 3<5
```

```yaml
# Triad: description here
exampleValue: true
testValue: 4
# End Triad
```

One line changes should have the comment on the modified line itself:

```yaml
changedValue: true # Triad: false -> true
```

When you replace inherited code, comment it out rather than deleting it. The dead lines are what makes a future merge conflict:

```csharp
// Triad: removed — collision masks now come from the recipe
// private readonly int _legacyMask = ...;
```

Delete outright only what wizden itself has already deleted.

## Adding new files

Original work goes under `_Triad/`. Large modifications to a non-Triad file can be moved to ``_Triad`` as well.

If you want explicit attribution on your own work:

```csharp
// SPDX-FileCopyrightText: 2026 Your Name
//
// SPDX-License-Identifier: AGPL-3.0-or-later
```

## Modifying non-Triad systems, prototypes, and components
Wherever possible, modifications to the systems/components of other forks should use partial classes.

Instead of modifying it outright:
```cs
using Foo;

namespace Content.Shared.Turrets;

/// <summary>
/// Attached to turrets that can be toggled between an inactive and active state
/// </summary>
[RegisterComponent, NetworkedComponent, AutoGenerateComponentState]
[Access(typeof(SharedDeployableTurretSystem))]
public sealed partial class DeployableTurretComponent : Component
{
    /// <summary>
    /// Whether the turret is toggled 'on' or 'off'
    /// </summary>
    [DataField, AutoNetworkedField]
    public bool Enabled = false;

    // Triad Start - Start enabled for turrets
    /// <summary>
    /// Whether the turret is starts on.
    /// </summary>
    [DataField, AutoNetworkedField]
    public bool StartEnabled = false;
    // Triad End

    /// <summary>
    /// Whether the turret is currently broken
    /// </summary>
    [DataField, AutoNetworkedField]
    public bool Broken = false;
}
```

Use a partial class instead, like this:

```cs
namespace Content.Shared.Turrets;

public sealed partial class DeployableTurretComponent : Component
{
    /// <summary>
    /// Whether the turret is starts on.
    /// </summary>
    [DataField, AutoNetworkedField]
    public bool StartEnabled = false;
}
```

The code reads partial classes as if they were one file.

Using partial classes massively helps in lessening merge conflicts when the time to merge comes.

For naming schemes, you can name partial systems like this:
```
EntitySystem.Triad
ShipyardSystem.Triad
```

For system names that already have a dot suffix, you can name it like this:
```
EntitySystem.Triad.Suffix
GunSystem.Triad.Projectiles
```

Components and prototypes do not need their names changed on the ``_Triad`` side. You can name them as they were:
```
GunComponent
SpeciesPrototype
```

## Deleting files from non-wizden forks
You are allowed to delete files from forks that are not wizden (upstream).
For example, you could delete a markings prototype file under ``_NF``.

## Porting from another fork

When porting content, keep the origin namespace and folder (`_NF/`, `_DV/`, `_Mono/`), keep the ported `meta.json` license and authors verbatim, and mark only the inherited files you edit to wire it in. `_Triad/` means "we authored this".

Major modifications to a file can warrant remaking the file under the ``_Triad`` namespace.

Sprite files from other forks can go under the ``_Triad`` namespace as long as it is properly attributed with the origin fork.

## Sprites and assets

Every RSI's `meta.json` declares license and copyright, usually CC-BY-SA 3.0. New art credits you; modified art keeps the original authors and appends you; ported art copies the metadata verbatim.

> **Important:** Do not remove an existing license notice, in a header or a `meta.json`. Before you push, check that nothing you authored credits another fork's name.
