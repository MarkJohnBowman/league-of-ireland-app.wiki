League of Ireland App – User Guide
Overview
The League of Ireland App is a Progressive Web App (PWA) built using the Ionic Framework (v7+), Angular standalone components, and Capacitor plugins. The app allows users to view League of Ireland football teams, save favorites locally, and view device information.

Features
Browse Teams
View a full list of teams from a JSON data source.

Save Favorites
Save your favorite teams using local storage (Ionic Storage).

View Saved Teams
See all your saved teams and manage them (delete if needed).

Device Information
View the current device's model, platform, and OS version (Capacitor Device Plugin).

Pages Overview
Home Page
Entry point of the app

Includes navigation buttons to other pages

Shows basic device info (model, platform, OS version)

Teams Page
Fetches and displays a list of League of Ireland teams

Each team shows name and city

“Save” button stores a team to local storage

Saved Teams Page
Displays all teams saved locally

Each team has a “Delete” button to remove from saved list

Technologies Used
 Ionic Framework v7+

 Angular Standalone Components

 Capacitor Device Plugin

 @ionic/storage-angular

 Angular HttpClient & Observables
