# Replace simple variables with Text

`OdtContainer doc = new OdtContainer(is);
DefaultODTEngine engine = new DefaultODTEngine(doc);
engine.registerSimpleDollarReplacement("name",System.getProperty("user.name"));
engine.registerSimpleDollarReplacement("date",String.valueOf(new Date()));
engine.run();
doc.save(os);`

# Create PDF