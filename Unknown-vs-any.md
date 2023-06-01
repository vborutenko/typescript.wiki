`let vAny: any = 10;          // We can assign anything to any`
`let vUnknown: unknown =  10; // We can assign anything to unknown just like any `


`let s1: string = vAny;     // Any is assignable to anything `
`let s2: string = vUnknown; // Invalid; we can't assign vUnknown to any other type (without an explicit assertion)`

`vAny.method();     // Ok; anything goes with any`
`vUnknown.method(); // Not ok; we don't know anything about this variable`

_You can assign anything to unknown type but you have to do a type check or type assertion to operate on unknown_

_You can assign anything to any type and you can perform any operation on any_
