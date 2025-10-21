# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

A **function** is like a machine in a factory — it’s a way we can repeatedly take in variables (or boxes) and output something different!

Machines can do many different things in one build; similarly, we can add different blocks to our function to do different things!

---

Check out this example:

```js
function greetMe(name) {
  return 'Hello ' + name
}
console.log(greetMe('baka'))
```

This is an “outdated” method of creating functions (I still use it).  
The more commonly used version looks like this:

```js
const greetMe = (name) => {
  return 'Hello ' + name
}
console.log(greetMe('baka'))
```

This is called an **arrow function**. Notice the `=>`?  
That’s one way you can tell if a function is an arrow function or not.

---

Now let’s compare the syntax for both of them.  
Both functions take in something called a **parameter**  a parameter is like a configuration we set for the function.

On the line where we call the function, we pass in an **argument**.  
An argument can be an expression; in this example, we pass the string expression `'baka'`.  
This sets the parameter `name` of our function.

---

But arrow functions actually have a **superpower**!  
If you’re like me and love single-line functions, arrow functions make this easy we can just get rid of the brackets `{}` and the expression following the arrow gets **implicitly returned**.

```js
const greetMe = (name) => 'Hello ' + name

console.log(greetMe('baka'))
```

This is called an **implicit return**.
