# ****Understanding LCB syntax modules,&#x20;**`lc-compile`**, and Gentle**

There are three closely related technologies to understand here:

1. ***Loadable Code Builder (LCB) or Extension Builder / xBuilder *** — the language, including its extensible syntax system.
2. `lc-compile` — the compiler that parses LCB source, resolves definitions and generates LiveCode Builder bytecode.
3. **Gentle** — a domain-specific language used to implement substantial parts of the compiler's parsing machinery, generating Flex and Bison source code.

The interesting part is that LCB was designed to be more than a conventional language with a fixed collection of keywords. It has a mechanism for defining additional language syntax in modules.

That is particularly interesting from the perspective of implementing an xTalk language, because it separates the language's basic grammar from much of its higher-level vocabulary.

## **1. What exactly is a syntax module?**

Your uploaded `canvas.lcb` file is an excellent example.

Its module declaration is:

```
module com.livecode.canvas

use com.livecode.foreign
```

It imports the foreign-function facilities and defines a collection of canvas-related types, handlers, and syntax definitions.

The important distinction is that the module contains two different kinds of declarations:

- **Implementation/interface declarations:** types and handlers describing operations that the runtime can perform.
- **Syntax declarations:** definitions describing how programmers can express those operations in LCB source code.

For example, consider this foreign handler:

```
public foreign handler MCCanvasRectangleMakeWithList(
    in pRect as List,
    out rRect as Rectangle
) returns nothing binds to "<builtin>"
```

This declares an interface to an implementation provided by the LiveCode runtime.

It does not implement rectangle construction in LCB itself.

Now consider the syntax definition:

```
syntax RectangleMake is prefix operator with constructor precedence
    "rectangle" <mRect: Expression>
begin
    MCCanvasRectangleMakeWithList(mRect, output)
end syntax
```

This is a different kind of declaration.

It teaches LCB how to recognize:

```
rectangle [50, 100, 150, 200]
```

and associate that expression with the foreign handler.

The syntax definition is effectively a grammar rule coupled with an implementation template.

**The relationship between the declarations**

**LCB source expression**

`rectangle [50, 100, 150, 200]`

**Syntax definition**

`RectangleMake`

Recognizes the expression and specifies its expansion.

**Foreign handler invocation**

`MCCanvasRectangleMakeWithList(mRect, output)`

**Runtime implementation**

Creates the actual Rectangle value.

This is the central concept: a syntax definition associates a recognizable source-language construct with executable implementation code.

## **2. Understanding the syntax declaration types**

The `canvas.lcb` module demonstrates several different grammar categories.

These categories determine where a syntax construct can be used and how it participates in expression parsing.

| Declaration               | Purpose                                         | Example from canvas                |
| ------------------------- | ----------------------------------------------- | ---------------------------------- |
| `is expression`           | Standalone expression                           | `the identity transform`           |
| `is phrase`               | Reusable grammatical phrase                     | `linear`, `radial`, `conical`      |
| `is statement`            | Executable statement                            | `concat tTransform with tRotation` |
| `is prefix operator`      | Expression beginning with a grammatical pattern | `rectangle [50,100,150,200]`       |
| `is left binary operator` | Operator between two expressions                | `tTranslate * tRotate`             |

The distinction between these categories is important.

### **A. Expression**

Consider:

```
syntax TransformMakeIdentity is expression
    "the" "identity" "transform"
begin
    MCCanvasTransformMakeIdentity(output)
end syntax
```

This introduces:

```
put the identity transform into tTransform
```

The expression evaluates to a value.

The special identifier `output` indicates where the resulting value is delivered.

### **B. Prefix operator**

Consider:

```
syntax PointMake is prefix operator with property precedence
    "point" <mPoint: Expression>
begin
    MCCanvasPointMakeWithList(mPoint, output)
end syntax
```

This introduces:

```
point [50, 100]
```

The grammar consists of:

- A literal keyword: `"point"`
- A grammatical argument: `<mPoint: Expression>`

The argument is captured and made available to the implementation body as `mPoint`.

