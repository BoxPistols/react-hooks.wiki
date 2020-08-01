# Props -> change to hooks

## Basic Props / use this

```jsx
import React, { Component } from "react"
class Counter extends Component {
  constructor(props){
    super(props)
    this.state = {
      count: 0
    }
  }
  inc = () =>{
      this.setState({
      count: this.state.count + 1
    })
  }
  render() {
      return (
        <>
          <h1>count</h1>
          <p>{this.state.count}</p>
          <button onClick={this.inc}>Add</button>
        </>
      ) }
}

export default Counter
```

## use Hooks

```jsx
import React, { useState } from "react"

function CounterHooks() {
  const [count, setCount] = useState(0)

  const incHook = () =>{
    setCount(count + 1)
  }

  return (
    <>
      <h1>CounterHooks</h1>
      <p>{count}</p>
      <button onClick={incHook}>Add</button>
    </>
  )}

export default CounterHooks
```