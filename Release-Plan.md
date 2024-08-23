Here is a plan which feature is already available or will be probably released in future versions. This plan or syntax might change during development.

| Feature       | Example       | PLanned for version  | Availability |
| ------------- | ------------- | ------------- | ------------- |
| Find/Replace Text by RegEx     | `Hello $name`                                         | 0.1.0  | available |
| Create PDF                     | _- no textual representation -_                       | 0.1.0  | available |
| Replace image by other         | _- no textual representation -_                       | 0.2.0  | available |
| Parameterized placeholders     | `${CurrentDate format:"dd-mm-yyyy"}`                  | 0.3.0  | available |
| Hierarchical Data-Model access | _- no textual representation -_                       | 0.4.0  | |
| Add custom command handlers    | `${MyCustomPlaceholder @value="anyData"}`             | 0.4.0  | partial   |
| Loop document parts            | `${Loop @value="persons"} ... {$EndLoop}`             | 0.4.0  | |
| Data-Model Text Output         | `${String @value="name"}`                             | 0.4.0  | |
| Navigate in Data-Model         | `${Model visit:"entries[2]"}`                         | 0.4.0  | |
| Import other documents         | `${Import value:"../fragment.odt"}`                   | 0.5.0  | |
| Fill table                     | `${Loop @value:"persons", tablerow:1} ... {$EndLoop}` | 0.5.0  | |
| If conditions                  | `${If @value:"female"} Sehr geehrte Frau ${EndIf}`    | 0.5.0  | |
| Import image by command        | `${Image value="../image.jpg"}`                       | 0.6.0  | |
| Date                           | `${Date @value:"date", format:"DDMMYYYY"})`           | 0.7.0  | |
| Loop List Items                | `${Loop @value:"persons", listitem:1} ... {$EndLoop}` | 0.7.0  | |
| Export Documents               | `${Export to:"../otherDoc.odt"}`                      | 0.7.0  | |
| Page Breake / Change Layout    | `${PageBreak orientation:"landscape"}`                | 0.7.0  | |
| Complex Table                  | `${Table ...}`                                        | 0.8.0  | |
