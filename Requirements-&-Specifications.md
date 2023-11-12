![EmojiHub](https://github.com/snuhcs-course/swpp-2023-project-team-2/assets/86061157/689bcc2e-a2da-4c1f-875c-76a152016f63)
<br/></br>
<br/></br>
# Document Revision History
`2023-10-08` Initial Requirements & Specifications draft w/o Use Cases and UI Requirements.<br/>
`2023-10-08 15:52` Added Use Cases. <br/>
`2023-10-22` Added details to "Project Abstract" and "User Interface Requirements". <br/>
`2023-11-08` Selected 5 major user stories and modified remaining TODOs. <br/>
`2023-11-12` Changed post reaction listing method from long tap to press emoji icons & fixed typos.
<br/><br/>


# Project Abstract
The emergence of short-form video content formats like YouTube Shorts and Instagram Reels has brought significant changes to the world of video content. Additionally, emojis are also evolving from simple graphic files into more dynamic forms, such as GIFs or Live Stickers in iOS 17. In line with this trend, we intend to develop a new form of social media that utilizes a new type of emoji called `dynamic emoji` which **maps video with a single emoji that most likely to represent the context of the video.** This new social media platform will utilize a fresh style of emojis that can maintain the concise and straightforward communication function of emojis while adding the dynamism and expressiveness that previous emojis lacked.

By embedding short videos into basic emojis, our app will *automatically select* the emoji that best represents the uploaded video. We aim to enhance the expressive capabilities of emojis while allowing users to maintain the essence of emojis. Users will be able to r**eact to text-based feeds with dynamic emojis**, and **share their own dynamic emojis with others!**

We believe that expressing thoughts using emojis and one’s own short videos can engage users more effectively than simply reacting with traditional emojis. Furthermore, users can explore and use the videos matched to emojis by other users, fostering a new emoji ecosystem. Users will explore a world of unique expressions, as each traditional emoji comes alive with endless creative possibilities from our community.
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
| Primary actor            | Registered user      |
| Preconditions     | User is at the login screen |
| Success end | Dynamic emoji is created & user saves it to collection or shares it to Emoji-Hub (optional depends on user's choice)
| Failure end | Dynamic emoji is not created
| |
| Main success scenario | 1. User enters userId and password. |
| | 2. System verifies and log user in. |
| | 3. User enters the `Emoji` tab and presses `New` button. |
| | 4. System check user permission on local repository and if it is not permitted yet, system requests user permission on it. |
| | 5. User permits system can reach his local repository. |
| | 6. System shows available videos in his local repository. |
| | 7. User selects a single video to be used for emoji matching. |
| | 8. System predicts emoji that best represents the video context and make the video-emoji pair to `dynamic emoji`. |
| | 9. System notifies to user that dynamic emoji is successfully made and recommends user to save it to collection. |
| | 10. User accept the recommendation. |
| | 11. System puts the created dynamic emoji to the user's collection. |
| | 12. System recommends user to share it to Emoji-Hub. |
| | 13. User accept the recommendation. | 
| | 14. System puts the created dynamic emoji to DB. |
| | 15. System re-presents `Emoji` tab.
| Extensions<br/> (error scenarios) | 2a. Password is incorrect <br/>&nbsp;&nbsp;2a.1 System returns user to login screen.<br/>&nbsp;&nbsp;2a.2 User backs out or tries again. |
| | 4a. User dismisses the permission. <br/>&nbsp;&nbsp;4a.1 System returns user to `Emoji` tab. <br/>&nbsp;&nbsp;4a.2 User backs out or tries again. |
| | 7a. No video is available. <br/>&nbsp;&nbsp;7a.1 System returns user to `Emoji` tab. <br/>&nbsp;&nbsp;7a.2 User backs out or takes/downloads a new video and tries again. <br/>7b. Selected video is too large to be used. <br/>&nbsp;&nbsp;7b.1 System returns user to video selection page. <br/>&nbsp;&nbsp;7b.2 User selects another video with small size or backs out and makes a clip of the video and tries again. |
| Variations<br/>(alternative scenarios)|  10. If user doesn't accept the recommendation, skip scenario 11.<br/>13. If user doesn't accept the recommendation, skip sscenario 14.


### 2. Save Dynamic Emoji from Emoji-Hub to Personal Collection
| Goal     |     **Save dynamic emoji from Emoji-Hub to personal collection**      |
|-------------------|---------------------------------|
| Primary actor            | Registered user      |
| Preconditions     | User is at the login screen |
| Success end | The selected dynamic emoji is saved to the user's collection 
| Failure end | The selected dynamic emoji is not saved to the user's collection 
| |
| Main success scenario | 1. User enters userId and password. |
| | 2. System verifies and log user in. |
| | 3. User enters the `Emoji` tab and browse the emojis by scrolling the screen. |
| | 4. User clicks the dynamic emoji that he is interested in and presses `save` button. |
| | 5. System puts the `emoji_id` of the selected emoji to the user's collection. |
| | 6. System notifies the task success to user and offers an option to navigate to `Profile` tab to see user's updated collection. |
| | 7. User confirms the option. |
| | 8. System navigates user to `Profile` tab and shows his updated collection. |
| Extensions<br/> (error scenarios) | 2a. Password is incorrect <br/>&nbsp;&nbsp;2a.1 System returns user to login screen.<br/>&nbsp;&nbsp;2a.2 User backs out or tries again. |
| | 4a. System cannot save the dynamic emoji. <br/>&nbsp;&nbsp;4a.1 System returns user to `Emoji` tab he was looking for. <br/>&nbsp;&nbsp;4a.2 User backs out or tries again. |
| | 8a. Collection is not updated. <br/>&nbsp;&nbsp;8a.1 User refreshes the page. <br/>&nbsp;&nbsp;8a.2 System retries to fetch updated user data.
| Variations<br/>(alternative scenarios)| 7. User dismisses the option and remains on `Emoji` tab.

### 3. Upload a Post in Feed Tab
| Goal     |     **upload a post in feed tab**      |
|-------------------|---------------------------------|
| Primary actor            | Registered user      |
| Preconditions     | User is at the login screen |
| Success end | A post is created and shared via `Feed`. |
| Failure end | A post is not created or is not shared via `Feed` |
| |
| Main success scenario | 1. User enters userId and password. |
| | 2. System verifies and log user in. |
| | 3. User enters the `Feed` tab and presses `create post` button. |
| | 4. System turns the page to the editable text block. |
| | 5. User writes a post with text and presses `upload` button. |
| | 6. System uploads the post to the DB and shows updated `Feed` tab. |
| Extensions<br/> (error scenarios) | 2a. Password is incorrect <br/>&nbsp;&nbsp;2a.1 System returns user to login screen.<br/>&nbsp;&nbsp;2a.2 User backs out or tries again. |
| | 5a. Written post exceeds the word limits. <br/>&nbsp;&nbsp; 5a.1 System notifies that the word limits and the content of the post needs to be reduced. <br/>&nbsp;&nbsp; 5a.2 User backs out or modifies the post and tries again.


### 4. React to a Post using a Dynamic Emoji
| Goal     |     **React to a post using a dynamic emoji**      |
|-------------------|---------------------------------|
| Primary actor            |  Registered user      |
| Preconditions     | User is at the login screen |
| Success end | Reaction to a post is made. |
| Failure end | Reaction to a post is not made. |
| |
| Main success scenario | 1. User enters userId and password. |
| | 2. System verifies and log user in. |
| | 3. User enters the `Feed` tab and presses `add-emoji-like-icon`. |
| | 4. System shows the list of available dynamic emojis from user's collection. |
| | 5. User selects a dynamic emoji to be shared from the list. |
| | 6. System add the reaction info to the post and visualize the user's reaction on post. |
| Extensions<br/> (error scenarios) | 2a. Password is incorrect <br/>&nbsp;&nbsp;2a.1 System returns user to login screen.<br/>&nbsp;&nbsp;2a.2 User backs out or tries again. |
| | 4a. User doesn't have dynamic emoji in his collection. <br/>&nbsp;&nbsp;4a.1 User backs out or performs `Use Case #1` or `Use Case #2` to add dynamic emoji to his collection. <br/>&nbsp;&nbsp;4a.2 User tries again with updated collection. |


### 5. Browse Posts in Feed Tab and See Dynamic Emoji Reactions
| Goal     |     **Browse posts in feed tab and see collection of dynamic emoji reactions related to each post**      |
|-------------------|---------------------------------|
| Primary actor            | User      |
| Preconditions     | User is at the login screen |
| Success end | A collection of dynamic emoji reactions are displayed. |
| Failure end | A collection of dynamic emoji reactions are not displayed. |
| |
| Main success scenario |1. User enters userId and password. |
| | 2. System verifies and log user in. |
| | 3. User enters the `Feed` tab and makes a long tab on the post he wants to see other users' reactions. |
| | 4. System gets the lists of dynamic emoji reactions of the post and display them on a new page. <br/>Reactions are classified with representative emojis which are also displayed in header. |
| | 5. User presses a specific emoji, let's say :smile: as an example. |
| | 6. System only selects reactions with :smile: emoji and display them. |
| Extensions<br/> (error scenarios) | 2a. Password is incorrect <br/>&nbsp;&nbsp;2a.1 System returns user to login screen.<br/>&nbsp;&nbsp;2a.2 User backs out or tries again. |
| Variations<br/>(alternative scenarios)| 1. Unregistered user presses `Try EmojiHub!` in login scren.<br/> 2. System allow the user to use the app with limited features. Limited features are:<br/>&nbsp;&nbsp;&nbsp;&nbsp;- Make custom dynamic emojis, Save dynamic emojis to a collection, Upload posts, Make reactions on posts.<br/>&nbsp;&nbsp;&nbsp;&nbsp;- Simly put, `preview mode` user is in `READ ONLY` mode.


<br/>

## User Stories

The main User stories are **#4, #7, #9, #10, #11**. <br/>
Browsing dynamic emojis in Emoji tab (story #5) and Posting (story #8) are also our key stories, but not accepted for UAT.

| | User Story | User Acceptance Criteria |
| --- | --- | --- |
| 1 | **As an** unregistered user, <br/> **I can** create my account using an ID, password, and email, <br/>**so that** I can log in and use the features of EmojiHub. | **Given** that `SignIn` tab appears as user first opens the app, <br/>**when** he presses `create account` button, <br/>**then** a page for creating account appears allowing users to put their ID, password, and E-mail. |
| 2 | **As a** registered user, <br/>**I can** log in to the EmojiHub, <br/> **so that** I can use abundant features of it. | **Given** that `SignIn` tab appears as user first opens the app, <br/>**when** he fills ID & password and presses `LogIn` button, <br/>**then** user authentication has passed and `Feed` tab will be shown as default. |
| 3 | **As an** unregistered user, <br/>**I can** explore EmojiHub features with `preview mode`, <br/>**so that** I can determine if it is worth to register to the EmojiHub. | **Given** that `Sign In` tab appears as user first opens the app,<br/>**when** he presses `start with guest mode` button, <br/>**then** he can use EmojiHub with limited features.<br/>(e.g. save dynamic emoji from `Emoji` tab to user *collection* will be blocked) |
| **4** | **As a** registered user, <br/>**I can** upload short video(*~5 seconds*) by pressing `transform` button in `Emoji` tab, <br/>**so that** I can create `dynamic emoji` and save it to my *collection*. And also can share it to Emoji-Hub. | **Given** that a user is registered, <br/>**when** he is in `Emoji` tab and he presses `transform` button and upload his short video from his local repository, <br/>**then** he gets `dynamic emoji` about the video and he can save it to his *collection*, which is visible in `Profile` tab. And he can also save it to `EmojiHub` to share his `dynamic emoji`s to other users. |
| 5 | **As a** registered user or unregistered user with `preview mode`, <br/>**I can** see the shared `dynamic emoji`s in `Emoji` tab, <br/>**so that** I can browse some amazing `dynamic emoji`s and save something I like. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Emoji` tab and scroll the screen up and down, <br/>**then** he can browse interesting `dynamic emoji`s. |
| 6 | **As a** registered user or unregistered user with `preview mode`, <br/>**I can** refresh the shared `dynamic emoji`s in `Emoji` tab by scrolling up at the top of the page, <br/>**so that** I can browse new `dynamic emoji`s and save something I like. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Emoji` tab and scroll the screen up at the top of the page <br/>**then** he can browse new `dynamic emoji`s. |
| **7** | **As a** registered user, <br/>**I can** save multiple `dynamic emoji`s made by other users to my *collection*, <br/>**so that** I can use them to react to posts on `Feed` Tab. | **Given** that a user is registered, <br/>**when** he is in `Emoji` tab of the app and he presses `save` button of an `dynamic emoji`, <br/>**then** the user can save the `dynamic emoji` to his *collection* so that he can use it for reacting to other users’ posts at Feed Tab. |
| 8 | **As a** registered user, <br/>**I can** upload a post in text form, <br/>**so that** other registered users and unregistered users with `preview mode` can see my post and (only) registered users can react to it in `Feed` tab. | **Given** that a user is registered, <br/>**when** he is in `Feed` tab of the app, after writing some words and pressing `create post` button, <br/>**then** a post will be created and be visible to other users in `Feed` Tab. |
| **9** | **As a** registered user, <br/>**I can** react to the existing posts with `dynamic emoji`s in my *collection*, <br/>**so that** I can communicate with the post author. | **Given** that a user is registered, <br/>**when** he is in `Feed` tab of the app and he presses `add-emoji-like-icon` and select a `dynamic emoji` to be shared from his *collection*, <br/>**then** the reaction is applied to the post and it is visible to registered users and unregistered users with `preview mode`. |
| **10** | **As a** registered user or unregistered user with `preview mode`, <br/>**I can** see the reactions related to any post, <br/>**so that** I can find out how other users think and feel about the post. | **Given** that a user is registered or unregistered with `preview mode`, <br/>**when** he is in `Feed` tab and press emoji icons at bottom left side of a post, <br/>**then** post related reactions page will appear in bottom up way. |
| **11** | **As a** registered user or unregistered user with `preview mode`, <br/>**I can** see the reactions on post for *only a single emoji class*, <br/>**so that** I can see reactions on certain mood. | **Given** that a user is registered or unregistered with `preview mode` and get a reaction page of a post(as `Acceptance Criteria #10`), <br/>**when** he presses specific emoji class in header, <br/>**then** reactions classified to the emoji *only* will be displayed. |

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
### ![Login & Signup](https://github.com/snuhcs-course/swpp-2023-project-team-2/blob/main/docs/images/Login_Signup.png)
### ![Feed Tab](https://github.com/snuhcs-course/swpp-2023-project-team-2/blob/main/docs/images/Feed_Tab.png)
Interaction with posts is only through reaction using dynamic emoji (i.e. no likes or comments). Dynamic emoji reactions will be displayed under each post like in the picture above. 

### ![Emoji Tab](https://github.com/snuhcs-course/swpp-2023-project-team-2/blob/main/docs/images/Emoji_Tab.png)
### ![Profile Tab](https://github.com/snuhcs-course/swpp-2023-project-team-2/blob/main/docs/images/Profile_Tab.png)