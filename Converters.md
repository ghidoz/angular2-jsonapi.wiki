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
       // your logic
   }

   unmask(value:any){
       // your logic
   }
}
```