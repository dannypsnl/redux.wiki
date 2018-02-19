First, you have to import "github.com/dannypsnl/redux/action"
```Go
import "github.com/dannypsnl/redux/action"
```
Then you have several ways to create an Action instance.  
First is create by yourself.  
Example:
```Go
store.Dispatch(&action.Action{
    type: "Action_Type",
})
```
With this, have a little bit problem.  
If you trying to insert Argument into this action, you will get an error, because you can't insert anything into an uninitialized map. Reference [here](https://blog.golang.org/go-maps-in-action)  
You can use make(map[string]interface{}) to fixed it. But program became complex & repeated.  

My suggest is using the API of package action.  
```Go
store.Dispatch(
    action.New("Action_Type").
        Arg("author", "dannypsnl").
        Arg("age", 20))
```
It perfectly solved every problem will happen in the first style.  
So my suggestion is to use it.