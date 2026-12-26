# CramCraft 🕯️📜


## Video Demo:[(https://www.youtube.com/watch?v=fHnAwesK304)]


## Description:

- CramCraft is a cozy, distraction-free Pomodoro timer designed to help students focus while studying, reading, or working on assignments. I created CramCraft to provide a simple, aesthetic, and calming digital workspace where users can clear their minds without worrying about intrusive pop-up ads, paywalls, or cluttered interfaces.

## Technologies Used

• HTML: Used to structure the semantic layout of the web application, including the timer display, control buttons, and mode selectors.
• CSS: Used to style the cozy, dark-academia aesthetic, handle the background imagery, and ensure responsive design across different screen sizes.
• JavaScript: Used to power the countdown logic, handle user interactions (start, stop/pause, reset), and dynamically update the Document Object Model (DOM) in real time.

## Project Structure & Key Files

- CramCraft is built using a clean, lightweight front-end architecture consisting of three primary files alongside local media assets:
• index.html: This file serves as the structural backbone of the application. It contains the main container for the Pomodoro timer, the text elements that display the minutes and seconds, and the interactive control buttons. I organized the markup using semantic elements and clear class names so that JavaScript can easily target and update the timer display without reloading the page.
• style.css: To achieve the "cozy" atmosphere implied by the name CramCraft, I focused heavily on visual comfort and minimalism in this stylesheet. I paired a warm, gentle color palette with a custom background image to evoke a quiet, candlelit study session. Using modern CSS layout techniques, I centered the timer interface on the screen and added subtle hover effects to the buttons so the page feels responsive and tactile without being distracting.
• app.js: This file handles all the core functionality and state management of the timer. Using JavaScript's setInterval() method, the script decrements the remaining time every 1,000 milliseconds and formats the output so that single-digit seconds always display with a leading zero (for example, displaying 05 instead of 5). It also listens for user click events to start, pause, or reset the clock cleanly without creating overlapping timer intervals.

## How the Webpage Works

When a user opens CramCraft, they are greeted with a calm, minimal interface set to a standard Pomodoro study interval.
1. Starting the Timer: Clicking the Start button triggers the JavaScript countdown interval, smoothly updating the minutes and seconds on the screen in real time.
2. Stopping & Pausing: If a student needs to step away or take a quick breather, clicking Stop halts the active interval without losing their current progress, allowing them to resume right where they left off.
3. Resetting the Session: Clicking Reset clears the running timer and restores the clock back to its original starting time so the user can begin a fresh study block whenever they are ready.

## Design Choices & Challenges

- One of the biggest design decisions I made was keeping CramCraft strictly front-end and lightweight. While many productivity apps require user accounts, databases, or heavy frameworks, I wanted CramCraft to load instantly in any browser with zero friction or setup. I also intentionally avoided bright, harsh colors in favor of softer tones that reduce eye strain during late-night study sessions.
However, because the cozy atmosphere relies heavily on visual styling, one major technical challenge I faced during development was getting the custom background image to show up and load reliably. Initially, the image would either fail to appear entirely or stall and refuse to load properly when previewing the site. After debugging the file structure and stylesheet, I traced the issue to how the image file path and CSS background properties were configured.
I resolved this by organizing my project directory cleanly, correcting the relative path inside style.css, and applying background-size: cover alongside background-position: center so the image loads properly and scales smoothly across different screen sizes. I also included a solid fallback background color so the interface remains legible and cozy even on slower connections.

## Future Improvements

- In future updates, I would like to add customizable timer durations, optional ambient study sounds, and a subtle chime notification when a session ends.

## Conclusion

- Building CramCraft reinforced my understanding of front-end web development, event-driven programming, and responsive web design. Moving from structured CS50 problem sets to designing and debugging an application from scratch taught me how HTML, CSS, and JavaScript work together to create a seamless user experience. Most importantly, it turned concepts from CS50 into a practical, everyday tool that I—and other students—can genuinely use to stay focused while studying.