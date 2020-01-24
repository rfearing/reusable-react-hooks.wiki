# How to use each react hook.

- `useIsInView` - Note, ensure you pass the `ref` into your element. `isInView` returns a boolean.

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