## Problem

One of the major problems in SwiftUI is the lack of an imperative presentation/navigation API. This makes implementing complex navigation such as deeplinking and dynamic backend-driven user flows nigh extremely difficult, and in some cases downright impossible. This is where `DynamicViewPresenter` comes in.

```swift
/// A type that manages view presentation.
public protocol DynamicViewPresenter: DynamicViewPresentable, EnvironmentProvider, PresentationManager {
    /// The presented item.
    var presented: DynamicViewPresentable? { get }
    
    /// Presents a new item.
    func present(_ item: AnyModalPresentation)
    
    /// Dismisses the currently presented item (if any).
    func dismiss(animated: Bool, completion: (() -> Void)?)
}
```

`DynamicViewPresenter` is the bridge between SwiftUI and imperative AppKit/UIKit presentation APIs. It completely abstracts you away from `UIViewController` and `NSViewController`, while providing almost all of the same functionality in an idiomatic SwiftUI-esque API. 

`DynamicViewPresenter` is available through SwiftUI's `EnvironmentValues`. This syntax may seem familiar to you, because it is styled after `presentationMode` - a similar but much less powerful construct offered by the standard SwiftUI library that allows you to only dismiss the view and/or check whether it is being presented.

## Usage

Here is a simple example of how to present and dismiss a sheet with `DynamicViewPresenter`.

```swift
struct ContentView: View {
    @Environment(\.dynamicViewPresenter) var dynamicViewPresenter
    
    var body: some View {
        Button(action: present) {
            Text("Present")
        }
    }
    
    func present() {
        dynamicViewPresenter!.present(ChildView())
    }
}

struct ChildView: View {
    @Environment(\.dynamicViewPresenter) var dynamicViewPresenter

    var body: some View {
        Button(action: dismiss) {
            Text("Dismiss")
        }
    }
    
    func dismiss() {
        dynamicViewPresenter?.dismissSelf()
    }
}
```

## Frequently Asked Questions

### Why use `dismissSelf()` over `dismiss()`?

You'll notice that in `ChildView.dismiss()` - we call `dismissSelf()` rather than `dismiss()` on the `dynamicViewPresenter`. This is because everytime a presenter presents an item - the item itself gets its very own presenter instance, that in turn allows _it_ to present items. `dismissSelf()` is sugar for `dynamicViewPresenter?.presenter?.dismiss()`. 

### Why is `dynamicViewPresenter` optional?

Why is `dynamicViewPresenter` an `Optional`? This is because there is no way to extract the `UIViewController` from a SwiftUI view, in a vanilla setup. For _all_ of this to work, your app's first view controller _must_ be `CocoaHostingController` (SwiftUIX's custom subclass of `UIHostingController`). 

### Why is my `dynamicViewPresenter` `nil`? 

Note that `dynamicViewPresenter` will **not** be available for sheets presented via the declarative, standard SwiftUI presentation modifiers. This means that any sheets presented via `View.sheet` controlled by a `Binding` will not have a `dynamicViewPresenter` instance attached to them. The reason for this is that SwiftUIX has no way of injecting `CococaHostingController` into the existing sheet API, which is fixed and unoverridable.