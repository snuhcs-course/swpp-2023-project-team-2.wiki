# Document Revision History
`2023-10-08` Initial Requirements & Specifications draft w/o Use Cases and UI Requirements.
<br/><br/>


# Project Abstract
The emergence of short-form video content formats like YouTube Shorts and Instagram Reels has brought significant changes to the world of video content. Additionally, emojis are also evolving from simple graphic files into more dynamic forms, such as GIFs or Live Stickers in iOS 17. In line with this trend, we intend to develop a new form of social media that utilizes a new type of emoji called `dynamic emoji` which **maps video with a single emoji that most likely to represent the context of the video.** This new social media platform will utilize a fresh style of emojis that can maintain the concise and straightforward communication function of emojis while adding the dynamism and expressiveness that previous emojis lacked.

By embedding short videos into basic emojis, our app will *automatically select* the emoji that best represents the uploaded video. We aim to enhance the expressive capabilities of emojis while allowing users to maintain the essence of emojis. Users will be able to r**eact to text-based feeds with dynamic emojis**, and **share their own dynamic emojis with others!**

We believe that expressing thoughts using emojis and one’s own short videos can engage users more effectively than simply reacting with traditional emojis. Furthermore, users can explore and use the videos matched to emojis by other users, fostering a new emoji ecosystem.
<br/><br/>


# Customer
Anyone who enjoys taking short videos and sharing them on Social Media.
<br/><br/>


# Competitive Landscape
| Baselines               |                        Post type                        |                       React type                        | Feed available | Count # Reactions | Can summarize video reactions' context? | Android support |
| ----------------------- | :-----------------------------------------------------: | :-----------------------------------------------------: | :------------: | :---------------: | :-------------------------------------: | :-------------: |
| Youtube Shorts          |                    short form video                     |                     comment[`text`]                     |       O        |         O         |                   N/A                   |        O        |
| Tictok                  |                    short form video                     |                     comment[`text`]                     |       O        |         O         |                   N/A                   |        O        |
| Instagram Reels         |                    short form video                     |       ❤️(like)<br/> comment[`text`, `GIPHY file`]        |       O        |         O         |                    X                    |        O        |
| GIPHY                   |               GIF,<br/> short form video                |                         ❤️(like)                         |       X        |         X         |                   N/A                   |        O        |
| Live Sticker from iOS17 | Live Sticker<br/>[**`customized dynamic image/video`**] | Live Sticker<br/>[**`customized dynamic image/video`**] |       X        |         X         |                   N/A                   |        X        |
| **EmojiHub (Ours)**     |                        **text**                         |   **dynamic emoji<br/>[`customized dynamic video`]**    |     **O**      |       **O**       |                  **O**                  |      **O**      |

In response to the boom in short-form videos, we aimed to create a social media platform that facilitates bidirectional short-form communication. Among the mentioned baselines, Instagram Reels utilized GIPHY content to enable bidirectional short-form communication. However, it was challenging to discern the meaning behind GIPHY reactions, making it difficult to gauge the overall trends in reactions.

Therefore, we devised a system where short-form videos are matched with emojis that best represent the content. This allows users to react to posts using videos while providing insights into the overall trends of video reactions based on the ratio of each emoji class. To maintain simplicity in implementation, we restricted posts to text only.
<br/><br/>


# Functional Requirements

## Use Cases

### 1. Make Customized Dynamic Emoji
| Goal     |     **Make customized dynamic emoji using ML inference and save it to collection or share it to Emoji-Hub**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | 
| Failure end |
| |
| Main success scenario |
| Extensions<br/> (error scenarios) |

--> will be replaced with use case diagram   

### 2. Save Dynamic Emoji from Emoji-Hub to Personal Collection
| Goal     |     **Save dynamic emoji from Emoji-Hub to personal collection**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | 
| Failure end |
| |
| Main success scenario |
| Extensions<br/> (error scenarios) |

### 3. Upload a Post in Feed Tab
| Goal     |     **upload a post in feed tab**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | 
| Failure end |
| |
| Main success scenario |
| Extensions<br/> (error scenarios) |

-> will be replaced with use case diagram

### 4. React to a Post using a Dynamic Emoji
| Goal     |     **React to a post using a dynamic emoji**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | 
| Failure end |
| |
| Main success scenario |
| Extensions<br/> (error scenarios) |

-> will be replaced with use case diagram

### 5. Browse Posts in Feed Tab and See Dynamic Emoji Reactions
| Goal     |     **Browse posts in feed tab and see collection of dynamic emoji reactions related to each post**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | 
| Failure end |
| |
| Main success scenario |
| Extensions<br/> (error scenarios) |

-> will be replaced with use case diagram

<br/>

## User Stories

