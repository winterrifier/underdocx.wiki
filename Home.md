
# Underdocx User Guide
![](images/logo-title.svg)

This Guide will describe what Underdocx exactly is, how this framework can be used in your project,
how templates can be defined and how custom data can be provided for document generation.

## About
Underdocx is an extendable open source Java framework to manipulate ODT Documents (LibreOffice / OpenOffice).
It uses different types of parameterizable placeholders that will be replaced by custom texts, images, tables and even 
other documents. This allows you to define "components" that can be easily reused. Underdocx also allows
you to define custom placeholders and provide custom functionalities. 
Also documents can be converted directly to PDF if LibreOffice has been installed on the system.

Underdox is a Template Engine or Template Processor. It receives template documents and data and combines it
to generate the concrete document. This is a simplified overview that Underdocx does:

![Overview](images/overview.png)

## Getting Started
Add Underdocx as dependency to your project, for example in your pom.xml add:
```
<dependency>
    <groupId>io.github.winterrifier</groupId>
    <artifactId>underdocx</artifactId>
    <version>0.6.0</version>
</dependency>
```

Now you can use this code to create a simple template that will be
processed by the template engine:

```java
public class HelloWorld {
    public static void main(String[] args) throws IOException {
        OdtContainer doc = new OdtContainer("Hello ${$name}");
        DefaultODTEngine engine = new DefaultODTEngine(doc);
        engine.pushVariable("name", "World");
        engine.run();
        File tmpFile = File.createTempFile("Test_", ".odt");
        doc.save(tmpFile);
        System.out.println("Document created: %s".formatted(tmpFile));
    }
}
```
This code will create a ODT-document with prefix "Test_" in your temp folder that contains text "Hello World"

## Principles
### Technical abstraction
Depending on your software project, multiple teams with different knowledge can be involved when Underdocx is used:
- The Template documents could be created by customers without knowledge about software development. Technical
details can be hidden behind simple placeholders.
- Additional importable document "fragments" can also be provided and used by the customer or by the software development team 
that define document fragments as reusable components, similar to components used in web development.
- The data used to fill the templates can be provided by customer, by the software development team or any third party
- Software developers are responsible to use the Underdocx API to combine data and templates
- Software developers can also extend Underdocx with custom placeholders and functionalities to simplify or improve
definition of templates

![Roles](images/templateengine_roles.png)

### Placeholders
Underdocx uses placeholders to replace them with text or other document components.
It provides a predefined placeholder syntax and predefined parameterizable placeholders, 
so called "commands". The default syntax of placeholders is as follows:
```
${Key}
```
or
```
${Key attr1:<value1>}
```
or
```
${Key attr1:<value1>, "attr2":<value2>}
```
Actually the syntax is derived from the JSON-syntax, which allows definition of complex attribute values.
Here are some example of placeholders that are supported by default:
```
${Date}
${Date value:"2022-01-05", outputFormat:"dd.MM.yyyy"}
${For value:[{firstName: "Hans", lastName:"Müller"}, {firstName: "Jon", lastName:"Doe"}], $as:"person"}
```
Underdocx also supports placeholders of different kinds. For example images can be defined to be
placeholders for other images. Also Underdocx can be extended to define custom placeholders with different syntax.

