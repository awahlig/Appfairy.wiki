The `Render` component is used to render a part of the view's HTML while filling in the gaps using [proxies](Proxy).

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

The `IndexView` [view](View) component itself does not output the HTML of the page. It just stores it in a React context for `Render` to use.

The `Render` component has two tasks:
- Process the [proxies](Proxy) passed to it as children.
- Render the HTML from the React context using those proxies.

`Proxy` is the only type of an element that can appear inside `Render`. Using anything else will result in an error.

## Pick up after Proxy

One of the main ways to compose a page from multiple components is to use `Proxy` to override containers with React components. These components need a way to render the content that they originally replaced. They do that using `Render`.

```js
import { IndexView, indexSock as sock, Render, Proxy } from "views";

export function Index() {
  return (
    <IndexView>
      <Render>
        // Override the content of <div af-sock="navbar"> with <Navbar/>
        // while storing the original content in a React context.
        <Proxy sock={sock.navbar} element={<Navbar />} />
      </Render>
    </IndexView>
  );
}

function Navbar() {
  return (
    // Retrieve the original content of <div af-sock="navbar">
    // from a React context and render it.
    <Render>
      <Proxy sock={sock.navbar.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

Every `Proxy` creates a new React context letting `Render` pick up wherever the `Proxy` left off.

Every `Render` knows its namespace and will only accept proxies that lie inside of this namespace.

## Proxy resolution

When a socket element is about to be rendered, proxies are searched for starting with the innermost `Render` component and continuing toward the root of the view. Once a proxy is found, no further parents are checked.

```jsx
export function Navbar() {
  return (
    <Render>
      <Proxy sock={sock.home} merge><Link to="/" /></Proxy>
      {/* There is no proxy for sock.user with a <Render> in it so the search for sock.user.picture proxy ends up finding it here. */}
      <Proxy sock={sock.user.picture} merge><img src={pictureUrl} /></Proxy>
    </Render>
  );
}

function Index() {
  return (
    <IndexView>
      <Render>
        <Proxy sock={sock.navbar} element={<Navbar />} />
        {/* Navbar doesn't have a proxy for sock.navbar.user.name so this one is used. */}
        <Proxy sock={sock.navbar.user.name} text={username} />
      </Render>
    </IndexView>
  );
}
```

This is further enhanced by the ability to create additional nested `Render` blocks.

```jsx
export function NavbarWithLogout() {
  const click = () => {
    console.log("click");
  };
  return (
    // Processes the proxies as usual but then, instead of rendering the HTMl from the React context, renders <Navbar /> from the element prop.
    <Render element={<Navbar />}>
      <Proxy sock={sock.logout} merge>
        <a onClick={click} />
      </Proxy>
    </Render>
  );
}
```
