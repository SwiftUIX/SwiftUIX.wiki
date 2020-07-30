This is the documentation for `GeometryReader`: 
>A container view that defines its content as a function of **its own size** and coordinate space.

This is the documentation for `IntrinsicGeometryReader`
>A container view that recursively defines its content as a function of **the content's size** and coordinate space.

`IntrinsicGeometryReader` is a `GeometryReader` that reads the _content's_ size, and not the parent container's size.

For example, the following code:

```swift
struct ContentView: View {
    var body: some View {
        IntrinsicGeometryReader { geometry in
            ZStack {
                Rectangle()
                    .fill(Color.yellow)
                    .frame(width: 250, height: 250)
                
                Text(String(describing: geometry.size))
            }
        }
    }
}
```

Will result in a yellow square with the text "(250.0, 250.0)" in the center. `GeometryReader`, on the other hand, would print the bounds of the enclosing container - the entire screen's bounds in this case. 