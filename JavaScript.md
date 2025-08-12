# What is javascript
- JavaScript is a versatile and widely-used ==programming language== that plays a crucial role in ==web== development.
- it enables developers to create interactive and dynamic elements within web pages, enhancing the user experience by adding functionality that responds to user actions.
- JavaScript is primarily executed in web browsers, but it's also used in other environments like server-side scripting(Node.js)
```javascript
let name = "abel";

let whatDoYouWannaBecomeInYourLife = "programmer";

let gender = "male";

let twitterHandle = "my twiter";

console.log(name, whatDoYouWannaBecomeInYourLife, gender, twitterHandle);

let num = 20;

console.log(typeof num);

let num1 = 43;

let num2 = 47;

console.log(num1 + num2);

console.log(num1 - num2);

console.log(num1 * num2);

console.log(num1 / num2);

console.log(num1 % num2);

console.log(num1 ** num2);

  

num1++;

num2--;
```

### Falsy value
- // falsy value

  

// -> false

// -> null

// -> undefined

// -> 0

// -> -0

// -> NaN

// -> '',"",`` ,(empty quotes)

```javascript
let isJsProgrammingLanguage = true;

let isJsHard = false;

let favNum = 20;

console.log(favNum + undefined);

console.log(isJsHard);

console.log(isJsProgrammingLanguage);

console.log(10 === "10"); //false

console.log(10 === 10); //true
```

### strings & Operations
```javascript
  
const firstFavNum = 21;

const secondFavNum = 10;

console.log(firstFavNum > secondFavNum);

console.log(firstFavNum < secondFavNum);

console.log(firstFavNum >= secondFavNum);

console.log(firstFavNum <= secondFavNum);

console.log(firstFavNum === secondFavNum);

console.log(firstFavNum == secondFavNum);

console.log(firstFavNum !== secondFavNum);

  

const firstName = "abel";

const lastName = "abone";

  

const fullName = firstName + " " + lastName;

console.log(fullName);
// append

let firstNamee = "abel ";

const lastNamee = "abone";

  

firstNamee += " is a programmer";

console.log(firstNamee);

  

// Example of using the length property with a string

const exampleString = "Hello, world!";

console.log(exampleString.length); // Output: 13

  

// Example of using the length property with an array

const exampleArray = [1, 2, 3, 4, 5];

console.log(exampleArray.length); // Output: 5

  

console.log(firstNamee.toUpperCase());

console.log(firstNamee.toLowerCase());

  

// slice

console.log(firstNamee.slice(0, 2));

  

// split & join method

console.log(firstNamee.split(" ").join(""));
// Includes

console.log(firstNamee.includes("b"))
// trim

  

let text = "   Hello, world!   ";

console.log(text.trim()); // Output: "Hello, world!"


```

### Type conversion

```javascript
  

// convert string to number

let money = "50  ";

// method 1

money = parseInt(money);

// method 2

money = +money;

// method 3

money = Number(money);

  

console.log(money);

console.log(typeof money);

  

//  convert number to string

  

let money1 = 50;

// method 1

money1 = money1.toString();

  

console.log(money1);

console.log(typeof money1);

  

// convert string to decimal

  

let birr = "50.57";

birr = parseFloat(birr);

console.log(birr);

console.log(typeof birr);
```

### Conditional Statements

```javascript
let a = 39;

let b = 20;

if (a > b) {

  console.log("a is greater than b"); // a is greater than b

}

  

let time = 10;

let greetings;

  

if (time < 10) {

  greetings = "Good morning";

  console.log(greetings);

} else if (time < 20) {

  greetings = "Good day";

  console.log(greetings);

} else {

  greetings = "Good evening";

  console.log(greetings);

}

  

let password = 5;

  

if (password === 8) {

  console.log("welcome");

} else if (password <= 8) {

  console.log("password is too short");

} else if (password >= 8) {

  console.log("password is too long");

} else {

  console.log("password is empty");

}
```

### switch statements

