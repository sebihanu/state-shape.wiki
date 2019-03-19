[Normalizing State Shape](https://redux.js.org/recipes/structuring-reducers/normalizing-state-shape)

> When a piece of data is duplicated in several places, it becomes harder to make sure that it is updated appropriately.
>
> Nested data means that the corresponding reducer logic has to be more nested and therefore more complex. In particular, trying to update a deeply nested field can become very ugly very fast.
>
> Since immutable data updates require all ancestors in the state tree to be copied and updated as well, and new object references will cause connected UI components to re-render, an update to a deeply nested data object could force totally unrelated UI components to re-render even if the data they're displaying hasn't actually changed.


The basic concepts of normalizing data are:

* Each type of data gets its own "table" in the state.
* Each "data table" should store the individual items in an object, with the IDs of the items as keys and the items themselves as the values.
* Any references to individual items should be done by storing the item's ID.
* Arrays of IDs should be used to indicate ordering.

> Note that a normalized state structure generally implies that more components are connected and each component is responsible for looking up its own data, as opposed to a few connected components looking up large amounts of data and passing all that data downwards. As it turns out, having connected parent components simply pass item IDs to connected children is a good pattern for optimizing UI performance in a React Redux application, so keeping state normalized plays a key role in improving performance.

https://stackoverflow.com/questions/37264415/how-to-optimize-small-updates-to-props-of-nested-component-in-react-redux

[normalizr](https://github.com/paularmstrong/normalizr)

[normalizr API](https://github.com/paularmstrong/normalizr/blob/master/docs/api.md)

[updating-normalized-data](https://redux.js.org/recipes/structuring-reducers/updating-normalized-data#managing-normalized-data)

https://github.com/reduxjs/redux/tree/master/examples/real-world
https://github.com/gaearon/todos
