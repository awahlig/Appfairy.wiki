To access a socket element (an element with `af-sock` attribute) in React in order to modify it, a `<Proxy>` component is used.

Proxies are used to change the content, add attributes and even override the type of the corresponding HTML elements.

###### React
```jsx
<div af-sock={sock.nav}>
  <a af-sock={sock.nav.home}>
    <img af-sock={sock.nav.home.logo} />
  </a>
  <a af-sock={sock.nav.aboutUs}>About</a>
</div>
```

This structure must be preserved - `nav` and `nav.home` proxies need to be added in order to access the `nav.home.logo` proxy.

Elements with no sockets cannot be referred to using a proxy. Such elements are always rendered unchanged.

## Adding attributes

Attributes (other than `af-sock`) added to the proxy are merged with the attributes defined by Webflow to form the final set that is rendered.

Merging means adding new or overriding existing attributes. There's one special case, `className`, which is merged by joining both values.

###### Webflow
```html
<div af-sock="container"
     id="12345"
     title="Container"
     class="w-container"
></div>
```

###### React
```jsx
<div af-sock={sock.container}
     title="Box"
     className="box"
     tabindex="2"
></div>
```

###### Result
```html
<div id="12345"
     title="Box"
     class="w-container box"
     tabindex="2"
></div>
```

## Changing content

Content provided to a proxy replaces the content from Webflow. If no content is provided, the Webflow content is rendered unchanged.

The replacement content is treated as any other JSX and can contain other React components.

Only the content of leaf sockets (elements with no child sockets) can be overridden. Otherwise, the content is a list of child proxies.

###### Webflow
```html
<div af-sock="container"></div>
```

###### React
```jsx
<div af-sock={sock.container}>
  <p>{name}</p>
  <a href={url}>Link</a>
</div>
```

###### Result
```html
<div>
  <p>GitHub</p>
  <a href="https://github.com">Link</a>
</div>
```

## Overriding the type

So far, the element types (`a`, `div`) used in all proxies have been the same as the types created by Webflow. The type can be freely selected though.

Changing `a` or `div` to another primitive type is rarely useful as you might realize, the real power comes from using React components instead.

A prime use case is replacing plain links with the `Link` component from [react-router-dom](https://reactrouter.com/en/main/components/link) for linking between views without reloading the page.

###### Webflow
```html
<a af-sock="home" href="#">Home</a>
```

###### React
```jsx
<Link af-sock={sock.home} to="/" />
```

When the view is rendered, the merged attributes and content are passed to the selected component which is then free to render whatever it wants. This works out of the box with many existing components.

Creating a custom component for this gives an even bigger control over how a proxy is rendered as the attributes/content from Webflow can be intercepted and further modified here.

This example intercepts the `data-wait` attribute set by Webflow.

###### Webflow
```html
<input af-sock="submit" type="submit" data-wait="Please wait..." value="Submit" />
```

###### React
```jsx
<SubmitButton af-sock={sock.submit} disabled={true} />
```

###### SubmitButton
```jsx
function SubmitButton(props) {
  const { value, ...other } = props;
  return <input {...other}
    value={props.disabled ? props["data-wait"] : value} />;
}
```

###### Result
```html
<input type="submit" data-wait="Please wait..." disabled value="Please wait..." />
```

It's important to understand that changing the type of a proxy has no influence on the process of resolving the sockets of a view. Consider this example:

###### Webflow
```html
<div af-sock="nav">
  <a af-sock="home">Home</a>
  <a href="https://github.com">GitHub</a>
</div>
```

###### React
```jsx
<MyContainer af-sock={sock.nav}>
  <a af-sock={sock.nav.home} href="/" />
</MyContainer>
```

The fact that the `div` has been replaced with `MyContainer` doesn't change the fact that the `nav.home` proxy needs to be specified inside the `nav` proxy.

The entire proxy tree of the current view needs to be resolved and merged before the result is handed off back to React so it can render any components contained within.

When `MyContainer` is eventually rendered, its `props.children` will contain the resolved element tree (including both the `home` link and the GitHub link that didn't have a socket).

If instead you'd like to move child proxies like `nav.home` into `MyContainer`, you'd need to turn the container `div` into a [child view](Child-views) by replacing `af-sock="nav"` with `af-view="nav"`.

## Repeat modes

By default, the following rules apply:

- Socket elements with missing proxies are rendered unchanged.
- Adding more than one proxy for a single socket results in an error.

While a good fallback, this behavior is unwanted in certain cases, like implementing a dynamic list of elements or making part of the view conditional. Repeat modes make those possible.

To set a different repeat mode, add an `af-repeat=` attribute to the socket element in Webflow.

The possible values are:

Attribute|No proxy|One proxy|More than one proxy
-|-|-|-
default|render unchanged|merge proxy|error
`af-repeat=?`|skip|merge proxy|error
`af-repeat=*`|skip|merge proxy|merge proxies
`af-repeat=+`|render unchanged|merge proxy|merge proxies
`af-repeat=!`|error|merge proxy|error

More detailed explanations:

Value|Explanation
-|-
render unchanged|Render the element as it was defined in Webflow.
merge proxy|Customize the element from Webflow using the provided proxy.
merge proxies|Customize the element from Webflow using each provided proxy and output them as siblings.
skip|Don't include the element or any of its children in the output at all.
error|Throw a runtime error.

### Example: Display a heading with username only when a user is logged in

###### Webflow
```html
<div>
  <h1 af-sock="title"
      af-repeat="?">Foo</h1>
</div>
```

###### React
```jsx
<IndexView>
  {loggedIn &&
    <h1 af-sock={sock.title}>{username}</h1>
  }
</IndexView>
```

###### Result when `loggedIn = false`
```html
<div>
</div>
```

### Example: Render a list of items

###### Webflow
```html
<div>
  <h1 af-sock="item"
      af-repeat="*">Foo</h1>
</div>
```

###### React
```jsx
<IndexView>
  {titles.map((title, i) =>
    <h1 af-sock={sock.item} key={i}>{title}</h1>)}
</IndexView>
```

###### Result when `titles = ["Foo", "Bar", "Baz"]`
```html
<div>
  <h1>Foo</div>
  <h1>Bar</div>
  <h1>Baz</div>
</div>
```
