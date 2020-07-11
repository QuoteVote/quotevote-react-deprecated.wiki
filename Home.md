# VoxPOP

VoxPOP was built to enable anyone, anywhere to create a forum where they can share their
knowledge and learn from others. The existing platforms all had problems, whether that
was a system that could be gamed to exclude the people most in need of a place to have
their voices heard, shady data collection practices, geographic limitations, or all of the
above.

## Table of Contents
- [Requirements](#requirements)
- [Installation](#installation)
- [Features](#features)
- [Feature Development](#feature-development)
- [Pages](#pages)
- [Contributing](#contributing)

## Requirements
  - If working on a mac, you will need to have Xcode properly installed for your current OS version.


## Installation
 Ensure the backend is running. Follow the [instructions.](https://github.com/scoreboardinc/voxpop-GraphQL-API/blob/master/README.md)

2. Clone the repository

    `git clone https://github.com/scoreboardinc/voxpop-React.git && cd voxpop-React`
3. Create a `.env` file and add the following:
    ```
    NODE_ENV=dev
    REACT_APP_SERVER=https://api.scoreboard.vote
    REACT_APP_SERVER_WS=wss://api.scoreboard.vote
    REACT_APP_DOMAIN=https://dev.scoreboard.vote
    ```

3. Install dependencies

    `npm install`

3. Run the application

    `npm start`

## Features
  - Chat with buddies
  - Create posts
  - Upvote and downvote posts
  - Quote posts

    
## Feature Development

  Testing of new React components is provided via Jest

    `npm run test`

## Pages

  ### Post Page.
+ Create a post, add to a Subscoreboard_
  
### Content Page.
  + View the entire content of a post and interact with it through comments, quotes, upvotes/downvotes_
  
### Trending Page
  + Pages are listed in terms of highest to lowest interactions
  
### User profile.
  + Displays the activities of all the people you follow
  
### Activity feed.
  + Displays your interaction score along with the activities of people you follow

### Bookmark posts.
  + Bookmark a post and then you comment on that post and all its followers and creator will be notified
  
### Follow user.
  + This adds their activity detail to the home page and activity page

## Contributing

1. Clone the repo, this pull our dev branch. it's our default branch  
  `git clone https://github.com/scoreboardinc/voxpop-React.git`
2. Install node_modules  
`cd voxpop-react && npm i`
3. Check out a new branch, with `dev-` prefix  
  `git checkout -b dev-feature`  
  for example `dev-eslint-fix`
4. Do your work, check UI, run tests.
5. Make as many commits as you like. After each commit, push the branch back up to origin.
`git push origin dev-branchName`  
As a note, if it's incomplete, add `[WIP]` to the git commit message first line.  
For example
`[WIP] Linting files. Linted hssbComponent` 
Rest of git message
6. Once you are done with your work, make sure all test still pass, and that you have linted the files.  
  `npm run lint:check`  
  * Make the adjustments needed so there is no warnings or errors.
  * Ensure you can build without any problems.  
    `npm run build`
7. [Squash your commits](https://github.com/scoreboardinc/voxpop-React/wiki/Squashing-Commits) so there is only one.
8. Create your PR using pull request template.

See the deployed version on the netlify preview build. Wait for code review, feedback, or approval.

  To see the preview build from Netlify, and scroll down to the bottom. Next to where it says "Deploy preivew", it says Details. If it's still building, it'll direct you to the netlify log of the build process. Once complete it will show a green check like the example below.

  ![Netlify Deploy Preview](https://i.imgur.com/oPYdnvc.png)

I highly suggest this reading this: [Introducing Git Flow](https://datasift.github.io/gitflow/IntroducingGitFlow.html)  
Here's a YouTube video with a helpful video [Git Flow Explain](https://www.youtube.com/watch?v=1SXpE08hvGs)  
Linus Torvalds may know a thing or two about good commit messages [A Good Commit Message](https://gist.github.com/matthewhudson/1475276)  
For more information on tagging read this: [Tutorial for Tagging](https://dev.to/neshaz/a-tutorial-for-tagging-releases-in-git-147e)  
Here’s information about netlify: [https://docs.netlify.com/](https://docs.netlify.com/)

***

### [Storybook](https://storybook.js.org/docs/basics/introduction/)
For every feature, there should be a storybook for each components so that you can develop the UI fast enough and also, the other developers can play around the UI components easily. Please check it out this [website](https://storybook.js.org/docs/basics/introduction/) for more details of the tool.

To get it started, please do the following:
* Delete `node_module` folder, `package-lock.json` and `yarn.lock` to remove the old version that's currently installed to your local system and avoid errors when running the storybook command
* Re-install the dependencies again via `npm run install` or `yarn install`
* Run storybook: `npm run storybook` or `yarn storybook`
* You can access the storybook in this url: [http://localhost:9009/](http://localhost:9009/) ![Storybook](https://storybook.js.org/docs/static/screenshot-1238fcb2cf32e5d5acd29492e1e22124-250be.png)
* Here's a great tutorial how to create a storybook [https://www.learnstorybook.com/intro-to-storybook/react/en/get-started/](https://www.learnstorybook.com/intro-to-storybook/react/en/get-started/)