Okay now that you have your environment properly setup lets start the engine all you have to do is to write Application.Start in your Projects main function something like this:

```
public static void Main(string[] args)
{
    Application.Start("Example Title", new ExampleLevel());
}
```