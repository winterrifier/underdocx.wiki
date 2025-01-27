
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

### Use Cases
#### Example Use Case: Reporting
As describe above, Underdocx can be used to create individual software solutions where different
roles can apply data and templates through a WebApp. This WebApp may also allow other users to generate
report-documents after selecting data that shall be visualized. 

#### Example Use Case: Web Shop
Underdocx might also be used by software developers to simply generate PDF documents based on templates.
In this example a WebApp has been implemented. Its Backend uses predefined 
templates to let Underdocx generate invoice-documents that can be downloaded by
the user.

![WebAppExample](images/exampleWebShop.png)
#### Example Use Case: Translatable Document

Underdocx might be used as a translation tool, taking a document with placeholders
that shall be replaced by translations. Underdocx also takes the translation
data, provided by translation files, and generates the document in multiple
translated variants.


![WebAppExample](images/ExampleTranslation.png)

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
Example: ${Date @value:"persons[1].birthday" outputFormat:"dd.MM.yyyy"}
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
Example: 07.03.2021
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
```OdtContainer``` instances represent an ODT document which can be modified by
the engine or by user. This class provides multiple constructors to load
or create documents.
```java
public class Main {
    public static void main(String[] args) throws IOException {
        new OdtContainer(); // creates an empty document
        new OdtContainer("Hello World\nHow are you?"); // creates a document with two paragraphs "Hello World" and "How are you?"
        new OdtContainer(new File("file.odt")); // loads an ODT file
    }
}
```
### DefaultODTEngine
This is the main class to process a document, exchange its placeholder and to
register custom extensions to provide more placeholders or functionalities. This
example registers variable "name" at the engine and 
processes a text document containing a single placeholder. A file is created
that contains text "Hello World"
```java
public class Main {
    public static void main(String[] args) throws IOException {
        OdtContainer doc = new OdtContainer("Hello ${$name}");
        DefaultODTEngine engine = new DefaultODTEngine(doc);
        engine.pushVariable("name", "World");
        engine.run();
        File tmpFile = File.createTempFile("Test_", ".odt");
        doc.save(tmpFile);
    }
}
```
### Resource
```Resource``` in an interface that represents data that can be loaded. This interface is important
for command like ```${Import}```, ```${Export}``` and ```${Image}``` that load images or other
documents to include them into the template. There are default implementation to convert URLs,
Files or binary data into ```Resource```-instances
```
Resource resource = new Resouce.FileResource(File file);   // Creates a Resource instance based on a file
Resource resource = new Resouce.DataResource(byte[] data); // Creates a Resource instance based on binary data
Resource resource = new Resouce.UriResource(String uri);   // Creates a Resource instance based on an URI/URL
Resource resource = new Resouce.UriResource(URI uri);      // Creates a Resource instance based on an URI/URL
```

