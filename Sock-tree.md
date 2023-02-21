Sock is a tree-like object used as a directory of all [socket](Socket) elements on a page. It's used in combination with [proxies](Proxy).

Usually, the `sock` tree is imported along with the view. In some cases though, you might want to define the tree yourself, for example to create a reusable component for a repeating socket pattern on different pages.

This can be accomplished using `defineSock()`.

###### Navbar.js
```js
import { IndexView, defineSock, Render, Proxy } from "views";

// Define `sock` with the "navbar" namespace.
const sock = defineSock("navbar", {
  // null-s denote leafs
  home: null,
  aboutUs: null,
  user: {
    name: null,
  },
};

export function Navbar() {
  return (
    // Provide Render with the namespace.
    <Render namespace={sock}>
      <Proxy sock={sock.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

The first argument of `defineSock()` is a namespace and can be set to any string.

In order for [Render](Render) to accept this local sock, it needs to be told what namespace it is rendering, using the `namespace` prop. This can be the same string or simply the tree itself.

A page using that component could look like this:

###### Index.js
```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";
import { Navbar } from "./Navbar";

export function Index() {
  return (
    <IndexView>
      <Render>
        <Proxy sock={sock.navbar} element={<Navbar />} />
      </Render>
    </IndexView>
  );
}
```
