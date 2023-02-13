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

This will create a view called ListView (using the same name conversion logic as with page slugs for main views) and move the referenced div into it.

Child views are created inside the parent view components and must therefore be accessed as `IndexView.ListView`.

## Using child views

As with main views, a component can be created to customize a child view.

###### react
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
