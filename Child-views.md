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

Child views are generally meant to be used only at the spot where they were defined.

While in theory the `List` component above could be used elsewhere, it would be like copy&pasting part of the exported page to a different spot - there's no guarantee that the styling or supporting code would work correctly.

A better approach is to use Webflow's "Components" feature and mark a component as a child view. Every instance of the component will then result in a separate view.

A classic example of this is a Navbar, with an instance on every page. Adding `af-view="navbar"` to it would result in several views being generated, something like:

```js
IndexView.NavbarView
AboutView.NavbarView
ContactView.NavbarView
```

These views will be very similar, in particular they will have the same sockets. As such, they could reuse the same logic in React. This can be easily achieved by creating a single React component, `Navbar`, that is using a view provided to it in a prop instead of a hardcoded one.

The page components would then simply pass their respective child view to that component.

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

Hint: when using TypeScript, the type of the view prop could be defined as `typeof IndexView.NavbarView`. TypeScript would then automatically check that the view passed in the prop is really compatible (has the same sockets and child views).