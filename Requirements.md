# Introduction
This document outlines the requirements for developing a personal software development, graphics, and digital art portfolio, demonstrating full-stack development skills, interesting and exciting UI/UX ideas, and cohesive artistic and narrative design. The primary goal is to create an immersive, memorable user experience that showcases both technical capabilities and creative vision through interactive 3D elements and thoughtful navigation.
***
# Functional Requirements
### UC 1 - Animated Home-Page

**Description:** Simple black home screen displaying "Emma Clair Brodsky" with a subtle hand-drawn animated effect that creates an organic, personalized introduction  
**Actors:** User  
**Preconditions:** User navigates to portfolio URL; page assets are loaded  
**Main Flow:** 
1. User lands on portfolio homepage
2. Black background fades in
3. Name appears with hand-drawn animation effect
4. System awaits user scroll input

### UC 2 - 3D Glasses Scroll Effect and Portfolio Selection Reveal

**Description:** As the user scrolls, a 3D glasses object travels upward and scales larger, creating a zoom effect. Upon reaching a threshold, the glasses reveal the portfolio's 3D art backdrop and two selection buttons with a top navigation menu appearing    
**Actors:** User  
**Preconditions:** User is scrolling  
**Main Flow:** 
1. User scrolls down from homepage
2. Portfolio title disappears proportionally to scroll
3. Glasses begin moving upward and scale proportionally to scroll position
4. 3D art appears proportional to scroll
5. Glasses fade to simulate the appearance of being worn
6. Two buttons fade in: "Software Development" and "Visual Development"
7. Top navigation menu slides into view  

### UC 3 - Software Development Portfolio Selection  
**Description:** User selects the Software Development button or Software Development from top menu and is taken to a list of projects with brief descriptions descriptions and dates.  
**Actors:** User    
**Preconditions:** User has pressed the Software Development button or selected Software Development from the top menu  
**Main Flow:** 
1. User presses Software Development Projects button
2. User is taken to Software Development page
3. User is shown a list of Projects with brief descriptions, images, and dates that can be selected
 
### UC 4 - Visual Development Portfolio Selection
**Description:** User selects the Visual Development button or Visual Development from top menu and is taken to a list of projects with brief descriptions descriptions and dates.  
**Actors:** User    
**Preconditions:** User has pressed the Visual Development button or selected Visual Development from the top menu  
**Main Flow:** 
1. User presses Visual Development Projects button
2. User is taken to Visual Development page
3. User is shown a list of Projects with brief descriptions, images, and dates that can be selected

### UC 5 - Software Development Project Selection

### UC 6 - Visual Development Project Selection

***
# Non-Functional Requirements

***
# Constraints  
1. Technical Constraints
> * The system will be implemented in JavaScript with Three.js and Vite
> * The system will deployed using GitHub Pages
> * Optimized such that no latency is introduced with 3D models

2. Business Constraints  
> * FONTS AVAILABLE FOR USE

3. Design Constraints
> * The UI must maintain consistency across all pages

4. Project Constraints
> * The project must be completed by 12/14/26