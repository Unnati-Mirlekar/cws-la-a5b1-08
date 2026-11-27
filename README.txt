THE LITTLE TRAVELLER — VERSION 3

PROJECT FILES
- index.html: website structure
- style.css: theme, responsive layout and CSS animations
- script.js: scroll reveal, active navigation and back-to-top
- images/originals/: original images supplied in the Drive ZIP
- images/figma-slides/: exported compositions from the supplied Figma PDF

RUN THE WEBSITE
1. Extract this ZIP completely.
2. Open the extracted THE-LITTLE-TRAVELLER-V3 folder in VS Code.
3. Open index.html.
4. Right-click and choose Open with Live Server (if installed).
5. Keep the images folder beside index.html.

VERSION 3 CHANGES
- Destination selection buttons replace the separate destination-map slide.
- The three supplied dialogue illustrations are shown in a Bootstrap carousel.
- Japan and New York welcome compositions have the detached/cropped side traveller masked out.
- Japan and India retain their previous visual structure and palette.
- Japan Smart Travel Buddy includes animated feature highlights and a small car moving along the phone route.
- New York contains one Let's Explore New York slide and exactly three attraction rows.
- New York attraction rows use a smaller photo panel (about 35%) and a larger history panel (about 65%), equal in height on desktop.
- Statue of Liberty and Times Square information follows the supplied CWS PDF.
- Brooklyn Bridge facts are additional information sourced from NYC Department of Transportation:
  https://www.nyc.gov/html/dot/html/infrastructure/brooklyn-bridge.shtml
- Unnecessary white frames and duplicate New York food/photo galleries have been removed.
- Yellow taxi motion strip appears in Japan, New York and India sections.

DEPENDENCIES
Bootstrap 5.3.3 and Google Fonts are loaded online, so an internet connection is needed for those resources.


VERSION 4 VISUAL IMPROVEMENTS
- Google Fonts retained: Oswald for headings and Roboto Condensed for body/navigation, with system fallbacks.
- Smart Travel Buddy feature descriptions are rebuilt as non-clickable text panels that pop in one after another.
- The Smart Travel Buddy tagline is separated from the illustration with additional spacing.
- New York food photos are separated into individual moving cards: cheesecake, bagel and pizza.
- New York landmark photos have subtle continuous movement and a brighter treatment.
- India food photos are separated into individual moving cards: Gulab Jamun, Indian Thali and Samosa.
- India memory photos are presented as an improved floating scrapbook collage: festivals, handicrafts and dance/culture.
- The travel diary closing and credits compositions have gentle continuous image motion.
- Animations run without requiring hover; hover only adds a small optional emphasis.
- prefers-reduced-motion is respected for accessibility.


VERSION 7 — BOOTSTRAP-ONLY JAVASCRIPT UPDATE
- Removed the custom script.js file and its HTML reference.
- Kept the existing HTML content, images, layout, colours, fonts and CSS motion effects.
- Bootstrap 5.3.3 bundle remains included and provides the responsive navbar collapse and carousel behaviour.
- Enabled Bootstrap ScrollSpy through data-bs-spy attributes on the body so the navigation can highlight the current section.
- Converted the back-to-top control into a normal anchor link to #home; smooth scrolling is provided by the existing CSS rule.
- The custom scroll-reveal behaviour has been removed; reveal-marked content is now visible by default. All other CSS keyframe animations are retained.
- No project-authored JavaScript file is included. Bootstrap bundle is loaded from its official CDN.
