### `PaginatedViews`

SwiftUIX offers a port of `UIPageViewController` via `PaginatedViews`.

```swift
/// A view that paginates its children along a given axis.
public struct PaginatedViews<Content: View>: View {
    public init(
        _ pages: [Content],
        axis: Axis = .horizontal,
        pageIndicatorAlignment: Alignment? = nil
    )

    /// Declares the content and behavior of this view.
    public var body: some View { get }
}
```