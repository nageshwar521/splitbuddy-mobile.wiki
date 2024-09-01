Welcome to the splitbuddy-mobile wiki!
Version 1.0: MVP (Minimum Viable Product)

Core Features

	•	Expense Management
	•	Add Expense: Users can add expenses with details like amount, category, date, and description.
	•	Edit/Delete Expense: Ability to modify or delete existing expenses.
	•	Categorization: Use predefined categories for expenses.
	•	Expense Splitting: Simple expense splitting between users (without group management).

User Interface

	•	Basic UI/UX
	•	Home Screen: Overview of recent expenses.
	•	Add Expense Screen: Form for adding new expenses.
	•	Simple Navigation: Basic navigation between home, add expense, and expense list screens.

Technical Requirements

	•	Data Storage
	•	Local Storage: Use AsyncStorage for storing expenses locally.
	•	State Management
	•	Implement basic state management using React’s Context API or Redux.

Non-Functional Requirements

	•	Performance
	•	Ensure the app loads quickly and handles basic operations smoothly.

Version 1.1: Group Expense Management

New Features

	•	Group Management
	•	Create Group: Users can create groups for managing shared expenses.
	•	Add/Remove Members: Ability to manage group members.
	•	Group Expenses: Assign expenses to a specific group.

User Interface

	•	Group Screen
	•	Overview of group expenses and members.
	•	Option to view individual member contributions.

Technical Requirements

	•	Backend & Database
	•	Start with basic Firebase or Node.js backend to manage groups and shared expenses.
	•	Sync group-related data with the backend (optional).

Version 1.2: Reports & Analytics

New Features

	•	Reports & Analytics
	•	Expense Summary: View monthly/weekly summaries of expenses.
	•	Graphs & Charts: Visual representation of spending patterns.
	•	Export Data: Option to export expense reports in PDF/CSV format.

User Interface

	•	Report Screen
	•	Visual analytics for users to track spending.
	•	Export options integrated into the UI.

Technical Requirements

	•	Data Storage
	•	Introduce Firebase/Firestore integration for storing user expenses (optional).
	•	Third-Party Libraries
	•	Integrate chart libraries like Victory Native for graph generation.

Version 1.3: Notifications and Reminders

New Features

	•	Notifications
	•	Push Notifications: Reminders for due settlements or new group expenses.
	•	Simple notifications for upcoming payments or expense reminders.

User Interface

	•	Settings Screen
	•	Option to configure notification preferences.

Technical Requirements

	•	Third-Party Libraries
	•	Implement notification services using Firebase Cloud Messaging (FCM).

Version 2.0: Authentication & User Management

Core Features

	•	User Authentication
	•	Sign Up/Sign In: Email, Google, Facebook authentication.
	•	Profile Management: Update profile information, including name and email.
	•	Password Reset: Option to reset the password via email.

Technical Requirements

	•	Backend & Database
	•	Fully integrate Firebase Authentication or OAuth for user management.
	•	Securely store user data linked with authentication.

User Interface

	•	Profile Screen
	•	Manage account settings, change password, update profile picture.

Version 2.1: Currency & Localization

New Features

	•	Currency & Localization
	•	Multi-Currency Support: Handle expenses in multiple currencies with real-time conversion rates.
	•	Localization: Support for multiple languages in the app.

User Interface

	•	Localization Options
	•	Settings for selecting language and preferred currency.

Technical Requirements

	•	Third-Party APIs
	•	Integrate currency conversion APIs.
	•	Implement language translation files for multi-language support.

Version 2.2: Advanced Group Management & Debt Settlement

New Features

	•	Advanced Group Management
	•	Settle Debts: Track and settle debts between group members.
	•	Enhanced group features with detailed balance tracking.

User Interface

	•	Group Management Screen
	•	Detailed view of debts and settlements within groups.

Version 2.3: User Feedback & Iteration

New Features

	•	User Feedback Mechanism
	•	In-app feedback submission for user suggestions and bug reports.
	•	Track user feedback for continuous improvement.

Version 3.0: Full-Feature Release

New Features

	•	Complete Feature Set
	•	All features from previous versions fully integrated and optimized.
	•	Additional refinements based on user feedback.
	•	Marketing and referral features to encourage app growth.

Post-Version 3.0: Continuous Updates

	•	Regular Updates
	•	Bug fixes, performance enhancements, and new feature additions based on user feedback and market demands.