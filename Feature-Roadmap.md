This roadmap outlines our anticipated major feature releases in addition to proposed and planned ongoing service releases. 

> **Disclaimer**
> We cannot predict the future and how everything will shake out. Things will change. Timing may be adjusted due to priority changes, in pursuit of quality standards, or any number of other really good reasons that we will strive to proactively and openly communicate.
## vCurrent (Q1 2017 - vNext)

Bug Fixes and Quality improvements - [Project Board](https://github.com/xamarin/Xamarin.Forms/projects/4)


## vNext (Q1 2018 Pre-Release - Q2 2018 Stable)

| **Feature**                       | **Description**                                                                                                                                              | **Status** |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| Accessibility Improvements        | Adding direct support for focus order and tab index.                                                                                                         | Planned    |
| CSS                               | An alternative styling implementation to complement XAML styles and support `FlexLayout`. [Pull Request](https://github.com/xamarin/Xamarin.Forms/pull/1207) | Complete   |
| FlexLayout                        | A flexible box layout container using [Xamarin Flex](https://github.com/xamarin/flex). [1261](https://github.com/xamarin/Xamarin.Forms/pull/1261), [1759](https://github.com/xamarin/Xamarin.Forms/pull/1759)    | Completed  |
| Globalization                     | Right to Left (RTL) flow direction for text, layouts, and images. [Pull Request](https://github.com/xamarin/Xamarin.Forms/pull/1222)                         | Complete   |
| GTK# Backend Preview              | Runs Xamarin.Forms on Linux using GTK# 2.                                                                                                                    | Complete   |
| macOS Backend Preview             | Improvements.                                                                                                                                                | Complete   |
| .NET Standard 2.0                 | All code moved to .NET Standard 2.0. [Pull Request](https://github.com/xamarin/Xamarin.Forms/pull/1306)                                                      | Complete   |
| Renderer Registration Improvement | Reduce reflection burden by allowing developer to specify which assemblies to search for renderers at initialization. After spiking this work we measured no meaningful improvement.                                        | Cut    |
| Visual State Manager              | Specify states for a control to customize appearance and behavior. [Pull Request](https://github.com/xamarin/Xamarin.Forms/pull/1405)                        | Complete   |
| WP8/8.1 Removed                   | Removed in this version. To allow .NET Standard 2.0 and to improve performance.                                                                              | Complete   |
| x:Bind                            | Compiled bindings using the same syntax you get in UWP.                                                                                                      | Planned    |



## vNext2 (Q3 2018 Pre-Release)

| **Feature**                  | **Description**                                                                                     | **Status** |
| ---------------------------- | --------------------------------------------------------------------------------------------------- | ---------- |
| Android Fast Renderers       | Entry and Switch.                                                                                   | Planned    |
| Android GPU Overdraw         | Avoid overdraw where possible to improve performance.                                               | Planned    |
| Android ListView             | Optimizations using RecyclerView to preload renderers.                                              | Planned    |
| Context Actions              | Replace current implementation with native.                                                         | Planned    |
| Gestures                     | Add a Long Press gesture and new custom gesture implementation that doesn’t require platform code.  | Planned    |
| GTK# Backend Preview         | Improvements from community                                                                         | Planned    |
| iOS Native Swipe             | Replace implementation of swipe for context actions to use native.                                  | Planned    |
| ListView Improvements        | Remove need for `ViewCell` and the overhead that creates. Additional improvements                   | Planned    |
| Native Views                 | Improvements for using iOS, Android, and UWP controls directly in Xamarin.Forms UI.                 | Planned    |
| Page Renderer Caching        | New API for caching pages.                                                                          | Planned    |
| Renderer API Standardization | Make it easier to create custom renderers. Pull in helpers and extend directly like XAML templates. | Planned    |
| WPF Backend Preview          | Improvements from community                                                                         | Planned    |



## Status Legend
| **Proposed**    | This is something we want to do, but as yet it hasn’t been fully spec’d and scheduled.                |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| **Planned**     | This is work we are in the process of defining and it has been scheduled.                             |
| **In Progress** | Development work has begun.                                                                           |
| **In Review**   | Primary development work has been completed and is currently being reviewed, but has not been merged. |
| **Completed**   | The work has finished, approved in review, merged and available on our Nightly feed.                  |

## Have a proposal? 
Check out [our guide on submitting proposals](https://github.com/xamarin/Xamarin.Forms/blob/master/CONTRIBUTING.md).

## Discussion
Please join the discussion by [visiting the Roadmap forum thread](https://forums.xamarin.com/discussion/85747/xamarin-forms-feature-roadmap/).
