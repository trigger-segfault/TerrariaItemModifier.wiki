# **Example Modifications**
Below are some examples of item modifications through <u>ItemModifications.xml</u>.

## Fast Instruments

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Magical Harp-->
  <Item ID="494">
    <ManaUse>0</ManaUse>
    <UseAnimation>3</UseAnimation>
    <UseTime>3</UseTime>
  </Item>

  <!--Harp-->
  <Item ID="508">
    <UseAnimation>3</UseAnimation>
    <UseTime>3</UseTime>
  </Item>

  <!--Bell-->
  <Item ID="507">
    <UseAnimation>3</UseAnimation>
    <UseTime>3</UseTime>
  </Item>
</ItemModifications>
```

## Gag Items

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Old Shoe-->
  <Item ID="2337">
    <Name>Senpai's Shoe</Name>
    <Tooltip>'Just one whiff and you'll be full of energy'</Tooltip>
    <BuffID>58</BuffID><!--Rapid Healing Buff-->
    <BuffTime>18000</BuffTime><!--Five minutes-->
    <IsConsumable>True</IsConsumable>
    <UseStyle>2</UseStyle><!--Drink UseStyle-->
    <UseSound>Item7</UseSound><!--Air Sound-->
    <UseAnimation>17</UseAnimation>
    <UseTime>17</UseTime>
    <UseTurn>True</UseTurn>
    <Rarity>11</Rarity>
    <IsExpert>True</IsExpert>
  </Item>

  <!--Seaweed-->
  <Item ID="2338">
    <Name>Magical Herb</Name>
    <Tooltip>'For medicinal purposes only'</Tooltip>
    <BuffID>156</BuffID><!--Stoned Debuff-->
    <BuffTime>120</BuffTime><!--Two seconds-->
    <IsConsumable>True</IsConsumable>
    <UseStyle>4</UseStyle><!--Hold by Head UseStyle-->
    <UseSound>Item13</UseSound><!--Rocket Boot Sound-->
    <UseAnimation>17</UseAnimation>
    <UseTime>17</UseTime>
    <UseTurn>True</UseTurn>
    <Rarity>7</Rarity>
  </Item>

  <!--Tin Can-->
  <Item ID="2339">
    <Name>Spoiled Food</Name>
    <Tooltip>'Guaranteed to maybe give you food poisoning'</Tooltip>
    <BuffID>20</BuffID><!--Poisoned Debuff-->
    <BuffTime>36000</BuffTime><!--Ten minutes-->
    <IsConsumable>True</IsConsumable>
    <UseStyle>2</UseStyle><!--Drink UseStyle-->
    <UseSound>Item3</UseSound><!--Drink Sound-->
    <UseAnimation>17</UseAnimation>
    <UseTime>17</UseTime>
    <UseTurn>True</UseTurn>
    <Color>15,70,31</Color><!--Green-->
  </Item>
</ItemModifications>
```

## NPC-Spawning Voodoo Dolls

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Guide Voodoo Doll-->
  <Item ID="267">
    <SpawnNPCID>22</SpawnNPCID><!--Guide NPC-->
    <AutoReuse>False</AutoReuse>
    <NoUseGraphic>True</NoUseGraphic>
    <UseStyle>1</UseStyle>
    <UseAnimation>15</UseAnimation>
    <UseTime>10</UseTime>
    <UseTurn>True</UseTurn>
    <UseSound>Item25</UseSound><!--Fairy Summon Sound-->
  </Item>
  <!--Clothier Voodoo Doll-->
  <Item ID="1307">
    <SpawnNPCID>54</SpawnNPCID><!--Clothier NPC-->
    <AutoReuse>False</AutoReuse>
    <NoUseGraphic>True</NoUseGraphic>
    <UseStyle>1</UseStyle>
    <UseAnimation>15</UseAnimation>
    <UseTime>10</UseTime>
    <UseTurn>True</UseTurn>
    <UseSound>Item25</UseSound><!--Fairy Summon Sound-->
  </Item>
</ItemModifications>
```