### Model, Variables and Values
There are three ways how templates can address data that shall be used.
- **Values** are directly provided as placeholder attributes that do 
not use prefixes characters like '@' and '$'.
- **Variables** are stored values, added though the engine API
but also dynamically created during template processing
The Attribute-Prefix '$' is associated with variables, which means the attribute refers to a variable
- The **Model**-tree defines a static data structure the engine can walk through.
This data type is optional. 
The Attribute-Prefix '@' is associated with the model, which means the attribute
points to a node of the model-data-tree
#### Values
Values are placeholder attribute values that are directly defined and used by the placeholder itself, for 
example this document content:
```
Example: ${Date value:"2022-01-05" outputFormat:"dd.MM.yyyy"}
```
will always be replaced by this text:
```
Example: 05.01.2022
```
because the value of the date and the output format to use are defined directly in the placeholder as values.
#### Variables
A simple way to import data to the template engine are the definition of variables that can be
accessed by the placeholders. Usually the attribute prefix '$' indicates access to a variable. For example,
the given text:
```
Example: ${Date $value:"dateToShow" outputFormat:"dd.MM.yyyy"}
```
and the code snipped:
```java
String lastYear = LocalDate.now().minusYear(1).format(DateTimeFormatter.ofPattern("yyyy-MM-dd"));
engine.pushVariable("dateToShow", lastYear);
```
will generate a document with the date one year ago, which has been stored in the variable "dateToShow".
For example:
```
Example: 19.01.2024
```
#### Model
The model is a static hierarchical data structure the template engine can navigate through during
template processing. It has one unnamed root node, therefore it is not possible to register
multiple models. Existing tree nodes won't usually change their value.
The Template Engine always has a current position within the model tree that may
change during template processing (for example in for-loops). References to
model nodes are always relatively to the engines current model tree position.
The usage of models is optional, you might also use variables.
This example shows how to register a model and how to address a node:
```
Example: ${Date @value:"persons[1].birthday"}
```
and this code snipped:
```java
ModelNode model = new MapModelNode("""
    {
        persons: [
            {birthday: "1975-05-14"},
            {birthday: "2021-03-07"}
        ]
    }
""");
engine.setModel(model);
```
will always generate a document with content:
```
Example: 2021-03-07
```
In this example,
the model is defined by using the JSON syntax, which is converted to a data-tree using the MapModelNode-class.
The "@value" parameter uses the model-path-syntax to address a certain node in the model data tree.
### ModelPath-Syntax
Variables and models can store hierarchical data. The ModelPath-Syntax can be used to address certain
(sub-)nodes in the tree, or even to address parent nodes. There is an overview of characters that have
a special meaning:

| Character | Description                         | Example    | Explanation                                                             |
|-----------|-------------------------------------|------------|-------------------------------------------------------------------------|
| .         | introduces the next hierarchy level | a.b        | access to the value "b" which is a child node of "a"                    |
| [ ]       | selects an item of a list           | persons[1] | access to the second item of a list named "persons"                     |
| ^         | selects the root node               | x^a.b      | access to node "b" which is child of node "a". Node "x" will be ignored |
| <         | selects the parent node             | a.b.c<d    | access to node "d" which is child of "b"                                |
## API Introduction
### OdtContainer
OdtContainer instances represent an ODT document which can be modified by
the engine or by user. This class provides multiple constructors to load
or create documents.
```java
new OdtContainer(); // creates an empty document
new OdtContainer("Hello World\nHow are you?"); // creates a document with two paragraphs "Hello World" and "How are you?"
new OdtContainer(new File("file.odt")); // loads an ODT file
```
### DefaultODTEngine
This is the main class to process a document, exchange its placeholder and to
register custom extensions to provide more placeholders or functionalities. This
example registers variable "name" at the engine and 
processes a text document containing a single placeholder. A file is created
that contains text "Hello World"
```java
OdtContainer doc = new OdtContainer("Hello ${$name}");
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.pushVariable("name", "World");
engine.run();
File tmpFile = File.createTempFile("Test_", ".odt");
doc.save(tmpFile);
```
### ModelNode
All type of values (model and variables) are stored as a tree structure that implement the
interface ModelNode. You can write your own implementation to provide data to the engine.
But there are also some predefined implementation you can easily use, such as
MapModelNode, ModelNodeBuilder and ReflectionModelNode
#### MapModelNode
Use MapModelNode to manually register values in a map. These values might also
be maps, lists or single (leaf) values. MapModelNode also allows to convert
JSON text into ModelNodes. The following example uses a JSON to create a ModelNode
that is stored as variable "persons". The resulting document will contain text "Hello Jenny"
```java
ModelNode persons = new MapModelNode("""
        persons: [
            {name: "Hans"},
            {name: "Jenny"}
        ]
        """);
OdtContainer doc = new OdtContainer("Hello ${$persons[1].name}");
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.pushVariable("persons", persons);
engine.run();
File tmpFile = File.createTempFile("Test_", ".odt");
doc.save(tmpFile);
```
#### ModelNodeBuilder
The ModelNodeBuilder provides a fluent API to build up a tree data structure. It helps
to construct structures that can not be expressed by JSON, for example structures that
contains non primitive objects. The next example create a list of persons that contain
Resource-objects representing images.
```java
private ModelNode createPersonsData() throws IOException {
  ModelNode data = ModelBuilder
            .beginList()
              .beginMap()
                .add("firstName", "Hans")
                .add("lastName", "Müller")
                .add("birthDate", "1975-02-01")
                .add("imageTitle", "Hans")
                .add("imageName", "hans.png")
                .addObj("imageResource", readResource("image1.png"))
              .end()

              .beginMap()
                .add("firstName", "Helene")
                .add("lastName", "Schäfer")
                .add("birthDate", "2009-05-03")
                .add("imageTitle", "Helene")
                .add("imageName", "helene.png")
                .addObj("imageResource", readResource("image2.png"))
              .end()

            .end()
            .build();

        return data;
    }
 ```
