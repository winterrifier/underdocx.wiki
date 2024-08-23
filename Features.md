# Replace simple variables with Text

```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerSimpleDollarReplacement("name",System.getProperty("user.name"));
engine.registerSimpleDollarReplacement("date",String.valueOf(new Date()));
engine.run();
doc.save(os); // pos = OutputStream for ODT file
```

# Replace existing images with others 

```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerSimpleDollarImageReplacement("image", imageURL, true); // Image name must be "$name"
engine.run();
doc.save(os); // pos = OutputStream for ODT file
```

# Create PDF
```
OdtContainer doc = new OdtContainer(is); // is = InputStream of ODT file
doc.writePDF(pos); // pos = OutputStream for PDF file
```

# Register custom commands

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