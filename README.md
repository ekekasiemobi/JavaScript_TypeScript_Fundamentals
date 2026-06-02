# JavaScript_and_TypeScript_Fundamentals
SBTS week 1 day 1 assignment on JavaScript and TypeScript fundamental


## Section A: Theory Questions

### Programming Fundamentals

#### 1. What is programming, and why is it important in software development?

Programming is the process of writing instructions that tell a computer what to do. These instructions are written using programming languages like JavaScript, Python, or Java.

Programming is important because it helps developers create software, websites, mobile apps, games, automation systems, and many other digital solutions. Without programming, computers would not know how to perform tasks or solve problems.

---

#### 2. Explain the three stages of programming: Think, Write, and Run & Iterate.

1. **Think**
   This stage involves understanding the problem and planning the solution before writing code.

2. **Write**
   In this stage, the programmer writes the actual code using a programming language.

3. **Run & Iterate**
   The code is executed to test if it works correctly. Errors are fixed and improvements are made repeatedly until the program works as expected.

---

#### 3. Why should code be written for humans first and machines second?

Code should be written for humans first because developers often work in teams and may revisit code later. Clean and readable code makes it easier to understand, maintain, debug, and improve.

Computers can execute almost any correctly written code, but humans need readable code to work efficiently.

---

#### 4. What are some real-world problems that programming can solve?

Programming can solve many real-world problems such as:

* Online banking systems
* Hospital management systems
* School portals and e-learning platforms
* Traffic and navigation systems
* Social media applications
* Business automation
* Weather forecasting
* Cybersecurity protection

---

## JavaScript Fundamentals

#### 5. What is JavaScript, and who created it?

JavaScript is a programming language mainly used to make websites interactive and dynamic.

It was created by Brendan Eich in 1995.

---

#### 6. Briefly explain the evolution of JavaScript from 1995 to today.

* **1995:** JavaScript was created for web browsers.
* **1997:** JavaScript became standardized as ECMAScript.
* **2009:** Node.js allowed JavaScript to run outside browsers.
* **2015 (ES6):** Major improvements were added such as let, const, arrow functions, and classes.
* **Today:** JavaScript is used for frontend, backend, mobile apps, desktop apps, and even AI applications.

---

#### 7. List and explain four environments where JavaScript can run.

1. **Web Browsers**
   JavaScript runs inside browsers like Chrome and Firefox to create interactive web pages.

2. **Node.js**
   Allows JavaScript to run on servers and backend systems.

3. **Mobile Applications**
   Frameworks like React Native use JavaScript for mobile app development.

4. **Desktop Applications**
   Tools like Electron allow JavaScript to create desktop software.

---

#### 8. What is ECMAScript?

ECMAScript is the official standard or specification that defines how JavaScript should work.

JavaScript follows the ECMAScript rules and updates.

---

#### 9. What role did Node.js play in JavaScript's growth?

Node.js allowed developers to use JavaScript outside web browsers.

This made JavaScript useful for backend development, APIs, real-time applications, and server-side programming, greatly increasing its popularity.

---

## Variables and Data Types

#### 10. Explain the difference between var, let, and const.

| Keyword | Scope          | Can Reassign? | Can Redeclare? |
| ------- | -------------- | ------------- | -------------- |
| var     | Function scope | Yes           | Yes            |
| let     | Block scope    | Yes           | No             |
| const   | Block scope    | No            | No             |

---

#### 11. Why is const preferred in modern JavaScript?

`const` is preferred because it prevents accidental reassignment of variables, making code safer and easier to maintain.

---

#### 12. Define the following primitive data types.

##### String

A string stores text values.

Example:

```js
let name = "Kassie";
```

##### Number

A number stores numeric values.

Example:

```js
let age = 25;
```

##### Boolean

A boolean stores either `true` or `false`.

Example:

```js
let isLoggedIn = true;
```

##### Null

`null` represents an intentional empty value.

Example:

```js
let result = null;
```

##### Undefined

`undefined` means a variable has been declared but not assigned a value.

Example:

```js
let score;
```

---

#### 13. What does the typeof operator do?

The `typeof` operator checks the data type of a value.

Example:

```js
typeof "Hello"; // string
typeof 10; // number
```