#### ReflectionModelNode
ReflectionModelNode provides a convenient way to convert any object 
dynamically to ModelNode instances. Fields and get methods are
called by the java reflection API to build up the tree dynamically.

Additionally the definition of "Resolvers" allows to dynamically
simulate fields that are not provided by the reflected object. This
allows injection of additional data to the model node that is not
provided by its origin object.
```java
private static class TestClassA {
    public TestClassB b = new TestClassB();
}

private static class TestClassB {
    public List<String> getC() {
        return Arrays.asList("Item1", "Item2");
    }
}

public static void main (String[] args) {
    String content = """
            ${@b.x}
            ${@b.c[0]}
            """;
    OdtContainer doc = new OdtContainer(content);
    ReflectionModelNode.Resolver resolver = (object, name) -> name.equals("x")
            ? java.util.Optional.of(new LeafModelNode("42"))
            : Optional.empty();
    DefaultODTEngine engine = new DefaultODTEngine(doc);
    engine.setModel(new TestClassA(), resolver);
    engine.run();
    File tmpFile = File.createTempFile("Test_", ".odt");
    doc.save(tmpFile);
}
```
This snipped will create a document with content:
```
42
Item1
```
Reason: ```${@b.c[0]}``` is a placeholder to print out model node addresses by ModelPath ```b.c[0]```.
Also ```${@b.x}``` is a placeholder to print out model node addresses by ModelPath "b.x".
The call of ```engine.setModel(new TestClassA())``` creates an instance of TestClassA and
converts it into a ReflectionModelNode. This node is now declared as model data.
The Additional "resolver" provides value 42 when property "x"
is requested by an placeholder. "x" is not part of the reflected classes.
## Predefines Commands
Underdocx provides multiple predefined placeholders and attributes to enable some basic
functions.
### &#x24;&#x7B;String&#x7D;-Command
The placeholder with keyword String is used to be replaced with text. The text can be taken
from a variable, model or directly from attribute. Attribute "value" refers 
to the text value that has to be printed. There are also shotcuts of the command
as you can see in the example below. The String command
supports multiple attributes. These attributes can also be used in the shotcut versions.

| Attribute | Type                                                                                                                                                                    | Mandatory                                             | Description                                           |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|-------------------------------------------------------|
| value     | String or Primitive                                                                                                                                                     | yes                                                   | Text to be printed                                    |
| onNull    | String of "skip", "fallback", "empty", "deletePlaceholderKeepParagraph", "deletePlaceholderDeleteEmptyParagraph", "deletePlaceholderDeleteParagraph", "keepPlaceholder" | no                                                    | Strategy how to deal with missing data                |
| onEmpty   | String of "skip", "fallback", "empty", "deletePlaceholderKeepParagraph", "deletePlaceholderDeleteEmptyParagraph", "deletePlaceholderDeleteParagraph", "keepPlaceholder" | no                                                    | Strategy how to deal with empty data                  |
| onError   | String of "skip", "fallback", "empty", "deletePlaceholderKeepParagraph", "deletePlaceholderDeleteEmptyParagraph", "deletePlaceholderDeleteParagraph", "keepPlaceholder" | no                                                    | Strategy how to react on invalid data                 |
| fallback  | String                                                                                                                                                                  | when "fallback" is used in onEmpty, onNull or onError | text to use when fallback strategy is applied         |
| markup    | true/false                                                                                                                                                              | no                                                    | text contains markup tags, e.g. <b> for bold          |
| rescan    | true/false                                                                                                                                                              | no                                                    | text may contain placeholder itself to be interpreted |


Here is an example document with placeholder and its expectations when the code below is executed

