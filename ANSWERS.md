# ANSWERS - IT 120 Lab: Flutter Architecture, Widgets and Basic UI

**Name:** ILGX3_ASPERA_LEE

## 1. GitHub repository link

https://github.com/YOUR_USERNAME/flutter_basics_lab   (EDIT: use your real username)

## 2. Activity 2: last three build() called lines

build() called: 4 glasses
build() called: 5 glasses
build() called: 6 glasses

## 3. Observations from the experiments

**Activity 2 (moving `_glasses++` outside `setState`):**
When I tapped +, the number on the screen did not change. The value of `_glasses` did change in memory, but Flutter was not told to redraw, so `build()` was not called and the screen stayed the same. (EDIT: write what you actually saw.)

**Activity 3 (removing `Expanded` from one StatBox):**
The Humidity box stopped sharing the row equally. It shrank to only the width of its content, while the other boxes shared the remaining space, so the boxes were no longer the same size. (EDIT: write what you actually saw.)

**Activity 4 (changing `crossAxisCount` from 2 to 3):**
The grid showed three cards per row, so each card became narrower. I changed it back to 2.

**Activity 5 (changing the button corner radius in `buildTheme()` from 8 to 20):**
The Elevated button became much more rounded. Because the change was made in the theme, it applies to every ElevatedButton in the app.

## 4. Review questions

**1. What is the difference between a StatelessWidget and a StatefulWidget? Give one example of each from this lab.**
A StatelessWidget never changes after it is drawn, because it has no data that changes. A StatefulWidget keeps data that can change while the app runs, and it redraws when that data changes. Example of stateless: `ProfileCard` in Activity 1. Example of stateful: `WaterTrackerPage` in Activity 2.

**2. Why is a StatefulWidget written as two classes? What does each class do?**
The widget class is only a description and it creates the State object with `createState()`. The State class keeps the data that changes (like `_glasses`) and has the `build()` method that draws the screen. The widget can be recreated often, but the State object stays, so the data is not lost.

**3. In Activity 2, what happened when you changed `_glasses` outside `setState()`? Why?**
The screen did not update. `setState()` is what tells Flutter that data changed and that it should call `build()` again. Without it, the variable changed but nothing was redrawn.

**4. Looking at the Debug Console in Activity 2, when is build() called?**
`build()` is called when the screen is first drawn, and again every time `setState()` runs, which is every time I tap +, -, or Reset. It also runs on hot reload.

**5. Explain the main axis and the cross axis of a Row and of a Column.**
In a Row, the main axis is horizontal (left to right) and the cross axis is vertical. In a Column, the main axis is vertical (top to bottom) and the cross axis is horizontal. `mainAxisAlignment` controls spacing along the main axis, and `crossAxisAlignment` controls alignment along the cross axis.

**6. In Activity 3, what happened when you removed Expanded from a StatBox? What does Expanded do?**
The box without `Expanded` only took the width it needed, so it was smaller than the others. `Expanded` makes a child take a share of the leftover space in a Row or Column, so several Expanded children share the space equally and nothing overflows.

**7. Why do we use GridView.builder for the menu instead of a Column with many children?**
`GridView.builder` builds only the cards that are visible, which keeps long lists fast, and it scrolls and arranges items in columns automatically. A Column builds every child at once, does not scroll by default, and would overflow the screen if there are many items.

**8. How do Stack and Positioned create the Best seller badge in Activity 4?**
A Stack draws its children on top of each other. The card content is the first child (at the bottom), and the badge is placed on top of it. `Positioned(top: 8, left: 8)` pins the badge 8 pixels from the top-left corner of the card. The `if (item.bestSeller)` makes the badge appear only for best sellers.

**9. What is the difference between customizing with ThemeData and with a style on one widget? Give one example of each from Activity 5.**
ThemeData customizes the look of the whole app in one place, so every widget of that type follows it. A style on one widget only changes that single widget. Example of ThemeData: `elevatedButtonTheme` in `buildTheme()` sets the shape and padding of all ElevatedButtons. Example of one-widget style: `TextStyle` used on a single `Text` widget (as in Activity 3), or `Theme.of(context).textTheme.headlineSmall` used on only the "My skills" title.

**10. When you flip the dark-mode switch in Activity 5, which widget holds the state, and how does the change reach MaterialApp?**
`_ThemeDemoAppState` (the State of `ThemeDemoApp`) holds the `_isDark` value. The switch in `SettingsPage` calls `onDarkChanged`, which is the `_setDark` function from the parent. `_setDark` changes `_isDark` inside `setState()`, so `build()` runs again and `MaterialApp` gets the new `themeMode` (dark or light). This pattern is called lifting state up.