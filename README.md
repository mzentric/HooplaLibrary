# Hoopla Library

An iPhone and iPad app for browsing popular movies in the hoopla catalog, built with SwiftUI, Combine and GraphQL.

I built this as a sample project in December 2024. It is not an official hoopla app and is not affiliated with or endorsed by hoopla. Movie artwork and descriptions belong to their respective owners.

## Screenshots

| iPad grid | iPad detail |
|:---:|:---:|
| <img src="Screenshots/ipad-grid.png" width="600" alt="Movie grid on iPad"/> | <img src="Screenshots/ipad-detail.png" width="600" alt="Movie details on iPad"/> |

| iPhone grid | iPhone detail |
|:---:|:---:|
| <img src="Screenshots/iphone-grid.png" width="300" alt="Movie grid on iPhone"/> | <img src="Screenshots/iphone-detail.png" width="300" alt="Movie details on iPhone"/> |

## Features

- Grid of popular movies, with two columns on iPhone and four on iPad
- Infinite scrolling that loads the next page as you near the end of the list
- Detail screen with the poster, synopsis, genres, directors and cast
- Separate detail layouts for iPhone and iPad

The "Start Watching" button shows a confirmation only. The app does not play video.

## How it works

The app uses MVVM and has no third-party dependencies, including for GraphQL.

| Layer | What it does |
|---|---|
| `Views/` | SwiftUI grid and detail screens |
| `ViewModels/` | Publish loading, error and content state, and keep track of pagination |
| `Services/MovieService.swift` | Builds the GraphQL requests for the movie list and movie details |
| `Services/NetworkService.swift` | Generic Combine request function that decodes any `Decodable` response |
| `Services/MovieServiceProtocol.swift` | Lets the view models take a mock service in tests |
| `Models/` | Movie models, the GraphQL queries and a generic response wrapper |

## Running it

You need Xcode 16.1 or later and an iOS 18.1 or later simulator or device.

1. Clone the repository:
   ```sh
   git clone https://github.com/mzentric/HooplaLibrary.git
   ```
2. Open `HooplaLibrary.xcodeproj` in Xcode.
3. Choose an iPhone or iPad simulator and run.

The app depends on hoopla's live web service, so it may stop working if that service changes.
