### Don't use lambda in v1

Because local variable function work will out of your expected.
```go
func TestA(t *testing.T) {
    load := // A redcucer
    store := store.New(load) // sorry, it's func1, interesting, right?
}
```

### When you meet DeadLock with redux-go

You should check those function you Subscribe, make sure they didn't call Dispatch or Subscribe in its body.

### Purpose of v2

In v2, there will contain some changes.

Of course, the core concept is the same, but more safety in this version.

In v2, you don't need to fall back to the state with type `interface{}`, but the model you want.

The first example still using the counter:

```go
func counter(state int, action string) int {
    switch action {
    case "INC":
        return state + 1
    case "DEC":
        return state - 1
    default:
        return state
    }
}

func main() {
    store.New(counter)
    store.Dispatch("INC")
    store.GetState(counter)
}
```

Ha, hold on, the action is a string? Yp, in v2, you don't need to have action creator now since we accept any type now. Ya, haha, now we have both type safe with `redux-go2`! Not just state, but action!!!

About rematch & middleware, of course, will still exist. But you have to wait a few weeks. Be fun!!!