# The code and its expected quality

This short guide is language agnostic. It represents personal opinionated best practices.

## Idiomatic code

Every programming language has a different way to do something. Sometimes its through primitive type methods, classic design patterns, structured programming, object-oriented programming, impl blocks, traits, hooks... just to name a few. Using language-specific features makes the code usually way more concise and fast. Programming in an idiomatic way requires extensive knowledge about a programming language. This kind of knowledge is usually obtained by reading the docs and researching better ways to do an operation instead of falling back to a classic pattern automatically.

## Declarative progamming

Favor declarative programming over imperative. The code should describe what happens, not show step-by-step how it happens.

Here is a JavaScript example:

```js
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

for (let i = 0; i < numbers.length; i++) {
  numbers[i] += 42;
}
```

This code takes an array of numbers then loops on each index of the array, takes the number at this index and adds 42 to it. It reads like a recipe.

```js
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

numbers.map((number) => number + 42);
```

This codes takes an array of numbers and maps every number in this array with the number plus 42. This code reads like the recipe title.

The recipe title would be "Add 42 to each number". The step by step process would read exactly like the first code block.

However, readability is not the only advantage. Because there is no procedural iteration through the array, these functional higher-order array methods (map, reduce, filter) produce code that can be distributed across multiple threads hence speeding the code runtime.

For these reasons, favor the declarative programming style.

## Comments

Usually, single line comments are unnecessary. The code should be readable and the naming of the functions/variables should reflect what the code is doing. You should only really comment when you are using a "hack" to go around some API flaws.

Some people call it "self documenting", but I don't agree. Documentation is specific to a language: JSDoc, Doxygen, etc. and generated documentation/hinting. Its a language-specific thing. Every library should have its own extensive documentation and examples.
