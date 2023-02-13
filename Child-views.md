By default, every migrated page is a single, monolithic view. As the complexity and number of sockets grow, parts of a view can be split off into child views.

This is achieved by adding `af-view="name"` attribute to an element in Webflow.

###### Webflow (index)
```html
<div>
  <div af-view="list">
    <div af-sock="item"
         af-repeat="*">
      <h1 af-sock="title"></h1>
    </div>
  </div>
</div>
```

This will create a view called `ListView` (using the same name conversion logic as with page slugs for main views) and move the referenced `div` into it.

The spot in the parent view where the `div` was, will be marked by a [socket](Sockets-and-proxies). The name from `af-view` attribute is used for the socket, unless a different name is specified using `af-sock`.

Since child views can be nested inside other child views, they are created inside the parent view component (`IndexView.ListView` in this case).

## Using child views

As with main views, create a component to render and customize a child view.

###### React
```jsx
function List(props) {
  const sock = IndexView.ListView.sock;
  return (
    <IndexView.ListView>
      {props.items.map((title, i) =>
        <div af-sock={sock.item} key={i}>
          <h1 af-sock={sock.item.title}>{title}</h1>
        </div>
    </IndexView.ListView>
  );
}
```

The socket in the parent view is then used to attach this component there using a proxy. This is also a good place to pass additional props with data down to the child component.

###### React
```jsx
function Index() {
  const items = ["Foo", "Bar", "Baz"];
  return (
    <IndexView>
      <List af-sock={sock.list} items={items} />
    </IndexView>
  );
}
```

## Reusable logic

Because `List` always uses `IndexView.ListView` internally, it can only be used with that one proxy in `Index`.

With Webflow's components feature, which enables parts of the UI to be easily reused, we'd want to reuse the same logic for all instances of the Webflow component.

This can be easily achieved by passing the child view in a prop instead of hardcoding it.

A classic example is a navbar component, with an instance on every page. Adding `af-view="navbar"` to it would result in the following views:

```js
IndexView.NavbarView
AboutView.NavbarView
ContactView.NavbarView
```

The page components would then simply need to pass their child view to the `Navbar` component.

###### React
```jsx
function About() {
  return (
    <AboutView>
      <Navbar af-sock={sock.navbar} view={AboutView.NavbarView} />
    </AboutView>
  );
}
```

Hint: when using TypeScript (recommended), the type of the view prop could be defined as `typeof IndexView.NavbarView`. TypeScript would then automatically check during compilation, that the view passed in the prop is really compatible (has the same sockets and child views).