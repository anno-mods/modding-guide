# Modding Infotips (tooltips)

You can mod infotips by adding a `data/infotips/export.bin.xml` patch file to your mod, see the [modloader documentation](https://jakobharder.github.io/anno-mod-loader/infotips/) (use the Anno 1800 syntax).
You can extract the vanilla "data\infotips\export.bin" file with the FileDBReader (https://github.com/anno-mods/FileDBReader/releases) and the FileFormat "infotip.xml": `.\FileDBReader.exe decompress -i "FileFormats/infotip.xml" -f "tounpack/export.bin" -y`  
Alternatively I attached the extracted file in the modding discord channel here: https://discord.com/channels/578443209940926465/1146098268850376816/1149910673678159964  

For valid text-embed commands (I mean these [Selection Object ...] things you find in the file and texts), see the textsourcelist.json file from the game (unfortunately a bit outdated though..) or this huge list of textsource commands [lua ENUMs](https://github.com/anno-mods/modding-guide/blob/main/Scripting/ENUMs.md). You can not directly use the wording from that list since it is lua form, see also [textembeds](https://github.com/anno-mods/modding-guide/blob/main/Scripting/textembeds.md).

**How reliable is this page?** The meaning of the numbers, the default values, and the fields of each ElementType were checked in the game code (final Ubisoft version, the main tables also in the Steam version). Which fields the PC and console interface really use was checked in the UI files of the game. Other descriptions of the look (colors, word wrap, spacing) come from ingame observations. Things marked with *(not tested ingame)* were only read from the code or UI files.

## Compatibility with other mods (please read if you mod infotips!)
Because of the structure of infotips code the ModOp Path we use to change something at a specific location needs to contain huge parts of the content of the InfoElement we want to mod. If another mod now changes the content (eg. Condition or Text) from an InfoElement, our ModOp may fail. It is still better to **not** use Conditions/AllowNoMatch to prevent the error in the logfile, because we want to get notified of incompatibilities this way in the logfile!  
Using "add/AddNextSibling/AddPrevSibling" is usually not a compatibility problem, since the Path to vanilla code is not changed this way. But when you use merge/replace/remove for vanilla code, it is extremely likely to cause incompatibility with mods changing the same infotip (even if the change is for a different part of the infotip).  
Most of the time infotip adjustments are made to support new mod-objects to be displayed in infotips. It is recommended to find a general solution for this, instead of hardcoding your own GUIDs into the infotips. For such general adjustments you should create a shared mod, so also other modders can use it. And to keep an overview about all existing general infotip adjustments, please also add your shared mod to the Community Patch mod: https://github.com/anno-mods/BugFixes/tree/main .  
If your change is very specific to your mod and no other mod could need such a change or a general solution is not possible, then still do your infotip change in a separate folder with its own modinfo.json. This way other modders can more easily disable your change later in case they do find a general solution for the problem.  
Example for general solution: https://github.com/Serpens66/Anno-1800-SharedMods-for-Modders-/blob/main/shared_TT_ModPalaceMinistryHacienda/data/infotips/export.bin.xml  

## Structure of the file

- **InfoTipData**
  - One infotip, addressed as usual by its `Guid`.
- **InfoElement**
  - Each infotip is made of any number of InfoElements. Their order in the code corresponds to the display in the game: The first visible InfoElement is at the top.
  - InfoElements can contain other InfoElements. If the parent is not visible, its children are not shown either. If the parent displays something itself, its visible children are shown below it.
- **VisibilityElement**
  - Decides if the InfoElement and everything within it is shown. VisibilityElements can be nested. They have their own ElementType, which has nothing to do with the ElementType of InfoElements:
    - 1 a single condition (`Condition`, `CompareOperator`, `ResultType`, `ExpectedValue...`)
    - 2 a group of VisibilityElements, combined with `OperatorType`
- **ChildCount**
  - The number of InfoElements within this InfoElement, or of VisibilityElements within this VisibilityElement.
  - The game reads exactly this many children. If ChildCount is missing, it counts as 0 and **no** child is loaded.
  - The modloader automatically corrects existing values, but it does **not** add missing ChildCount entries! So add one to every element that has children, no matter which ElementType it is.
- **InfoTipCount / TemplateCount**
  - The game reads the first `InfoTipCount` entries as normal infotips and the next `TemplateCount` entries as templates. Only the position counts here, not `IsTemplate`. The modloader corrects both numbers, but does not sort the entries.
  - **So do not add a new infotip at the very end of the file**, because it would end up behind the vanilla templates. Add it next to an existing normal infotip instead *(not tested ingame)*:

        <ModOp Type="AddNextSibling" Path="//InfoTipData[Guid='500460']">
          <InfoTipData>
            <!-- your new infotip -->
          </InfoTipData>
        </ModOp>

## Conditions

By default all non-defined values are 0. An InfoElement without any condition is always visible.

- **OperatorType** (for VisibilityElements with ElementType 2)
  - 0 (or not defined) "and": all VisibilityElements on the level directly below must be true. An empty group is true.
  - 1 "or": at least one of them must be true. An empty group is false.

- **CompareOperator** (`Condition` on the left side, `ExpectedValue...` on the right side)
  - 0 (or not defined) equal
  - 1 not equal
  - 2 smaller than
  - 3 smaller than or equal
  - 4 bigger than or equal
  - 5 bigger than

- **ResultType**
  - 0 (or not defined) boolean, compared with `ExpectedValueBool` (if not defined, it is "True")
  - 1 integer, compared with `ExpectedValueInt` (if not defined, it is 0). Decimal places of the condition result are cut off.
  - 2 float, compared with `ExpectedValueFloat` (if not defined, it is 0). Use numbers separated by "dot" here, like "1.2", not "1,2".
  - The expected values are saved as fixed bool/int/float values. So you can **not** use constructs like this in them, even if they evaluate to an int: `[ItemAssetData([RefGuid]) InputAmountUpgradeProduct(#index0#)]`
  - **Beware**: Do not use ResultType 0 for conditions that return a number. The game then treats 0 as true and every other number as false *(not tested ingame)*. Use ResultType 1 and compare with 0 instead.
  - If the result is empty or can not be converted to the ResultType, the condition is false, regardless of the CompareOperator.

- **Condition**
  - textsource/textembed code is used here, see [textembeds](https://github.com/anno-mods/modding-guide/blob/main/Scripting/textembeds.md) or [scripting](https://github.com/anno-mods/modding-guide/blob/main/Scripting/README.md) for general information.
  - [RefGuid] Most basic condition which checks for the Guid of a selected asset or an asset where the mouse hovers over at the moment.
  - [Selection ... ] These conditions only work for selected assets, mouse-over is not recognized. This way, infotips change their information depending on which building was selected last (unwanted behaviour). "Selection Picked" seems to catch the object you are currently hovering (or last hovered over), while "Selection Object" is the one currently selected.
  - [StaticData ... ] These conditions work for mouse-over too, e.g. when hovering over construction menu icons. However, valid arguments are very limited.

### "Does (not) have property"-Check
To write more general tooltips, you sometimes have to check if the object has a specific property or not.  
The game itself indeed uses sth. like `<Condition>[Selection Object Shipyard]</Condition>` to check if the object is a shipyard.  
Unfortunately you can not invert this check:
- objects with the Shipyard property will have this condition ALWAYS be true, regardless what ResultType, CompareOperator or expected value you use.
- objects without that property will ALWAYS be false, regardless what ResultType, CompareOperator or expected value you use.

The reason: The game only compares values if the condition returns a text or value. If it returns a whole object/property, the condition is true without any comparison. If it returns nothing, it is false without any comparison.

So that makes it quite difficult to create a condition "show X if it has the property and show Y if it does not have the property".  
Only **workaround** to this is to find other things to check. Eg. if you want to know if sth. is a ship you can check for Walking property. And an alternative to the check "has not Walking" might be "has `Culture` property" (unfortunately we can not check for Building property, see textsourcelist.json in CAsset what is available).  

**Beware**: For things like `Selection` this `<Condition>[Selection Object Walking]</Condition>` works fine. But it does not work for `<Condition>[MetaObjects SessionGameObject([RefOid]) Walking]</Condition>` unfortunately! This check will ALWAYS fail for ALL objects even if they have the Walking property!  
The reason: SessionGameObject marks the found object internally in a different way than Selection does, and conditions only accept the marking from Selection as true. This affects every condition with SessionGameObject that ends with an object or property.  
The solution is to always end with a real value, which vanilla also does everywhere. Eg. `BaseSpeedWithUpgrades`: `<Condition>[MetaObjects SessionGameObject([RefOid]) Walking BaseSpeedWithUpgrades]</Condition>` which will properly work for objects which have the Walking property (use it with ResultType 1 or 2).

## ElementType of InfoElements

These are all types that exist. "Fields" lists everything the game reads for this type (in addition to `VisibilityElement`, `ChildCount` and child InfoElements). Other fields are ignored. Fields in (brackets) are read, but not used by the normal PC UI, only by the console UI or not at all.

| Type | Meaning | Fields |
| --- | --- | --- |
| 0 | empty, shows nothing | |
| 1 | header | `Icon`, `Text`, (`Value`), (`BackgroundType`) |
| 2 | header with second line | `Icon`, `Text`, `SubText`, (`BackgroundType`) |
| 3 | body text | `Text`, `Value`, `WarningType`, (`BackgroundType`) |
| 4 | attribute line, the most universal type | `Icon`, `Text`, `Value`, `WarningType`, (`BackgroundType`) |
| 5 | subline / description text | `Text`, (`BackgroundType`) |
| 6 | separator line | `Text` |
| 7 | loop | `Source` |
| 8 | group | `ShowDelayed` |
| 9 | simple tooltip, e.g. for UI buttons | `Text` |
| 10 | grid (e.g. costs) | `Source`, (`Columns`) |
| 11 | cell of a grid | `Icon`, `Text`, `WarningType` |
| 12 | list of tabs | |
| 13 | one tab | (`IconGUID`) |
| 14 | shortcut / action hint | `Text`, (`BackgroundType`) |
| 15 | centered separator | `Text` |
| 16 | large header with category | `Icon`, `CategoryIcon`, `Headline`, `Subline`, `ColorValue`, `ColorText` |
| 17 | category headline | `Text`, (`BackgroundType`) |
| 18 | fluff text | `Text`, (`BackgroundType`) |
| 19 | insert a template | `TemplateGUID`, `Variables` |

Details:

- **1**: `Text` is bold and uses bright color, uses wordwraps; `Icon` is centered along the y axis. `Value` is not shown in the PC UI.
- **2**: like 1, with some empty space added below the text. `SubText` can result in a bigger icon on the left and two lines of different text next to it.
- **3**: `Text` and `Value` both in bright color; uses wordwraps; can't display icons.
- **4**: `Text` and `Value` both in bright color; writes text in one line only, no matter how long it is.
- **5**: `Text` in dark-grey "background" text; can't display `Icon` and `Value`.
- **6**: a separator line below the text (if specified).
- **7**: shows its child InfoElements multiple times. `Source` has to result in an integer, which is the number of repetitions, e.g. `[Selection Object Upgradability Reasons COUNT]`.
  - Within the children you can use `#index0#` for the current repetition (starts at 0). If you put a loop into another loop, the outer one is `#index0#` and the inner one `#index1#`.
  - The VisibilityElement of the loop itself is checked before the loop starts, so its index is not available there, only in the children.
- **8**: does not show anything itself, just groups its children under a common VisibilityElement.
  - `<ShowDelayed>True</ShowDelayed>` shows the group only after hovering for some time. The time in seconds is defined in `InfoTipBalancing/GroupVisibilityDelay` of asset 500671 (vanilla: 2). The time only restarts when a different infotip is shown, so it continues if you move directly from one object to another one with the same infotip. Vanilla does not use this in any infotip *(not tested ingame)*.
- **9**: `Text` is bold and written in one line only (no wordwraps). Can't display icons.
- **10**: works like the loop from 7, but arranges the entries in columns. Only children with ElementType 11 are used, all others are ignored.
  - `Columns` has no effect in the PC UI, it always shows 2 columns with a fixed size, because both is hardcoded in the UI file. Only the console UI uses the value.
- **11**: only works directly within 10. Used for materials, permits, godlikes, blueprints, upgradability and so on.
- **12 / 13**: 12 may only contain children of type 13, and each of them is one tab with `IconGUID` as its icon. Real tabs are only used in the console UI, and only if at least 2 tabs are visible. In the normal PC UI both behave like the group from 8, so the content of all tabs is shown.
- **14**: `Text` in medium-grey color; used for action-descriptions (e.g. click on ... to jump to ...); does not adapt infotip size to text length!
- **15**: like 6, but its own centered variant of the separator.
- **16**: used for items and main category infotips, e.g. MonumentEventCategories. Uses `Headline` and `Subline` instead of `Text`. For the background color see `ColorValue / ColorText` below.
- **17**: `Text` in dark-grey "background" text; does not adapt infotip size to text length! Vanilla uses it only once (600338).
- **18**: text in italics, like fluff-texts of buffs / items.
- **19**: inserts the content of another infotip at this place, eg. all effects from a buff. `TemplateGUID` has to be the Guid of a template (`<IsTemplate>True</IsTemplate>`). Vanilla has 4 of them: 319435862, 454144439, 1022171025, 1563783317. With `Variables` you can hand over values to the template. Child InfoElements of type 19 are ignored. If you change a template, you change all infotips using it.

## Other fields

- **TextGUID / Text** (same for `Value`, `SubText`, `Headline`, `Subline`)
  - TextGUID: The text from that GUID will be used, including variables (eg. {ItemGuid}) within that text.
  - Text: Uses the text here directly. If both are defined, `Text` is used and `TextGUID` is ignored.
  - Beware when eg. using `<Text>[AssetData(12345) Text]</Text>`: the text from GUID 12345 can NOT use the Variables (eg. {ItemGuid}). The game replaces variables first and evaluates the [ ] commands afterwards, so variables within the resulting text are not replaced anymore. Variables you write directly into `Text` do work.

- **IconGUID / IconText**
  - IconGUID: uses the icon of this asset.
  - IconText: uses a command that returns an icon, e.g. `[AssetData([RefGuid]) Icon]`. If both are defined, `IconText` is used.

- **Variables**
  - Each entry has a `Name` and a `Source`. `{Name}` is then replaced with the result of `Source`, e.g. `ItemGuid` with `[RefGuid]`.

- **WarningType** (ElementType 3, 4 and 11)
  - 0 (or not defined) none
  - 1 warning: only shows a warning icon *(not tested ingame)*. Used only once in vanilla, in 132172.
  - 2 error: shows a different icon and highlights the entry in red (3 and 4 with a warning background)

- **Style** (within texts, values and icons)
  - 0 (or not defined) default
  - 1 highlight
  - 2 timer (not for icons)
  - It has **no effect in the PC UI**. The console UI only uses it for the `Value` of 1 (highlight), the `Value` of 4 (timer) and the `Icon` of 4 (highlight). To format text on PC, use formatting within the text itself.

- **BackgroundType**
  - 0 (or not defined) default
  - 1 highlight
  - It has **no effect in the PC UI**. The console UI only uses it for ElementType 1 and 4.
  - Vanilla uses `BackgroundType` 1 and all `Style` values other than 0 only in 10000118 (CurrentBuildCost_Console_Infotip).

- **ColorValue / ColorText** (only ElementType 16)
  - ColorValue: background color as signed integer (ARGB), e.g. -2448096 is #DAA520 and -1 is white.
  - ColorText: a command that returns the color, e.g. `[ToolOneHelper ItemRarityColor([RefGuid])]`. If defined, it is used instead of ColorValue.

- **AssetForValue / ValueAssetMap**
  - can be used to translate one value into another, eg. a Participant ID to a GUID and so on (search vanilla examples to see usage).
  - The order of entries in the ValueAssetMap asset does matter! Sorted from low to high value. `ValidFrom` of the first entry is ignored, all lower values also use this entry.
  - `ValidFrom` is a float. Whole numbers are only exact up to 16777216, higher numbers get rounded. So do not use it for higher GUIDs.

## Code Snippets
To add a separator line (but they are as buggy as the vanilla lines below headers. Sometimes they are visible, sometimes not..)

    <InfoElement>
      <ElementType>6</ElementType>
      <VisibilityElement>
        <ElementType>
          <ElementType>2</ElementType>
        </ElementType>
        <OperatorType />
      </VisibilityElement>
      <Text>
        <Style />
      </Text>
    </InfoElement>

To compare a number (here: show the element only if there is at least one entry). Note that ElementType, CompareOperator, ResultType, OperatorType, WarningType, BackgroundType and Style need the same tag twice, except for the ElementType directly within an InfoElement:

    <VisibilityElement>
      <ElementType>
        <ElementType>2</ElementType>
      </ElementType>
      <ChildCount>1</ChildCount>
      <VisibilityElement>
        <ElementType>
          <ElementType>1</ElementType>
        </ElementType>
        <CompareOperator>
          <CompareOperator>5</CompareOperator>
        </CompareOperator>
        <ResultType>
          <ResultType>1</ResultType>
        </ResultType>
        <ExpectedValueInt>0</ExpectedValueInt>
        <Condition>[Selection Object Upgradability Reasons COUNT]</Condition>
      </VisibilityElement>
      <OperatorType />
    </VisibilityElement>
