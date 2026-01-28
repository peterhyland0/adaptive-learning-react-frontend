# Adaptive Learning App 📚

An intelligent, personalized learning mobile application built with React Native and Expo that adapts to individual learning styles and preferences. The app provides an interactive educational experience through various learning modalities including podcasts, flashcards, mind maps, and quizzes.

## 🌟 Key Features

### Adaptive Learning System
- **Personalized Learning Paths**: Tailored content delivery based on individual learning styles
- **Learning Style Assessment**: Comprehensive questionnaire to identify user's optimal learning approach (VAK - Visual, Auditory, Kinesthetic)
- **Progress Tracking**: Real-time monitoring of user progress across modules and submodules
- **AI-Powered Tutoring**: Real-time AI interaction using OpenAI's GPT-4 Realtime API for voice-based learning assistance

### Multiple Learning Modalities
- **Podcast Learning**: Audio-based content for auditory learners
- **Flashcards**: Interactive flashcard system for memorization and quick review
- **Mind Maps**: Visual representation of concepts and their relationships
- **Quizzes**: Interactive assessments to test knowledge retention

### User Management
- **Firebase Authentication**: Secure user authentication and authorization
- **Profile Management**: Personalized user profiles with learning preferences
- **Progress Analytics**: Track learning progress and performance metrics
- **Cloud Storage**: Firebase-based storage for user-generated content and materials

### Content Management
- **Module Organization**: Hierarchical content structure (Modules → Submodules)
- **File Uploads**: Support for various document types and media files
- **Document Processing**: Integration for processing uploaded learning materials

## 🛠 Technology Stack

### Frontend
- **React Native** (0.74.1) - Cross-platform mobile framework
- **Expo** (~51.0.9) - Development platform for universal React applications
- **React Navigation** (v6) - Navigation library for screen management

### Backend & Database
- **Firebase**
  - Firebase Auth - User authentication
  - Cloud Firestore - NoSQL database for user data and content
  - Firebase Storage - File storage for media and documents

### AI/ML Integration
- **OpenAI GPT-4 Realtime API** - Real-time voice AI tutoring
- **WebRTC** - Real-time communication for AI voice features

### Key Dependencies
- **React Native Firebase** - Firebase integration for React Native
- **Lottie React Native** - Animations
- **React Native Vector Icons** - Icon library
- **React Native Paper** - Material Design UI components
- **React Native WebRTC** - WebRTC implementation for real-time communication
- **React Native Document Picker** - File selection functionality
- **React Native Image Picker** - Image and media selection

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Git**
- **Expo CLI**: `npm install -g expo-cli`

### Platform-Specific Requirements

#### For Android Development:
- **Android Studio** (latest version)
- **Android SDK**
- **Java Development Kit (JDK)**
- **Physical Android device** or **Android Emulator**

#### For iOS Development:
- **macOS** (required for iOS development)
- **Xcode** (latest version from Mac App Store)
- **CocoaPods**: `sudo gem install cocoapods`
- **Physical iOS device** or **iOS Simulator**

### Firebase Setup
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable the following services:
   - Authentication (Email/Password)
   - Cloud Firestore
   - Storage
