## Table of Contents
* [1 Requirements addressed in this milestone](#1-requirements-addressed-in-this-milestone)

* [2 Deliverables](#2-deliverables)
    * [2.1 List and status of deliverables](#21-list-and-status-of-deliverables)
    * [2.2 UX Design](#22-ux-design)
    * [2.3 W3C Standard](#23-w3c-standard)
    * [2.4 API Documentation](#24-api-documentation)   
* [3 Testing](#3-testing)
    * [3.1 The general test plan for the project](#31-the-general-test-plan-for-the-project)
    * [3.2 Generated unit test reports](#32-generated-unit-test-reports)
        * [3.2.1 Backend](#321-backend)
        * [3.2.2 Frontend](#322-frontend)
        * [3.2.3 Mobile](#323-mobile)

* [4 Planning and team process](#4-planning-and-team-process)
    * [4.1 Changes since first milestone](#41-changes-since-first-milestone)
    * [4.2 Plan for completing the project](#42-plan-for-completing-the-project)
    * [4.3 Project plan](#43-project-plan)

* [5 Evaluation](#5-evaluation)
    * [5.1 Summary of customer feedback and reflections](#51-summary-of-customer-feedback-and-reflections)
    * [5.2 Evaluation of the status of project deliverables](#52-evaluation-of-the-status-of-project-deliverables)
    * [5.3 Evaluation of tools and processes](#53-evaluation-of-tools-and-processes)

* [6 Individual Contributions](#6-individual-contributions)



# 1 Requirements addressed in this milestone


# 2 Deliverables

## 2.1 List and status of deliverables

| Deliverable | Status |
|-|-|
|[Project Repository](https://github.com/bounswe/bounswe2024group8)|Completed & Maintained|
|[Issues](https://github.com/bounswe/bounswe2024group8/issues)|Completed & Maintained|
|[Weekly Meeting and Lab Notes](https://github.com/bounswe/bounswe2024group8/wiki)|Completed|
|[RAM](https://github.com/bounswe/bounswe2024group8/wiki/CMPE-451-%E2%80%90-Responsibility-Assignment-Matrix-(RAM))|Completed|
|[Second Customer Milestone Report](https://github.com/bounswe/bounswe2024group8/wiki/Second-Customer-Milestone-Report)|Completed|
|[Deployed Backend](http://34.32.44.43:8080/)|Completed|
|[Deployed Frontend](http://34.32.44.43:3000/)|Completed|
|[Mobile Apk](https://github.com/bounswe/bounswe2024group8/releases/tag/customer-milestone-2)|Completed |
|[Release Version](https://github.com/bounswe/bounswe2024group8/releases/tag/customer-milestone-2)|Completed |

## 2.2 UX Design

## 2.3 W3C Standard

We decided to use the annotation W3C standard for our project. Our implementation leverages the W3C Web Annotation Data Model to provide a robust annotation system. The backend server is designed with three core entities: Annotation, Body, and Target. The Body entity is represented as a simple string to store annotation content. The Target entity utilizes the Text Position Selector, with attributes like start, end, id, type, post, and comment, enabling precise text selection. The Annotation entity captures metadata such as id, type, motivation, target, body, creator, created, and modified timestamps. On the frontend and mobile applications, users can select text within a post and create annotations. Once the annotation is confirmed, a POST request is sent to the backend with a JSON payload containing target, body, access token, and either a post id or comment id. An example of the response JSON structure from the backend is as follows:

```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno6",
  "type": "Annotation",
  "bodyValue": "Comment text",
  "creator": {
    "id": "http://example.org/user1",
    "type": "Person",
    "nickname": "pseudo"
  },
  "created": "2021-06-01T12:00:00Z",
  "target": {
    "source": "http://example.org/ebook1",
    "selector": {
      "type": "TextPositionSelector",
      "start": 412,
      "end": 795
    }
  }
}
```
To enhance the user experience, the frontend allows users to toggle annotations visibility by enabling an annotation view mode. Once enabled, annotations are highlighted within the text. Clicking on a highlighted section reveals detailed annotation data, including the author's identity and the annotation content.

This implementation ensures seamless annotation management, enhancing content interaction and supporting collaborative annotation workflows.

## 2.4 API Documentation





# 3 Testing

## 3.1 The general test plan for the project



## 3.2 Generated unit test reports

### 3.2.1 Backend


### 3.2.2 Frontend


### 3.2.3 Mobile


# 4 Planning and team process

## 4.1 Changes since first milestone

By far, the most significant changes on our work methodologies are about the communication quality and frequency. All three teams were always in touch during the implementation phase, which prevented any potential bottlenecks. Frontend and mobile teams being able to run the latest state of the backend on their local machines saved us a lot of time, as they no longer had to wait until deployment to finalize their implementations. Moreover, we have also managed to divide and prioritize the responsibilities in a more efficient manner, compared to the first milestone. Finally, we have spent a lot more effort for the presentation this time, which we think helped properly expressing what our application is.

## 4.2 Plan for completing the project

## 4.3 Project plan

# 5 Evaluation

## 5.1 Summary of customer feedback and reflections

### 5.1.1 Design Improvements
- **Current Issue**: The design of the model viewer screen and its ratio do not fully meet user expectations, and the perspective options are limited.
- **Suggested Improvement**: 
   - Change the closed screen of the model viewer.
   - Adjust the ratio of the model viewer for better presentation.
   - Add a "reset perspective" feature for users to easily return to the default view.

### 5.1.2 Tournament
- **Current Issue**: The current tournament measurement criteria may not adequately reflect the full range of participant abilities and achievements.
- **Suggested Improvement**: Introduce different measurement criteria for tournaments to evaluate various aspects like creativity, technical skills, and user engagement.

### 5.1.3 Create Post
- **Current Issue**: Users may not always provide enough context or details when sharing their designs.
- **Suggested Improvement**: Add design tags or a form that encourages users to provide more information about their design, fostering a more informative and engaging sharing process.

## 5.2 Evaluation of the status of project deliverables

After the first milestone, we were able to increase our pace significantly, which helped introducing plenty of new features in the second milestone. Therefore, we are satisfied with our performance overall, yet there are still room for improvement in certain processes. For backend and frontend development, we have managed to implement all the features we were initially planning. On the other hand, our current mobile implementation still lacks several major features. Furthermore, since we have shifted our focus to the development for this milestone, certain documentation work became outdated and incomplete.

## 5.3 Evaluation of tools and processes



# 6 Individual Contributions
## [Yekta Ercul](https://github.com/bounswe/bounswe2024group8/wiki/Yekta-Eren-Ercul)


- Responsibilities:

- Main Contributions:

- API Contributions:


- Code-related significant issues:



- Management-related significant issues:

  

- Pull Requests:

- Additional Information:



## [Eren Donmez](https://github.com/bounswe/bounswe2024group8/wiki/Eren-Donmez)

- Responsibilities:
As part of the mobile team, I was mainly responsible for implementing features as specified in the requirements document, and implementing backend integration for the mobile app.


- Main Contributions:
After the first customer milestone, I implemented a post creation screen for the mobile app, as part of Lab 6 ([#288](https://github.com/bounswe/bounswe2024group8/issues/288)). During Lab 7, as part of UI/UX improvements, I implemented a return to login button to the register screen ([#318](https://github.com/bounswe/bounswe2024group8/issues/318)). I implemented the profile screen, showing some details about the user and their last posts ([#319](https://github.com/bounswe/bounswe2024group8/issues/319), [#372](https://github.com/bounswe/bounswe2024group8/issues/372)). I connected the feed page that was prepared before the first customer milestone to the backend ([#351](https://github.com/bounswe/bounswe2024group8/issues/351)). I implemented the follow, comment, like/dislike, and 3D model file upload/download features and connected them to their respective endpoints in the backend([#354](https://github.com/bounswe/bounswe2024group8/issues/354), [#357](https://github.com/bounswe/bounswe2024group8/issues/357), [#367](https://github.com/bounswe/bounswe2024group8/issues/367)). Finally, I connected the category feature to the backend ([#369](https://github.com/bounswe/bounswe2024group8/issues/369)).


- API Usages:
I have used the following API endpoints in their respective environments:

| Endpoint | Issue | PR |
| :-----: | :---: | :-: |
| Create Post | [#288](https://github.com/bounswe/bounswe2024group8/issues/288) | [#295](https://github.com/bounswe/bounswe2024group8/pull/295) |
| Get Feed | [#351](https://github.com/bounswe/bounswe2024group8/issues/351) | [#350](https://github.com/bounswe/bounswe2024group8/pull/350)|
| Get Posts in Category | [#351](https://github.com/bounswe/bounswe2024group8/issues/351) | [#350](https://github.com/bounswe/bounswe2024group8/pull/350)|
| Get Posts by User | [#372](https://github.com/bounswe/bounswe2024group8/issues/372) | [#373](https://github.com/bounswe/bounswe2024group8/pull/373)|
| Follow Category | [#354](https://github.com/bounswe/bounswe2024group8/issues/354) | [#356](https://github.com/bounswe/bounswe2024group8/pull/356)|
| Create Comment | [#357](https://github.com/bounswe/bounswe2024group8/issues/357) | [#358](https://github.com/bounswe/bounswe2024group8/pull/358)|
| React to Post | [#357](https://github.com/bounswe/bounswe2024group8/issues/357) | [#358](https://github.com/bounswe/bounswe2024group8/pull/358)|
| React to Comment | [#357](https://github.com/bounswe/bounswe2024group8/issues/357) | [#358](https://github.com/bounswe/bounswe2024group8/pull/358)|
| Get All Categories | [#369](https://github.com/bounswe/bounswe2024group8/issues/369) | [#370](https://github.com/bounswe/bounswe2024group8/pull/370)|

- Code-related significant issues:

| Summary | Issue | PR |
| :-----: | :---: | :-: |
| Implement post creation | [#288](https://github.com/bounswe/bounswe2024group8/issues/288) | [#295](https://github.com/bounswe/bounswe2024group8/pull/295) |
| Implement profile screen | [#319](https://github.com/bounswe/bounswe2024group8/issues/319), [#372](https://github.com/bounswe/bounswe2024group8/issues/372) | [#350](https://github.com/bounswe/bounswe2024group8/pull/350)|
| Connect feed page to backend | [#351](https://github.com/bounswe/bounswe2024group8/issues/351) | [#350](https://github.com/bounswe/bounswe2024group8/pull/350)|
| Implement follow category | [#354](https://github.com/bounswe/bounswe2024group8/issues/354) | [#356](https://github.com/bounswe/bounswe2024group8/pull/356)|
| Implement comments | [#357](https://github.com/bounswe/bounswe2024group8/issues/357) | [#358](https://github.com/bounswe/bounswe2024group8/pull/358)|
| Implement 3D model file upload/download | [#367](https://github.com/bounswe/bounswe2024group8/issues/367) | [#368](https://github.com/bounswe/bounswe2024group8/pull/368)|
| Connect categories page to backend | [#369](https://github.com/bounswe/bounswe2024group8/issues/369) | [#370](https://github.com/bounswe/bounswe2024group8/pull/370)|


- Pull Requests:
I have participated in the following pull requests: [#295](https://github.com/bounswe/bounswe2024group8/pull/295), [#330](https://github.com/bounswe/bounswe2024group8/pull/330), [#350](https://github.com/bounswe/bounswe2024group8/pull/350),
[#356](https://github.com/bounswe/bounswe2024group8/pull/356),
[#358](https://github.com/bounswe/bounswe2024group8/pull/358), [#370](https://github.com/bounswe/bounswe2024group8/pull/370), [#373](https://github.com/bounswe/bounswe2024group8/pull/373). The contents of each PR are summarized in the tables above.

## [Ersel Çanakçılı](https://github.com/bounswe/bounswe2024group8/wiki/Ersel-%C3%87anak%C3%A7%C4%B1l%C4%B1)

- Responsibilities:

   

- Main Contributions:

- API Contributions:

   
- Code-related significant issues:

   

- Management-related significant issues:

  

- Pull Requests:

  

- Additional Information:

   

## [Oğuz Kağnıcı](https://github.com/bounswe/bounswe2024group8/wiki/Oğuz-Kağnıcı)

- Responsibilities:
I was mainly working on user-post interaction features for backend, including reactions, comments, search, achievements.


- Main Contributions:
I have spent most of my time doing development and implementing core features in backend. After the first customer milestone, I have started by finalizing Wikidata queries for semantic search and incorporating it to the post search function. [#307](https://github.com/bounswe/bounswe2024group8/issues/307) Then, I have implemented comment feature that allows users to interact with the existing posts. [#270](https://github.com/bounswe/bounswe2024group8/issues/270) Afterwards, I have also implemented reactions (like, dislike, bookmark), which was a tedious experience, as it was heavily dependent on post and comment features and therefore required careful version control management [#269](https://github.com/bounswe/bounswe2024group8/issues/269). I have also done several documentation work in Labs. For instance, I have written one of the user stories representing several UX decisions [#296](https://github.com/bounswe/bounswe2024group8/issues/296). Regarding Labs, I have also managed our branch and version control structure to be able to create desired deliverables [#315](https://github.com/bounswe/bounswe2024group8/issues/315). Next, I have implemented the user achievement feature, which allows users to earn points based on their activities on our app and fixed minor bugs before completing our deliverable [#343](https://github.com/bounswe/bounswe2024group8/issues/343), [#349](https://github.com/bounswe/bounswe2024group8/issues/349), [#361](https://github.com/bounswe/bounswe2024group8/issues/361), [#362](https://github.com/bounswe/bounswe2024group8/issues/362). Then, I have implemented unit tests for post and user services. Finally, I have decided which categories to include and also prepared the scenario for the customer milestone demo.

- API Contributions:

| Summary | Issue | PR |
| :-----: | :---: | :-: |
| Implement Comments | [#270](https://github.com/bounswe/bounswe2024group8/issues/270) | [#273](https://github.com/bounswe/bounswe2024group8/pull/273) |
| Implement Reactions | [#269](https://github.com/bounswe/bounswe2024group8/issues/269) | [#293](https://github.com/bounswe/bounswe2024group8/pull/293)|
| Implement Achievements | [#343](https://github.com/bounswe/bounswe2024group8/issues/343) | [#344](https://github.com/bounswe/bounswe2024group8/pull/344)|
| Implement Post Retrieval Endpoints | [#307](https://github.com/bounswe/bounswe2024group8/issues/307) | [#320](https://github.com/bounswe/bounswe2024group8/pull/320)|


- Code-related significant issues:

| Summary | Issue | PR |
| :-----: | :---: | :-: |
| Review Tournament Implementation PR | | [#309](https://github.com/bounswe/bounswe2024group8/pull/309)|
| Review User Followings Implementation PR | | [#325](https://github.com/bounswe/bounswe2024group8/pull/325)|
| Review Annotation Implementation PR | | [#326](https://github.com/bounswe/bounswe2024group8/pull/326)|
| Write unit tests for Post and User services | [#366](https://github.com/bounswe/bounswe2024group8/issues/366) | |




- Management-related significant issues:

| Summary | Issue |
| :-----: | :---: |
| Writing user story for UX | [#296](https://github.com/bounswe/bounswe2024group8/issues/296) |
| Creating&Maintaining branches for Lab 7 | [#315](https://github.com/bounswe/bounswe2024group8/issues/315) |
| Preparing scenarios for customer milestone 2 presentation | [#384](https://github.com/bounswe/bounswe2024group8/issues/384) |
| Choosing categories for the app | [#371](https://github.com/bounswe/bounswe2024group8/issues/371) |

- Pull Requests:
As mentioned above, I have reviewed the pull requests regarding tournament, user following and annotation endpoint implementations. [#309](https://github.com/bounswe/bounswe2024group8/pull/309), [#325](https://github.com/bounswe/bounswe2024group8/pull/325), [#326](https://github.com/bounswe/bounswe2024group8/pull/326) Then, I have implemented comments, reactions, achievements, post retrieval and created a pull requests. [#273](https://github.com/bounswe/bounswe2024group8/pull/273), [#293](https://github.com/bounswe/bounswe2024group8/pull/293), [#344](https://github.com/bounswe/bounswe2024group8/pull/344), [#320](https://github.com/bounswe/bounswe2024group8/pull/320).

- Additional Information:
I have also conducted a research about implementation of the web annotation model standard and participated in all meetings.


## [Onur Çerli](https://github.com/bounswe/bounswe2024group8/wiki/Onur-%C3%87erli)
- Responsibilities: 
 

- Main Contributions:

- API Contributions:
 

- Code-related significant issues:

  
- Management-related significant issues:

 

- Pull Requests:  
   
## [Deniz Ulaş Poyraz](https://github.com/bounswe/bounswe2024group8/wiki/Deniz-Ula%C5%9F-Poyraz)

- Responsibilities:
My main responsibilities for milestone 2 were ensuring the frontend application gets completed, completing key components (Search Results, Tournaments, Annotations) and connecting several components to our backend application (Feed, categories, annotations, create post, change profile picture, change password).

- Main Contributions:
After splitting our tasks to complete the frontend application, I was assigned to several functionality tasks. Until milestone 1, our frontend app displayed all 3D models as soon as the feed loaded. This behaviour caused our app to freeze/lag for several seconds. To fix this I made our posts render 3D models conditionally [#259](https://github.com/bounswe/bounswe2024group8/issues/259). We also didnt have the generic feed to show recommended posts, I implemented it [#263](https://github.com/bounswe/bounswe2024group8/issues/263). Our sidebar and feed were not properly working with the app categories, I made them display the current category [#264](https://github.com/bounswe/bounswe2024group8/issues/264). After that I implemented the download 3d model function [#266](https://github.com/bounswe/bounswe2024group8/issues/266). For our lab 5 pull request, I initalized our annotation logic with proper interfaces [pr277](https://github.com/bounswe/bounswe2024group8/pull/277). I then initialized the vertical menu that allows users to access several functionalities [#278](https://github.com/bounswe/bounswe2024group8/issues/278). In lab 6 Ersel and I started working on post pages [#287](https://github.com/bounswe/bounswe2024group8/issues/287) and feed tabs [#298](https://github.com/bounswe/bounswe2024group8/issues/298). We completed almost every feature that week. In lab 7 Ersel and I decided to complete the post creation component [#322](https://github.com/bounswe/bounswe2024group8/issues/322). After that I connected the component to backend [#334](https://github.com/bounswe/bounswe2024group8/issues/334). I completed the display logic of annotations [#342](https://github.com/bounswe/bounswe2024group8/issues/342) along with annotation creation dialog that lied in the vertical menu [#341](https://github.com/bounswe/bounswe2024group8/issues/341). Towards the end I completed the tournament information component and the leaderboard pages [#355](https://github.com/bounswe/bounswe2024group8/issues/355). The last day our goal was to complete our application as soon as possible, therefore as the frontend group we didn't want to open issues and waste time. Therefore, I'm going to refer to my commits for some of my contributions. I completed the challenge post function and connected to backend [(Commit)](https://github.com/bounswe/bounswe2024group8/commit/bed378c2ba880576867931c0ca49509ef242ab18). I connected change profile photo function to backend [(Commit)](https://github.com/bounswe/bounswe2024group8/commit/a0a5174c0fa3332c54bcb32c6712fb016eac93d7) and I added the achievements dialog to profile pages [(Commit)](https://github.com/bounswe/bounswe2024group8/commit/742ee81b9b9741765a6923d4b00aef4e44c6e0ff).


- API Contributions:

- Code-related significant issues:

 
- Management-related significant issues:

   

- Pull Requests:

## [Ali Alperen Sönmez](https://github.com/bounswe/bounswe2024group8/wiki/Ali-Alperen-S%C3%B6nmez)
- **Responsibilities**


- **Main Contributions**

- API Contributions:


- **Code-related Significant Issues**


- **Management-related Significant Issues**


- **Pull Requests**



- **Additional Information**



## [Mehmet Tuluyhan Sözen](https://github.com/bounswe/bounswe2024group8/wiki/Mehmet-Tuluyhan-Sozen)

- Responsibilities: My focus in the second milestone continued to revolve around implementing core backend services, ensuring code, reviewing teammates issues and pull requests, and supporting the team’s documentation efforts. My responsibilities included:

Adapting and extending the backend architecture.
Implementing backend services such as post management and category handling.
Writing and refining user stories to ensure that features met functional requirements.
Contributing to unit testing to ensure the reliability of the system.
Documenting key processes and architectural decisions.
Summarizing customer feedback and ensuring alignment with the team's development approach.

- Main Contributions: In the second milestone, I focused on implementing key backend functionalities, improving system quality through documentation and testing, and actively reviewing teammates' work. I participated in the Backend Architecture Review meeting [#271](https://github.com/bounswe/bounswe2024group8/issues/271), where we discussed the architecture and made adjustments to align with our design goals. I worked on the implementation of the category functionality across all layers [#279](https://github.com/bounswe/bounswe2024group8/issues/279) and implment the Post endpoint, which is central to our post management system [#280](https://github.com/bounswe/bounswe2024group8/issues/280). I also wrote the user story, ensuring it accurately captured the requirements and use cases for smoother development [#294](https://github.com/bounswe/bounswe2024group8/issues/294). I refined the post creation functionality, addressing key feedback to enhance the user experience [#311](https://github.com/bounswe/bounswe2024group8/issues/311). I contributed to the documentation of the Software Quality Plan, outlining our approach to meet testing standards[#328](https://github.com/bounswe/bounswe2024group8/issues/328). I wrote and implemented unit tests for the Comment and File Services, enhancing code reliability and coverage [#388](https://github.com/bounswe/bounswe2024group8/issues/388). Additionally, I summarized customer feedback and reflections, ensuring our development was aligned with user needs [#391](https://github.com/bounswe/bounswe2024group8/issues/391). I also reviewed teammates' issues and pull requests, providing feedback to ensure alignment with project goals and maintaining high code quality across the team.



- API Contributions:

| Summary | Issue | PR |
| :-----: | :---: | :-: |
| Implement Category| [#279](https://github.com/bounswe/bounswe2024group8/issues/271) | [#281](https://github.com/bounswe/bounswe2024group8/pull/281) |
| Implement Post| [#280](https://github.com/bounswe/bounswe2024group8/issues/279) | [#282](https://github.com/bounswe/bounswe2024group8/pull/282)|
| Refine Post Create Endpoint | [#311](https://github.com/bounswe/bounswe2024group8/issues/311) | [#310](https://github.com/bounswe/bounswe2024group8/pull/344) [#312](https://github.com/bounswe/bounswe2024group8/pull/344)|



- Code-related significant issues:

| Summary | Issue | PR |
| :-----: | :---: | :-: |
| Review Implement GCP Bucket File service PR |[#291](https://github.com/bounswe/bounswe2024group8/issues/291) | |
| Review Unit tests for Tournament Service PR | [#390](https://github.com/bounswe/bounswe2024group8/issues/390) | [389](https://github.com/bounswe/bounswe2024group8/pull/389)|
| Write unit tests for Comment services | [#388](https://github.com/bounswe/bounswe2024group8/issues/388) | [#386](https://github.com/bounswe/bounswe2024group8/pull/386) |
| Write unit tests for File services | [#388](https://github.com/bounswe/bounswe2024group8/issues/388) | [#387](https://github.com/bounswe/bounswe2024group8/issues/387) | 




- Management and documentation related significant issues:

| Summary | Issue |
| :-----: | :---: |
| Backend Architecture Review for Milestone | [#271](https://github.com/bounswe/bounswe2024group8/issues/271) |
| Creating User Stories | [#294](https://github.com/bounswe/bounswe2024group8/issues/294) |
| Documentation of Software Quality Plan | [#328](https://github.com/bounswe/bounswe2024group8/issues/328) |
| Summary of Customer Feedback and Reflections | [#391](https://github.com/bounswe/bounswe2024group8/issues/391) |


- Additional Information:
I have also reviewed teammates issues, contributed researches about implementation of the web annotation model standard and participated in all meetings except for one due to illness.



## [Huseyin Turker Erdem](https://github.com/bounswe/bounswe2024group8/wiki/Huseyin-Turker-Erdem)
- Responsibilities: 
  
- Main Contributions:

- API Contributions:

- Code-related significant issues:


- Management-related significant issues:



- Pull Requests:  
 