Name: Gavin Daly
Student ID: R11877473

Project Title: The Matchday 
Concept:n The Matchday is a football-focused editorial website designed to highlight the culture, atmosphere, and analysis surrounding the modern game. Inspired by platforms like The Athletic, the site focuses on storytelling rather than just reporting scores. The goal was to create a clean, professional layout that emphasizes typography, imagery, and structured content while exploring topics such as matchday experience, tactics, and football identity.

Pages Included:
1. Home Page (index.html)
   The homepage features a large “feature story” section with a hero image, headline, and subheadline. Alongside it is a sidebar of recent articles, allowing users to quickly explore additional content. The page also includes a subscription section and a footer with navigation and social links.

2. Article Page (article.html)
   This page contains a full-length article with proper typography, including headings, body text, and a pull quote. It also includes an image with caption and a related articles section at the bottom to encourage further reading.

3. Category Page (category.html)
   The category page organizes content into sections such as Premier League, Champions League, and Analysis. Each section includes multiple article cards arranged in a grid layout for easy browsing.

4. About Page (about.html)
   The about page explains the purpose of the website and includes a longer “Our Story” section. It also features a contact form for users to submit their name, email, and message.

Sketching and Planning Process:
My planning process began with hand-drawn sketches for each page to create an idea of a layout, hierarchy, and content placement. This helped determine where major elements such as navigation, feature stories, and article grids would be positioned. The sketches were then used as a guide when building the HTML structure and CSS layout.

Fonts Used:
* Headings: “Syne” (Google Fonts)
* Body text: “Inter” (Google Fonts)

Both fonts were imported from Google Fonts and used to create contrast between headings and body text for a more editorial feel.

Color Palette:
* Main Color: #CDEA68
* Dark Green: #4d6b15
* Heading Color: #1a1a1a
* Text Color: #2d2d2d
* Background: #ffffff
* Light Background: #fafafa
* Surface Color: #f5f5f5
* Border Color: #e5e5e5
* Secondary Text: #666666
* Muted Text: #999999

Image Sources:
Images used throughout the site were sourced from Unsplash (upsplash.com). These images were selected to match the football theme and were optimized for web performance.

Credits:
The big article, about page, and any other bulk text in this assignment were written by ChatGPT. 
Photo Compression: https://squoosh.app/
html Checker: https://validator.w3.org/
CSS Checker: https://jigsaw.w3.org/css-validator/
Icons: https://fontawesome.com/icons/instagram?f=brands&s=solid

Special Features and Techniques:
* Use of CSS custom properties (variables) for consistent styling
* Combination of CSS Grid and Flexbox for layout design
* Responsive design using media queries for mobile and tablet views
* Mobile navigation menu implemented using a checkbox (no JavaScript)
* Semantic HTML structure for accessibility
* ARIA attributes used where appropriate
* SEO optimization including meta tags, Open Graph, and Twitter tags
* Image optimization using WebP format and lazy loading
* CSS transitions for interactive elements

Challenges and Solutions:
One challenge I had was making sure all of the article cards across different pages looked consistent. Since they appeared on the home page, category page, and related articles section, it was easy for there to be small differences in spacing, font sizes, or image styling to make them feel inconsistent. To solve this, I created variables for each version and then just used those variables on all of the pages.

Another challenge that I had were some of the accessibility issues identified through WAVE, such as empty labels and heading hierarchy. These were resolved by adjusting my HTML structure and ensuring proper use of semantic elements.

Performance optimization was also a challenge due to large image sizes. I had this issue in past assignments, however, I was able to address this by compressing images and resizing them appropriately.

Overall, these challenges helped improve both the technical quality and usability of the final website.
