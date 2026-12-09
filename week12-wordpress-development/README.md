# Southtown Community Arts | Module 12 WordPress Handoff

## Project links

- **Published WordPress homepage** — [[Paste the live homepage URL.](https://southtownart.wpcomstaging.com/)]
- **Module 11 design baseline** — [[Paste the direct GitHub design commit URL containing `/commit/`.](https://github.com/jacquelinenayeli-del/WebWorks-Studio/commit/a335bbe)]

## Implementation decisions

- **Global styles** — I used the WordPress Site Editor to apply the approved color palette from my Module 11 design. I used dark navy for headings, navigation, and the footer, teal for buttons and links, white for the main background, and light sage for callout sections. I maintained consistent typography using bold sans-serif headings and readable body text. I also adjusted content widths, padding, and block spacing to create a consistent layout throughout the website.

- **Shared structure** — I configured the primary navigation and footer through the global template parts in the WordPress Site Editor. The navigation includes Home, Programs, News, and About. The footer contains the organization name, location, email address, and approved footer statement. These shared elements appear throughout the website without needing to be recreated on individual pages.'

- **Branded pattern** — used a reusable branded callout pattern named Southtown - Program Callout. The pattern maintains consistent background colors, typography, spacing, and button styling while allowing each instance to have its own approved content and action. The Programs page callout directs visitors to News, while the About page callout directs visitors to Programs.
  Programs: https://southtownart.wpcomstaging.com/programs/
  About: https://southtownart.wpcomstaging.com/about/

### Controlled development change

- **Change and placement** — I applied a scoped CSS rule through the Additional CSS area in the WordPress Site Editor to customize the global header background.
- **Reason** — The header needed to match the dark navy color established in my Module 11 design. Using a scoped CSS class allowed me to target the header without changing unrelated sections of the website.
- **Reference** —Reference — WordPress CSS documentation: https://wordpress.org/documentation/article/css/
- **Test** — I previewed the website after applying the CSS and confirmed that the header displayed the intended background color consistently without affecting the other page sections.

**Snippet** —
.southtown-header {
background-color: #17313F;
}

## One visible design revision

- **Before** — During desktop testing, I noticed that the three program preview cards on the Home page had uneven button alignment because their descriptions contained different amounts of text.
- **Change** — I grouped the image, heading, description, and button within each card into a Stack block. I applied the Space between vertical alignment setting and set the minimum height to 100% for each Stack. This allowed the buttons to align without changing the approved descriptions.
- **Result** — All three View Programs buttons now align horizontally on the Home page at a wide viewport. The cards maintain their individual content while creating a more consistent and organized appearance.

## Visitor and editor QA

- **Visitor path** — I tested the navigation between Home, Programs, News, and About. I confirmed that the News page displays the Fall Workshop Registration Opens September 3 announcement and that selecting the article opens its individual post. I also checked the program buttons, About callout, and shared navigation to confirm that visitors can move between pages.
- **Responsive checks** — I used the WordPress desktop, tablet, and mobile preview options to review the website at different viewport widths. The Home page mobile preview displayed at approximately 479px wide. I checked the stacking order of the program cards, image proportions, text readability, and horizontal overflow. The program cards stacked correctly, and the content remained readable at narrow widths.
  Wide viewport: [Insert tested desktop width]
  Narrow viewport: 479px for Home; [confirm Programs width]
- **Accessibility checks** — I reviewed the heading hierarchy and maintained consistent heading levels throughout the page content. I used dark navy text on light backgrounds and white text on dark backgrounds to support readability. Before submission, I also need to confirm keyboard navigation, visible focus indicators, and meaningful alternative text for the images.
- **Client update** —The updated Community Workshops sentence was already included in my initial WordPress build within the Programs page content.
  The updated sentence reads:
  “Short-format workshops introduce participants to a focused medium or technique through guided, beginner-friendly practice.”
  This content is located in an editable Paragraph block on the Programs page, allowing staff to make routine changes without rebuilding the layout or modifying the global templates. The header, footer, primary navigation, and reusable callout are managed separately from this paragraph. This structure protects the consistency of the website while allowing staff to maintain individual page content.
  I still need to complete the separate post-build editing test and verify the updated Programs page at both viewport widths.

## Images and AI use

I reused the visual assets established during my Module 11 design process to maintain consistency between the approved mockups and the completed WordPress website.
Image credits and original design assets are documented in my Module 11 project handoff.
I used ChatGPT throughout the development process to help understand the WordPress Site Editor, troubleshoot block layouts, configure global template parts, apply scoped CSS, improve program card alignment, and organize my project documentation.
For development assistance, I reviewed the suggested changes before applying them in WordPress. I verified the results through the website preview and adjusted the settings when necessary. I used the actual WordPress interface to confirm which editing controls were available rather than relying only on AI-generated instructions.
Evidence

## Evidence

### Home at a wide viewport

all in evidence folder

![Published Southtown Home page at a wide viewport](evidence/home-customized.png)

### Programs at a wide viewport

![Published Southtown Programs page at a wide viewport](evidence/programs-customized.png)

### Branded pattern in the editor

![Named Southtown callout pattern in the WordPress editor](evidence/branded-pattern.png)

### Home at a narrow viewport

![Published Southtown Home page at a narrow viewport](evidence/mobile-customized.png)

### Client update in the editor

![Updated Community Workshops sentence in the Programs Page editor](evidence/editor-maintainability.png)