3. Download configuration files:
   - **Android**: `google-services.json` → Place in `/android/app/`
   - **iOS**: `GoogleService-Info.plist` → Place in `/ios/AdaptiveLearningApp/`

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/peterhyland0/adaptive-learning-app.git
cd adaptive-learning-app
```

### 2. Install Dependencies
```bash
npm install --legacy-peer-deps
```

### 3. Environment Configuration
Create a `.env` file in the root directory with the following variables:
```env
EXPO_PUBLIC_SERVER_URL=your_backend_server_url
```

### 4. Platform-Specific Setup

#### Android Setup

1. **Prebuild the Android project:**
   ```bash
   npx expo prebuild --platform android
   ```

2. **Open Android Studio:**
   - Open the `/android` directory in Android Studio
   - Let Gradle sync complete

3. **Connect your Android device** (or start an emulator)

4. **Set up port forwarding:**
   ```bash
   adb reverse tcp:8081 tcp:8081
   ```

5. **Start the Metro bundler:**
   ```bash
   npx expo start
   ```

6. **Run the app:**
   - In Android Studio, click the "Run" button (green play icon)
   - Or use command line: `npm run android`

#### iOS Setup

1. **Prebuild the iOS project:**
   ```bash
   npx expo prebuild --platform ios
   ```

2. **Install CocoaPods dependencies:**
   ```bash
   cd ios
   pod install
   cd ..
   ```

3. **Add Firebase configuration:**
   - Download `GoogleService-Info.plist` from Firebase Console
   - Place it in `/ios/AdaptiveLearningApp/` directory

4. **Open in Xcode:**
   ```bash
   open ios/AdaptiveLearningApp.xcworkspace
   ```

5. **Configure signing:**
   - Select your development team in Xcode
   - Configure bundle identifier if needed

6. **Start the Metro bundler:**
   ```bash
   npx expo start
   ```

7. **Run the app:**
   - In Xcode, select your device/simulator
   - Press `⌘ + R` to build and run

**Note**: iOS development requires a Mac. For non-Mac users, consider using:
- **Expo Go app** for testing during development
- **EAS Build** for cloud-based iOS builds

### 5. Development Workflow

After making code changes:
1. Save the file
2. The app will automatically reload (Fast Refresh)

After installing new dependencies:
```bash
npm install <package-name>
# Then rebuild for your platform
npx expo prebuild --clean
```

## 📁 Project Structure

```
adaptive-learning-app/
├── src/
│   ├── api/                      # API integration layer
│   │   ├── LogIn.js             # User authentication
│   │   ├── signUp.js            # User registration
│   │   ├── RealtimeAI.js        # AI tutoring integration
│   │   ├── getModulesByUser.js  # Fetch user modules
│   │   ├── getSubmodulesByModuleId.js
│   │   ├── updateUserProgress.js
│   │   ├── updateUserLearningStyle.js
│   │   └── uploadFile.js        # File upload handling
│   │
│   ├── ui/
│   │   └── screens/             # App screens
│   │       ├── splashScreen/    # Initial loading screen
│   │       ├── signUpView/      # User registration flow
│   │       ├── uploadView/      # Content upload interface
│   │       ├── learningStyleView/ # Learning style assessment
│   │       ├── modulesView/     # Main modules screen
│   │       ├── submodulesView/  # Submodule screens
│   │       │   ├── podcastSubmodule/
│   │       │   ├── flashCardSubmodule/
│   │       │   ├── mindMapSubmodule/
│   │       │   └── quizSubmodule/
│   │       └── profileView/     # User profile management
│   │
│   ├── components/              # Reusable UI components
│   │   ├── CustomBottomBar.js
│   │   └── animations/
│   │
│   ├── util/                    # Utility functions
│   │   ├── SessionContext.js   # Global session management
│   │   ├── checkNetworkConnected.js
│   │   └── downloadAudioFile.js
│   │
│   └── assets/                  # Images, animations, icons
│       ├── images/
│       └── animations/
│
├── android/                     # Android native code
├── ios/                        # iOS native code
├── App.js                      # Root component
├── index.js                    # Entry point
├── app.json                    # Expo configuration
├── package.json                # Dependencies
└── babel.config.js            # Babel configuration
```

## 🔧 Configuration

### App Configuration (`app.json`)

The `app.json` file contains Expo configuration including:
- App name and slug
- Version information
- Platform-specific settings (iOS/Android)
- Permissions configuration
- Plugin configuration

### Firebase Configuration

Firebase is initialized in `App.js`. Ensure your Firebase configuration files are properly placed:
- Android: `/android/app/google-services.json`
- iOS: `/ios/AdaptiveLearningApp/GoogleService-Info.plist`

### Environment Variables

Access environment variables in your code:
```javascript
const serverUrl = process.env.EXPO_PUBLIC_SERVER_URL;
```

## 📱 Usage Guide

### For Students

1. **Sign Up/Login**: Create an account or log in with existing credentials
2. **Learning Style Assessment**: Complete the initial questionnaire to identify your learning style
3. **Upload Materials**: Upload study materials and documents
4. **Browse Modules**: Access your learning modules organized by subject
5. **Choose Learning Mode**: Select from podcasts, flashcards, mind maps, or quizzes
6. **Track Progress**: Monitor your learning progress and performance
7. **AI Tutor**: Interact with the AI tutor for real-time assistance

### For Administrators

1. **Student Management**: View and manage student accounts
2. **Content Organization**: Organize modules and submodules
3. **Progress Monitoring**: Track student progress across modules

## 🔌 API Integration

### Authentication API
```javascript
import { login } from './src/api/LogIn';
const user = await login(email, password);
```

### Module Management
```javascript
import { getModulesByUser } from './src/api/getModulesByUser';
const modules = await getModulesByUser(userId);
```

### Real-time AI Integration
```javascript
import RealtimeAI from './src/api/RealtimeAI';
const aiTutor = new RealtimeAI({ moduleContent });
await aiTutor.start();
```

## 🧪 Testing

Run tests (if configured):
```bash
npm test
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

### Development Guidelines

- Follow React Native best practices
- Maintain consistent code style
- Write clear commit messages
- Test on both iOS and Android platforms before submitting
- Update documentation as needed

## 🐛 Troubleshooting

### Common Issues

**Metro bundler not starting:**
```bash
npx expo start --clear
```

**Android build fails:**
```bash
cd android
./gradlew clean
cd ..
npx expo prebuild --clean
```

**iOS build fails:**
```bash
cd ios
pod deintegrate
pod install
cd ..
```

**Firebase not working:**
- Verify configuration files are in the correct locations
- Check that Firebase services are enabled in console
- Ensure bundle identifiers match Firebase project settings

## 📄 License

This project is private. All rights reserved.

## 👥 Authors

- **Peter Hyland** - [@peterhyland0](https://github.com/peterhyland0)

## 📞 Support

For issues, questions, or contributions, please:
- Open an issue on GitHub
- Contact the development team

## 🙏 Acknowledgments

- Expo team for the excellent development framework
- React Native community for continuous support
- Firebase for backend infrastructure
- OpenAI for AI integration capabilities

---

**Note**: This app is under active development. Features and documentation are subject to change.
