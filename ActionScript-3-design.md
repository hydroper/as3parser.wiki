Languages such as Haxe are vastly more fully featured than ActionScript, supporting declarative macros, static extensions, heavy type inference, user typed meta data, algebraic data types, and much more. However, with all that, comes together "complexity".

One of the reasons why I prefer ActionScript over several C family languages is because of its consistency in design and its focus in the AIR runtime; that is, it's not a very generic language that serves all use cases, but seems very ideal for the AIR runtime, as a C family language.

One possible alternative is the family of BASIC languages, such as Visual Basic; the issue is that Visual Basic was designed for .NET, Excel (VBA), Internet Explorer (VBScript) and WindowsForms, but there can be an adaption of BASIC for the AIR runtime.

So far, I have considered C and BASIC families. The readability of ActionScript and VBScript is pleasant to me. I do not know of a language family that is way different from these two.

# The Rust language

I've once already imagined how it'd be to develop an AIR application using Rust. I've came to certain conclusions:

* Rust is not suitable for the AIR runtime because it is a "systems" focused language
* Rust is far complex than ActionScript 3, and is more suitable for uses outside the AIR runtime, such as compilers, data processing, low-level graphical rendering, and concurrent tasks.
* Rust would difficultly target a SWF and benefit from the AIR runtime, even with the use of macros. It is pratically impossible to interoperate with the inheritance model from the AIR runtime.

# The Go language

The Go language is said to be more friendly than Rust and is just slightly less efficient, integrated with a mark-and-sweep garbage collector. The issue of Go is that, similiarly to Rust, it does not support the inheritance model of AIR, but just individual structure data types.

# MXML and CSS

An important relationship of the ActionScript source tree are the associated file extensions: `.as`, `.mxml`, and `.css`. For more generic languages like Rust and Go that have multiple audiences and not just AIR, it is difficult to associate these file extensions to the unique compiler of that language with a common code editor such as Visual Studio Code or JetBrains.

When you think of the ActionScript 3 language, you also have to associate MXML and CSS to the same compiler, otherwise the syntax highlighting, problems and autocompletion are wrong.

# The Haxe language

Haxe differs entirely from ActionScript 3 and its syntax is loosely based in it. Haxe is a language that acts as an "universal" language that embraces multiple languages into one with varying runtime behavior.

Haxe fully strips E4X off, and maybe that's fine since XML is not commonly a demand data format. I find E4X beautiful, but its only issue is that it's limited to work solely with XML and not additional data formats such as JSON (unless you convert JSON to XML and vice-versa).

Haxe is supported by a HaxeUI technology which I am not familiar with, but that is similiar to Flex, supporting HXML components. I'm not sure whether HXML is part of the Haxe compiler or whether it is handled by an external tool.

# The ActionScript 3 language

I like ActionScript 3 because of its readability in grammar.

There are certain things that, if adapted into ActionScript 3, would difficult the parser, such as TypeScript's arrow functions, since they include optional type annotations within the signature.

This parser includes more of ECMAScript 4 into ActionScript 3, making the language slightly more flexible.

However, ECMAScript 4 proposed certain features that are difficult to support, such as `let(x) {...}` expressions, which affect the control flow of an activation, since they can use `break`, `continue`, and `return`; therefore, this project preferred not to bring these.

Function types in the ES4 proposal are much simpler than these in TypeScript, therefore they are included in the project (excluding the `this` parameter).

# The TypeScript language

TypeScript is far complex than ActionScript 3, but, in difference to Haxe, it is well designed.

The issue I see with TypeScript is that it difficultly fits into AVM2 and is more designed for the V8 engine, since most structural types in TypeScript, such as object types, are POJO (plain old JavaScript objects).

I also think that TypeScript is used far differently from ActionScript 3; for example, React and JSX use a type model that is entirely different.

TypeScript modules also work heavily differently from ActionScript 3 packages.