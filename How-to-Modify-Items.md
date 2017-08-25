# **How to Modify Items**

In order to modify an item. You must add an `Item` element inside the root element `ItemModifications`. All `Item` elements must have the `ID` attribute, which is the internal identifier of the item. Item IDs can be found on the Terraria Wiki [Item IDs](https://terraria.gamepedia.com/Item_IDs) page. They are also listed on each items' individual page.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Magical Harp-->
  <Item ID="494">
  </Item>
</ItemModifications>
```

## Defining Variables
Inside the `Item` element, add elements with the names of variables and set the value as the inner text.

Remember to use [[Escape Codes|How to Edit XML#escape codes]] when defining values. Otherwise the item modifier may fail to read the XML file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Magical Harp-->
  <Item ID="494">
    <Name>Loud &amp; Obnoxious Harp</Name>
    <Tooltip>'Turn that racket down you darn kids!'</Tooltip>
    <ManaUse>0</ManaUse>
    <UseAnimation>3</UseAnimation>
    <UseTime>3</UseTime>
  </Item>
</ItemModifications>
```

### All supported variables can be found here: [[Variable List]]

## Multiple Items
Multiple items can be defined at the same time. Just start a new `Item` element with a different ID. If two or more `Item` elements have the same ID, then only the first one will be processed.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemModifications>
  <!--Magical Harp-->
  <Item ID="494">
    <Name>Loud &amp; Obnoxious Harp</Name>
    <Tooltip>'Turn that racket down you darn kids!'</Tooltip>
    <ManaUse>0</ManaUse>
    <UseAnimation>3</UseAnimation>
    <UseTime>3</UseTime>
  </Item>

  <!--Tin Can-->
  <Item ID="2339">
    <Name>Spoiled Food</Name>
    <Tooltip>'Guaranteed to maybe give you food poisoning!'</Tooltip>
    <BuffID>20</BuffID><!--Poisoned Debuff (Remove Ankh Shield)-->
    <BuffTime>36000</BuffTime><!--Ten minutes-->
    <Color>15,70,31</Color><!--Green-->
    <IsConsumable>True</IsConsumable>
    <UseStyle>2</UseStyle><!--Drink UseStyle-->
    <UseSound>Item3</UseSound><!--Drink Sound-->
    <UseAnimation>17</UseAnimation>
    <UseTime>17</UseTime>
    <UseTurn>True</UseTurn>
  </Item>
</ItemModifications>
```

***

### Previous: [[How to Edit XML]] | Next: [[Error Checking]]