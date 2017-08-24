# Variable List

Below are all modifiable variables with *ItemModifications.xml*. Most of these variable uses are guessed based on which items have them set.

You may need to look at [Terraria's source code](https://github.com/csnxs/Terraria) in order to determine how to use some variables.

## Types

<table><tr>
  <th>Type</th>
  <th>Description</th>
</tr><tr>
  <td>bool</td>
  <td>A togglable value, True or False</td>
</tr><tr>
  <td>short</td>
  <td>A whole number between –32768 and 32767</td>
</tr><tr>
  <td>int</td>
  <td>A whole number between –2147483648 and 2147483647</td>
</tr><tr>
  <td>float</td>
  <td>Any real number with optional decimal places, positive or negative</td>
</tr><tr>
  <td>string</td>
  <td>Text</td>
</tr><tr>
  <td>Color</td>
  <td>An RGB color input as R,G,B with no spaces</td>
</tr></table>

## XML Escape Codes

See [List of XML & HTML Character Entity References](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references).

**New Line:** `&#10;`

## Categorization

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>bool</td>
  <td>IsMelee</td>
  <td>This weapon benefits from melee bonuses.</td>
</tr><tr>
  <td>bool</td>
  <td>IsRanged</td>
  <td>This weapon benefits from ranged bonuses.</td>
</tr><tr>
  <td>bool</td>
  <td>IsThrown</td>
  <td>This weapon benefits from throwing bonuses.</td>
</tr><tr>
  <td>bool</td>
  <td>IsMagic</td>
  <td>This weapon benefits from magic bonuses.</td>
</tr><tr>
  <td>bool</td>
  <td>IsSummon</td>
  <td>This weapon benefits from minionbonuses.</td>
</tr><tr>
  <td>bool</td>
  <td>IsSentry</td>
  <td>This weapon benefits from sentry bonuses. ('IsSummon' is normally set as well)</td>
</tr><tr>
  <td>bool</td>
  <td>IsAccessory</td>
  <td>This item can be placed in an accessory slot.</td>
</tr><tr>
  <td>bool</td>
  <td>IsVanity</td>
  <td>Labels the item as a vanity item.</td>
</tr><tr>
  <td>bool</td>
  <td>IsPotion</td>
  <td>This item can be used as a potion.</td>
</tr></table>

## Combat

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>int</td>
  <td>AmmoID</td>
  <td>The type of ammo this item functions as.</td>
</tr><tr>
  <td>int</td>
  <td>BuffID</td>
  <td>The type of buff applied by this item.</td>
</tr><tr>
  <td>bool</td>
  <td>BuffTime</td>
  <td>The duration of the applied buff in frames.</td>
</tr><tr>
  <td>int</td>
  <td>CritChance</td>
  <td>The critical strike chance of this weapon.</td>
</tr><tr>
  <td>int</td>
  <td>Damage</td>
  <td>The damage of this weapon.</td>
</tr><tr>
  <td>int</td>
  <td>Defense</td>
  <td>The defense of this item.</td>
</tr><tr>
  <td>int</td>
  <td>HealLife</td>
  <td>How much life this item restores.</td>
</tr><tr>
  <td>int</td>
  <td>HealMana</td>
  <td>How much mana this item restores.</td>
</tr><tr>
  <td>float</td>
  <td>Knockback</td>
  <td>The knockback of this item. Regular knockbacks are between 0 and 7 while the Slap Hand is set at 20.</td>
</tr><tr>
  <td>int</td>
  <td>LifeRegen</td>
  <td>The life regen bonus of this item?</td>
</tr><tr>
  <td>int</td>
  <td>ManaIncrease</td>
  <td>The additional mana added by this item.</td>
</tr><tr>
  <td>int</td>
  <td>ManaUse</td>
  <td>The amount of mana this weapon requires.</td>
</tr><tr>
  <td>bool</td>
  <td>NotAmmo</td>
  <td>Used if this item has AmmoID set but cannot be placed in the ammo slots.</td>
</tr><tr>
  <td>int</td>
  <td>ProjectileID</td>
  <td>The type of projectile shot by this weapon.</td>
</tr><tr>
  <td>float</td>
  <td>ProjectileSpeed</td>
  <td>The speed of the shot projectiles.</td>
</tr><tr>
  <td>int</td>
  <td>RequiredAmmoID</td>
  <td>The type of ammo this weapon requires to fire.</td>
</tr></table>

## Details

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>string</td>
  <td>Name</td>
  <td>The name of this item.</td>
</tr><tr>
  <td>string</td>
  <td>Tooltip</td>
  <td>The tooltip for this item.</td>
</tr><tr>
  <td>int</td>
  <td>Rarity</td>
  <td>The rarity type for this item.</td>
</tr><tr>
  <td>bool</td>
  <td>IsExpert</td>
  <td>True if this item has the rainbow rarity.</td>
</tr><tr>
  <td>bool</td>
  <td>IsQuestItem</td>
  <td>True if this item has the quest rarity. (Normally set with 'IsUniqueItem')</td>
</tr><tr>
  <td>int</td>
  <td>Value</td>
  <td>The value of this item in copper.</td>
</tr></table>

## Restrictions

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>bool</td>
  <td>IsConsumable</td>
  <td>True if the item is consumed upon use.</td>
</tr><tr>
  <td>bool</td>
  <td>IsUniqueItem</td>
  <td>More than one of this item cannot be acquired. Also reduces inventory maneuverability.</td>
</tr><tr>
  <td>int</td>
  <td>MaxStackSize</td>
  <td>The maximum number an item can reach before starting a new stack.</td>
</tr><tr>
  <td>bool</td>
  <td>IsExpertOnly</td>
  <td>Item can only be used in expert mode.</td>
</tr><tr>
  <td>bool</td>
  <td>IsUnusableUnderwater</td>
  <td>Item cannot be used underwater.</td>
</tr></table>

## Tools

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>int</td>
  <td>AxePower</td>
  <td>The axe power of this tool.</td>
</tr><tr>
  <td>int</td>
  <td>BaitPower</td>
  <td>The bait power of this item.</td>
</tr><tr>
  <td>int</td>
  <td>FishingPower</td>
  <td>The fishing power of this tool.</td>
</tr><tr>
  <td>int</td>
  <td>HammerPower</td>
  <td>The hammer power of this tool.</td>
</tr><tr>
  <td>bool</td>
  <td>IsHoldableLight</td>
  <td>True if the item produces lite while selected on the hotbar.</td>
</tr><tr>
  <td>short</td>
  <td>MakeNPCID</td>
  <td>The type of NPC created when this item is used. (NPC refers to humans and monsters)</td>
</tr><tr>
  <td>int</td>
  <td>PickaxePower</td>
  <td>The pickaxe power of this tool.</td>
</tr><tr>
  <td>int</td>
  <td>PlacedTileID</td>
  <td>The type of tile placed when this item is used. (See 'PlaceStyle')</td>
</tr><tr>
  <td>int</td>
  <td>PlacedWallID</td>
  <td>The type of wall placed when this item is used.</td>
</tr><tr>
  <td>int</td>
  <td>PlaceStyle</td>
  <td><i>Unknown</i></td>
</tr><tr>
  <td>int</td>
  <td>TileRange</td>
  <td>The increased range of the tool.</td>
</tr><tr>
  <td>int</td>
  <td>TileWandResourceID</td>
  <td>The type of item that is consumed when using a tile wand.</td>
</tr></table>

## Using

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>bool</td>
  <td>AutoReuse</td>
  <td>True if the item will keep firing without requiring a reclick.</td>
</tr><tr>
  <td>bool</td>
  <td>CanChangeDirection</td>
  <td>True if the direction you're swinging in is the direction you're moving in.</td>
</tr><tr>
  <td>int</td>
  <td>reuseDelay</td>
  <td>This seems to be how long it takes a weapon to charge up. (Examples: Last Prism, Medusa Head)</td>
</tr><tr>
  <td>int</td>
  <td>UseAnimation</td>
  <td>The duration of the item's animation in frames. If 'UseTime' is shorter than this then it will continue refiring until the animation finishes.</td>
</tr><tr>
  <td>int</td>
  <td>UseStyle</td>
  <td>How the item is displayed in front of the player when used. (This needs to be set in order for an item to be usable)</td>
</tr<tr>
  <td>int</td>
  <td>UseTime</td>
  <td>How long before this item can be fired again in frames. (Generally you should set this and 'UseAnimation' to the same value)</td>
</tr></table>

## Visuals

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
</tr><tr>
  <td>int</td>
  <td>Alpha</td>
  <td>The opacity of the item. [0-255]</td>
</tr><tr>
  <td>Color</td>
  <td>Color</td>
  <td>The coloration of the item.</td>
</tr><tr>
  <td>int</td>
  <td>HoldStyle</td>
  <td>How the player holds the item while it is selected.</td>
</tr><tr>
  <td>bool</td>
  <td>NoSwingAnimation</td>
  <td>True if the weapon is not swung when used.</td>
</tr><tr>
  <td>float</td>
  <td>Scale</td>
  <td>The scale of the item during use and when lying in the world.</td>
</tr><tr>
  <td>string</td>
  <td>UseSound</td>
  <td>The name of the `LegacySoundStyle` constant in the `SoundID` class to be played when the item is used.</td>
</tr>></table>