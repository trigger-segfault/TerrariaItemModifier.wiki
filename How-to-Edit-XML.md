# **How to Edit XML**
XML stands for eXtensible Markup Language. It's designed to store and transport data as well as be both human- and machine-readable.

For all intensive purposes of editing <u>ItemModifications.xml</u>, your XML file should always start with this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
```

## Tags
XML is mainly defined by opening and closing tags. Tag names are case-sensitive.

* `<Name>` denotes the starting tag.
* `</Name>` denotes the ending tag.
* `<Name/>` denotes and open and close tag.

All open tags must be closed by the end of the file or else the XML cannot be read.

### Tag Containment
Tags can be placed inside of each other like such. Tags can also have values inside them.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ItemList>
  <Item>
    <Value/>
    <AnotherValue>0</AnotherValue>
  </Item>
  <Item>
    <Value/>
    <AnotherValue>5</AnotherValue>
  </Item>
</ItemList>
```

### Tag Order
Tags must always be opened and closed in the same order. For example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OutsideTag>
  <InsideTag>SomeValue</OutsideTag>
</InsideTag>
```
This is incorrect.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OutsideTag>
  <InsideTag>SomeValue</InsideTag>
</OutsideTag>
```
While this is correct.

***

## Attributes
Attributes are created by declaring and defining a variable within an open tag. Attribute values must be defined within quotes. Attribute names are case-sensitive. Both of the examples below are correct.

```xml
<OpenTag AttributeName="AttributeValue"></OpenTag>
```
```xml
<OpenCloseTag AnotherName="AnotherValue"/>
```

### Multiple Attributes
Multiple attributes can be assigned to the same tag.

```xml
<Food Name="Apple" Color="Red"/>
```

***

## Comments
Comments are defined by the opening tag of `<!--` and the closing tag of `-->`. Everything within a comment is ignored by the XML when being read. Comments cannot be started within a tag. Here is an example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Root>
  <!--This is a comment-->
  <!--This comment stretches across multiple lines
  <IgnoredOpenTag>
  The comment is closed here-->
</Root>
```

## Escape Codes
Escape codes are necessary in order to use certain characters when they already have another use as defined by XML. Escape codes are defined by an opening `&` and a closing `;`. Below are all of the relevant escape codes.

Code|Character
----|---------
`&quot;`|" (Double-quote)
`&amp;`|& (Ampersand)
`&apos;`|' (Single-quote)
`&lt;`|< (Less than)
`&gt;`|> (Greater than)
`&#10;`|Line break
`&#nnnn;`|Decimal Unicode
`&#xhhhh;`|Hex Unicode

***

### Previous: [[How to Patch Terraria]] | Next: [[How to Modify Items]]