Notice that the argument is itself an expression. Therefore, the syntax is not limited to literal lists.

For example:

```
point [tX + 10, tY + 20]
```

### **C. Statement**

Here is another example:

```
syntax TransformOperationRotate is statement
    "rotate" <mTransform: Expression> "by" <mRotation: Expression>
begin
    MCCanvasTransformRotate(mTransform, mRotation)
end syntax
```

This defines:

```
rotate tTransform by 90
```

Unlike the previous examples, this is a statement. It performs an operation rather than producing an expression value.

Other examples include:

```
scale tTransform by [2, 2]

skew tTransform by [1, 0]

translate tTransform by [50, 100]

concat tTransform with tRotation
```

This is a particularly interesting feature of LCB: the grammar can express fairly natural English-like commands without implementing each command as a special hard-coded compiler statement.

### **D. Left binary operator**

Consider:

```
syntax TransformOperationMultiply is left binary operator with multiplication precedence
    <Left: Expression> "*" <Right: Expression>
begin
    MCCanvasTransformMultiply(Left, Right, output)
end syntax
```

This introduces ordinary mathematical-looking syntax:

```
put tTranslate * tRotate * tScale into tTransform
```

The compiler recognizes the operator and its precedence and associates it with the corresponding implementation.

The `left binary` designation also specifies left associativity.

For example:

```
A * B * C
```

is interpreted as:

```
(A * B) * C
```

This is useful because it allows a module to extend the language's operator vocabulary without changing the underlying arithmetic implementation.

### **E. Phrase**

The Gradient section provides an especially good example:

```
syntax GradientType is phrase
    ( "linear" <mType=0>
    | "radial" <mType=1>
    | "conical" <mType=2>
    | "diamond" <mType=3>
    | "spiral" <mType=4>
    | "xy" <mType=5>
    | "sqrtxy" <mType=6> )
begin
    MCCanvasGradientEvaluateType(mType, output)
end syntax
```

This creates a reusable grammatical component.

It allows another syntax definition to use:

```
<mType: GradientType>
```

For example:

```
syntax GradientMakeWithRamp is prefix operator with constructor precedence
    <mType: GradientType> "gradient" "with" "ramp" <mRamp: Expression>
begin
    MCCanvasGradientMakeWithRamp(mType, mRamp, output)
end syntax
```

The resulting language accepts:

```
linear gradient with ramp tRamp
radial gradient with ramp tRamp
conical gradient with ramp tRamp
```

The phrase definition is effectively a reusable grammar production with an associated semantic value.

## **3. The special significance of&#x20;**`input`**&#x20;and&#x20;**`output`

One of the more interesting things in `canvas.lcb` is that syntax implementations can accommodate different evaluation contexts.

Look at the rectangle property:

```
syntax RectanglePropertyLeft is prefix operator with property precedence
    "the" "left" "of" <mRect:Expression>
begin
    MCCanvasRectangleGetLeft(mRect, output)
    MCCanvasRectangleSetLeft(input, mRect)
end syntax
```

It supports both:

```
put the left of tRect into tLeft
```

and:

```
set the left of tRect to 20
```

The same grammar definition handles both reading and writing.

The two operations are:

| Context               | Operation                  |
| --------------------- | -------------------------- |
| Expression evaluation | `MCCanvasRectangleGetLeft` |
| Assignment            | `MCCanvasRectangleSetLeft` |

This is a powerful abstraction.

The grammar identifies the property expression, while the compiler's evaluation context determines whether the implementation needs to retrieve or modify its value.

The same pattern appears throughout the module:

- Rectangle properties
- Point properties
- Color properties
- Transform properties
- Pattern properties
- Gradient properties
- Canvas properties

This is important when studying LCB because a syntax definition is not necessarily just a textual macro. It has a relationship with the compiler's expression and assignment machinery.

### **A useful example**

```
variable tRect
put rectangle [50, 100, 150, 200] into tRect

variable tLeft
put the left of tRect into tLeft

set the left of tRect to 20
```

