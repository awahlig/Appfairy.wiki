The `Render` component is used to render a part of the view's HTML while filling in the gaps using [proxies](Proxies).

## Example

###### React
```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";

export function Index() {
  return (
    <IndexView>
      <Render>
        <Proxy sock={sock.title}>My Page</Proxy>
      </Render>
    </IndexView>
  );
}
```

## Function

The `IndexView` component itself does not output the HTML of the page. It just stores it in a React context for other components to use.

The `Render` component has two tasks:
- Process the [proxies](Proxies) passed to it as children.
- Get the HTML from the React context and render it using those proxies.

`Proxy` is the only type of an element that can appear inside `Render`. Using anything else will result in an error.

Never use more than one `Render` as siblings. They will both pull from the same React context and render the same content multiple times. Use multiple [proxies](Proxies) if you'd like to reuse content.

## Pick up after Proxy

A `Proxy` can override the content of an element with a React component. That component can in turn use `Render` again to render the original content of the proxy.

```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";

function Navbar() {
  return (
    // Render retrieves the original content of <div af-sock="navbar">
    // from the context and renders it.
    <Render>
      <Proxy sock={sock.navbar.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}

export function Index() {
  return (
    // Proxy overrides the content of <div af-sock="navbar"> with <Navbar/>
    // while storing the original content in a React context.
    <IndexView>
      <Render>
        <Proxy sock={sock.navbar} element={<Navbar />} />
      </Render>
    </IndexView>
  );
}
```

Every `Proxy` creates a new React context letting `<Render>` pick up wherever the `Proxy` left off.

## Namespace

Usually, the `sock` enum is imported along with the view. In some cases though, you might want to define the enum yourself, for example to create a reusable component for a repeating socket pattern on different pages.

This can be accomplished using `defineSock()`.

###### Navbar.js
```js
import { IndexView, defineSock, Render, Proxy } from "views";

const sock = defineSock("navbar", {
  home: null,
  aboutUs: null,
  user: {
    name: null,
  },
};

export function Navbar() {
  return (
    <Render namespace="navbar"> {/* a new prop */}
      <Proxy sock={sock.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

The sock enums resolve to strings with absolute paths, starting with the first argument of `defineSock()`. In the example above, `sock.user.name` equals to `"navbar.user.name"`.

If instead, the sock was imported via `import { indexSock as sock } from "views";`, then `sock.navbar.user.name` would equal to `"indexSock.navbar.user.name"`. This would bind the `Navbar` component to the `IndexView` and it would be impossible to reuse it on another page.

Creating a local `sock` fixes that issue.

Note: the `null`-s in the tree definition are there just to denote leafs.

In order for `Render` to accept those local paths, it needs to be told what the root namespace it is rendering, using the `namespace="navbar"` prop.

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
