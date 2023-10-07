EmojijHub
=========
Welcome to the Design Documentation for EmojiHub!
---------

This platform allows users to interact by posting text content and reacting to posts using emojis, derived from their uploaded short videos. This guide provides an architectural overview, elucidating the interaction between the app's frontend and backend components and [TODO].

## Table of Contents
* [1. Document Revision History](#1.-Document-Revision-History)
* [2. System Design](#2.-System-Design)

# 1. Document Revision History
### 2023/10/08 version 1.0.0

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
#### Firebase : Secure User Management and Dynamic Data Handling
* **Technologies**:
  * **Firebase Authentication**: Manages user authentication, ensuring secure access and session management.
  * **Firebase Storage**: Stashes user-uploaded videos and their corresponding recommended emojis.
  * **Firestore**: Handles metadata storage, including user profiles, posts, and potential additional data regarding user interactions.
#### **PyTorch X3D Model**:Analyzes user-uploaded short videos, generating the most relevant emoji for representation and reaction purposes.

### [Interaction Overview]
***
#### **1. User Authentication and Session Management**
* Upon login or sign-up, user credentials are authenticated by Firebase Authentication via API calls conducted through Retrofit.

#### **2. Post Creation and Interaction**
* [TODO]
[TODO]