| | User Stories | User Acceptance Criteria |
| --- | --- | --- |
| 1 | **As an** unregistered user, <br/> **I can** create my account using an ID, password, and email, <br/>**so that** I can log in and use the features of EmojiHub. | **Given** that `Sign In` tab appears as user first opens the app, <br/>**when** he presses `create account` button, <br/>**then** a page for creating account appears allowing users to put their ID, password, and E-mail. |
| 2 | **As a** registered user, <br/>**I can** log in to the EmojiHub, <br/> **so that** I can use abundant features of it. | **Given** that `Sign In` tab appears as user first opens the app, <br/>**when** he fills ID & password and presses `Log In` button, <br/>**then** user authentication has passed and `Feed` tab will be shown as default. |
| 3 | **As an** unregistered user, <br/>**I can** explore EmojiHub features with `preview mode`, <br/>**so that** I can determine if it is worth to register to the EmojiHub. | **Given** that `Sign In` tab appears as user first opens the app,<br/>**when** he presses `Try EmojiHub!`(***naming should be modified***) button <br/> (***this button should be like "Don't you have account? <br/> `create account` \ `Try EmojiHub`***), <br/>**then** he can use EmojiHub with limited features.<br/>(e.g. save dynamic emoji from `Emoji` tab to user *collection* will be blocked) |
| 4 | **As a** registered user, <br/>**I can** upload short video(*~5 seconds*) by pressing `New` button in `Emoji` tab, <br/>**so that** I can create `dynamic emoji` and save it to my *collection*.<br/>(***Is it ok just saying "my collection"?***) and also can share it to Emoji-Hub. | **Given** that a user is registered, <br/>**when** he is in `Emoji` tab and he presses `New` button and upload his short video from his local repository, <br/>**then** he gets `dynamic emoji` about the video and he can savt it to his *collection*, which is visible in `Profile` tab. And he can also save it to `Emoji-Hub` to share his `dynamic emoji`s to other users. |
| 5 | **As a** registed user or unregistered user with `preview mode`, <br/>**I can** see the shared `dynamic emoji`s in `Emoji` tab, <br/>**so that** I can browse some amazing `dynamic emoji`s and save something I like. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Emoji` tab and scroll the screen up and down, <br/>**then** he can browse interesting `dynamic emoji`s. |
| 6 | **As a** registed user or unregistered user with `preview mode`, <br/>**I can** refresh the shared `dynamic emoji`s in `Emoji` tab by scrolling up at the top of the page, <br/>**so that** I can browse new `dynamic emoji`s and save something I like. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Emoji` tab and scroll the screen up at the top of the page <br/>**then** he can browse new `dynamic emoji`s. |
| 7 | **As a** registered user, <br/>**I can** save multiple `dynamic emoji`s made by other users to my *collection*, <br/>**so that** I can use them to react to posts on `Feed` Tab. | **Given** that a user is registered, <br/>**when** he is in `Emoji` tab of the app and he presses `save` button of an `dynamic emoji`, <br/>**then** the user can save the `dynamic emoji` to his *collection* so that he can use it for reacting to other users’ posts at Feed Tab. |
| 8 | **As a** registered user, <br/>**I can** upload a post in text form, <br/>**so that** other registered users and unregistered users with `preview mode` can see my post and (only) registered users can react to it in `Feed` tab. | **Given** that a user is registered, <br/>**when** he is in `Feed` tab of the app, after writing some words and pressing `create post` button, <br/>**then** a post will be created and be visible to other users in `Feed` Tab. |
| 9 | **As a** registered user, <br/>**I can** react to the existing posts with `dynamic emoji`s in my *collection*, <br/>**so that** I can communicate with the post author. | **Given** that a user is registered, <br/>**when**he is in `Feed` tab of the app and he presses `add-emoji-like-icon` and select a `dynamic emoji` to be shared from his *collection*, <br/>**then** the reaction is applied to the post and it is visible to registered users and unregistered users with `preview mode`. |
| 10 | **As a** registered user or unregistered user with `preview mode`, <br/>**I can** see the reactions related to any post, <br/>**so that** I can find out how other users think and feel about the post. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Feed` tab and make a long tap on a post, <br/>**then** post related reactions page will appear in bottom up way.

<br/><br/>


# Non-functional Requirements

| | Requirement | Related Features | Descriptions |
| --- | --- | --- | --- |
| 1 | Security | User Authentication | User data will be encrypted when stored, and will not be accessible to third-parties without user’s consent. |
| 2 | ML inference latency | Make Dynamic Emoji | Video to emoji matching should be performed in short time so that user doesn’t feel boring or feel like the app stopped. |
| 3 | Qualitative ML<br/> inference accuracy | Make Dynamic Emoji | Emoji matching should be understandably accurate that user can trust the emoji matching algorithm works well. |
| 4 | Useful emoji classes | Make Dynamic Emoji | Emoji classes that will be mapped with videos should contain various, useful emojis. |
| 5 | Query latency | Emoji-Hub,<br/> Feed | Dynamic emojis and posts must be displayed in no more than 2 seconds.<br/> Query that happens to see users' reactions on the post must happen in no more than 2 seconds. |
| 6 | Refresh randomness | Emoji-Hub | Unlike Feed tab that fetch the posts in descending order of posted datetime, Emoji-Hub displays dynamic emoji tiles that are trending or lately shared, etc. As the purpose of Emoji-Hub tab is to show users that there are lots of interesting and most liked dynamic emojis, when user refreshes the Emoji-Hub tiles, the app should provide new dynamic emojis in some proportion. |

<br/><br/>


# User Interface Requirements