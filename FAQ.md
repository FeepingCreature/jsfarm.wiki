# Common Questions

## What is JSFarm?

JSFarm is a tool that lets you connect computers together and share image rendering tasks between them. It is based on Javascript and runs entirely in your browser, meaning no installation is required. When you connect to the network, your browser will dedicate two background threads (by default) to rendering tasks, which will be made available to you and other users in the network.

## Why Browsers?

Why not a native client? Two things. First, by running in HTML, JSFarm can take advantage of a rich ecosystem of Javascript libraries, as well as networking infrastructure to connect to peers even past firewalls.

Second, installing a program takes trust and effort. Clicking a button and then letting a webpage idle in the background demands much less commitment. The default number of two background threads has been chosen to make sure that regular browsing is not impacted by background work.

## Isn't Javascript slow?

JSFarm utilizes the "asm.js" feature, which simplifies Javascript to the point where it can be easily compiled to highly efficient code. In practice, asm.js is only about two to five times slower than native code.

## Wait, letting other people run code in my browser? Isn't this very unsafe?

There are multiple layers of isolation.

The code that other people send you comes in the form of a dedicated language called Renderlisp, which is compiled down to asm.js and executed on a background thread. Other peers do not have the ability to directly determine the Javascript code that you run. Furthermore, asm.js is largely immune to buffer overflows and similar attack vectors that plague native code. Beyond that, the background thread cannot allocate new memory or block the site, so executing a denial of service attack would be hard.

To execute an attack, a malicious peer would have to find a hole in the Renderlisp compiler, then find a hole in the asm.js runtime model, then find a hole in the WebWorker isolation, and then find a hole in the browser's own sandbox. I consider that a remote risk.

## Why Lisp?

Making the scene language a Lisp derivate made it very easy to get started. Even now, the Renderlisp parser is only about two pages long. Furthermore, macros are nice. :)
