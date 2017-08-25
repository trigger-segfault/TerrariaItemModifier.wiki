# **Example Modifications**

Here is an example XML file for configuring items. In this case, the goal is to make all 3 instruments playable at extremely fast speeds.

The ID attribute must be specified inside the `Item` element with quotes. All names are case-sensitive.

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