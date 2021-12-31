- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Glossary
- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Types
- https://developer.apple.com/xcode/swiftui/
- https://developer.apple.com/sf-symbols/
- https://developer.apple.com/documentation/swiftui/state-and-data-flow
- https://developer.apple.com/documentation/swiftui/view-layout-and-presentation
- https://www.hackingwithswift.com/100/swiftui



1. App
2. Scene
3. View
4. Property Wrapper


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
* 3.40. LabelStyleConfiguration.Title
* 3.41. LazyHGrid
* 3.42. LazyHStack
* 3.43. LazyVGrid
* 3.44. LazyVStack
* 3.45. LinearGradient
* 3.46. Link
* 3.47. List
* 3.48. Menu
* 3.49. MenuButton
* 3.50. MenuStyleConfiguration.Content
* 3.51. MenuStyleConfiguration.Label
* 3.52. ModifiedContent <sub>Conforms when Content conforms to View and Modifier conforms to ViewModifier.</sub>
* 3.53. NavigationLink
* 3.54. NavigationView
* 3.55, OffsetShape
* 3.56. OutlineGroup <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, Parent conforms to View, Leaf conforms to View, and Subgroup conforms to View.</sub>
* 3.57. OutlineSubgroupChildren
* 3.58. PasteButton
* 3.59. Path
* 3.60. Picker
* 3.61. PrimitiveButtonStyleConfiguration.Label
* 3.62. ProgressView
* 3.63. ProgressViewStyleConfiguration.CurrentValueLabel
* 3.64. ProgressViewStyleConfiguration.Label
* 3.65. RadialGradient
* 3.66. Rectangle
* 3.67. RotatedShape
* 3.68. RoundedRectangle
* 3.69. ScaledShape
* 3.70. ScrollView
* 3.71. ScrollViewReader
* 3.72. [Section](https://developer.apple.com/documentation/swiftui/section) <sub>Conforms when Parent conforms to View, Content conforms to View, and Footer conforms to View.</sub>
* 3.73. [SecureField](https://developer.apple.com/documentation/swiftui/securefield)
* 3.74. Slider
* 3.75. Spacer
* 3.76. Stepper
* 3.77. SubscriptionView
* 3.78. TabView
* 3.79. Table
* 3.80. Text
* 3.81. TextEditor
* 3.82. [TextField](https://developer.apple.com/documentation/swiftui/textfield)
* 3.83. TimelineView <sub>Conforms when Schedule conforms to TimelineSchedule and Content conforms to View.</sub>
* 3.84. Toggle
* 3.85. ToggleStyleConfiguration.Label
* 3.86. TransformedShape
* 3.87. TupleView
* 3.88. VSplitView
* 3.89. VStack
* 3.90. ZStack


# 4. Property Wrapper
4. Property Wrapper
4.1. [@AppleStorage](https://developer.apple.com/documentation/swiftui/appstorage)
4.2. [@Binding](https://developer.apple.com/documentation/swiftui/binding)
4.3. [@FocusState](https://developer.apple.com/documentation/swiftui/focusstate)
4.4. [@SceneStorage](https://developer.apple.com/documentation/swiftui/scenestorage)
4.5. [@State](https://developer.apple.com/documentation/swiftui/state)
4.6. [@StateObject](https://developer.apple.com/documentation/swiftui/stateobject/)
