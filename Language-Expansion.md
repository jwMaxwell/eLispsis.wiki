# Introduction
This language is very simple and remains within the confines of the terminal. This is not optimal for some people who would like to do networking tasks, database management, GUIs, web application development, etc. The beautiful thing about eLispsis is that you have all the tools that you need right at your fingertips. If a user would like the ability to do any of the above, it can be implemented in a fairly straightforward way inside of eLispsis. 

# Expansion
To expand the capabilities of the language, you simply need to become comfortable using **meta symbols**. Meta symbols allow eLispsis to do anything that NodeJS is capable of. Once you are comfortable, you can begin implementing the new features yourself, truly making the language yours along the way.

Let's say you wanted to add file management to the language.

```lisp
(defun readFile (fileName)
  (meta (& "fs.readFileSync(" fileName ", {encoding: "utf8", flag: "r"})")))

(readFile "~/hello-world.txt")
```

In this example, we were able to create a function, which will read a file (in utf8/ascii) and return its contents as a string. If we expand this further, we could then create an entire file IO system.

# Language saftey
`meta` was implemented in a very simple and insecure way. Misusing or not fully understanding `meta` can easily lead to eLispsis failing to function properly. Generally speaking, it is safer to modify the source code as needed, since `meta` is simply a function to inject side-effects into your code. Side-effects are generally seen as a bad thing in the modern world of programming and `meta` is not that different. However, if you are confident in your skills and know-how, `meta` can be a great way to expand the language.

To be as safe as possible when working with `meta` you must know how and where it is implemented in the source code. `meta` is located along with all of the other built-in functions, in an array of arrays. The function is implemented simply by using the NodeJS `eval` function, which interprets NodeJS code. Because all of the code for the language is located in a single file (main.js), any part of the source code can be accessed and modified from within eLispsis. In this way, the language can do anything NodeJS can do, only in a less secure and much more side-effecty way.