### ModelNode
All type of values (model and variables) are stored as a tree structure that implement the
interface ```ModelNode```. You can write your own implementation to provide data to the engine.
But there are also some predefined implementation you can easily use, such as
```MapModelNode```, ```ModelNodeBuilder``` and ```ReflectionModelNode```
#### MapModelNode
Use ```MapModelNode``` to manually register values in a map. These values might also
be maps, lists or single (leaf) values. ```MapModelNode``` also allows to convert
JSON text into ModelNodes. The following example uses a JSON to create a ```ModelNode```
that is stored as variable "persons". The resulting document will contain text "Hello Jenny"
```java
public class Main {
    public static void main(String[] args) throws IOException {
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
    }
}
```
#### ModelNodeBuilder
The ```ModelNodeBuilder``` provides a fluent API to build up a tree data structure. It helps
to construct structures that can not be expressed by JSON, for example structures that
contains non primitive objects. The next example create a list of persons that contain
```Resource```-objects representing images.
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
                .addObj("imageResource", new Resource.FileResource(new File("image1.png")))
              .end()

              .beginMap()
                .add("firstName", "Helene")
                .add("lastName", "Schäfer")
                .add("birthDate", "2009-05-03")
                .add("imageTitle", "Helene")
                .add("imageName", "helene.png")
                .addObj("imageResource", new Resource.FileResource(new File("image2.png")))
              .end()

            .end()
            .build();

        return data;
    }
 ```
#### ReflectionModelNode
```ReflectionModelNode``` provides a convenient way to convert any object 
dynamically to ModelNode instances. Fields and get methods are
called by the java reflection API to build up the tree dynamically.

Additionally the definition of ```Resolver``` allows to dynamically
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
from a variable, model or directly from attribute. Attribute ```value``` refers 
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

![StringCommands](images/stringDemo.png)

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
iteration. Every ```${For}```-Command must have a corresponding ```${EndFor}``` command to define a repeatable area.
#### Loops over model, variables or values
Similar to the String command there is a mandatory ```value```-Attribute, that addresses
the list of items to walk though. The attribute may refer a variable, a model node or directly use the
attribute value. Additionally you can (or maybe have to)
use the ```as``` attribute to make the current item accessible by a name. The usage of ```as```depends on how
the attribute ```value``` is used. 

![LoopVariableAccess](images/LoopVariableAccess.png)

#### Loop of Tablerows
To repeat table rows, a template-table has to be placed between the ```${For}``` and
the ```${EndFor}```-command. The mandatory attribute ```tablerow``` defines
which row index or range of rows shall be repeated. Also the optional attribute ```rowgroupsize```
defines how may of these rows belong to a single list item.

The example below uses the ```${Push}```-Command to define
a variable "data" that contains a list of person objects.
The ```${For}```-command uses this "data"-list to generate a table.
```tablerowRow:[1,6]``` indicates that indices 1 to 6 are
used for the loops. Attribute ```rowgroupsize:3``` ensures each item receives 3
rows of the repeatable rows. 
As you can see in the example, cells of multiple rows can be merged as long
they are part of one group. Placeholder ```${Counter}``` prints the current loop iteration
![TableLoopExample](images/tableLoopGroup.png)
![TableLoopExampleResult](images/tableLoopGroupResult.png)
#### Loop of ListItems
To Loop items of a list use attribute ```listitem``` to define a list item index that
shall be repeated. The example below uses the ```${Push}```-Command to define
a variable "data" that contains a list of person objects.
The ```${For}```-command uses this "data"-list to extends the list.
![ForList](images/forList.png)
#### ${$index} and &#x24;&#x7B;Counter&#x7D;-Command
Within loops, the current item index will be stores in Variable ```$index```. The
first item will be associated with index 0. Because humans are use to count
beginning with 1, the Command ```${Counter}``` prints out the index increased by one.
### &#x24;&#x7B;If&#x7D;-Command
The ```${If}```-command is used to hide or show parts of the document. To define
the visible area each ```${If}```-command requires a corresponding  ```${EndIf}```-command.
The visibility decision is made by the first attribute, which is a simple or complex condition
that depends on variables or model values.
A condition is a hierarchical structure of one or multiple condition elements.
The next example shows the syntax of these condition elements:
```
$v:true           // condition is true only when variable "v" contains value true
$v:false          // condition is false only when variable "v" contains value true
$v:"x"            // condition is true only when variable "v" contains string "x"
$v:"42            // condition is true only when variable "v" contains integer 42
$v:null           // condition is true only when variable "v" is null or does not exist
$v:[]             // condition is true only when variable "v" is an empty list

