readme


# Cloud-Based Community Volunteer Management System

A responsive web application that lets a community organization register volunteers,
view and update their information, and remove records. Data is stored in
Firebase Realtime Database and updates in realtime without refreshing the page.

## Features

- Volunteer registration form (Create)
- Realtime volunteer table using `onValue()` (Read)
- Edit volunteer records (Update)
- Delete volunteer records with a confirmation dialog (Delete)
- Firebase Authentication (email/password, password reset)
- Form validation: required fields, email format, phone format, duplicate email
- Success and error messages for every operation
- Firebase Security Rules: only signed-in users can read or write data
- Responsive design with Bootstrap 5

## Technologies

- HTML5, CSS3, JavaScript (ES modules)
- Bootstrap 5.3
- Firebase Realtime Database and Firebase Authentication
- Git and GitHub

## Setup Instructions

1. Clone the repository:

   git clone https://github.com/PhuongNamSeven/volunteer-management-system.git
   cd volunteer-management-system
   
2. Open the folder in VS Code and run `index.html` with the Live Server extension.
  

## Security

- Database rules deny all access by default and allow read/write only to authenticated users
- The rules also validate each field's type, format and allowed values
- No passwords, private keys or service-account files are stored in the repository
- User input is escaped before it is rendered in the table

## Group Members and Responsibilities


1.Nam: github account: PhuongNamSeven 
User interface (Bootstrap), UPDATE and DELETE with confirmation modal,screenshots
 `feature/ui-form`, `feature/update-delete` 

2. Haydn: github account:  smirnoff-sunday 
Firebase configuration, CREATE and READ (realtime), README, final testing 
 `feature/create-read`, `feature/readme-testing` 

3. Ferguson: github account: fergusonijeboi7-ship-xi 
 Authentication, Security Rules, form validation 
`feature/auth`, `feature/security-validation` 

## Screenshots

See the `screenshots/` folder:

- `01-firebase-records.png`: records in Firebase Console
- [list the rest]

## Project Structure

```
volunteer-management-system/
├── index.html
├── css/style.css
├── js/
│   ├── app.js
│   ├── auth.js
│   ├── ui.js
│   └── firebase-config.js
├── screenshots/
└── README.md
```

