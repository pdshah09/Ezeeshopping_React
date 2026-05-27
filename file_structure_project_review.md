# **FILE\_STRUCTURE\_TREE**





my-react-native-app/

├── android/             <-- Native Android Java/Kotlin/Gradle code

├── ios/                 <-- Native iOS Objective-C/Swift/Xcode code

├── node\_modules/

├── src/                 <-- (Usually created by the developer)

│   ├── assets/

│   ├── components/

│   ├── screens/         <-- Represents full mobile pages/views

│   └── navigation/      <-- React Navigation setups

├── App.js               <-- The root React component

├── app.json             <-- App configuration (name, display name)

├── index.js             <-- Entry point (Registers the app with the OS)

├── metro.config.js      <-- Metro bundler configuration

└── package.json





my-react-app/

├── node\_modules/

├── public/

│   ├── favicon.ico

│   ├── index.html       <-- The single HTML page that loads the app

│   └── manifest.json

├── src/

│   ├── assets/          <-- Images, fonts, etc.

│   ├── components/      <-- Reusable UI pieces (Buttons, Headers)

│   ├── App.css          <-- Standard web stylesheets

│   ├── App.js           <-- The root React component

│   └── main.js/index.js <-- Mounts the React app to the HTML DOM

├── package.json

└── vite.config.js       <-- Or webpack.config.js





expo-app/

├── src/

│   ├── app/               # Expo Router (file-based routes)

│   ├── features/          # Flutter-like "feature modules"

│   │   ├── auth/

│   │   │   ├── login-screen.tsx

│   │   │   ├── components/

│   │   │   └── auth-store.tsx

│   │   └── home/

│   ├── components/        # Shared UI (like Flutter widgets)

│   │   ├── atoms/

│   │   └── organisms/

│   ├── hooks/             # Custom hooks (like Flutter providers)

│   ├── services/          # API calls (like Flutter services)

│   ├── models/            # TypeScript interfaces (like Dart models)

│   └── utils/

├── app.json

└── package.json

