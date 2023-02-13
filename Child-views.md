In order to not have the logic for the entire page in a single controller, parts of the page can be extracted into separate views (called child views or sub-views).

This is achieved by adding `af-view="name"` attribute to an element in Webflow.

###### Webflow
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

The spot in the parent view will be marked by a [socket](Sockets-and-proxies) of the same name (`list`).

Child views are created inside the parent view components and are accessed using `IndexView.ListView`.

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

The socket in the parent is then used to attach this component to the parent.

###### React
```jsx
function Index() {
  return (
    <IndexView>
      <List af-sock={sock.list} />
    </IndexView>
  );
}
```

Props and children are passed to the child component as-is. No further processing is done.