---

#### 14. What are template literals and why are they useful?

Template literals are strings written using backticks `` ` ``, allowing variables and expressions to be inserted easily.

Example:

```js
let name = "Kassie";
console.log(`Hello ${name}`);
```

They are useful because they make strings cleaner and easier to read.

---

## Functions and Control Flow

#### 15. What is a function?

A function is a reusable block of code designed to perform a specific task.

Example:

```js
function greet() {
  console.log("Hello");
}
```

---

#### 16. Compare traditional functions and arrow functions.

| Traditional Function       | Arrow Function                    |
| -------------------------- | --------------------------------- |
| Uses `function` keyword    | Uses `=>` syntax                  |
| Has its own `this` keyword | Inherits `this` from parent scope |
| Longer syntax              | Shorter syntax                    |

Example:

```js
function add(a, b) {
  return a + b;
}
```

```js
const add = (a, b) => a + b;
```

---

#### 17. What are default parameters?

Default parameters allow a function parameter to have a default value if no argument is provided.

Example:

```js
function greet(name = "Kassie") {
  return `Hello ${name}`;
}
```

---

#### 18. Explain the purpose of conditional statements (if, else if, else).

Conditional statements allow programs to make decisions based on conditions.

Example:

```js
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

---

#### 19. What is a loop, and when would you use one?

A loop repeatedly executes code while a condition is true.

Loops are used when performing repetitive tasks like printing numbers or processing lists.

Example:

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

---

## Modern JavaScript

#### 20. What is destructuring?

Destructuring allows values to be extracted from arrays or objects into variables easily.

Example:

```js
const person = { name: "Kassie", age: 20 };
const { name, age } = person;
```

---

#### 21. Explain the spread operator and rest parameter.

##### Spread Operator (`...`)

Expands elements from arrays or objects.

Example:

```js
const nums = [1, 2, 3];
const newNums = [...nums, 4];
```

##### Rest Parameter (`...`)

Collects multiple values into one array.

Example:

```js
function sum(...numbers) {
  return numbers;
}
```

---

#### 22. What problem does optional chaining solve?

Optional chaining prevents errors when accessing properties that may not exist.

Example:

```js
user?.profile?.name
```

Instead of crashing, it safely returns `undefined`.

---

#### 23. What are the advantages of async/await over callbacks?

Advantages include:

* Cleaner and more readable code
* Easier error handling
* Avoids callback nesting ("callback hell")
* Makes asynchronous code look synchronous

---

#### 24. Explain the difference between map() and filter().

| map()                        | filter()                              |
| ---------------------------- | ------------------------------------- |
| Transforms items in an array | Selects items based on a condition    |
| Returns same number of items | Returns fewer or same number of items |

Example:

```js
const nums = [1, 2, 3];

nums.map(num => num * 2);
nums.filter(num => num > 1);
```

---

#### 25. Why are ES6+ features important for modern development?

ES6+ features improve code readability, reduce complexity, and increase developer productivity.

Features like arrow functions, destructuring, classes, modules, async/await, and template literals make JavaScript more powerful and easier to maintain.

---

# Section B: JavaScript Practical Questions

### 1. Create variables to store your name, age, and favorite programming language. Print them using a template literal.

```js
const name = "Kassie";
const age = 25;
const favoriteLanguage = "JavaScript";

console.log(`My name is ${name}, I am ${age} years old, and my favorite programming language is ${favoriteLanguage}.`);
```

---

### 2. Write a program that checks whether a number is positive, negative, or zero.

```js
const number = -5;

if (number > 0) {
  console.log("Positive");
} else if (number < 0) {
  console.log("Negative");
} else {
  console.log("Zero");
}
```

---

### 3. Create a function called greetUser that accepts a name and returns a greeting message.

```js
function greetUser(name) {
  return `Hello, ${name}!`;
}

console.log(greetUser("Kassie"));
```

---

### 4. Write an arrow function that multiplies two numbers.

```js
const multiply = (a, b) => a * b;

console.log(multiply(4, 5));
```

---

### 5. Create a loop that prints numbers from 1 to 20.

```js
for (let i = 1; i <= 20; i++) {
  console.log(i);
}
```
