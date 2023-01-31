# TYPESCRIPT GUIDE
In this guide, how typescript should be used in order to provide a better development experience will be described. If any questions ask Yiğit 👍 ❤️ 

## Useful VSCode extensions
* [Refactoring help](https://marketplace.visualstudio.com/items?itemName=paulshen.paul-typescript-toolkit)
* [TypeScript official extension](https://code.visualstudio.com/docs/languages/typescript)

## Why use typescript?
ts will allow us static type binding which results in: 
* vscode autocomplete
* seeing possible bugs with compile errors<br/>this will allow us to spend less time debugging which is nice 💯 
## Primitive types
To assign a type to a variable, ts syntax is as follows:
`const <variable_name> : <type> = <value>` 
```typescript
const sum: number = 20
```
### Commonly used type values
* number
```typescript
const sum: number = 20
```
* string
```typescript
const str: string = "20"
```
* boolean
```typescript
const bool: boolean = false
```
* Array (can be defined as either number[] as a number array or with the generic array class Array\<number\>) for more information [ref](https://www.typescriptlang.org/docs/handbook/basic-types.html#array)
```typescript
const arrayDefinition1: number[] = [1,2,3]
const arrayDefinition2: Array<number> = [1,2,3]
```
* Tuple (a fixed number of values with their types defined)
```ts
const tuple: [number, string] = [1,"a"]
//first element of the tuple must be a number and the second element must be a string and tuple.length === 2
```
* null
```typescript
const nullish: null = null
```
The ! operator in TypeScript is used to indicate that a property or a variable is of the non-nullable type.

By default, TypeScript considers all types to be nullable, meaning that a property or a variable can have a value of null or undefined. This can cause unexpected behavior in your code, especially if you are trying to access a property of an object that doesn't exist.

The ! operator is used to tell TypeScript that a property or a variable is not null or undefined, even though it might appear that way in the code. This allows TypeScript to skip the type checking for null and undefined, and consider the property or variable to have a non-nullable type.

For example, consider the following code:
```ts
let user: string | null;

console.log(user.length);  // TypeScript error: Object is possibly 'null'
```

In this code, we define a variable user of type string | null, meaning that it can be either a string or null. When we try to access the length property of user, TypeScript raises an error because the user variable might be null and the length property doesn't exist for null.

To fix this, we can use the ! operator to indicate that the user variable is non-nullable:

```ts
let user: string | null;

console.log(user!.length);  // No TypeScript error
```
With the ! operator, TypeScript knows that the user variable is not null, and allows us to access its properties without raising an error.

Note that using the ! operator should be used with caution, as it can make your code more prone to runtime errors. It's generally better to use type assertions or non-null assertions to indicate that a property or a variable is non-nullable, as they are less prone to bugs and easier to understand.

* undefined
```typescript
const undf: undefined = undefined
```
* Functions (they are defined like array function syntax. You might need the void keyword for functions that do no return a value)
```ts
const sum: (arg1: number, arg2: number) => number = (arg1, arg2) => {return arg1 + arg2};
const voidExammple = () => void = () => console.log("hello");
```
* Object (please define them with either interface or type)
```ts
const person: { name: string; age: number } = {name: "can", age: 21};

//Interface Example
interface Person { name: string; age: number } 
const person: Person = {name: "can", age: 21};

//Type Example
type Person = { name: string; age: number } 
const person: Person = {name: "can", age: 21};
```

## Advanced types
* Constants<br/>
If you do not give the type on the assignment the typescript will infer the type as the constant literal value
```ts
const a = 26;
console.log(typeof a === "number") //prints false
console.log(typeof a === 26) //prints true
```
In order to lock the value of the variable you can use typecasting
### Typecasting
In ts, typecasting is done by `as` keyword. You can also lock the value to the literal value by `as const`.
```ts
const a = 26 as number
const a = :number = 26 as const 
console.log(typeof a) //prints 26 not number!
//This will mostly be used in objects. In ts, object types an their equivalent objects are not equal hence we will use typecasting to prevent compile errors.

interface Person { name: string; age: number } 
const person1: Person = {name: "can", age: 21};
const person2: { name: string; age: number } = {name: "can", age: 21};
console.log(typeof person1 === typeof person2) //this will be false but this can be avoided with doing typecasting

const person3 = {name: "can", age: 21} as Person;
console.log(typeof person1 === typeof person3) //true



```
* Union (union means the type of the variable is one of the given types given in the union set. These types are separated by | operator.)
```ts
const booleanOrNumber: number | boolean = true;
```
* Generics<br/>
Generics provide variables to types. A common example is an array. An array without generics could contain anything. An array with generics can describe the values that the array contains. Similar to the generic classes that we have learned in CS101 and CS102. 
```ts
type StringArray = Array<string>;
type NumberArray = Array<number>;
type ObjectWithNameArray = Array<{ name: string }>;
```
* Interface
```ts
interface Example {
 prop1: number;
 prop2: number;
}
```
* type (can be used to define aliases)
```ts
type stringOrNumber = number | string;
```
* any
<br/>any will make ts compiler ignore this value and force it to not yield an error.<br/>
use any for third party libraries and if it will be too exhausting to provide a type for an interface.<br/> 
```ts
const axiosResponse: any = axios.get(...)
```
## Typescript with React Native

After learning the previous steps, ts with react is easy. Only 2 things are changing from jsx -> tsx
 ### 1. Provide interface types for props to components
Here is an example of a TypeScript component in React using an interface for the props:
```ts
interface Props {
  message: string;
  name: string;
}

const Hello: React.FC<Props> = ({ message, name }) => {
  return (
    <div>
      <p>{message}</p>
      <p>My name is {name}</p>
    </div>
  );
};

```
In this example, we define an interface Props with two properties message and name, both of type string. Then, we create a functional component Hello that takes in the props message and name and returns a div with two paragraphs displaying the values of the props.

By using the React.FC type, we are able to specify the type of the props the component takes in using the angle brackets <Props>. This way, TypeScript will check if the props passed to the component match the shape defined in the Props interface and will give us typechecking and better tooling support for our component.

However, sometimes some of the properties are optional. Optional means not required. 

Here is another example of a TypeScript component in React using an interface for the props, with an optional property
```ts
interface Props {
  message: string;
  name: string;
  age?: number;
}

const Hello: React.FC<Props> = ({ message, name, age }) => {
  return (
    <div>
      <p>{message}</p>
      <p>My name is {name}</p>
      {age && <p>I am {age} years old</p>}
    </div>
  );
};
```
In this example, we add an optional property age of type number to the Props interface. Then, in the functional component Hello, we display the age in a paragraph only if it is present, using a conditional rendering pattern with the && operator.

By marking the age property as optional with the ? symbol, we allow the caller of the component to omit this property if they choose to. If they do pass in the age property, TypeScript will make sure it is a number. If they don't pass in the age property, TypeScript will not raise an error and instead allow the component to render without it.

 ### 2. Using Hooks with Generics
In order to obtain type-safety we will use typescript with React Hooks as well. By default, React hooks are generic. The only change that needs to be is to add the state to the `useState`, `useCallback`and `useRef` hook. Here are some examples:

### useState
```ts
const [state, setState] = useState(false);
// `state` is inferred to be a boolean
// `setState` only takes booleans
```

```ts
const [user, setUser] = useState<User | null>(null);

// later...
setUser(newUser);
```

```ts
const [user, setUser] = useState<User>({} as User);

// later...
setUser(newUser);
```

### useCallback
```ts
const memoizedCallback = useCallback(
  (param1: string, param2: number) => {
    console.log(param1, param2)
    return { ok: true }
  },
  [...],
);
/**
 * VSCode will show the following type:
 * const memoizedCallback:
 *  (param1: string, param2: number) => { ok: boolean }
 */
```
### useRef
```ts
function Foo() {
  // - If possible, prefer as specific as possible. For example, HTMLDivElement
  //   is better than HTMLElement and way better than Element.
  // - Technical-wise, this returns RefObject<HTMLDivElement>
  const divRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Note that ref.current may be null. This is expected, because you may
    // conditionally render the ref-ed element, or you may forgot to assign it
    if (!divRef.current) throw Error("divRef is not assigned");

    // Now divRef.current is sure to be HTMLDivElement
    doSomethingWith(divRef.current);
  });

  // Give the ref to an element so React can manage it for you
  return <div ref={divRef}>etc</div>;
}
```

### Important Note
On events, it is enough to assign any type as we only use it once. If you want, you can always check the official ts documentation and assign the necessary type however, any would be sufficient.
```ts
const Example = () => {
return <Pressable onPress={(e: any)=> console.log(e.target.value)}
}