```javascript
  

let x = 1;

let text;

switch (x) {

  case 0:

    text = "off";

    console.log(text);

    break;

  

  case 1:

    text = "on";

    console.log(text);

  

    break;

  default:

    text = "no value found";

    console.log(text);

}

  

// exercise

  

let fruit = "apple";

switch (fruit) {

  case "banana":

    console.log("banana is good");

    break;

  case "orange":

    console.log("I am not a fan of orange");

    break;

  case "apple":

    console.log("how you like them apples");

    break;

  default:

    console.log("I have never heard of that fruit");

}
```


### for loop

```javascript
for (let i = 0; i <= 12; i++) {

 console.log("hello", i);

 }

for (let idx = 0; idx < 5; idx++) {

  console.log("--Outer loop--", idx);

  for (let j = 0; j < 9; j++) {

    console.log("--Inner loop--", j);

  }

}
```

### while loop

```javascript
// while loop

  

let i = 1;

  

while (i <= 5) {

  console.log("hello world", i);

  i++;

}

  

// exercise

  

let age = 10;

  

while (age <= 100) {

  console.log("abel", age);

  age++;

}
```

### do while loop

```javascript
// do while loop

  

let b = 1;

do {

  console.log("hello world", b);

  b++

} while (b <= 5);

  

// exercise

let c = 20;

do {

  console.log("abebe",c);

  c++

} while (c <= 400);
```

## Logical operators

1. Logical AND(&&)
- TRUE if both operands /Boolean values are true, else evaluate false.
2. Logical OR(||)
- TRUE if either of the operands /Boolean value is true. evaluates to false if both are false.
3. Logical NOT(!)
- TRUE if the operands is false and vice-versa.

```javascript
const a = true;

const b = false;

const e = 4;

console.log(e > 2 && e < 2); // false

console.log(a && b);

console.log(a || b);

console.log(b || b);

console.log(e > 2 || e < 2);

console.log(a !== b);

console.log(!a);

console.log(!b);

  

let password = "abel-webdev";

  

if (password.length >= 8 && password.includes("web")) {

  console.log("valid password");

} else {

  console.log("invalid password");

}
```


## Arrays


| method     | description                                                                             |     |
| ---------- | --------------------------------------------------------------------------------------- | --- |
| concat()   | joins two or more arrays and returns a result                                           |     |
| includes() | checks if an array contains a specified element.                                        |     |
| push()     | adds a new element to the end of an array and returned the new length of an array       |     |
| unshift()  | adds a new element to the beginnings of an array and returns the new length of an array |     |
| pop()      | removes the last element of an array and returns the removed element                    |     |
| shift()    | removes the first element of an array and returns the removed element                   |     |
| sort()     | sorts the elements alphabetically in strings and in ascending order                     |     |
| slice()    | selects the part of an array and returns the new array                                  |     |
| splice()   | removes or replaces existing elements and/or adds new elements                          |     |
```javascript
let favSingers = ["abel", "abebe", "alemu"];

console.log(favSingers[0]);

let favNumbers = [2, 5, 6, 7];

let mixedArr = ["adil", ["solomon"], 42, true];

console.log(mixedArr[0]);

console.log(mixedArr[1][0]);

console.log(mixedArr[2]);

console.log(mixedArr[3]);

  

const fruits = ["mango", "orange", "banana"];

fruits.push("apple");

console.log(fruits);

fruits.pop();

console.log(fruits);

fruits.shift();

console.log(fruits);

fruits.unshift("avocado");

console.log(fruits);

  

const fruitss = ["apple", "mango", "banana"];

const moreFruits = ["strawberries", "pineappke", "grapefruit"];

const totalFruits = fruitss.concat(moreFruits)

console.log(totalFruits)

const example = [{id:2}]

console.log(example);
  

// exercise

  

const favStrings = ["abebe", "abel", "nati"];

console.log(favStrings[0]);

const favNumbers = [321, 32, 42, 34];

console.log(favNumbers)

const mixedArr = ["abel", ["beso"], 12, true];

const namee = mixedArr[0];

const other = mixedArr[[1][0]];

const num = mixedArr[2];

const boolean = mixedArr[3];

console.log(namee, other, num, boolean);
```
