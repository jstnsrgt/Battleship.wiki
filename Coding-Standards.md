DO's 

* using camelCasing for method argument and local variables
* 
* use PascalCasing fir abbreviation 3 characters or more (2 chars are both uppercase)

* use predefined type names instead of system type names.

* use implicit type var for local variable declarations. Exception: primitive types (int, string, 
          double, etc) use predefined names.

* use noun or noun phrases to name a class.

* prefix interfaces with the letter I.  Interface names are noun (phrases) or adjectives.

* name source files according to their main classes. Exception: file names with partial classes
          reflect their source or purpose, e.g. designer, generated, etc

* organise namespaces with a clearly defined structure.

* declare all member variables at the top of a class, with static variables at the very top

* use singular names for enums. Exception: bit field enums.



DO NOT

* use Screaming Caps for constants or readonly variables

* use Underscores in identifiers. Exception: you can prefix private static variables 
                    with an underscore.

* explicitly specify a type of an enum or values of enums (except bit fields)

* suffix enum names with Enum




References: http://www.dofactory.com/reference/csharp-coding-standards