not:{ ... }       // condition is true when condition element within { } is false, otherwise true
and:[ ... ]       // condition is only true when all comma separated condition elements within [ ] are true, otherwise false
or:[ ... ]        // condition is only true when at least one of the comma separated condition elements within [ ] is true, otherwise false
```

The next example box shows multiple if statements. The ```${Push}```-command is
used to define some example variables the if conditions will rely on. 
All "HIDDEN" texts will be invisible when Underdocx would interpret the following statements:
```
${Push key:"testString", value:"Test"
${Push key:"testTrue", value:true}

${If $testString:"Test"} VISIBLE ${EndIf}
${If $testString:"xyz"} HIDDEN ${EndIf}
${If $testTrue:true} VISIBLE ${EndIf}
${If $testTrue:false} HIDDEN ${EndIf}
${If not:{$testTrue:false}} VISIBLE ${EndIf}

${If and:[{$testString:"Test"},{$testTrue:true}]}
 VISIBLE
${EndIf}

${If and:[{$testString:"Test"},{not:{$testTrue:true}}]}
 HIDDEN
${EndIf}

${If or:[{$testString:"Test"},{$testTrue:false}]}
 VISIBLE
${EndIf}

${If or:[{$testString:"x"},{$testTrue:false}]}
 HIDDEN
${EndIf}
```

### &#x24;&#x7B;Import&#x7D;-Command
This command enables
creation of reusable document-components that
are imported into the main document. Imported document are usual
document that also may contain placeholders that will be interpreted after
the document has been imported. Note that only the main content of a component
will be imported, footer or headers fill be ignored. ```$Import``` offers
three different attributes to address a document that shall be imported:

| Attribute | Description                                                                    |
|-----------|--------------------------------------------------------------------------------|
| uri       | Attribute refers to a String that contains an URI to the the document          |
| data      | Attribute refers to a byte-Array that contains the binary data of the document |
| resource  | Attribute refers to a Resource-object that represents the document             |

This example code create a document with different Import-Placeholders. All of them will be replaced
by the content of the same document:
```java
public class Main {
    public static void main(String[] args) throws IOException {
        String content = """
                ${Import uri:"file:///home/User/doc1.odt"}
                ${Import $data:"data"}
                ${Import $resource:"resource"}
                """;
        OdtContainer doc = new OdtContainer(content);
        DefaultODTEngine engine = new DefaultODTEngine(doc);
        byte[] data = Files.readAllBytes(Paths.get(new File("/home/User/doc1.odt")));
        engine.pushLeafVariable("data", data);
        Resource resource = new Resource.FileResource(new File("/home/User/doc1.odt"));
        engine.pushLeafVariable("resource", resource);
        engine.run();
        doc.createTmpFile("Test", false, null);
        doc.save(tmpFile);
    }
}
```

### &#x24;&#x7B;Export&#x7D;-Command
The ```${Export}```-command is quite similar the ```${Import}```-command, but it
addresses a master-document that shall import the current document. That means
the footer and header of the master document will be visible in the final document.
When Attribute ```name``` and placeholder ```${ExportTarget}``` are not used,
the content of the current document will be appended to the master document.

| Attribute  | Description                                                                                     |
|------------|-------------------------------------------------------------------------------------------------|
| uri        | Attribute refers to a String that contains an URI to the the document                           |
| data       | Attribute refers to a byte-Array that contains the binary data of the document                  |
| resource   | Attribute refers to a Resource-object that represents the document                              |
| name       | Name of the ${ExportTarget} placeholder in the master document that shall receive this document | 

#### &#x24;&#x7B;ExportTarget&#x7D;-Command
The master document may contain a ```${ExportTarget}```-placeholders that shall receive the content of the current
document that contains the ```${Export}```-command. This this case, both the ```${Export}``` and
```${ExportTarget}``` placeholders have to use the ```name``` Attribute with 
an identical string value.
### &#x24;&#x7B;Image&#x7D;-Command
This command is a special placeholder, because it is not a plain textual command. Images placeholder are real
images that are placed during template creation. An image becomes a placeholder image by adding
the ```${Image}``` as image name. This textual part of the placeholder is located
in the "Name" field of the "Options"-tab of the "Properties..."-window of the image, which is selectable
when you right-click the image.

![ImageProperties](images/ImageContextMenu.png)

![ImageProperties](images/ImageProperties.png)

The textual image command provides following attributes

| Attribute | Required                                       | Description                                                                                                                                                                                                   |
|-----------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| uri       | required if not data or resource has been used | Attribute refers to a String that contains an URI to the image to use                                                                                                                                         |
| data      | required if not resource or uri has been used  | Attribute refers to a byte-Array that contains the binary data of the image                                                                                                                                   |
| resource  | required if not data or uri has been used      | Attribute refers to a Resource-object that represents the image                                                                                                                                               |
| name      | yes                                            | Name of the image file. It must contain the file extension, for example "image.png"                                                                                                                           | 
| title     | no                                             | Will be the new name of the image after replacement                                                                                                                                                           |
| keepWidth | yes                                            | when true, replaced image will have same width as this template image and height will be recalculated. When false, replaced image will have same height as this template image and width will be recalculated |

Note that images must contain unique names. Ensure the textual commands are different and
attribute "title" provides unique names after replacement.
### &#x24;&#x7B;Date&#x7D;-Command
This command simplifies printing dates. It uses the ```value```-attribute to read
a date string from a variable, model property or from attribute directly. This
command can also be used to print the current date, in this case don't use the  ```value```-attribute

| Attribute     | Required | Description                                                                                       |
|---------------|----------|---------------------------------------------------------------------------------------------------|
| value         | no       | date string. If not set, the current date will be used                                            |                              
| inputFormat   | no       | expected date-format of the string addressed by attribute "value". Default format is "yyyy-MM-dd" |
| outputFormat  | no       | preferred date format to display after replacement. Default format is "yyyy-MM-dd"                |

Examples:
```
${Date}                                              // prints the current date, e.g. 2025-01-25
${Date outputFormat:"dd.MM.yyyy"}                    // prints the current date, e.g. 25.01.2025
${Date value:"2024-12-24"}                           // prints 2024-12-24
${Date value:"2024-12-24" outputFormat:"dd.MM.yyyy"} // prints 24.12.2024
${Date value:"24.12.2024" inputFormat:"dd.MM.yyyy"}  // prints 2024-12-24
${Date $value:"date"}                                // prints the date stored in variable "date"
```
### &#x24;&#x7B;PageStyle&#x7D;-Command
PageBreaks, Page-Orientation-Changes and new page numbers can be forced with
the ```${PageStyle}```-command. To understand this command it is important to understand how
ODT handles pages breaks with page style changes. First of all there are to types of page break
- "Before": The page break will be inserted before this paragraph/placeholder begins (default)
- "After" The page break will be inserted after this paragraph (not recommended)

Only page breaks of type "Before" can define/change the page style to use for the next page.
And only page breaks with explicit page style can change the page number. You can try it
in Libre Office Write by manually editing the page break: 

![](images/PageBreakWithPageStyle.png)

All available page style  can be shown or edited in the styles view (Press F11 and select button "Page Styles").
Here you can also add custom page styles with different header and footers.

![](images/MyPageStyle.png)

The ```${PageStyle}```-command acts like this LibreOffice Writer component:

![](images/PageBreakWithPageStyleZoom.png)

Therefore you can use these attributes:

| Attribute       | Values     | Description                                                                                     |
|-----------------|------------|-------------------------------------------------------------------------------------------------|
| pageBreakAfter  | true/false | if true, a page break is inserted after this paragraph                                          |
| pageBreakBefore | true/false | if true, a page break is inserted before this paragraph (recommended)                           |
| masterPage      | String     | only allowed when pageBreakBefore is true, sets the new page style for the page after the break |
| pageNumber      | Integer    | only allowed when masterPage is set, reset the page number for the page after the break         |

When the ```${PageStyle}```-command is used in a document that will be exported 
to a master document by the ```${Export}```-command, ensure attribute ```masterPage``` uses
a style name that is defined in the master document.

### &#x24;&#x7B;Push&#x7D;-Command / &#x24;&#x7B;Pop&#x7D;-Command

The ```${Push}```-command allows definition of variables within the document. It
can also be used to copy a variables or model nodes. Technically spoken all new variables
are pushed onto a stack, that means the previous variable value will not be
overwritten but becomes hidden by the new one. The ```${Pop}```-command removes
a variable value from the stack and makes the previous value visible again.
Underdocx uses this stack to ensure the ```$index``` always represent
the current index in the current loop, even when loops are nested.

The ```${Push}```-command provides two mandatory attributes

| Attribute | Description                                                                                   |
|-----------|-----------------------------------------------------------------------------------------------|
| key       | Name of the variable. You can access an other variable or model node to read out the name     |
| value     | Variable value to store. You can access an other variable or model node to read out the value |

The ```${Pop}```-command only support the attribute ```key``` to address the variable that shall be removed
from the stack.

### &#x24;&#x7B;Model&#x7D;-Command
This command is used to test the current model position / current model node. It is internally used by
Underdocx to realize For-Loop by copying the content of the loop multiple times and setting the model 
position before and after every repeat. 

In case you want to change the model position the ```${Model}``` command provides these attributes:

| Attribute                  | Description                                                                           |
|----------------------------|---------------------------------------------------------------------------------------|
| interpret                  | set the model position according to the model path relativly to the current position. |
| value                      | set the model position according to the absolute model path                           |
| activeModelPathPrefix      | registers a prefix that has to be used in model paths (see @as in for-loops)          |

## PDF generation
Class ```OdfContainer``` which is a superclass of ```OdtContainer``` provides method
```writePDF(OutputStream os)``` so save the document as PDF.

Underdocx can use an existing installation of LibreOffice to convert a document into PDF.
Ensure environment variable ```LIBREOFFICE``` contains the path of the libre office installation,
for example "C:/Program Files/LibreOffice/program/soffice.exe" on windows. 

## Custom Extensions
Underdocx has been designed of extendability.
You can change the syntax of placeholders and add custom placeholders
and functionalities in different ways.  
### Custom Placeholders 
A simple way to add custom placeholders is to add a new custom "key" as command that
will be replaced by an other more complex command. This allows you to hide complexity
behind simple placeholders. For example, you can import an other sub document
using the ```${Import}``` command and hide the functionality bind the custom command
```${ReportTable}```

The engine provides method ```registerStringReplacement``` to register such replacements.
Note: All replacements will be performed in the document when the engine detects
the first alias placeholder.

The following example creates a custom  ```${Begin}```- and ```${End}```-command
that will be replaced by
an predefined more complex ```${For}``` and  ```${EndFor}``` command. 
```java
String documentStr = """
        "${Begin}                
        "${$index} ${$element} 
        "${End}    
        """;
OdtContainer doc = new OdtContainer(documentStr);
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerStringReplacement("Begin", "${For value:[\"A\", \"B\", \"C\"], $as:\"element\"} ");
engine.registerStringReplacement("End", "${EndFor}");
engine.run();
```
### Custom Handlers
CommandHandlers can be written and registered at the engine. They receive detected placeholders 
and an API to modify the document DOM if they "feal resonsible" for the provided placeholder. Usualy these
CommandHandlers read out the attributes of the placeholder and pass the collected information to a 
so called Modifier that is responsible to manipulate the internal document DOM. 
#### Example: Custom &#x24;&#x7B;Add&#x7D;-Command
The next example defines a custom CommandHandler hat adds two attribute ```a``` and ```b``` and
stores the sum in a variable defined by attribute ```target```.
The ```AddCommandHandler``` extends class ```AbstractTextualCommandHandler``` and uses
```ExtendedDataPicker``` instances that read out the attributes of the placeholder.
The result is stored in the variable stack with help of the provided ```ModelAccess``` instance.
The ```${Add}``` placeholder itself will be deleted by the ```DeletePlaceholderModifier``` that
receives the DOM-Node that represent the handled placeholder.
The ```AddCommandHandler``` is registered at the engine by calling the
```registerParametersCommandHandler``` method.

This example creates a document that initially contains the ```${Add}``` -command to add two values (2+3). After
execution the document will just contain the calculated sum (5).
```java
public class AddExample {

    private static class AddCommandHandler extends AbstractTextualCommandHandler<OdtContainer, OdfTextDocument> {
        protected AddCommandHandler() {
            super(new Regex("Add"));
        }

        @Override
        protected CommandHandlerResult tryExecuteTextualCommand() {
            DataPickerResult<Integer> aValue = new IntegerDataPicker().asPredefined("a").pickData(modelAccess, placeholderData.getJson());
            DataPickerResult<Integer> bValue = new IntegerDataPicker().asPredefined("b").pickData(modelAccess, placeholderData.getJson());
            DataPickerResult<String> target = new StringConvertDataPicker().asPredefined("target").pickData(modelAccess, placeholderData.getJson());
            if (!(aValue.isResolvedNotNull() && bValue.isResolvedNotNull() && target.isResolvedNotNull()))
                return CommandHandlerResult.IGNORED;
            int result = aValue.value + bValue.value;
            modelAccess.pushVariable(target.value, new LeafModelNode<>(result));
            DeletePlaceholderModifier.modify(selection.getNode());
            return CommandHandlerResult.EXECUTED;
        }
    }
    
    public static void main(String[] args) throws IOException {
        String content = """
                ${Add a:2, b:3, target:"sum"}
                ${$sum}
                """;
        OdtContainer doc = new OdtContainer(content);
        DefaultODTEngine engine = new DefaultODTEngine(doc);
        engine.registerParametersCommandHandler(new AddCommandHandler());
        engine.run();
        File tmpFile = File.createTempFile("Test_", ".odt");
        doc.save(tmpFile);
        System.out.println("Document created: %s".formatted(tmpFile));
    }
}
```
### Custom Syntax
To define custom placeholders with custom syntax, you have to implements
the ```PlaceholdersProvider``` and it's ```PlaceholderProvider.Factory``` interfaces.
There are some base classes you can reuse as done in the example below. For example
the ```RegexExtractor``` finds text sequences in the document by passing a 
regular expression, the ```TextualPlaceholderToolkit``` simplifies
placeholder node handling, and the  ```AbstractTextualPlaceholdersProvider```
uses these helpers to create the ```PlaceholdersProvider```.

The example below also defines a custom ```UpperCaseCommandHandler``` that accepts placeholders
provided by the custom ```MyPlaceholdersProvider```. It provides all word beginning with
```<``` and ending with ```>```. The ```UpperCaseCommandHandler``` takes the placeholder playload, 
converts it in uppercase, and replaces the placeholder with the converted text.

The main method of theexample creates a document
that initially contains text ```Hello <name>```, which will modified to ```Hello NAME```.

```java
public class CustomPlaceholderExample {

    private static class MyPlaceholdersProvider extends AbstractTextualPlaceholdersProvider<OdtContainer, String, OdfTextDocument> {

        private static final Regex regex = new Regex("\\<\\w+\\>");
        private static final EncapsulatedNodesExtractor defaultExtractor = new RegexExtractor(regex, OdfTextNodeInterpreter.INSTANCE);
        private static final Codec<String> codec = new Codec<>() {
            @Override
            public String parse(String string) {
                if (string.startsWith("<") && string.endsWith(">"))
                    return string.substring(1, string.length() - 1);
                throw new RuntimeException("parse error");
            }

            @Override
            public String getTextContent(String data) {
                return "<" + data + ">";
            }
        };

        public MyPlaceholdersProvider(OdtContainer doc) {
            super(doc, new TextualPlaceholderToolkit<>(defaultExtractor, codec));
        }

        public static class MyPlaceholderProviderFactory implements PlaceholdersProvider.Factory<OdtContainer, String, OdfTextDocument> {

            @Override
            public MyPlaceholdersProvider createProvider(OdtContainer doc) {
                return new MyPlaceholdersProvider(doc);
            }
        }
    }

    private static class UpperCaseCommandHandler implements CommandHandler<OdtContainer, String, OdfTextDocument> {

        @Override
        public CommandHandlerResult tryExecuteCommand(Selection<OdtContainer, String, OdfTextDocument> selection) {
            selection.getPlaceholderToolkit().ifPresent(toolkit -> {
                Node placeholderNode = selection.getNode();
                String word = toolkit.parsePlaceholder(placeholderNode);
                toolkit.replacePlaceholderWithText(placeholderNode, word.toUpperCase());
            });
            return CommandHandlerResult.EXECUTED;
        }
    }

    public static void main(String[] args) throws IOException {
        String content = "Hello <name>";
        OdtContainer doc = new OdtContainer(content);
        DefaultODTEngine engine = new DefaultODTEngine(doc);
        engine.registerCommandHandler(new MyPlaceholdersProvider.MyPlaceholderProviderFactory(), new UpperCaseCommandHandler());
        engine.run();
        File tmpFile = File.createTempFile("Test_", ".odt");
        doc.save(tmpFile); // Expectation: Document containing "Hello NAME"
    }
}
```










