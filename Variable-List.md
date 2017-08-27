# Variable List

Below are all of the modifiable variables with <u>ItemModifications.xml</u>. Many variable uses are guessed based on which items have them set.

You may need to look at [Terraria's source code](https://github.com/csnxs/Terraria) in order to determine how to use some variables. Use the *Internal* column to locate the real variable name in the code.

### Warning

Terraria Item Modifier does not perform any error logging or error checking for setting item variables to something considered invalid by Terraria. Setting variables to an invalid value is likely to crash the game or cause unforeseen consequences.

### Data IDs

* **[All IDs](https://terraria.gamepedia.com/Data_IDs)**
* **[Item IDs](https://terraria.gamepedia.com/Item_IDs)**
* **[Tile IDs](https://terraria.gamepedia.com/Tile_IDs)**
* **[Wall IDs](https://terraria.gamepedia.com/Wall_IDs)**
* **[Buff IDs](https://terraria.gamepedia.com/Buff_IDs)**
* **[NPC IDs](https://terraria.gamepedia.com/NPC_IDs)**
* **[Projectile IDs](https://terraria.gamepedia.com/Projectile_IDs)**
* **[[Ammo IDs|List of AmmoIDs]]**
* **[[Use Sounds|List of UseSounds]]**

## Types

<table><tr>
  <th>Type</th>
  <th>Description</th>
</tr><tr>
  <td>bool</td>
  <td>A togglable value, True or False</td>
</tr><tr>
  <td>byte</td>
  <td>A whole number between 0 and 255</td>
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

## Categorization

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>bool</td>
  <td>IsMelee</td>
  <td>This weapon benefits from melee bonuses.</td>
  <td>melee</td>
</tr><tr>
  <td>bool</td>
  <td>IsRanged</td>
  <td>This weapon benefits from ranged bonuses.</td>
  <td>ranged</td>
</tr><tr>
  <td>bool</td>
  <td>IsThrown</td>
  <td>This weapon benefits from throwing bonuses.</td>
  <td>thrown</td>
</tr><tr>
  <td>bool</td>
  <td>IsMagic</td>
  <td>This weapon benefits from magic bonuses.</td>
  <td>magic</td>
</tr><tr>
  <td>bool</td>
  <td>IsSummon</td>
  <td>This weapon benefits from minionbonuses.</td>
  <td>summon</td>
</tr><tr>
  <td>bool</td>
  <td>IsSentry</td>
  <td>This weapon benefits from sentry bonuses. ('IsSummon' is normally set as well)</td>
  <td>sentry</td>
</tr><tr>
  <td>bool</td>
  <td>IsAccessory</td>
  <td>This item can be placed in an accessory slot.</td>
  <td>accessory</td>
</tr></table>

## Combat

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>int</td>
  <td>AmmoID</td>
  <td>The type of ammo this item functions as.</td>
  <td>ammo</td>
</tr><tr>
  <td>int</td>
  <td>BuffID</td>
  <td>The type of buff applied by this item.</td>
  <td>buffType</td>
</tr><tr>
  <td>bool</td>
  <td>BuffTime</td>
  <td>The duration of the applied buff in frames.</td>
  <td>buffTime</td>
</tr><tr>
  <td>int</td>
  <td>CritChance</td>
  <td>The critical strike chance of this weapon.</td>
  <td>crit</td>
</tr><tr>
  <td>int</td>
  <td>Damage</td>
  <td>The damage of this weapon.</td>
  <td>damage</td>
</tr><tr>
  <td>int</td>
  <td>Defense</td>
  <td>The defense of this item.</td>
  <td>defense</td>
</tr><tr>
  <td>int</td>
  <td>HealLife</td>
  <td>How much life this item restores.</td>
  <td>healLife</td>
</tr><tr>
  <td>int</td>
  <td>HealMana</td>
  <td>How much mana this item restores.</td>
  <td>healMana</td>
</tr><tr>
  <td>float</td>
  <td>Knockback</td>
  <td>The knockback of this item. Regular knockbacks are between 0 and 7 while the Slap Hand is set at 20.</td>
  <td>knockback</td>
</tr><tr>
  <td>int</td>
  <td>LifeRegen</td>
  <td>The life regen bonus of this item?</td>
  <td>lifeRegen</td>
</tr><tr>
  <td>int</td>
  <td>ManaIncrease</td>
  <td>The additional mana added by this item.</td>
  <td>manaIncrease</td>
</tr><tr>
  <td>int</td>
  <td>ManaUse</td>
  <td>The amount of mana this weapon requires.</td>
  <td>mana</td>
</tr><tr>
  <td>bool</td>
  <td>NoSwingDamage</td>
  <td>The weapon animation does not cause melee damage.</td>
  <td>noMelee</td>
</tr><tr>
  <td>int</td>
  <td>ProjectileID</td>
  <td>The type of projectile shot by this weapon.</td>
  <td>shoot</td>
</tr><tr>
  <td>float</td>
  <td>ProjectileSpeed</td>
  <td>The speed of the shot projectiles.</td>
  <td>shootSpeed</td>
</tr><tr>
  <td>int</td>
  <td>RequiredAmmoID</td>
  <td>The type of ammo this weapon requires to fire.</td>
  <td>useAmmo</td>
</tr></table>

## Details

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>string</td>
  <td>Name</td>
  <td>The name of this item.</td>
  <td><i>See Code</i></td>
</tr><tr>
  <td>string</td>
  <td>Tooltip</td>
  <td>The tooltip for this item.</td>
  <td><i>See Code</i></td>
</tr><tr>
  <td>int</td>
  <td>Rarity</td>
  <td>The rarity type for this item.</td>
  <td>rare</td>
</tr><tr>
  <td>bool</td>
  <td>IsExpert</td>
  <td>True if this item has the rainbow rarity and expert tag.</td>
  <td>expert</td>
</tr><tr>
  <td>bool</td>
  <td>IsMaterial</td>
  <td>Shows the material tag on the item.</td>
  <td>material</td>
</tr><tr>
  <td>bool</td>
  <td>IsQuestItem</td>
  <td>True if this item has the quest rarity. (Normally set with 'IsUniqueItem')</td>
  <td>questItem</td>
</tr><tr>
  <td>bool</td>
  <td>IsVanity</td>
  <td>Labels the item as a vanity item.</td>
  <td>vanity</td>
</tr><tr>
  <td>bool</td>
  <td>NotAmmo</td>
  <td>Used if this item does not have the ammo tag and would otherwise be considered ammo.</td>
  <td>notAmmo</td>
</tr><tr>
  <td>int</td>
  <td>Value</td>
  <td>The value of this item in copper.</td>
  <td>value</td>
</tr></table>

## Restrictions

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>bool</td>
  <td>IsConsumable</td>
  <td>True if the item is consumed upon use.</td>
  <td>consumable</td>
</tr><tr>
  <td>bool</td>
  <td>IsDD2Summon</td>
  <td>Uses Etherian Mana during Old One's Army and cannot be used outside the event until it has been cleared once.</td>
  <td>DD2Summon</td>
</tr><tr>
  <td>bool</td>
  <td>IsExpertOnly</td>
  <td>Item can only be used in expert mode.</td>
  <td>expertOnly</td>
</tr><tr>
  <td>bool</td>
  <td>IsHealingPotion</td>
  <td>This item is classified as a healing potion. It applies the 'PotionSickness' debuff and prevents the user from drinking it while under the debuff. This variable still takes effect even when the 'HealLife' setting is set to 0.</td>
  <td>potion</td>
</tr><tr>
  <td>bool</td>
  <td>IsUniqueItem</td>
  <td>More than one of this item cannot be acquired. Also reduces inventory maneuverability.</td>
  <td>uniqueStack</td>
</tr><tr>
  <td>int</td>
  <td>MaxStackSize</td>
  <td>The maximum number an item can reach before starting a new stack.</td>
  <td>maxStack</td>
</tr><tr>
  <td>bool</td>
  <td>UnusableUnderwater</td>
  <td>Item cannot be used underwater.</td>
  <td>noWet</td>
</tr></table>

## Tools

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>int</td>
  <td>AxePower</td>
  <td>The axe power of this tool.</td>
  <td>axe</td>
</tr><tr>
  <td>int</td>
  <td>BaitPower</td>
  <td>The bait power of this item.</td>
  <td>bait</td>
</tr><tr>
  <td>int</td>
  <td>FishingPower</td>
  <td>The fishing power of this tool.</td>
  <td>fishingPole</td>
</tr><tr>
  <td>int</td>
  <td>HammerPower</td>
  <td>The hammer power of this tool.</td>
  <td>hammer</td>
</tr><tr>
  <td>bool</td>
  <td>IsHoldableLight</td>
  <td>True if the item produces lite while selected on the hotbar.</td>
  <td>flame</td>
</tr><tr>
  <td>bool</td>
  <td>IsWiring</td>
  <td>Allows the user to see wires while holding the item.</td>
  <td>mech</td>
</tr><tr>
  <td>short</td>
  <td>SpawnNPCID</td>
  <td>The type of NPC created when this item is used. Only works with releasable critters on servers. (NPC refers to humans and monsters)</td>
  <td>makeNPC</td>
</tr><tr>
  <td>int</td>
  <td>PickaxePower</td>
  <td>The pickaxe power of this tool.</td>
  <td>pick</td>
</tr><tr>
  <td>int</td>
  <td>PlacedTileID</td>
  <td>The type of tile placed when this item is used. (See 'PlaceStyle')</td>
  <td>createTile</td>
</tr><tr>
  <td>int</td>
  <td>PlacedWallID</td>
  <td>The type of wall placed when this item is used.</td>
  <td>createWall</td>
</tr><tr>
  <td>int</td>
  <td>PlaceStyle</td>
  <td>The variation of the tile to be placed. Note that in <a href="https://terraria.gamepedia.com/Tile_IDs">Tile IDs</a>, the style ID in parentheses is one higher than the place style.</td>
  <td>placeStyle</td>
</tr><tr>
  <td>int</td>
  <td>TileRange</td>
  <td>The increased range of the tool.</td>
  <td>tileBoost</td>
</tr><tr>
  <td>int</td>
  <td>TileWandResourceID</td>
  <td>The type of item that is consumed when using a tile wand.</td>
  <td>tileWand</td>
</tr></table>

## Using

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>bool</td>
  <td>AutoReuse</td>
  <td>True if the item will keep firing without requiring a reclick.</td>
  <td>autoReuse</td>
</tr><tr>
  <td>int</td>
  <td>ReuseDelay</td>
  <td>This seems to be how long it takes a weapon to charge up. (Examples: Last Prism, Medusa Head)</td>
  <td>reuseDelay</td>
</tr><tr>
  <td>int</td>
  <td>UseAnimation</td>
  <td>The duration of the item's animation in frames. If 'UseTime' is shorter than this then it will continue refiring until the animation finishes.</td>
  <td>useAnimation</td>
</tr><tr>
  <td>int</td>
  <td>UseStyle</td>
  <td>How the item is displayed in front of the player when used. (This needs to be set in order for an item to be usable)</td>
  <td>useStyle</td>
</tr<tr>
  <td>int</td>
  <td>UseTime</td>
  <td>How long before this item can be fired again in frames. (Generally you should set this and 'UseAnimation' to the same value)</td>
  <td>useTime</td>
</tr><tr>
  <td>bool</td>
  <td>UseTurn</td>
  <td>True if the direction you're swinging in is the direction you're moving in.</td>
  <td>useTurn</td>
</tr></table>

## Visuals

<table><tr>
  <th>Type</th>
  <th>Name</th>
  <th>Description</th>
  <th>Internal</th>
</tr><tr>
  <td>int</td>
  <td>Alpha</td>
  <td>The opacity of the item. This value is reversed from what you'd expect, 0 is opaque and 255 is invisible.</td>
  <td>alpha</td>
</tr><tr>
  <td>Color</td>
  <td>Color</td>
  <td>The coloration of the item.</td>
  <td>color</td>
</tr><tr>
  <td>int</td>
  <td>Height</td>
  <td>The height dimension of the item?</td>
  <td>height</td>
</tr><tr>
  <td>int</td>
  <td>HoldStyle</td>
  <td>How the player holds the item while it is selected.</td>
  <td>holdStyle</td>
</tr><tr>
  <td>float</td>
  <td>Scale</td>
  <td>The scale of the item during use and when lying in the world.</td>
  <td>scale</td>
</tr><tr>
  <td>string</td>
  <td>UseSound</td>
  <td>The name of the `LegacySoundStyle` constant in the `SoundID` class to be played when the item is used. See <a href="https://github.com/trigger-death/TerrariaItemModifier/wiki/List-of-UseSounds">Available UseSounds</a>.</td>
  <td>UseSound<br><i>See Code</i></td>
</tr><tr>
  <td>int</td>
  <td>Width</td>
  <td>The width dimension of the item?</td>
  <td>width</td>
</tr></table>