![StringCommands](images/StringDemo.png)

```java
public class Main {
    public static void main(String[] args) throws IOException {
        OdtContainer doc = new OdtContainer(Main.class.getResourceAsStream("StringCommand.odt"));
        String modelData = """
                {
                   text: "Model",
                   markupText: "<b>bold</b> <i>italic</i> <u>underline</u> <font size=\\"20\\">large</font>"
                }
                """;
        DefaultODTEngine engine = new DefaultODTEngine(doc);;
        engine.pushVariable("text", "Variable");
        engine.setModel(new MapModelNode(modelData));
        engine.run();
        doc.createTmpFile("Test", false, null);
    }
}
```

### &#x24;&#x7B;For&#x7D;-Command
Placeholder keyword "For" introduces a loops. There are different loop implementations. You can repeat
multiple paragraphs, rows of a table or items of a list. 
Also there are some differences how to receive the iterable data and how to access the current item during
iteration. Every ${For}-Command must have a corresponding ${EndFor} command to define a repeatable area.
#### Loops over model, variables or values
Similar to the String command there is a mandatory "value"-Attribute, that addresses
the list of items to walk though. The attribute may refer a variable, a model node or directly use the
attribute value. Additionally you can (or maybe have to)
use the "as" attribute to make the current item accessible by a name. The usage of "as" depends on how
the attribute "value" is used. 

| Example                                                                  | Description                                                                                                                                                                                                                                                           |  
|--------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <nobr>${For value:["A", "B"], $as:"it"}</nobr><br>  ${$it}<br>${EndFor}  | The list is defined directly in the value attribute. During iteration, a variable "it" is created that stores the current list item. This item is printed out by command ${$it}                                                                                       |
| <nobr>${For $value:"list"], $as:"it"}</nobr><br>${$it}<br>${EndFor}      | The list is accessed through variable "list". During iteration, a variable "it" is created that stores the current list item. This item is printed out by command ${$it}                                                                                              |
| <nobr>${For @value:"list"], $as:"it"}</nobr><br>${$it}<br>${EndFor}      | The list is accessed through model property "list". During iteration, a variable "it" is created that stores the current list item. This item is printed out by command ${$it}. Also, the current item becomes the current model position aka current model node      |
| <nobr>${For @value:"list"], @as:"it"}</nobr><br>${@it}<br>${EndFor}      | The list is accessed through model property "list". During iteration, a prefix "it" is registered that represents the current list item. This item is printed out by command ${@it}. Also, the current item becomes the current model position aka current model node |
| <nobr>${For @value:"list"]}</nobr><br>${@}<br>${EndFor}                  | The list is accessed through model property "list". During iteration the current item becomes the current model position aka current model node. When no "as"-attribute is used, the current model node can be printed with command ${@}                              |

#### Loop of Tablerows
To repeat table rows, a template-table has to be placed between the ${For}- and
the ${EndFor}-command. The mandatory attribute "tablerow" defines
which row index or range of rows shall be repeated. Also the optional attribute "rowgroupsize"
defines how may of these rows belong to a single list item.

The example below uses the "${push}-Command to define
a variable "data" that contains a list of person objects.
The ${For}-command uses this "data"-list to generate a table.
"tablerowRow:[1,6]" indicates that indices 1 to 6 are
used for the loops. Attribute "rowgroupsize:3" ensures each item receives 3
rows of the repeatable rows. 
As you can see in the example, cells of multiple rows can be merged as long
they are part of one group. Placeholder ${Counter} prints the current loop iteration
![TableLoopExample](images/tableLoopGroup.png)
![TableLoopExample](images/tableLoopGroupResult.png)
#### Loop of ListItems
#### ${$index} and &#x24;&#x7B;Counter&#x7D;-Command
### &#x24;&#x7B;If&#x7D;-Command
### &#x24;&#x7B;Import&#x7D;-Command
### &#x24;&#x7B;Export&#x7D;-Command
### &#x24;&#x7B;Image&#x7D;-Command
### &#x24;&#x7B;Date&#x7D;-Command
### &#x24;&#x7B;PageStyle&#x7D;-Command
### &#x24;&#x7B;Model&#x7D;-Command
### &#x24;&#x7B;Push&#x7D;-Command
## Custom Extensions
### Custom Placeholders
### Custom Handlers
## PDF generation










