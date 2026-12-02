---
layout: post
title:  "The State of Things: Understanding State Management"
date:   2026-12-01 17:18:43 -0400
categories: Development Blog
---

![Heres Jonny, blog introduction image]({{ '/images/BlogLogo.png' | relative_url }})
## What is State?
In our previous blog, we discussed how declarative programming allows the interpreter to handle laying out views and that they create state-aware components that automatically re-render upon changing. There was a lot of discussion on state, but what even is state?
According to dev.to, state is the specific data a stateful program is managing. When a program is stateful, it mutates one or more states. Essentially, it is the data that is being displayed on screen that relates to the particular application, screen, or component that is being displayed. Let’s consider scrolling through a social media application. When you like a post, you expect the heart icon to remain filled even after navigating away. This consistency is made possible through state management which allows the user to track changes and ensure the user interface accurately reflects the interactions that are made.

![State in SwiftUI and in Jetpack Compose]({{  '/images/state/StateManagement_SwiftUIvsJetpackCompose.png' | relative_url }})
*A comparison of state management in SwiftUI and Jetpack Compose*

## State Management
After examinating the image above you can infer that SwiftUI and Jetpack Compose handle state management similarly. Jetpack Compose uses a combination of remember and mutableStateOf to store state, while SwiftUI uses @State to store local view state and @Binding to handle passing state between parent and child views.

It is very useful for views to be state aware, but it can quickly become complicated when multiple views rely on the same information. Fortunately, there's a solution: **State Hoisting**

If you are making a Jetpack Compose application State hoisting is a pattern of moving state of a UI element to make it stateless. By passing state up to an ancestor, you enable a single source of truth for the views to rely on, which creates a sharable state that can be shared with multiple views. You also receive the benefit of the view being decoupled from the state, allowing you to store it anywhere. All of these benefits assist with reducing state related errors and make the view easier to use in different situations.

SwiftUI follows a similar approach through @Binding. A binding allows a child view to read and modify state owned by a parent without maintaining a separate copy. Instead the child view receives a two-way connection to the original state. This ensures that the changes are reflected wherever this particular information is being observed.

Even though the implementation differs between the two frameworks, the underlying principle remains the same. Both implementations keep state ownership centralized while allowing multiple UI elements to interact with it.

![State in SwiftUI and in Jetpack Compose]({{  '/images/state/StateHoistingInASocialApp.png' | relative_url }})
*Example of state hoisting in a social media app*

State management is an essential part of building modern mobile applications. Whether you are developing with SwiftUI or Jetpack Compose, understanding how state is created, shared, and updated allows you to build interfaces that respond predictably for your users. As your application grows, managing state becomes even more important. By establishing a single source of truth and utilizing patterns like state hoisting or binding, we can reduce inconsistencies while creating reusable components and making our applications easier to maintain. 

Ultimately, effective state management isn’t just about keeping our code organized. It's about creating a consistent and reliable experience for our users.

While we have only just scratched the surface, I'd like to include some resources for what state management has to offer! If you're interested in learning more, I encourage you to explore Apple's and Google's documentation which I will attach below in the references.

References
---
[Apple - State and Data](https://developer.apple.com/documentation/swiftui/state-and-data-flow) <br>
[Google - State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state) <br>
[Dev.to - State in Programming: Useful explanations with 2 Examples](https://dev.to/oluwatobiss/state-in-programming-useful-explanation-with-2-examples-1ojj#what-is-a-stateful-program)