EmojijHub
=========
Welcome to the Design Documentation for EmojiHub!
---------

EmojiHub allows users to interact by posting text content and reacting to posts using emojis, derived from their uploaded short videos. This guide provides an architectural overview, elucidating the interaction between the app's frontend and backend components and [content2], [content3], ...

## Table of Contents
* [1. Document Revision History](#1.-Document-Revision-History)
* [2. System Design](#2.-System-Design)

# 1. Document Revision History
2023/10/08 version 1.0.0

# 2. System Design
## 2.1. System Architecture
![high-level-architecture](https://github.com/snuhcs-course/swpp-2023-project-team-2/assets/86061157/01ef9bc8-8a8c-44de-92e6-82c08e42fdbb)

### [**Frontend**] Interactivity, Post Creation, and Reaction Handling
***
#### **Android Studio + Kotlin**
* **Role** : Acts as our core development base where the app is constructed and managed.
* **Technologies**:
  * **Android Jetpack**: Manages UI elements, navigation, and lifecycle operations.
  * **Retrofit**: Facilitates API calls to backend services, enabling smooth communication and data transfer.

### [**Backend**] User Management, Data Storage, and Processing
***
#### Firebase
* **Role** : Secure User Management and Dynamic Data Handling
* **Technologies**:
  * **Firebase Authentication**: Manages user authentication, ensuring secure access and session management.
  * **Firebase Storage**: Stashes user-uploaded videos and their corresponding recommended emojis.
  * **Firestore**: Handles metadata storage, including user profiles, posts, and potential additional data regarding user interactions.
#### **PyTorch X3D Model**
* **Role** : Analyzes user-uploaded short videos, generating the most relevant emoji for representation and reaction purposes.

### [Interaction Overview]
***
#### 1. User Authentication and Session Management
* Upon login or sign-up, user credentials are authenticated by Firebase Authentication via API calls conducted through Retrofit.

#### 2. Post Creation and Interaction
* Users create posts (simple text) that are stored in Firestore, becoming accessible to other users for interaction.

#### 3. Video Upload and Emoji Recommendation
* When reacting to a post, users upload a short video, sent to the Server with PyTorch X3D Model through Retrofit.
* The server processes the video, deduces an appropriate emoji, and sends it back to the user’s app, ensuring an intuitive and engaging reaction experience.

#### 4. Data Storage
* The original video and its correlating dynamic emoji are securely stored in Firebase Storage.
* Additional metadata, including user posts and the dynamic emoji-video pair associations, are documented in Firestore.

#### 5. Interaction Display
* When users view posts and reactions, data (posts, reactions, dynamic emojis) is retrieved from Firestore and Firebase Storage, displayed interactively through the UI powered by Android Jetpack.
