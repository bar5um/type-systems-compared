# Comprehensive Data Type & Feature Comparison

A detailed comparison of data types, memory representations, and type system characteristics across modern and legacy programming languages.

| Language | Type System | Integer Types & Sizes | Float / Double | String & Encoding | Character Type | Null / Empty Concept | Arrays & Collections | Type Coercion / Safety |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **C++** | Static, Explicit | `int` (4B typical), `long long` (8B), fixed-width (`int32_t`, `int64_t`) | `float` (4B), `double` (8B), `long double` (8–16B) | `std::string` (Byte), `std::wstring` (Wide char) | `char` (1B), `wchar_t` (2–4B) | `nullptr` (C++11+), `NULL` | Fixed (C-array), Dynamic (`std::vector`) | Strict conversion rules; explicit casting allowed |
| **Java** | Static, Explicit (Inference via `var`) | `byte` (1B), `short` (2B), `int` (4B), `long` (8B) | `float` (4B), `double` (8B) | `String` (UTF-16 encoding, 2B/char) | `char` (2B UTF-16) | `null` | Fixed (`Array`), Dynamic (`ArrayList`, `List`) | Strict; no implicit narrowing or unsafe conversions |
| **PHP** | Dynamic (Strict hints & scalar types since PHP 7/8) | `int` (32/64-bit platform dependent) | `float` (IEEE 754 64-bit double) | `string` (Byte array / binary-safe) | No native `char` (String of length 1) | `null` (Case-insensitive) | `array` (Ordered map / Hash table hybrid) | Weak by default; strict with `declare(strict_types=1);` |
| **Python 2** | Dynamic & Weak Unicode | `int` (32/64-bit), `long` (Arbitrary precision) | `float` (64-bit double) | `str` (Byte/ASCII), `unicode` (Separate type) | No native `char` (String of length 1) | `None` | Dynamic (`list`, `tuple`, `dict`) | Weak in numeric comparisons; explicit conversion required elsewhere |
| **Python 3** | Dynamic & Strongly Typed (Type Hinting) | `int` (Unbounded / Arbitrary precision) | `float` (64-bit double) | `str` (Unicode UTF-8/32 by default), `bytes` (Raw bytes) | No native `char` (String of length 1) | `None` | Dynamic (`list`, `tuple`, `dict`) | Strong; strict separation between `str` and `bytes` |
| **JavaScript** | Dynamic, Weak | `Number` (64-bit float), `BigInt` (Arbitrary precision integer) | `Number` (IEEE 754 64-bit double precision) | `String` (UTF-16 code units) | No native `char` (String of length 1) | `null`, `undefined` | Dynamic (`Array`, `Set`, `Map`) | Implicit type coercion in many operations (`"5" + 1 == "51"`) |
| **TypeScript** | Static (Compile-time only), Compiles to JS | Same as JS (`number`, `bigint`) | Same as JS (`number`) | `string` | No native `char` (String of length 1) | `null`, `undefined` (Controlled via `strictNullChecks`) | Typed Arrays (`number[]`), Tuples (`[string, number]`) | Static type checking; erased at runtime |
| **Rust** | Static, Strong, Ownership-based | `i8`–`i128`, `u8`–`u128`, `isize`, `usize` | `f32` (4B), `f64` (8B) | `&str` (UTF-8 borrowed slice), `String` (Heap-allocated UTF-8) | `char` (4B Unicode Scalar Value) | No `null`; uses `Option<T>` (`Some`/`None`) | Fixed (`[T; N]`), Dynamic (`Vec<T>`) | Strict; zero implicit conversions between numeric types |
| **C#** | Static, Strong (Optional `dynamic`) | `sbyte` (1B), `short` (2B), `int` (4B), `long` (8B), `nint` (Native) | `float` (4B), `double` (8B), `decimal` (16B financial) | `string` (UTF-16 encoding) | `char` (2B UTF-16) | `null` (Controlled via Nullable Reference Types) | Fixed (`T[]`), Dynamic (`List<T>`) | Strong; explicit casts required for narrowing conversions |
| **Dart** | Static, Sound Null-Safe | `int` (64-bit signed on VM, 54-bit precision on Web) | `double` (64-bit float) | `String` (UTF-16 code units) | No native `char` (String of length 1) | `null` (Non-nullable by default; `T?` for nullable) | Fixed/Dynamic (`List<T>`), `Set<T>`, `Map<K, V>` | Strong & Sound; type mismatches caught at compile time |
| **Swift** | Static, Strong, Optionals-based | `Int8`–`Int64`, `UInt8`–`UInt64`, `Int` (Platform native) | `Float` (4B), `Double` (8B), `Float80` | `String` (UTF-8 extended grapheme clusters) | `Character` (Unicode extended grapheme cluster) | No `null`; uses `Optional<T>` (`nil`) | Array (`[T]`), Set (`Set<T>`), Dictionary (`[K: V]`) | Strict; requires explicit initialization to cast numeric types |

---

### Key Language Design Highlights

* **Memory Safety & Null Handling:** Modern languages like **Rust**, **Swift**, and **Dart** completely eliminate null-pointer exceptions at compile time using strict Non-Nullability or `Option`/`Optional` wrappers instead of traditional raw `null` pointers.
* **String Encoding Implementations:** While **Java**, **C#**, **JavaScript**, and **Dart** use UTF-16 internally, **Rust**, **Swift**, and **Python 3** default to UTF-8/Unicode character handling to prevent character corruption.
* **Primitive Numerical Differences:** **JavaScript** and **TypeScript** do not separate `int` and `float` at runtime; all numbers are treated as 64-bit floating points unless `BigInt` is used.
