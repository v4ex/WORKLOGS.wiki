- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Glossary
- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Types
- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Views
- https://developer.apple.com/xcode/swiftui/
- https://developer.apple.com/sf-symbols/
- https://developer.apple.com/documentation/swiftui/state-and-data-flow
- https://developer.apple.com/documentation/swiftui/view-layout-and-presentation
- https://www.hackingwithswift.com/100/swiftui



1. App
2. Property Wrapper
3. Scene
4. View


# 1. App
- https://developer.apple.com/documentation/swiftui/app-structure-and-behavior
- https://developer.apple.com/documentation/swiftui/app
- https://www.vadimbulavin.com/opaque-return-types-and-the-some-keyword-in-swift/

A type that represents the structure and behavior of an app.


# 2. Property Wrapper
* 2.1. [@AppleStorage](https://developer.apple.com/documentation/swiftui/appstorage)
* 2.2. [@Binding](https://developer.apple.com/documentation/swiftui/binding)
* 2.3. [@EnvironmentObject](https://developer.apple.com/documentation/swiftui/environmentobject)
* 2.4. [@FocusState](https://developer.apple.com/documentation/swiftui/focusstate)
* 2.5. [@SceneStorage](https://developer.apple.com/documentation/swiftui/scenestorage)
* 2.6. [@State](https://developer.apple.com/documentation/swiftui/state)
* 2.7. [@StateObject](https://developer.apple.com/documentation/swiftui/stateobject/)


# 3. Scene
https://developer.apple.com/documentation/swiftui/scene

* 3.1. WindowGroup
* 3.2. DocumentGroup

## 3.1. WindowGroup
https://developer.apple.com/documentation/swiftui/windowgroup

## 3.2. DocumentGroup
https://developer.apple.com/documentation/swiftui/documentgroup


# 4. View
- https://developer.apple.com/documentation/swiftui/view
- https://developer.apple.com/documentation/swiftui/declaring-a-custom-view

A type that represents a part of your app's interface and provide modifiers that you use to configure views.

```
struct MyView: View {
    var body: some View {
    }
}
```

* 4.1. AngularGradient
* 4.2. AnyView
* 4.3. AsyncImage
* 4.4. Button
* 4.5. ButtonStyleConfiguration.Label
* 4.6. Canvas <sub>Conforms when Symbols conforms to View.</sub>
* 4.7. Capsule
* 4.8. Circle
* 4.9. Color
* 4.10. ColorPicker
* 4.11. ContainerRelativeShape
* 4.12. ControlGroup
* 4.13. ControlGroupStyleConfiguration.Content
* 4.14. DatePicker
* 4.15. DisclosureGroup
* 4.16. Divider
* 4.17. EditButton
* 4.18. Ellipse
* 4.19. EllipticalGradient
* 4.20. EmptyView
* 4.21. EquatableView
* 4.22. ForEach <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, and Content conforms to View.</sub>
* 4.23. Form
* 4.24. Gauge
* 4.25. GaugeStyleConfiguration.CurrentValueLabel
* 4.26. GaugeStyleConfiguration.Label
* 4.27. GaugeStyleConfiguration.MarkedValueLabel
* 4.28. GaugeStyleConfiguration.MaximumValueLabel
* 4.29. GaugeStyleConfiguration.MinimumValueLabel
* 4.30. GeometryReader
* 4.31. Group <sub>Conforms when Content conforms to View.</sub>
* 4.32. GroupBox
* 4.33. GroupBoxStyleConfiguration.Content
* 4.34. GroupBoxStyleConfiguration.Label
* 4.35. HSplitView
* 4.36. HStack
* 4.37. Image
* 4.38. Label
* 4.39. LabelStyleConfiguration.Icon
* 4.40. LabelStyleConfiguration.Title
* 4.41. LazyHGrid
* 4.42. LazyHStack
* 4.43. LazyVGrid
* 4.44. LazyVStack
* 4.45. LinearGradient
* 4.46. Link
* 4.47. List
* 4.48. Menu
* 4.49. MenuButton
* 4.50. MenuStyleConfiguration.Content
* 4.51. MenuStyleConfiguration.Label
* 4.52. ModifiedContent <sub>Conforms when Content conforms to View and Modifier conforms to ViewModifier.</sub>
* 4.53. NavigationLink
* 4.54. [NavigationView](https://developer.apple.com/documentation/swiftui/navigationview)
* 4.55, OffsetShape
* 4.56. OutlineGroup <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, Parent conforms to View, Leaf conforms to View, and Subgroup conforms to View.</sub>
* 4.57. OutlineSubgroupChildren
* 4.58. PasteButton
* 4.59. Path
* 4.60. Picker
* 4.61. PrimitiveButtonStyleConfiguration.Label
* 4.62. ProgressView
* 4.63. ProgressViewStyleConfiguration.CurrentValueLabel
* 4.64. ProgressViewStyleConfiguration.Label
* 4.65. RadialGradient
* 4.66. Rectangle
* 4.67. RotatedShape
* 4.68. RoundedRectangle
* 4.69. ScaledShape
* 4.70. ScrollView
* 4.71. ScrollViewReader
* 4.72. [Section](https://developer.apple.com/documentation/swiftui/section) <sub>Conforms when Parent conforms to View, Content conforms to View, and Footer conforms to View.</sub>
* 4.73. [SecureField](https://developer.apple.com/documentation/swiftui/securefield)
* 4.74. Slider
* 4.75. Spacer
* 4.76. Stepper
* 4.77. SubscriptionView
* 4.78. TabView
* 4.79. Table
* 4.80. Text
* 4.81. TextEditor
* 4.82. [TextField](https://developer.apple.com/documentation/swiftui/textfield)
* 4.83. TimelineView <sub>Conforms when Schedule conforms to TimelineSchedule and Content conforms to View.</sub>
* 4.84. Toggle
* 4.85. ToggleStyleConfiguration.Label
* 4.86. TransformedShape
* 4.87. [TupleView](https://developer.apple.com/documentation/swiftui/tupleview)
* 4.88. [VSplitView](https://developer.apple.com/documentation/swiftui/vsplitview)
* 4.89. [VStack](https://developer.apple.com/documentation/swiftui/vstack)
* 4.90. [ZStack](https://developer.apple.com/documentation/swiftui/zstack)

