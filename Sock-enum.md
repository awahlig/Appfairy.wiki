The sock enum is a tree-like object used as a directory of all [socket](Socket) elements on a page to be used with [proxies](Proxy).

Usually, the `sock` enum is imported along with the view. In some cases though, you might want to define the enum yourself, for example to create a reusable component for a repeating socket pattern on different pages.

This can be accomplished using `defineSock()`.

###### Navbar.js
```js
import { IndexView, defineSock, Render, Proxy } from "views";

const sock = defineSock("navbar", { // namespace here ...
  // null-s denote leafs
  home: null,
  aboutUs: null,
  user: {
    name: null,
  },
};

export function Navbar() {
  return (
    // ... and namespace here
    <Render namespace="navbar">
      <Proxy sock={sock.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

The first argument of `defineSock()` is a namespace and can be set to anything.

In order for [Render](Render) to accept this local sock, it needs to be told what namespace it is rendering, using the `namespace` prop.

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
