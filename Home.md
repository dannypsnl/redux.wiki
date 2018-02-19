Welcome to the redux-go wiki!<br>
Redux is a package implement redux in Go.<br>
What is redux? redux is a module helps you manage data.<br>
The original use place is in GUI. The old way like MVC, MVVM have a problem.<br>
Who change the data? Can it change and change again(a -> b, b -> a, -> mean change here)?<br>
Redux rule they in one. You can only change data by dispatching action to store.<br>
It doesn't instead of MVC or whatever, it's improved them.<br>
Basic example
```go
import (
    "github.com/dannypsnl/redux/store"
    "github.com/dannypsnl/redux/action"
)

func counter(state interface{}, act action.Action) interface{} {
    if state == nil { return 0 }
    switch act.Type {
    case "INC":
        return state.(int) + 1
    case "DEC":
        return state.(int) - 1
    default:
        return state
    }
}

func main() {
    store := store.New(counter)
    store.GetState("counter") // counter state is 0
    store.Dispatch(action.New("INC"))
    store.GetState("counter") // Now counter state is 1
}
```