Conceptually, the compiler has to recognize the property expression, preserve the assignability of that expression, and generate the appropriate getter or setter operation.

That is a more sophisticated mechanism than simple search-and-replace.

## **4. Foreign types and handlers: the other half of the module**

The grammar definitions are only useful because the module also declares the operations they invoke.

For example:

```
public foreign type Rectangle binds to "MCCanvasRectangleTypeInfo"
```

This establishes a named LCB type associated with a runtime-defined foreign type.

The handler:

```
public foreign handler MCCanvasRectangleGetWidth(
    in pRect as Rectangle,
    out rWidth as CanvasFloat
) returns nothing binds to "<builtin>"
```

declares the interface for retrieving the width.

The binding:

```
<builtin>
```

means this is not a normal dynamically linked C or Objective-C symbol. It identifies a runtime-provided built-in binding.

There are three distinct layers here:

**1. Type system**

`Rectangle`, `Point`, `Transform`, `Color`, `Canvas`

**2. Foreign-function interface**

`MCCanvasRectangleGetWidth`, `MCCanvasTransformRotate`, etc.

**3. Language syntax**

`rectangle [...]`, `the width of ...`, `rotate ... by ...`

This separation is particularly useful when designing an Extension Builder library: you can expose a low-level foreign interface and then provide a higher-level language interface on top of it.

## **5. How Gentle fits into&#x20;**`lc-compile`

This is where things get particularly interesting.

Gentle is not the LCB language and it is not the bytecode generator.

It is a domain-specific language used to describe parts of the compiler's parsing implementation.

Peter Brett, one of the LiveCode developers, described this in a December 2016 article about debugging `lc-compile`.

His description is quite explicit:

> Much of `lc-compile` is implemented using a domain-specific language called Gentle, which generates `bison` and `flex` grammars.

Those grammars are subsequently processed to generate C code. Brett describes the resulting generated code as several megabytes, making it difficult to debug directly.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://blog.peter-b.co.uk\&sz=32)

blog.peter-b.co.uk+1



The relationship is therefore:

**Gentle source files**

Compiler grammar and parser specifications

Gentle code generation

**Flex and Bison grammar files**

Parser/scanner generation

**Generated C source code**

Native compilation

`lc-compile`**&#x20;executable**

There are two important implications.

**First:** Gentle is primarily a compiler-development/build-time technology. It is not something that an LCB programmer needs to invoke when compiling an ordinary extension.

**Second:** Bison and Flex are the actual parser/scanner generators in this arrangement. Gentle provides a higher-level way of describing the grammar machinery.

### **Why use Gentle?**

Consider the complexity of a language parser.

It must recognize:

- Identifiers and reserved keywords.
- Numeric and string literals.
- Expressions and operator precedence.
- Statement structures.
- Declarations and type definitions.
- Nested expressions and statement blocks.
- Error conditions and source locations.

Maintaining all of this directly in handwritten C or in large Bison/Flex files can become cumbersome.

A grammar-oriented DSL allows compiler developers to express much of that machinery in a more structured form.

There is also a useful historical clue: the LiveCode repository's build statistics identify a substantial `toolchain/gentle` component, rather than Gentle being an incidental external dependency.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://scan.coverity.com\&sz=32)

Static Analysis+1



## **6. How&#x20;**`lc-compile`**&#x20;turns LCB into bytecode**

Let's separate the compiler's work into conceptual stages.

## **LCB compilation pipeline**

1. **Source input**

   `.lcb` source files, such as `canvas.lcb`.
2. **Lexical analysis**

   The scanner recognizes tokens: identifiers, keywords, strings, numbers, operators and separators.
3. **Parsing**

   The parser recognizes module declarations, definitions, expressions, statements and syntax definitions.
4. **Semantic processing**

   The compiler resolves names, module imports, types, handlers, parameter modes and other definitions.
5. **Syntax processing**

   The syntax definitions provide additional grammatical constructs and their associated implementation bodies.
6. **Code generation**

   The compiler generates instructions for the LiveCode Builder virtual machine.
