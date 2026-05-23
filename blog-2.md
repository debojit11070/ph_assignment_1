# Unlocking Reusability with Generics in TypeScript

## Introduction

Imagine writing a function that works with arrays of numbers. Now write another for strings. Then another for objects. You'd be repeating the same logic over and over with only the type changing. This is where **Generics** become your superpower. Generics allow you to build components and functions that remain strictly typed regardless of the data structures passed in, eliminating code duplication while maintaining complete type safety. In this blog, we'll explore how generics transform your TypeScript code into flexible, reusable, and type-safe solutions.

## What Are Generics?

Generics are a way to create functions, classes, and interfaces that work with **any type** while maintaining type safety. Instead of writing `any`, you use a type variable (usually `T` or similar) as a placeholder.

```typescript
// Without generics - loses type information
function getFirstElement(arr: any[]): any {
  return arr[0];
}

const num = getFirstElement([1, 2, 3]); // Type is 'any'

// With generics - preserves type information
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}

const num = getFirstElement([1, 2, 3]); // Type is 'number'
const str = getFirstElement(["a", "b"]); // Type is 'string'
```

Notice how with generics, TypeScript **infers** the correct type automatically. You get full intellisense and type checking.

## Generic Functions: Building Reusable Logic

Generics shine when you need the same logic for different types:

### Example 1: A Simple Generic Function

```typescript
function wrapInArray<T>(value: T): T[] {
  return [value];
}

wrapInArray(42);           // Type: number[]
wrapInArray("hello");      // Type: string[]
wrapInArray({ id: 1 });    // Type: { id: number }[]
```

### Example 2: Working with Multiple Type Variables

```typescript
function merge<T, U>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 } as T & U;
}

const person = { name: "Alice" };
const status = { isActive: true };
const combined = merge(person, status);
// Type: { name: string; isActive: boolean }
console.log(combined); // { name: "Alice", isActive: true }
```

### Example 3: Conditional Logic with Generics

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "John", age: 30 };
const name = getProperty(user, "name");   // Type: string ✓
const age = getProperty(user, "age");     // Type: number ✓
// getProperty(user, "email");            // Error! 'email' doesn't exist
```

Notice the `K extends keyof T` constraint. This ensures the key actually exists on the object—powerful type safety!

## Generic Constraints: Controlling Type Variables

Sometimes you want to restrict what types can be passed into a generic:

```typescript
// Constraint 1: Must be an object with 'length' property
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength("hello");        // ✓ 5 (string has length)
getLength([1, 2, 3]);      // ✓ 3 (array has length)
getLength({ length: 10 }); // ✓ 10 (object has length)
// getLength(42);           // ✗ Error: number doesn't have length

// Constraint 2: Must extend a specific class
class BaseEntity {
  id: number = 0;
}

function createInstance<T extends BaseEntity>(cls: new () => T): T {
  return new cls();
}

class User extends BaseEntity {
  name: string = "";
}

const user = createInstance(User); // ✓ Works
// createInstance(String);         // ✗ Error: String doesn't extend BaseEntity
```

## Generic Classes: Reusable Data Structures

Generics aren't just for functions—they transform class designs:

```typescript
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }
}

// Usage with numbers
const numStack = new Stack<number>();
numStack.push(1);
numStack.push(2);
console.log(numStack.pop()); // 2 (type: number | undefined)

// Usage with strings
const strStack = new Stack<string>();
strStack.push("hello");
strStack.push("world");
console.log(strStack.pop()); // "world" (type: string | undefined)
```

Both stacks use identical logic, but are completely type-safe for their respective types!

## Generic Interfaces: Flexible Contracts

```typescript
interface Repository<T> {
  save(item: T): void;
  findById(id: number): T | undefined;
  findAll(): T[];
}

interface User {
  id: number;
  name: string;
}

class UserRepository implements Repository<User> {
  private users: User[] = [];

  save(user: User): void {
    this.users.push(user);
  }

  findById(id: number): User | undefined {
    return this.users.find(u => u.id === id);
  }

  findAll(): User[] {
    return this.users;
  }
}

// Same interface works for any type
interface Product {
  id: number;
  name: string;
  price: number;
}

class ProductRepository implements Repository<Product> {
  private products: Product[] = [];

  save(product: Product): void {
    this.products.push(product);
  }

  findById(id: number): Product | undefined {
    return this.products.find(p => p.id === id);
  }

  findAll(): Product[] {
    return this.products;
  }
}
```

One interface, infinite implementations—all type-safe.

## Real-World Example: Generic API Handler

```typescript
async function fetchData<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`Failed to fetch: ${response.statusText}`);
  }
  return response.json() as T;
}

interface Post {
  id: number;
  title: string;
  body: string;
}

async function getPosts(): Promise<Post[]> {
  return fetchData<Post[]>("https://api.example.com/posts");
}

async function main() {
  const posts = await getPosts(); // Type: Post[]
  posts.forEach(post => {
    console.log(post.title); // Full intellisense!
  });
}
```

## Benefits Recap

1. **Code Reusability:** Write once, use for unlimited types
2. **Type Safety:** No loss of type information unlike `any`
3. **Intellisense:** Full autocomplete and error checking
4. **Maintainability:** Changes in one place affect all uses
5. **Self-Documenting:** Generic signatures show expected types

## Conclusion

Generics are not just a TypeScript feature—they're essential to writing scalable, maintainable code. By allowing functions and classes to work flexibly with any type while preserving strict type safety, generics eliminate the false choice between "reusable" and "type-safe." Master generics, and you'll build components that are adaptable, testable, and a joy to work with. Whether you're building utility functions, data structures, or entire frameworks, generics are your foundation for writing truly professional TypeScript.
