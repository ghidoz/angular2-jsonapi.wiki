Nested model should be used for complex attributes.

For example Address:
```typescript
{
 street:'Bakerstreet 221b'
 city: 'London',
 zip: 'W6 7EB',
 country:'Great Britain'
}
```

```typescript
export class Address extends JsonApiNestedModel { }
```
_**NOTE:** Change of any field inside NestedModel will result in marking the whole NestedModel as dirty._
### Attribute decorators

* `@JsonAttribute`