## Introduction

FixedWidthTextUtils is a library designed to facilitate parsing data represented in text line form, reducing drastically the amount of lines of code. FixedWidthTextUtils allows:

* Describe the field structure within the text line through attributes in the model class properties.
* Trim data from the text, either by declaring the start and end position, or by declaring the full length of the field within the text line.
* Automatically validate the fields trimmed according to their declared types in its respective attribute.
* Alert with specific exceptions about the inconsistency found during the parsing or due to an inconsistency description (for example a DateTiemeFieled decorating an integer field)
* Generate the text line from a C# class.

All of this without write business parse logic or validation code, simply describing the waited behaviour of each parameter by means of _Attributes_

***

### Table of Content

* [Why use FixedWidthTextUtils?](https://github.com/tresvi/FixedWidthTextUtils/wiki#why-use-fixedwidthtextutils)
* [Use Description and functionality](https://github.com/tresvi/FixedWidthTextUtils/wiki#use-description-and-functioning)
* [Compatibility](https://github.com/tresvi/FixedWidthTextUtils/wiki#compatibility)
* [Next improvements](https://github.com/tresvi/FixedWidthTextUtils/wiki#next-improvements)
* [Examples](https://github.com/tresvi/FixedWidthTextUtils/wiki/Examples)

***

### Why use FixedWidthTextUtils

#### Code Simplification and decrease of probability of errors
Quit the parse logic of the business code, avoiding dirtying the code with very complex functions and rules destined to parse and validate the string text, providing greater clarity to the program approached only to the business logic.
The parse rules are applied directly in the class that models the data to parse by means of _Attributes_ describing its field size, format and type.
Because the model class known all characteristics early mentioned, the library will generate and apply  automatically a set of validations to the analized text.

#### Detailed description in face of a failure
When the model class has been decorated with the attributes from this library, already knowns all about the parse rules. This knowledge allow it analyze the possible errors in the text line to parse and even inconsistencies in the definition provided by the developer. (For example, try to parse a string field to fill a numeric property). All this makes possible the generation of exceptions with very specific messages indicating the cause, the error position and its related property.

#### Automatic consistency and range control
As mentioned early, the library can perform consistency definition validations. These validations are performed as the first step of Parse<T>() function and will control that the assigned attribute be consistent with the property type. For this reason the function can throw exceptions even before it starts to analyze text.
Also, the Parse<T> function will control the range in all numeric types.

#### Conversion to Text Line from model Class
With a properly decorated model class, you can not only parse text, also it is possible to convert the class in the text line equivalent using ToTextLine() function.

####Compatibility
Being developed under the .NET standard, the mass is compatible with the following runtimes:


### Use description and Functioning

The use of the library is based on the definition of a model class that represents the data fields included in the text line to parse. This model class must model with its properties, all the characteristics of fields defined in the text line, like size to trim them and type.
Done this, the library allows load an instance of this class with the data in a text line by means of Parse() function, or do the inverse way, converting the class in a line text equivalent by means of ToTextLine() function. 


## Compatibility
Being developed under the [.NET Standard 2.0](https://docs.microsoft.com/en-us/dotnet/standard/net-standard?tabs=net-standard-2-0), the same is compatible with the following runtimes:

| Implementation | Segundo encabezado |
| ------------- | ------------- |
| .NET Framework  | 4.6.1, 4.6.2, 4.7, 4.7.1, 4.7.2, 4.8  |
| .NET y .NET Core  | 2.0, 2.1, 2.2, 3.0, 3.1, 5.0, 6.0 y posteriores  |

### Extensibility
Although the library contains the necessary definitions to cover all C# data types, there is the possibility of creating new types by extending the String Field abstract class.

### Next improvements
Under construction...

### About this repository
Under construction...