7. **Compiled module**

   The result is a `.lcm` bytecode module, with interface information available in `.lci` files.

This is a conceptual view of the compiler pipeline, not a claim that every stage is implemented as an independent pass in precisely this order.

The official language reference establishes several important details:

- Modules are the smallest compilable units.
- Imported modules expose their public definitions.
- Expressions and statements are partly defined by auxiliary modules.
- LCB supports explicit bytecode blocks.
- The target execution environment is the LiveCode Builder virtual machine.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

  GitHub+1



### **What does the generated bytecode look like?**

LCB actually exposes a way to write bytecode directly:

```
bytecode
    register tValue as Number
    ...
end
```

The language reference calls this a bytecode statement and explains that it allows direct instructions for the LCB virtual machine.

This is useful because it demonstrates that the compiler has an intermediate executable representation with named registers, labels and opcodes.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



However, we should distinguish three things:

1. The source-level syntax declaration.
2. The compiler's internal representation of that declaration and its implementation.
3. The final VM instructions.

A syntax declaration is not itself a bytecode instruction. Its implementation body contains ordinary LCB operations, which the compiler must translate into executable instructions.

For example, the rectangle constructor:

```
syntax RectangleMake is prefix operator with constructor precedence
    "rectangle" <mRect: Expression>
begin
    MCCanvasRectangleMakeWithList(mRect, output)
end syntax
```

ultimately requires the compiler to generate code that evaluates the list expression, invokes the appropriate handler, and produces the resulting rectangle value.

The precise instruction sequence cannot be established just from `canvas.lcb`; we would need the compiler's bytecode output or its code-generation implementation.

### `.lcb`**,&#x20;**`.lci`**&#x20;and&#x20;**`.lcm`

These three file types are worth distinguishing:

| Extension | Role                         |
| --------- | ---------------------------- |
| `.lcb`    | LCB source code              |
| `.lci`    | Module interface information |
| `.lcm`    | Compiled module              |

The interface files are particularly important for dependencies.

For example:

```
use com.livecode.foreign
```

requires the compiler to locate the interface for `com.livecode.foreign`.

Peter Brett also documented the `--deps` option, which allows `lc-compile` to produce Make dependency rules from module imports.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://blog.peter-b.co.uk\&sz=32)

blog.peter-b.co.uk



## **7. An important architectural distinction**

There are actually two different grammar-related systems operating here.

| System                    | Responsibility                                          |
| ------------------------- | ------------------------------------------------------- |
| Gentle                    | Describes parts of the compiler's own parsing machinery |
| Flex                      | Generates the lexical scanner                           |
| Bison                     | Generates the parser                                    |
| LCB syntax declarations   | Describe additional language constructs                 |
| LCB implementation bodies | Define what those constructs do                         |

This distinction matters because the official language reference says the core parser and syntax rules are constructed at compiler build time using Bison.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



In other words, Gentle is involved in building the compiler, whereas LCB syntax modules participate in defining the language accepted by the compiler.

That is a rather unusual and interesting language architecture.

## **8. What I find particularly interesting in&#x20;**`canvas.lcb`

There are several design decisions worth studying if you want to understand the language architecture rather than simply learn the syntax.

**1. Syntax is modular.**

The canvas module adds drawing-related vocabulary without requiring the core language to have dedicated keywords for every drawing operation.

**2. Grammar and implementation are colocated.**

A syntax definition contains both the grammar pattern and the implementation body. This makes the relationship between language constructs and runtime operations explicit.

**3. Syntax definitions can be compositional.**

The `GradientType` phrase can be reused in another syntax definition. This makes it possible to build larger grammatical constructs from smaller ones.

**4. Properties have read/write semantics.**

The `input` and `output` mechanisms let a syntax definition participate in assignment and expression evaluation.

**5. Precedence and associativity are part of the syntax definition.**

The transform multiplication operator demonstrates that the syntax system has more than simple keyword matching.

These features are visible throughout the canvas.lcb module, particularly in its Rectangle, Transform, Gradient and Canvas sections.&#x20;
