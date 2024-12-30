Here is a plan which feature is already available or will be probably released in future versions. This plan or syntax might change during development.

| Feature       | Example                                              | PLanned for version  | Availability |
| ------------- |------------------------------------------------------| ------------- |--------------|
| Find/Replace Text by RegEx     | `Hello $name`                                        | 0.1.0  | available    |
| Create PDF                     | _- no textual representation -_                      | 0.1.0  | available    |
| Replace image by other         | _- no textual representation -_                      | 0.2.0  | available    |
| Parameterized placeholders     | `${CurrentDate format:"dd-mm-yyyy"}`                 | 0.3.0  | available    |
| Hierarchical Data-Model access | _- no textual representation -_                      | 0.4.0  | available    |
| Add custom command handlers    | `${MyCustomPlaceholder @value="anyData"}`            | 0.4.0  | available    |
| Loop document parts            | `${For @value="persons"} ... {$EndLoop}`             | 0.4.0  | available    |
| Data-Model Text Output         | `${String @value="name"}` or `${@name}`              | 0.4.0  | available    |
| Navigate in Data-Model         | `${Model visit:"entries[2]"}`                        | 0.4.0  | available    |
| Import other documents         | `${Import uri:"../fragment.odt"}`                    | 0.5.0  | available    |
| Fill table                     | `${For @value:"persons", tablerow:1} ... {$EndLoop}` | 0.5.0  | available    |
| If conditions                  | `${If @value:"female"} Sehr geehrte Frau ${EndIf}`   | 0.5.0  | available    |
| Import image by command        | `${Image value="../image.jpg"}`                      | 0.6.0  |              |
| Date                           | `${Date @value:"date", format:"DDMMYYYY"})`          | 0.7.0  | available    |
| Loop List Items                | `${For @value:"persons", listitem:1} ... {$EndLoop}` | 0.7.0  |              |
| Export Documents               | `${Export to:"../otherDoc.odt"}`                     | 0.7.0  |              |
| Page Breake / Change Layout    | `${PageBreak orientation:"landscape"}`               | 0.7.0  |              |
| Complex Table                  | `${Table ...}`                                       | 0.8.0  |              |
