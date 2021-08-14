# Use Spacer

Is a view component called Spacer.

In UIKit, you would define auto layout constraints to position the views. SwiftUI doesn't have auto layout. Instead, it provides a view called Spacer for you to create complex layouts.

> A flexible space that expands along the major axis of its containing stack layout, or on both axes if not contained in a stack.
> - SwiftUI documentation (https://developer.apple.com/documentation/swiftui/spacer)

Spacer will push views.

**To push a VStack to the left**

<img width="779" alt="Screenshot 2021-08-14 at 18 54 56" src="https://user-images.githubusercontent.com/724536/129453636-1f313a72-15f0-4051-ba55-4054d36486b4.png">

**To push to top in a ZStack**

<img width="292" alt="Screenshot 2021-08-14 at 18 56 11" src="https://user-images.githubusercontent.com/724536/129453674-75205305-6a52-4fde-a1c2-dc9bc6fac4b9.png">



# How to create a rounded card 

     VStack {
       .cornerRadius(10)
        .overlay(
            RoundedRectangle(cornerRadius: 10)
            .stroke(Color(.sRGB,
                          red: 150/255,
                          green: 150/255,
                          blue: 150/255,
                          opacity: 0.1),
                    lineWidth: 1)
        )
        .padding([.top, .horizontal])
     }