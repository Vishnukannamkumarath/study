# Angular - The Complete Guide

**Date:**28/06/2026
**Lession:**Introduction to Angular
**Watched:**31/762
**Status:**In progress

Q:What actually the angular ? 
A:*Angular is a front end java script framework*

## Key Points:
- it helps with building interactive,modern web user interfaces
- it also a collection of tools and features (CLI,Debugging tools,IDE pluggins)

Q:Difference between imperative code and declarative code ?
A: 
## 🧠 Imperative (HOW)
- Step-by-step instructions  
- You control every step  
- Focus on *how to do it*

## 🎯 Declarative (WHAT)
- Describe the final result  
- System handles the steps  
- Focus on *what you want*

## 💡 Simple idea (in general)
- Imperative = *HOW to do it*  
- Declarative = *WHAT you want*

Q.Why would you use angular ?
A:
- *angular uses declarative* coding mechanism it is different from the traditional imperative coding mechanism used in the vanilla java script

- for example we can enable or disable a button like this 
            <button [disabled]="isLoading">Submit</button>
don't need to use getElementById like methods to find out that particular button from the UI and disable it this is the one of the major feature of angular framework

- *separation of concern via components*. Develop components independently this allow developers to flexibility in developing new features after that collaborate it 

- *angular uses OOP concepts* helps to building *organised*,*maintainable*,*reusable*,*large-scale* applications

- *angular uses typescript* instead of traditional vanilla JS it helps to find the typo errors as soon as possible

Q.Which mechanism is used for angular change detection ?
A:*Zone*
- Zone.js notifies the angular about the user events,expired timers etc. (across all components defined)

Q:Which is the another angular change detection mechanism ?
A:*signal*
- it allow angular to change detection and UI updation in more efficient manner

Q:which function is meant to be used with signals
A:*computed*
- it is more efficient than the zone.js because it is only recomputed only when the change in the signal used in the component not all the changes occure in the component

-computed and signal called as a function in the template 
- example of signal declaration ![alt text](image.png)