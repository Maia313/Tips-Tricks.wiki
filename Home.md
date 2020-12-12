Welcome to the Tips-Tricks wiki!

### Add a design grid
```js
import { useState } from 'react'
import './App.css';

const GridColumn = () => <div className="column" ></div>
const GridGutter = () => <div className="gutter" ></div>

const EightColumnGridSystem = () => {
  return (
    <>
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
      <GridGutter />
      <GridColumn />
    </>
  )
}

export const HorizontalGrid = () => (
  <div className="horizontal"></div>
)


function App() {
  const [isDevTools, setDevTools] = useState(false)
  const [isHorizontal, setHorizontal] = useState(false)
  const [isVertical, setVertical] = useState(false)

  return (
    <div>
      <button className="dev-button" onClick={() => setDevTools(!isDevTools)}>dev</button>

      {isDevTools &&
        <>
          <button className="h-button" onClick={() => setHorizontal(!isHorizontal)}>
            H
          </button>
          <button className="v-button" onClick={() => setVertical(!isVertical)}>
            V
          </button>
        </>
      }
      {isDevTools && isHorizontal && <HorizontalGrid />}

      {isDevTools && isVertical && <div className="grid">
        <EightColumnGridSystem />
      </div>}
    </div>
  );
}

export default App;
```
