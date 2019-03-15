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