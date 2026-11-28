# RefinedJsonSchemaProvider: refined F# types from JSON Schema

An F# type provider that turns a JSON Schema into refined F# types.

```fsharp
[<Literal>]
let schema = """
{
  "type": "array",
  "items": { "type": "integer", "minimum": 0, "maximum": 255 },
  "minItems": 1
}"""
type NonEmpty = RefinedJsonSchemaProvider<schema = schema>

let numbers = NonEmpty.Create((1uy, [ 2uy; 3uy ]))   // byte * byte list: an empty array can't be built
```

This is a fork of [JsonSchemaProvider](https://github.com/florenzen/JsonSchemaProvider) by Florian Lorenzen,
extended as my master's thesis at DTU. It is research code, so the API can change.

## How it works

The provided type of every JSON node has two members: `Create` builds a value from F# values, and
`Parse` reads one from a JSON string. The provided types are refined types, and they fall into two
kinds:

- **Compile-time guarantee.** The refined type is built from idiomatic F# types such as tuples and
  options, so a value can't fail validation. A non-empty array gives `int * int list`, and an
  integer from 0 to 255 gives `byte`. `Create` evaluates to the value directly.
- **Runtime validation.** A constraint the F# type can't carry, like `pattern` or `format`, is
  validated at runtime. `Create` then evaluates to a `Result<'T, string list>`, which forces you to
  handle a value that fails validation.

`Parse` always evaluates to a `Result`. Validation uses [NJsonSchema](https://github.com/RicoSuter/NJsonSchema).

## Install

1. Unzip `RefinedJsonSchemaProvider` next to your F# project folder.
2. Add this to your `.fsproj`:

   ```xml
   <ItemGroup>
     <ProjectReference Include="..\RefinedJsonSchemaProvider\src\RefinedJsonSchemaProvider.Runtime\RefinedJsonSchemaProvider.fsproj" />
     <ProjectReference Include="..\RefinedJsonSchemaProvider\src\RefinedJsonSchemaProvider.DesignTime\RefinedJsonSchemaProvider.DesignTime.fsproj" ReferenceOutputAssembly="false" />
   </ItemGroup>
   ```

3. Put this in `Program.fs` and run `dotnet run`:

   ```fsharp
   open RefinedJsonSchemaProvider

   [<Literal>]
   let schema = """{ "type": "object", "properties": { "name": { "type": "string" } } }"""

   type Person = RefinedJsonSchemaProvider<schema = schema>

   printfn "%A" (Person.Parse """{ "name": "Ada" }""")
   ```

### Build and test the provider

1. Install the [.NET SDK 10](https://dotnet.microsoft.com/download).
2. In the unzipped `RefinedJsonSchemaProvider` folder, run `dotnet build`.
3. Run `dotnet test`.

## Usage

### Objects

```fsharp
open RefinedJsonSchemaProvider

[<Literal>]
let personSchema = """
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "age":  { "type": "integer", "minimum": 0, "maximum": 255 },
    "tags": { "type": "array", "items": { "type": "string" } }
  },
  "required": ["name", "tags"]
}"""

type Person = RefinedJsonSchemaProvider<schema = personSchema>

match Person.Parse """{ "name": "Ada", "age": 36, "tags": ["math"] }""" with
| Ok person -> printfn "%s is %A" person.name person.age   // Ada is Some 36uy
| Error errors -> printfn "%A" errors

Person.Parse """{ "age": "old" }"""
// Error ["PropertyRequired: #/name"; "IntegerExpected: #/age"; "PropertyRequired: #/tags"]

let grace = Person.Create(name = "Grace", tags = [ "navy" ])   // Result, since a string may be null
```

A required JSON property gives a provided property of its plain type, and an optional one an option
(`age : byte option`).
`ToString()` on a value gives its JSON.

### Refined arrays

With `"minItems": 1` on `tags`, its type becomes `string * string list`, and `tags = []` is a
compile error. The `minItems` mandatory items come first as nested pairs, and the room `maxItems`
leaves becomes a chain of options:

| Keywords | F# type |
|---|---|
| none | `'T list` |
| `minItems: 2` | `'T * ('T * 'T list)` |
| `maxItems: 1` | `'T option` |
| `maxItems: 2` | `('T * 'T option) option` |
| `minItems: 1, maxItems: 2` | `'T * 'T option` |
| `minItems: 1, maxItems: 1` | `'T` |
| `minItems: 3, maxItems: 3` | `'T * ('T * 'T)` |

Every array type has a `ToList` helper, and a fixed size of at least two also has `ToTuple`:

```fsharp
[<Literal>]
let rgbSchema = """
{
  "type": "array",
  "items": { "type": "integer", "minimum": 0, "maximum": 255 },
  "minItems": 3,
  "maxItems": 3
}"""
type Rgb = RefinedJsonSchemaProvider<schema = rgbSchema>

let colour = Rgb.Create((255uy, (128uy, 0uy)))   // no Result needed
Rgb.ToTuple colour                               // (255uy, 128uy, 0uy)
Rgb.ToList colour                                // [255uy; 128uy; 0uy]
```

With `uniqueItems`, `Create` drops duplicates and `Parse` rejects them. Items are compared as
instances, so objects that differ only in the order of their JSON properties count as duplicates. `uniqueItems`
combined with `minItems` is checked at runtime.

### Refined integers

The bounds of an integer pick the smallest F# integer type that holds them, unsigned if the lower
bound is at least 0. If the bounds match the type's range exactly, `Create` needs no `Result`:

| Bounds | F# type | `Create` evaluates to |
|---|---|---|
| 0 to 255 | `byte` | `byte` |
| -2147483648 to 2147483647 | `int` | `int` |
| 0 to 100 | `byte` | `Result<byte, string list>` |
| 1 to 65535 | `uint16` | `Result<uint16, string list>` |
| none | `int` | `int` (`Parse` can raise on overflow) |
| only one side | 32-bit type or larger | as above; `Parse` can raise on overflow |

With `requireIntegerBounds = true` an integer without both bounds is a compile error that says what
to add, so `Parse` can't overflow.

A schema with no valid instances (minimum above maximum, `minItems` above `maxItems`) is a compile
error.

### oneOf

A `oneOf` becomes a `Choice`, and object branches get their own provided types:

```fsharp
// "payment": { "oneOf": [ { object with "iban" }, { object with "cardNumber" } ] }
type Order = RefinedJsonSchemaProvider<schema = orderSchema>

match Order.Parse json with
| Ok order ->
    match order.payment with
    | Choice1Of2 bank -> printfn "Bank transfer from %s" bank.iban
    | Choice2Of2 card -> printfn "Card %s" card.cardNumber
| Error errors -> printfn "%A" errors

let bank = Order.paymentCase1.Create(iban = "DK5000400440116243")
```

The branch is found by validation, trying the branches in order. An instance that is valid against
more than one branch is rejected, as the spec requires.

### Schema files

```fsharp
[<Literal>]
let path = __SOURCE_DIRECTORY__ + "/schemas/config.schema.json"
type Config = RefinedJsonSchemaProvider<schemaFile = path>
```

Use `__SOURCE_DIRECTORY__`, because a relative path is resolved against the compiler's working
directory.

## Type mapping

| Handled by | Keywords |
|---|---|
| The type | `type`, `properties`, `required`, `items`, `oneOf`, `minItems`, `maxItems`, integer bounds |
| Runtime validation | `uniqueItems`, `pattern`, `minLength`, `maxLength`, `format`, `enum`, `multipleOf`, number bounds, `minProperties`, `maxProperties`, `additionalProperties`, ... |
| Ignored | `title`, `description`, `default`, `examples`, `$comment`, `deprecated` |

## API

**Static parameters:**

| Parameter | Default | Meaning |
|---|---|---|
| `schema` | `""` | The schema as a string literal. |
| `schemaFile` | `""` | Path to a schema file. Set exactly one of the two. |
| `skipRuntimeValidation` | `false` | No runtime validation: `Create` never evaluates to a `Result`, and `Parse` only checks the JSON syntax. For trusted data only. |
| `refinedTypes` | `true` | With `false`: plain lists and `int`, and the keywords are validated at runtime instead. |
| `requireIntegerBounds` | `false` | An integer without both bounds is a compile error, so `Parse` can't overflow. |
| `allowNullStrings` | `false` | Treats a string as if it can't be null, so a string without keywords needs no runtime validation and `Create` gives the value directly. A null string is then stored as JSON `null` instead of giving an `Error`. |
| `allowNonFiniteNumbers` | `false` | Treats a number as if it can't be `nan`, `infinity` or `-infinity`, so a number without keywords needs no runtime validation and `Create` gives the value directly. Such a value is then stored as JSON `null` instead of giving an `Error`. |

**Nested provided types** are named after where they appear: `Root.addressObj` for a JSON property, `Root.rowsItem`
for array items, `Root.paymentCase1` for a `oneOf` branch, and `Root.Item`/`Root.Case1` at the root.
Array helpers live on `Root.valuesArray`, `...ItemArray` and so on.

## License

[MIT](LICENSE) © 2026 Jonas Dahl Larsen. Based on [JsonSchemaProvider](https://github.com/florenzen/JsonSchemaProvider), © 2024 Florian Lorenzen, also MIT.
