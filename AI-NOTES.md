# AI Notes — Personal Portfolio Website

## Tools I Used

I used ChatGPT as my primary AI agent throughout the development of my personal portfolio website. ChatGPT generated nearly all of the HTML, CSS, and JavaScript code, while I directed the design, implemented the generated code, tested its functionality, and participated in troubleshooting and deployment.

I used Visual Studio Code as my development environment, Google Chrome to test the website, and GitHub Pages to publicly host the completed project.

## What It Got Right

ChatGPT significantly accelerated the development process, particularly because I had limited prior experience with web development.

The agent successfully:

- Generated the initial website structure using HTML.
- Adapted the visual design to my preferred industrial minimalist aesthetic.
- Organized my educational background, professional experiences, academic achievements, and skills using information from my resume.
- Implemented interactive light and dark modes.
- Used local storage to preserve theme preferences after refreshing the website.
- Created expandable professional experience sections.
- Developed a responsive layout for desktop and mobile devices.
- Implemented a collapsible mobile navigation menu.
- Provided structured functionality tests throughout development.

What surprised me most was the agent's ability to translate relatively broad descriptions of my preferred aesthetic into functional code. This saved considerable time that would otherwise have been spent independently learning web development syntax and design techniques.

## What It Got Wrong

### Failure 1: Missing Sticky Navigation

**What I asked for:**

I wanted a professional portfolio website with navigation that remained accessible as visitors explored its different sections.

**What it gave me:**

The initial CSS included styling for the navigation bar, including its layout, colors, spacing, and typography. However, it did not include the positioning properties necessary for sticky navigation.

**Why it was wrong:**

Without sticky positioning, the navigation bar remained in the normal document flow and disappeared from view when scrolling down the website. This meant visitors could not immediately access navigation links while exploring lower sections.

**How I figured out it was wrong:**

While reviewing the website's navigation functionality and generated CSS, we identified that the navigation bar lacked sticky positioning.

The website appeared visually complete, but its appearance alone did not establish that the intended navigation behavior had been implemented.

**How I fixed it:**

With assistance from ChatGPT, I added the following CSS:

    nav {
        position: sticky;
        top: 0;
        z-index: 1000;
    }

The position property allows the navigation bar to remain visible while scrolling. The top property establishes its position at the top of the viewport, while z-index helps ensure that other website content does not overlap it.

After implementing the correction, I conducted six tests involving scrolling, section navigation, mobile responsiveness, and light mode. All six tests passed.

This experience demonstrated the importance of evaluating the actual behavior of generated code rather than relying exclusively on its visual appearance.

### Failure 2: GitHub Pages Deployment Troubleshooting

**What I asked for:**

I asked ChatGPT to guide me through publishing my portfolio website using GitHub Pages so that it could be accessed publicly.

**What it gave me:**

The agent provided instructions for creating a public repository, uploading the website files, and configuring GitHub Pages to deploy from the main branch and repository root.

However, my initial upload placed the website files inside an additional Portfolio-Website folder.

During subsequent troubleshooting, the agent instructed me to upload the individual files again without first confirming that I had navigated outside the nested folder.

**Why it was wrong:**

GitHub Pages was configured to publish from the repository root, but the index.html file was located inside a subfolder.

Consequently, the public website URL returned a 404 error even though GitHub reported a successful deployment.

The troubleshooting instructions were incomplete because they did not initially verify my exact location within the repository before recommending another upload.

**How I figured out it was wrong:**

I attempted to access the published website and received a 404 error.

I verified that GitHub Pages was configured correctly and that the deployment workflow displayed a green checkmark. Despite these indicators, the website remained inaccessible.

I eventually provided ChatGPT with a screenshot of my repository. The screenshot revealed that the website files were still located inside the Portfolio-Website folder.

This established that the problem involved the repository's file structure rather than the HTML, CSS, or JavaScript code.

**How I fixed it:**

I navigated back to the repository root and uploaded the individual website files directly into it.

After committing the changes and allowing GitHub Pages to redeploy, I successfully accessed the website through its public URL.

This experience taught me that a successful deployment indicator does not necessarily mean that the intended website is accessible. It also demonstrated the importance of providing AI agents with specific contextual information, such as screenshots and file locations, when troubleshooting technical problems.

## What I Had to Understand Myself

Although ChatGPT generated nearly all of the code, I needed to develop a foundational understanding of how the different components interacted.

HTML provides the structure and content of the website, including headings, sections, navigation links, and buttons.

CSS controls the visual presentation of the website, including typography, colors, spacing, layout, and responsiveness.

JavaScript provides interactive functionality. For example, the theme button uses an event listener to respond to a user's click and adds or removes a CSS class to change the website's appearance.

Local storage allows the browser to remember the user's selected theme after refreshing the website.

I also needed to understand the relationship between the repository's file structure and GitHub Pages. The deployment issue demonstrated that repeatedly following AI-generated instructions was insufficient without examining where the files were actually located.

Understanding these concepts allowed me to participate more effectively in troubleshooting rather than simply copying generated solutions.

## Testing and Verification

Throughout development, I conducted 38 functionality checks covering:

- Navigation and section links
- Light and dark mode functionality
- Theme persistence
- Expandable professional experience sections
- Mobile responsiveness
- Sticky navigation
- Hamburger menu functionality
- Keyboard interactions

I also verified that the publicly deployed website was accessible after resolving the GitHub Pages deployment issue.

Testing each feature helped me evaluate whether the generated code behaved as intended.

## What I Would Do Differently

In future AI-assisted development projects, I would establish clearer technical requirements before generating code and test individual features immediately after implementation.

I would also publish an initial version of the project earlier in development to identify potential deployment issues before completing the entire website.

When troubleshooting, I would provide more specific information about my development environment, file structure, expected behavior, and actual results instead of relying on broad descriptions of problems.

Additionally, I would dedicate more time to independently understanding the generated code so that I could identify potential errors without relying entirely on the AI agent.

This project reinforced that artificial intelligence can significantly accelerate software development, but human verification, critical thinking, and technical understanding remain essential to producing a reliable final product.
