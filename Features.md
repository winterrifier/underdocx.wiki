# Replace simple variables with Text
Simple placeholders can be words marked with $. These placeholders
can be replaced by any other text
```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerSimpleDollarReplacement("name",System.getProperty("user.name"));
engine.run();
doc.save(os); // pos = OutputStream for ODT file
```

# Replace existing images with others 
You can insert images in your template document and let them replace
with other images dynamically. Ensure each image-placeholder has a name that
starts with "$". Use method
registerSimpleDollarImageReplacement to let it exchange with any other image.
```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerSimpleDollarImageReplacement("image", imageURL, true); // Image name must be "$image"
engine.run();
doc.save(os); // pos = OutputStream for ODT file
```

# Create PDF
Underdocx can be used to create PDF files. Ensure executable file path is set
in environment variable "LIBREOFFICE"
```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
doc.writePDF(pos); // pos = OutputStream for PDF file
```

# Register custom commands
You can register your own CommandHandlers to add custom functionality to underdocx. 
The data of complex placeholders is parsed and provided to
your implementation. This example replaces the "key"-placeholder by the text
defined in attribute "att1". Placeholders with other keys will be ignored.

```
OdtContainer doc = new OdtContainer("ABC ${Key att1:\"value1\"} XYZ");
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerParametersCommandHandler(
  selection -> {
    if (selection.getPlaceholderData().getKey().equals("Key")
       && new ReplaceWithTextModifier<OdtContainer, ParametersPlaceholderData, OdfTextDocument>()
            .modify(selection, "Test"))
       return CommandHandler.CommandHandlerResult.EXECUTED;
    else 
       return CommandHandler.CommandHandlerResult.IGNORED;
});
engine.run();
```