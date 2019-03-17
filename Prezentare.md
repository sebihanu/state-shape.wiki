* Organizare state

https://redux.js.org/faq/organizing-state
1. ce salvez in Redux, ce salvez in state-ul componentei
2. Reguli pentru a stabili ce tipuri de date sa pun in Redux

> Do other parts of the application care about this data?
> Do you need to be able to create further derived data based on this original data?
> Is the same data being used to drive multiple components?
> Is there value to you in being able to restore this state to a given point in time (ie, time travel debugging)?
> Do you want to cache the data (ie, use what's in state if it's already there instead of re-requesting it)?
> Do you want to keep this data consistent while hot-reloading UI components (which may lose their internal state when swapped)?
3. Redux = complexitate. Merita compromisul ?
https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367

4. https://medium.com/react-ecosystem/how-to-handle-state-in-react-6f2d3cd73a0c
> Think of a component library that you want to share across projects, where all the components are self-contained and independent. You really don’t want to have a state container as a dependency here.

[What should I keep in React state](https://twitter.com/dan_abramov/status/749710501916139520/photo/1?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E749710501916139520&ref_url=https%3A%2F%2Fmedium.com%2Fmedia%2F562b6ce2ea57d9c7f8ce74466183acf6%3FpostId%3D6f2d3cd73a0c)

> Is it true that setState( ) is asynchronous? - YES ...
>
> I heard that under certain circumstances calling setState( ) doesn’t trigger a re-render. Which are those circumstances?
>
> When you call setState() within componentWillMount() or componentWillRecieveProps() it won’t trigger any additional re-render. React batches the updates.
>
> When you return false from shouldComponentUpdate(). This way the render() method is completely skipped along with componentWillUpdate() and componentDidUpdate().

5. https://medium.freecodecamp.org/where-do-i-belong-a-guide-to-saving-react-component-data-in-state-store-static-and-this-c49b335e2a00
> But this question is actually too simplistic, because there are also two other ways you can store data for use in a component: static and this.

> The Redux store is great for keeping application state rather than UI state. A perfect example is a user’s login status. Many of your components will need access to this information, and as soon as the login status changes, all of those components (the ones that are rendered, at least) will need to be re-rendered with the updated information.

> Redux is also useful for triggering events for which you need access on multiple components or across multiple routes. An example of this would be a login modal, which can be triggered by a multitude of buttons all across your app. Rather than conditionally rendering a modal in a dozen places, you can conditionally render it at the top-level of your app and use a Redux action to trigger it by changing a value in the store.

> The use case for this is to store values for which a change should not trigger a re-render. For example, sockets are a perfect thing to store on this.

> Static methods and properties are rarely used, and should be used for utility functions that all components of a particular type would need.

6. http://jamesknelson.com/5-types-react-application-state/
7. https://hackernoon.com/shape-your-redux-store-like-your-database-98faa4754fd5

> If you’re storing some data where each item has an id, you could shape your store as an Object or as an Array of Objects.
> Array of flat objects [{values}]:
> This is the most common one by far that I’ve seen. It makes iteration easy and you can store your data in a particular order, but you cant access a specific item by id or name without iterating and filtering

> Object keyed on id {id: {values}}:
> This gives you fast O(1) access to each item, but you cant easily access the id of a given item while you’re iterating using Object.values()

> Structure it like a database of rows indexed by id
> On our journey implementing a large redux app at Monadical, we stumbled upon a different approach that gives us the benefit of both easy iteration with Object.values(state.categories), and fast O(1) access to individual items:

> Further reading ...

Discutii:

[#1385: What are the disadvantages of storing all your state in a single immutable atom?](https://github.com/reduxjs/redux/issues/1385#issuecomment-182662009)