Bootstrap Refactoring Lab
QR Code Component & Blog Preview Card

Overview
This lab focused on refactoring two previously completed Frontend Mentor projects using Bootstrap. The goal was to replace most custom CSS with Bootstrap’s built-in utility classes, card components, and grid system to simplify layout and styling while maintaining the original design.
The two challenges included:
QR Code Component
Blog Preview Card
Both projects were updated to use Bootstrap features for layout, spacing, alignment, and typography.

Project 1: QR Code Component
Objective
Refactor the original QR Code Component project to use Bootstrap instead of custom CSS for layout and spacing.
Requirements
Replace custom padding, margin, and alignment styles with Bootstrap utility classes
Use Bootstrap’s Card Component to structure the layout
Use Bootstrap’s Grid or Flex utilities to center the card on the page
Implementation
The refactored layout used:
container to wrap the content
d-flex, align-items-center, and justify-content-center to center the card vertically and horizontally
min-vh-100 to center the component vertically within the viewport
Bootstrap’s card component to structure the design
Utility classes such as p-4, text-center, and rounded for spacing and styling
This allowed most custom CSS for spacing and alignment to be removed.

Project 2: Blog Preview Card
Objective
Refactor the Blog Preview Card project to use Bootstrap components and utilities while maintaining the original visual design.

Requirements
Replace custom CSS with Bootstrap’s Card Component
Use Bootstrap text utilities such as text-muted and font weight classes
Ensure responsiveness using Bootstrap’s grid system and responsive classes

Implementation
The following Bootstrap features were used:
Card component for the main layout
Utility classes such as:
p-4 for padding
fw-bold for font weight
text-muted for secondary text
Flex utilities (d-flex, align-items-center) to align the avatar and author name
Responsive spacing and layout using Bootstrap’s built-in utilities
Using Bootstrap significantly reduced the amount of custom CSS needed.

Reflection
What challenges did you face when refactoring your code to use Bootstrap?
Customization of size and colors seemed a bit more challenging. While Bootstrap provides many helpful default styles and utility classes, adjusting specific design elements to exactly match the original design sometimes required additional custom CSS.
How did using Bootstrap utility classes and components simplify your styling process?
Using Bootstrap greatly reduced the amount of CSS needed for layout and spacing. The built-in utility classes made it much easier to create flexbox layouts and control the placement of elements without writing as much custom styling code.
In what scenarios might you choose not to use Bootstrap and write custom CSS instead?
For smaller projects, I may choose to write my own custom CSS instead of using a full framework. However, I can clearly see the benefits of Bootstrap for larger projects, where built-in classes help maintain cleaner, more consistent code and speed up development.

Repository Links
https://github.com/HireFabiola/Lab3_DevelopingWithBootStrap.git

Technologies Used
HTML5
CSS3
Bootstrap 5
Git & GitHub

Key Takeaways
Bootstrap utility classes can significantly reduce custom CSS.
The card component provides a quick and consistent way to structure UI elements.
Bootstrap’s flex and grid utilities simplify alignment and responsive design.
Frameworks like Bootstrap are especially useful for scalable and consistent UI development.