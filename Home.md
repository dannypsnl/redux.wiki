Welcome to the redux wiki!
Redux is a package implement redux in Go.
What is redux? redux is a module help you manage data.
The original use place is in GUI. The old way like MVC, MVVM have a problem.
Who change the data? Can it change and change again(a -> b, b -> a, -> mean change here)?
redux rule they in one. You can only change data by dispatching action to store.
It doesn't instead of MVC or whatever, it's improved them.
Basic example
```go
func counter(state interface{}, act redux.Action) interface{} {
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
    store := redux.NewStore(counter)
}
```
