# Identifier Check

## Using .NET

```C#
using Microsoft.CodeAnalysis.CSharp;

// ...

var valid = SyntaxFacts.IsValidIdentifier(str);

// ...
```

## RegEx

```
(^@[_\p{Lu}\p{Ll}\p{Lt}\p{Lm}\p{Lo}\p{Nl}][\p{Lu}\p{Ll}\p{Lt}\p{Lm}\p{Lo}\p{Nl}\p{Nd}\p{Pc}\p{Mn}\p{Mc}\p{Cf}]*$)|(^(?!(abstract|as|base|bool|break|byte|case|catch|char|checked|class|const|continue|decimal|default|delegate|do|double|else|enum|event|explicit|extern|false|finally|fixed|float|for|foreach|goto|if|implicit|in|int|interface|internal|is|lock|long|namespace|new|null|object|operator|out|override|params|private|protected|public|readonly|ref|return|sbyte|sealed|short|sizeof|stackalloc|static|string|struct|switch|this|throw|true|try|typeof|uint|ulong|unchecked|unsafe|ushort|using|virtual|void|volatile|while)$)[_\p{Lu}\p{Ll}\p{Lt}\p{Lm}\p{Lo}\p{Nl}][\p{Lu}\p{Ll}\p{Lt}\p{Lm}\p{Lo}\p{Nl}\p{Nd}\p{Pc}\p{Mn}\p{Mc}\p{Cf}]*$)
```

### Annotation

[Written-out ruleset](https://msdn.microsoft.com/en-us/library/aa664670(v=vs.71).aspx)

* **identifier**:
  * **available-identifier `|` '@' identifier-or-keyword**
* available-identifier:
  * identifier-or-keyword `except` keyword<sup>1)</sup>
* identifier-or-keyword:
  * identifier-start-character identifier-part-characters `?`
* identifier-start-character:
  * '_' `|` letter-character
* identifier-part-characters:
  * identifier-part-character `+`
* identifier-part-character:
  * Lu<sup>2)</sup> `|` Ll `|` Lt `|` Lm `|` Lo `|` Nl `|` Nd `|` Pc `|` Mn `|` Mc `|` Cf
* letter-character:
  * Lu `|` Ll `|` Lt `|` Lm `|` Lo `|` Nl
* combining-character:
  * Mn `|` Mc
* decimal-digit-character:
  * Nd
* connecting-character:
  * Pc
* formatting-character:
  * Cf

***

1) [Keywords](https://msdn.microsoft.com/en-us/library/aa664671(v=vs.71).aspx)

2) [Unicode classes](http://www.fileformat.info/info/unicode/category/index.htm)