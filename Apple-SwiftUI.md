- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Glossary
- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Types
- https://github.com/v4ex/WORKLOGS/wiki/SwiftUI-Views
- https://developer.apple.com/xcode/swiftui/
- https://developer.apple.com/sf-symbols/
- https://developer.apple.com/documentation/swiftui/state-and-data-flow
- https://developer.apple.com/documentation/swiftui/view-layout-and-presentation
- https://www.hackingwithswift.com/100/swiftui
- https://www.hackingwithswift.com/quick-start/swiftui


1. App
2. Function
3. Property Wrapper
4. Scene
5. View


- https://developer.apple.com/videos/play/wwdc2019/216/

![https://developer.apple.com/videos/play/wwdc2019/216/](https://user-images.githubusercontent.com/72472538/147899821-40083df8-0dea-458a-ba97-3640fa78c3c6.jpg)

![https://developer.apple.com/videos/play/wwdc2019/216/](https://user-images.githubusercontent.com/72472538/147899824-9e11a805-f674-4dd5-ba3a-46a1928cc548.jpg)


# 1. App
- https://developer.apple.com/documentation/swiftui/app-structure-and-behavior
- https://developer.apple.com/documentation/swiftui/app
- https://www.vadimbulavin.com/opaque-return-types-and-the-some-keyword-in-swift/

A type that represents the structure and behavior of an app.


# 2. Function
* 2.1. [withAnimation(_:_:)](https://developer.apple.com/documentation/swiftui/withanimation(_:_:)/)


# 3. Property Wrapper
* 3.1. [@AppleStorage](https://developer.apple.com/documentation/swiftui/appstorage)
* 3.2. [@Binding](https://developer.apple.com/documentation/swiftui/binding)
* 3.3. [@EnvironmentObject](https://developer.apple.com/documentation/swiftui/environmentobject)
* 3.4. [@FocusState](https://developer.apple.com/documentation/swiftui/focusstate)
* 3.5. [@ObservedObject](https://developer.apple.com/documentation/swiftui/observedobject)
* 3.6. [@SceneStorage](https://developer.apple.com/documentation/swiftui/scenestorage)
* 3.7. [@State](https://developer.apple.com/documentation/swiftui/state)
* 3.8. [@StateObject](https://developer.apple.com/documentation/swiftui/stateobject/)

## 3.101. FAQ
### 3.101.1. Difference between @EnvironmentObject, @ObservedObject, @State, and @StateObject
- https://www.hackingwithswift.com/quick-start/swiftui/whats-the-difference-between-observedobject-state-and-environmentobject
### 3.101.2. Difference between @Binding and @State with $
- https://dev.to/thetealpickle/swiftui-state-and-binding-23j5

# 4. Scene
https://developer.apple.com/documentation/swiftui/scene

* 4.1. [WindowGroup](https://developer.apple.com/documentation/swiftui/windowgroup)
* 4.2. [DocumentGroup](https://developer.apple.com/documentation/swiftui/documentgroup)


# 5. View
- https://developer.apple.com/documentation/swiftui/view
- https://developer.apple.com/documentation/swiftui/declaring-a-custom-view

A type that represents a part of your app's interface and provide modifiers that you use to configure views.

```
struct MyView: View {
    var body: some View {
    }
}
```

* 5.1. AngularGradient
* 5.2. AnyView
* 5.3. AsyncImage
* 5.4. Button
* 5.5. ButtonStyleConfiguration.Label
* 5.6. Canvas <sub>Conforms when Symbols conforms to View.</sub>
* 5.7. Capsule
* 5.8. Circle
* 5.9. Color
* 5.10. ColorPicker
* 5.11. ContainerRelativeShape
* 5.12. ControlGroup
* 5.13. ControlGroupStyleConfiguration.Content
* 5.14. DatePicker
* 5.15. DisclosureGroup
* 5.16. Divider
* 5.17. EditButton
* 5.18. Ellipse
* 5.19. EllipticalGradient
* 5.20. EmptyView
* 5.21. EquatableView
* 5.22. ForEach <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, and Content conforms to View.</sub>
* 5.23. Form
* 5.24. Gauge
* 5.25. GaugeStyleConfiguration.CurrentValueLabel
* 5.26. GaugeStyleConfiguration.Label
* 5.27. GaugeStyleConfiguration.MarkedValueLabel
* 5.28. GaugeStyleConfiguration.MaximumValueLabel
* 5.29. GaugeStyleConfiguration.MinimumValueLabel
* 5.30. GeometryReader
* 5.31. Group <sub>Conforms when Content conforms to View.</sub>
* 5.32. GroupBox
* 5.33. GroupBoxStyleConfiguration.Content
* 5.34. GroupBoxStyleConfiguration.Label
* 5.35. HSplitView
* 5.36. HStack
* 5.37. Image
* 5.38. Label
* 5.39. LabelStyleConfiguration.Icon
* 5.40. LabelStyleConfiguration.Title
* 5.41. LazyHGrid
* 5.42. LazyHStack
* 5.43. LazyVGrid
* 5.44. LazyVStack
* 5.45. LinearGradient
* 5.46. Link
* 5.47. List
* 5.48. Menu
* 5.49. MenuButton
* 5.50. MenuStyleConfiguration.Content
* 5.51. MenuStyleConfiguration.Label
* 5.52. ModifiedContent <sub>Conforms when Content conforms to View and Modifier conforms to ViewModifier.</sub>
* 5.53. NavigationLink
* 5.54. [NavigationView](https://developer.apple.com/documentation/swiftui/navigationview)
* 5.55, OffsetShape
* 5.56. OutlineGroup <sub>Conforms when Data conforms to RandomAccessCollection, ID conforms to Hashable, Parent conforms to View, Leaf conforms to View, and Subgroup conforms to View.</sub>
* 5.57. OutlineSubgroupChildren
* 5.58. PasteButton
* 5.59. Path
* 5.60. Picker
* 5.61. PrimitiveButtonStyleConfiguration.Label
* 5.62. ProgressView
* 5.63. ProgressViewStyleConfiguration.CurrentValueLabel
* 5.64. ProgressViewStyleConfiguration.Label
* 5.65. RadialGradient
* 5.66. Rectangle
* 5.67. RotatedShape
* 5.68. RoundedRectangle
* 5.69. ScaledShape
* 5.70. ScrollView
* 5.71. ScrollViewReader
* 5.72. [Section](https://developer.apple.com/documentation/swiftui/section) <sub>Conforms when Parent conforms to View, Content conforms to View, and Footer conforms to View.</sub>
* 5.73. [SecureField](https://developer.apple.com/documentation/swiftui/securefield)
* 5.74. Slider
* 5.75. Spacer
* 5.76. Stepper
* 5.77. SubscriptionView
* 5.78. TabView
* 5.79. Table
* 5.80. Text
* 5.81. TextEditor
* 5.82. [TextField](https://developer.apple.com/documentation/swiftui/textfield)
* 5.83. TimelineView <sub>Conforms when Schedule conforms to TimelineSchedule and Content conforms to View.</sub>
* 5.84. Toggle
* 5.85. ToggleStyleConfiguration.Label
* 5.86. TransformedShape
* 5.87. [TupleView](https://developer.apple.com/documentation/swiftui/tupleview)
* 5.88. [VSplitView](https://developer.apple.com/documentation/swiftui/vsplitview)
* 5.89. [VStack](https://developer.apple.com/documentation/swiftui/vstack)
* 5.90. [ZStack](https://developer.apple.com/documentation/swiftui/zstack)
