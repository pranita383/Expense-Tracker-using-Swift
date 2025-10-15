# Expense Tracker

A modern, intuitive iOS expense tracking application built with SwiftUI and SwiftData. Track your income and expenses effortlessly with beautiful visualizations, advanced search, and secure app locking features.

## Features

### Core Functionality
- **Transaction Management**: Add, edit, and delete income and expense transactions
- **Categorization**: Organize transactions into Income and Expenses categories
- **Date-based Filtering**: Filter transactions by custom date ranges
- **Visual Charts**: Interactive bar charts showing monthly income vs expenses
- **Advanced Search**: Search transactions by title, remarks, or category
- **Swipe to Delete**: Intuitive swipe gestures for transaction removal with particle effects

### Security & UX
- **Biometric App Lock**: Secure your app with Face ID or Touch ID
- **Background Lock**: Automatically lock when app goes to background
- **Intro Screen**: Guided onboarding for new users
- **Customizable Tints**: Color-coded transactions with multiple tint options
- **Widget Support**: Home screen widgets for quick expense overview

### Data & Performance
- **SwiftData Integration**: Persistent local storage with SwiftData
- **Real-time Updates**: Live data synchronization across views
- **Optimized Queries**: Efficient filtering and sorting of transactions

## Technologies Used

- **SwiftUI**: Modern declarative UI framework
- **SwiftData**: Apple's latest data persistence framework
- **Charts**: Native SwiftUI charting capabilities
- **WidgetKit**: Home screen widgets
- **Swift Concurrency**: Async/await for smooth performance
- **Combine**: Reactive programming for search functionality

## Requirements

- iOS 17.0+
- Xcode 15.0+
- Swift 5.9+

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/expense-tracker.git
cd expense-tracker
```

2. Open the project in Xcode:
```bash
open ExpenseTracker.xcodeproj
```

3. Build and run the app on your iOS device or simulator.

## Project Structure

```
ExpenseTracker/
├── ExpenseTrackerApp.swift          # Main app entry point
├── ContentView.swift                # Root view with tab navigation
├── Model/
│   ├── Transaction.swift            # Transaction data model
│   ├── Category.swift               # Income/Expenses enum
│   ├── TintColor.swift              # Color tint options
│   ├── Tab.swift                    # Tab navigation enum
│   └── ChartModel.swift             # Chart data structures
├── View/
│   ├── TabView/
│   │   ├── Recents.swift            # Recent transactions view
│   │   ├── Search.swift             # Search and filter view
│   │   ├── Charts.swift             # Charts and analytics view
│   │   └── Settings.swift           # App settings view
│   ├── TransactionView.swift        # Add/Edit transaction view
│   ├── IntroScreen.swift            # Onboarding screen
│   └── Helpers/
│       ├── CardView.swift           # Income/Expense summary card
│       ├── TransactionCardView.swift # Individual transaction card
│       ├── FilterTransaactionView.swift # Filtered transaction list
│       └── ...                      # Other helper views
├── Components/
│   ├── Constants.swift              # App constants and colors
│   ├── View+Extension.swift         # View extensions and utilities
│   ├── Date+Extension.swift         # Date helper extensions
│   └── ...                          # Other utility files
├── Assets.xcassets/                 # App icons and colors
└── Info.plist                       # App configuration

StatsCardView/                       # Widget extension
DeleteTransaction/                   # Separate demo/example project
```

## Usage

### Adding Transactions
1. Tap the "+" button in the Recents tab
2. Fill in transaction details: title, remarks, amount, category, date
3. Choose a color tint for visual organization
4. Save to add to your transaction history

### Viewing Analytics
- **Recents Tab**: View recent transactions with date filtering
- **Charts Tab**: See monthly income vs expense charts
- **Search Tab**: Find specific transactions with advanced filters

### Security Setup
1. Go to Settings tab
2. Enable "App Lock" for biometric authentication
3. Optionally enable "Lock When App Goes Background"

## Widget Setup

The app includes a home screen widget for quick expense overview:

1. Long press on home screen
2. Tap "+" to add widget
3. Search for "Expense Tracker"
4. Choose widget size and add to home screen

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Acknowledgments

- Built with SwiftUI and SwiftData
- Inspired by modern expense tracking applications
- Particle effects and animations for enhanced UX


