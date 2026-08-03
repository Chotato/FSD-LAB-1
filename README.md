# Portfolio Website

This is a personal portfolio website built to showcase my academic background, projects, and skills as a Computer Science student at NIT Warangal.

## Design Rationale

I've chosen a dark theme for the website because it's easier on the eyes and looks better in my opinion. The colour palette consists of colours that provide strong contrast and ensure all the content is easily readable. The design was done entirely with CSS.
I've used the Inter font family to keep text clean and professional. To add to this, the dark theme specifically utilizes a primary background of very dark blue (`#0b0f19`) contrasted with a vibrant cyan (`#0bc5ea`) accent color to draw the user's attention to interactive elements like links and buttons. The typography scale is responsive, meaning the font sizes adapt seamlessly across mobile, tablet, and desktop viewports, ensuring readability regardless of the device. Additionally, subtle animations, such as the glowing floating orbs in the hero section and hover transformations on project cards, have been integrated to make the interface feel modern and alive without resorting to JavaScript.

## Layout Technique Justification

I implemented the layout using CSS Grid for the project gallery and the about section. It's great for 2D layouts where I need to control both rows and columns. 
I used Flexbox for 1D components like the nav-bar and aligning items inside project cards as it's very flexible for things like distributing space and aligning content along one axis. By combining both layout techniques, the structural integrity of the page is maintained across different screen sizes. For instance, the contact section utilizes a CSS Grid to place the contact form and information side-by-side on desktop displays, but elegantly collapses into a single column layout on mobile devices via a responsive media query breakpoint.

## Known Limitations

While the contact form is visually complete, accessible, and correctly utilizes HTML `<label>` and `input` associations for semantic correctness, it currently lacks a functional backend to process and send email submissions.Additionally, complex interactivity is limited since external frameworks and JavaScript were excluded from this phase to adhere to strict HTML5 and CSS3 constraints.

To view the project locally, open the index.html file in any modern web browser, or use the link: https://chotato.github.io/FSD-LAB-1/
