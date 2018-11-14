Every converter needs to implement PropertyConverter interface

```typescript
export interface PropertyConverter {
  mask(value: any): any;
  unmask(value: any): any;
}
```

#### Example:
```typescript
class ValueConverter implements PropertyConverter{
   mask(value:any){
       // your logic for deserialization
   }

   unmask(value:any){
       // your logic for serialization
   }
}
```

Converters can be used in @Attribute, @NestedAttribute and @JsonAttribute decorators like this:

```typescript
@Attribute({converter: new ValueConverter()}
value:any;
```