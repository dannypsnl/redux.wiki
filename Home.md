Welcome to the redux-go wiki!<br>
Redux is a package implement redux in Go.<br>
What is redux? redux is a module helps you manage data.<br>
The original use place is in GUI. The old way like MVC, MVVM have a problem.<br>
Who change the data? Can it change and change again(a -> b, b -> a, -> mean change here)?<br>
Redux rule them in one. You can only change data by dispatching action to store.<br>
It doesn't instead of MVC or whatever, it's improved them.<br>
Basic example
```go
import (
    "github.com/dannypsnl/redux/v2/store"
)

func counter(state, payload int) int {
    return state + payload
}

func main() {
    store := store.New(counter)
    store.StateOf(counter) // counter state is 0
    store.Dispatch(10)
    store.StateOf() // Now counter state is 10
}
```
