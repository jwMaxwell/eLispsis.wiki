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
`meta` was implemented in a very simple and insecure way. Misusing or not fully understanding `meta` can easily lead to eLispsis failing to function properly. 

WIP TODO