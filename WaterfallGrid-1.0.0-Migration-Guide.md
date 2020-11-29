This guide is provided in order to ease the transition of existing applications using WaterfallGrid 0.x.x to the latest APIs, as well as explain the design and structure of new and changed functionality.

## Breaking API Changes

### ScrollView

The grid is no longer embedded in a ScrollView at the library level. Wrap `WaterfallGrid` in `ScrollView` if the view needs to be scrollable.

```swift
ScrollView {
  WaterfallGrid(rectangles, content: RectangleView.init)
}
```

**Hide Scroll Indicators**

from:

```swift
WaterfallGrid(rectangles, content: RectangleView.init)
.scrollOptions(showsIndicators: false)
```

to:

```swift
ScrollView(showsIndicators: false) {
  WaterfallGrid(rectangles, content: RectangleView.init)
}
```

**Horizontal Scroll Direction**

from:

```swift
WaterfallGrid(rectangles, content: RectangleView.init)
.scrollOptions(direction: .horizontal)
```

to:

```swift
ScrollView(.horizontal, showsIndicators: false) {
  WaterfallGrid(rectangles, content: RectangleView.init)
  .scrollOptions(direction: .horizontal)
}
```

### Padding

Removed padding option from `gridStyle`, to apply a padding to the grid call SwiftUI `func padding(...) -> some View`.

from:

```swift
WaterfallGrid(rectangles, content: RectangleView.init)
.gridStyle(padding: EdgeInsets(top: 16, leading: 8, bottom: 16, trailing: 8))
```

to:

```swift
WaterfallGrid(rectangles, content: RectangleView.init)
.padding(EdgeInsets(top: 16, leading: 8, bottom: 16, trailing: 8))
```