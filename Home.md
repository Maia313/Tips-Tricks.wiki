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


```css
.grid {
  display: flex;
  height: 100%;
  max-width: 920px;
  margin: 0 auto;
  z-index: 1;
  
}

.column {
  height: 1000px;
  flex: 1;
  flex-shrink: 0;
  background: rgba(253, 210, 203, 0.747);
  z-index: 1;
}

.gutter {
  height: 100%;
  width: 8px;
  background: rgb(248, 248, 248);
  flex-grow: 0;
  flex-shrink: 0;
}

.horizontal {
  color: white;
  background: linear-gradient(
    to bottom,
    rgba(209, 247, 161, 0.801),
    rgba(209, 247, 161, 0.801) 50%,
    rgba(134, 132, 132, 0.74) 50%,
    rgba(134, 132, 132, 0.74)
  );
  opacity: 0.4;
  height: 1000px;
  width: 100%;
  z-index: -1;
  position: absolute;
  left: 0px;
  top: 0px;
  background-size: 10% 8px;
} 

.dev-button {
  z-index: 1;
  position: absolute;
  left: 10px;
  top: 10px;
}

.v-button {
  z-index: 1;
  position: absolute;
  left: 60px;
  top: 10px;
}

.h-button {
  z-index: 1;
  position: absolute;
  left: 100px;
  top: 10px;
}
```
