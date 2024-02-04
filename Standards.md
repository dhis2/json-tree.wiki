This page captures the standards implemented by this library and how it deviates from the specifications.

The deviations are on purpose to provide a more uniform and easy to use tool.

## [JSON](https://www.json.org/)
> [!Warning]
> ### Noncompliant
> * **Edge case**: The empty path means _self_ or _root_ and cannot be used to select an object's property with empty name. 
    The alternative path notation `{}` (`{<property>}` for the property with empty name) can be used instead.
    However, this also implies that property names starting with a `{` are understood as special path notation and not as a property name starting with `{`.

## [JSON Schema Validation](https://json-schema.org/)
This library only implements the [Vocabulary for Structural Validation](https://json-schema.org/draft/2020-12/json-schema-validation#name-a-vocabulary-for-structural) part of the specification. 

Thereby the validation schema is not provided via a JSON schema document but through annotations on the targeted property methods.
Therefore all validations are declared on the property method they affect and not on their parent (like in the case of `required` in the spec).

> [!Note]
> ### Remarks
> * **Unsupported**: [`minContains`](https://json-schema.org/draft/2020-12/json-schema-validation#name-mincontains) and [`maxContains`](https://json-schema.org/draft/2020-12/json-schema-validation#name-maxcontains) are not supported

> [!Warning]
> ### Noncompliant
> * **Divination**: [`required`](https://json-schema.org/draft/2020-12/json-schema-validation#name-required) and
    [`dependentRequired`](https://json-schema.org/draft/2020-12/json-schema-validation#name-dependentrequired) are not satisfied by a property that is defined `null` unless also used with `acceptNull()`
> * **Extension**: This library's variant of [`dependentRequired`](https://json-schema.org/draft/2020-12/json-schema-validation#name-dependentrequired) supports a richer sets of conditions and therefore uses a slightly different method of declaration

## [JSON Patch](https://jsonpatch.com/) - [RFC-6902](https://datatracker.ietf.org/doc/html/rfc6902)
WIP

## JSON Pointer - [RFC-6901](https://datatracker.ietf.org/doc/html/rfc6901)
> [!Note]
> ### Remarks
> * **Clarification**: (In the context of JSON patch) any path segment containing letters is considered a property name, for example `/1e0` is not a array index in exponential notation but the object property named `"1e0"`.
