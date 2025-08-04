Foreign Currency Exchange Desktop App
This is a local-first desktop application for managing foreign currency exchange operations, designed with separate panels for administrators and employees. It uses your computer's local storage to save all data, so no internet connection or external database is required.

Features
Admin Dashboard: View real-time reports on total buy and sell values (in BDT) and the current stock of all currencies.

Currency Management: Add, edit, and delete foreign currencies, including their base rates (in BDT) and stock quantities.

User Management: Create and delete employee accounts with a simple username (max 6 characters) and password.

Transaction Recording: Employees can perform buy and sell transactions, with automatic stock validation and updates.

Transaction History: A dedicated page for the admin to view all transactions, including calculated profit/loss per transaction.

Data Export: Download a .csv or .json file of all transaction data for easy reporting and analysis.

Customization: Customize the app's name and logo from the settings.

Getting Started
To run this application locally, you need Node.js and a code editor like VS Code.

Clone or Download: Get the project code to your local machine.

Install Dependencies: Open a terminal in the project directory and install the necessary packages.

npm install

Start the App: Run the following command to launch the app in your browser.

npm start

The application will open automatically at http://localhost:3000.

How to Use
Admin Login: Use the username admin and password admin to access the full administrative panel.

Employee Login: Use employee and employee to access the employee-only transaction panel.

Data Persistence: All your changes are saved automatically in your browser's local storage. This means your data will remain even if you close and reopen the app.

Data Storage Location
All application data is stored in your web browser's local storage. You can view this data by opening your browser's Developer Tools (F12 or Cmd + Option + I), navigating to the Application tab, and selecting Local Storage.

Building a Desktop Installer
If you wish to convert this web app into a distributable desktop application for Windows or macOS, you can use Electron and Electron-builder.

For Windows: npm run electron-dist will create an .exe file.

For macOS: npm run electron-dist will create a .dmg file.
