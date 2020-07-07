SwiftUI currently does not provide a way to round specific corners of a view. SwiftUIX offers a solution for this:

```swift
public struct PartlyRoundedRectangle: Shape {
    public let corners: [RectangleCorner]
    public let cornerRadii: CGFloat

    public init(corners: [RectangleCorner], cornerRadii: CGFloat)
}
```

Usage: 

```swift
struct Foo: View {
    var body: some View {
        PartlyRoundedRectangle(
            corners: [.topLeading, .topTrailing],
            cornerRadii: 13
        )
        .fill(Color.red)
    }
}
```