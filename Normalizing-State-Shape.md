[Normalizing State Shape](https://redux.js.org/recipes/structuring-reducers/normalizing-state-shape)

### Reasons to be concerned about storing denormalized data into Redux:

> When a piece of data is duplicated in several places, it becomes harder to make sure that it is updated appropriately.
>
> Nested data means that the corresponding reducer logic has to be more nested and therefore more complex. In particular, trying to update a deeply nested field can become very ugly very fast.
>
> Since immutable data updates require all ancestors in the state tree to be copied and updated as well, and new object references will cause connected UI components to re-render, an update to a deeply nested data object could force totally unrelated UI components to re-render even if the data they're displaying hasn't actually changed.

### The basic concepts of normalizing data are:

> Each type of data gets its own "table" in the state.
>
> Each "data table" should store the individual items in an object, with the IDs of the items as keys and the items themselves as the values.
>
> Any references to individual items should be done by storing the item's ID.
>
> Arrays of IDs should be used to indicate ordering.

### Improvements
> Because each item is only defined in one place, we don't have to try to make changes in multiple places if that item is updated.
>
> The reducer logic doesn't have to deal with deep levels of nesting, so it will probably be much simpler.
> The logic for retrieving or updating a given item is now fairly simple and consistent. Given an item's type and its ID, we can directly look it up in a couple simple steps, without having to dig through other objects to find it.
>
> Since each data type is separated, an update like changing the text of a comment would only require new copies of the "comments > byId > comment" portion of the tree. This will generally mean fewer portions of the UI that need to update because their data has changed. In contrast, updating a comment in the original nested shape would have required updating the comment object, the parent post object, the array of all post objects, and likely have caused all of the Post components and Comment components in the UI to re-render themselves.

### Note
> Note that a normalized state structure generally implies that more components are connected and each component is responsible for looking up its own data, as opposed to a few connected components looking up large amounts of data and passing all that data downwards. As it turns out, having connected parent components simply pass item IDs to connected children is a good pattern for optimizing UI performance in a React Redux application, so keeping state normalized plays a key role in improving performance.

https://stackoverflow.com/questions/37264415/how-to-optimize-small-updates-to-props-of-nested-component-in-react-redux

### Normalizing Nested Data
[normalizr](https://github.com/paularmstrong/normalizr)

[normalizr API](https://github.com/paularmstrong/normalizr/blob/master/docs/api.md)

[updating-normalized-data](https://redux.js.org/recipes/structuring-reducers/updating-normalized-data#managing-normalized-data)

https://github.com/reduxjs/redux/tree/master/examples/real-world

https://github.com/gaearon/todos
