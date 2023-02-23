The `Render` component is used to render a part of the view's HTML while filling in the gaps using [proxies](Proxy).

## Example

```jsx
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

The `Render` component has two functions:
- Process the [proxies](Proxy) passed to it as children.
- Render the HTML from the React context using those proxies.

`Proxy` is the only type of an element that can appear inside `Render`. Using anything else will result in an error.

## Pick up after Proxy

The view component is not the only one that provides HTML for `Render`. Every proxy does so as well, providing the content that the Proxy has replaced.

```jsx
import { IndexView, indexSock as sock, Render, Proxy } from "views";

export function Index() {
  return (
    <IndexView>
      <Render>
        /* Override the content of sock.navbar with <Navbar/>
         * while storing the original content in a React context.
         */
        <Proxy sock={sock.navbar} element={<Navbar />} />
      </Render>
    </IndexView>
  );
}

function Navbar() {
  return (
    /* Retrieve the original content of <div af-sock="navbar">
     * from a React context and render it.
     */
    <Render>
      <Proxy sock={sock.navbar.home} merge>
        <Link to="/" />
      </Proxy>
    </Render>
  );
}
```

## Proxy resolution

`Render` can contain proxies for any socket element in the HTML that it renders, at any depth.

```jsx
export function Navbar() {
  return (
    <Render>
      <Proxy sock={sock.home} merge><Link to="/" /></Proxy>
      <Proxy sock={sock.user.profile.picture} merge>
        <img src={pictureUrl} />
      </Proxy>
    </Render>
  );
}
```

## Intermediary `Render`

With the ability to provide proxies for elements deeper in the tree, it's sometimes useful to create an intermediary `Render` block that specifies proxies but doesn't render the HTML yet. The `element` prop allows that.

```jsx
export function NavbarWithX() {
  const [x, setX] = useState(0);
  return (
    /* This <Render> processes the proxies as usual but then, instead of rendering
     * the HTML, it renders the <Navbar /> component passed via the element prop.
     */
    <Render element={<Navbar />}>
      <Proxy sock={sock.navbar.x} merge>
        <button onClick={() => setX(x + 1)}>{x}</button>
      </Proxy>
    </Render>
  );
}
```

This way, a chain of `Render` blocks can be built, with all of them providing proxies and only the last one actually rendering the content.