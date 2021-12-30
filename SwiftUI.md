- https://developer.apple.com/xcode/swiftui/
- https://developer.apple.com/sf-symbols/
- https://developer.apple.com/documentation/swiftui/state-and-data-flow
- https://developer.apple.com/documentation/swiftui/view-layout-and-presentation


1. App
2. Scene
3. View


# 1. App
- https://developer.apple.com/documentation/swiftui/app-structure-and-behavior
- https://developer.apple.com/documentation/swiftui/app
- https://www.vadimbulavin.com/opaque-return-types-and-the-some-keyword-in-swift/

A type that represents the structure and behavior of an app.

# 2. Scene
https://developer.apple.com/documentation/swiftui/scene

* 2.1. WindowGroup
* 2.2. DocumentGroup

## 2.1. WindowGroup
https://developer.apple.com/documentation/swiftui/windowgroup

## 2.2. DocumentGroup
https://developer.apple.com/documentation/swiftui/documentgroup


# 3. View
- https://developer.apple.com/documentation/swiftui/view
- https://developer.apple.com/documentation/swiftui/declaring-a-custom-view

A type that represents a part of your app's interface and provide modifiers that you use to configure views.

```
struct MyView: View {
    var body: some View {
    }
}
```

* 3.1. AngularGradient
* 3.2. AnyView
* 3.3. AsyncImage
* 3.4. Button
* 3.5. ButtonStyleConfiguration.Label
* 3.6. Canvas <sub>Conforms when Symbols conforms to View.</sub>
* 3.7. Capsule
* 3.8. Circle
* 3.9. Color
* 3.10. ColorPicker
* 3.11. ContainerRelativeShape
* 3.12. ControlGroup
* 3.13. ControlGroupStyleConfiguration.Content
* 3.14. DatePicker
* 3.15. DisclosureGroup
* 3.16. Divider
* 3.17. EditButton
* 3.18. Ellipse
* 3.19. EllipticalGradient
* 3.20. EmptyView
* 3.21. EquatableView
* 3.22. ForEach <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, and Content conforms to View.</sub>
* 3.23. Form
* 3.24. Gauge
* 3.25. GaugeStyleConfiguration.CurrentValueLabel
* 3.26. GaugeStyleConfiguration.Label
* 3.27. GaugeStyleConfiguration.MarkedValueLabel
* 3.28. GaugeStyleConfiguration.MaximumValueLabel
* 3.29. GaugeStyleConfiguration.MinimumValueLabel
* 3.30. GeometryReader
* 3.31. Group <sub>Conforms when Content conforms to View.</sub>
* 3.32. GroupBox
* 3.33. GroupBoxStyleConfiguration.Content
* 3.34. GroupBoxStyleConfiguration.Label
* 3.35. HSplitView
* 3.36. HStack
* 3.37. Image
* 3.38. Label
* 3.39. LabelStyleConfiguration.Icon
LabelStyleConfiguration.Title
LazyHGrid
LazyHStack
LazyVGrid
LazyVStack
LinearGradient
Link
List
Menu
MenuButton
MenuStyleConfiguration.Content
MenuStyleConfiguration.Label
ModifiedContent
Conforms when Content conforms to View and Modifier conforms to ViewModifier.
NavigationLink
NavigationView
OffsetShape
OutlineGroup
Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, Parent conforms to View, Leaf conforms to View, and Subgroup conforms to View.
OutlineSubgroupChildren
PasteButton
Path
Picker
PrimitiveButtonStyleConfiguration.Label
ProgressView
ProgressViewStyleConfiguration.CurrentValueLabel
ProgressViewStyleConfiguration.Label
RadialGradient
Rectangle
RotatedShape
RoundedRectangle
ScaledShape
ScrollView
ScrollViewReader
Section
Conforms when Parent conforms to View, Content conforms to View, and Footer conforms to View.
SecureField
Slider
Spacer
Stepper
SubscriptionView
TabView
Table
Text
TextEditor
TextField
TimelineView
Conforms when Schedule conforms to TimelineSchedule and Content conforms to View.
Toggle
ToggleStyleConfiguration.Label
TransformedShape
TupleView
VSplitView
VStack
ZStack
