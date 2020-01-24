# useIsInView
**Params:**
- `options` - See about the IntersectionObserver options [here](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API#Intersection_observer_options).

**Returns:**
- `[ref, isInView]`
    - ref - ref to your dom element
    - isInView - boolean

**Notes:**
- ensure you pass the `ref` into your element.

```JS
import { useIsInView } from 'reausable-react-hooks';

const Whatever = () => {
  const [ref, isInView] = useIsInView('10px')
  return (
    <div ref={ref}>
      <h3>{isInView ? 'in view' : 'not in view'}</h3>
    </div>
  )
}
```