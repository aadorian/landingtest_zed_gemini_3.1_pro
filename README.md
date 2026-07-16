# FindAPaw Landing Page

FindAPaw is a pet adoption web application. This project contains a simple, user-friendly landing page and an adoption form. 

## UI/UX Design Patterns

The layout and interaction design of this page were guided by the **"Designing Interfaces"** pattern library (3rd Edition, Tidwell, Brewer & Valencia, O'Reilly 2020). Below is a detailed explanation of the patterns applied to the application:

### Layout & Information Architecture (Chapter 4)
* **Visual Framework**: The CSS establishes a consistent template using variables for typography, spacing, and brand colors (coral red and teal). This consistency allows the user to focus on content.
* **Center Stage**: The main hero section ("Give a Pet a Forever Home") occupies the dominant top-center area, clearly establishing the purpose of the page.
* **Titled Sections**: The adoption form is housed in a clean, card-like container with a strong section title and description. It uses the Gestalt principle of Proximity to visually group the form fields together, separate from the broader page context.

### Forms & Input Controls (Chapter 10)
* **Input Prompts**: Placeholder text inside fields (e.g., `Jane Doe`, `you@example.com`) provides zero-footprint guidance on what format is expected.
* **Input Hints**: Critical fields like "Email Address" include adjacent microcopy ("We'll use this to send you application updates") to proactively clarify *why* the information is being requested, preserving trust.
* **Forgiving Format**: The phone number field accepts flexible text (with a suggestion like `e.g., 555-0198`), shifting the parsing burden away from the user so they won't hit a validation error just for typing dashes instead of spaces.
* **Match the Control to the Data**: For the "Home Type" field, since there is a very small, closed set of options (House vs. Apartment), **Radio Buttons** are used instead of a dropdown. This instantly shows all available choices and saves the user a click.
* **Good Defaults**: The "Home Type" field pre-selects "House" to streamline completion for the most common answer while making it effortless to change if needed.

## Visual Flow (Mermaid Diagram)

The structure of the user interaction and visual flow can be mapped like this:

```mermaid
graph TD
    A[Header: Brand Identity] --> B[Center Stage: Hero Section]
    B --> C[Titled Section: Application Form]
    C --> D[Input: Full Name]
    C --> E[Input: Email + Hint]
    C --> F[Input: Phone + Forgiving Format]
    C --> G[Radio: Home Type + Default]
    C --> H[Textarea: Motivation]
    D --> I[Submit Action]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Success/Error Feedback]
```

## Running the Application

1. Open `index.html` in your web browser of choice.
2. Fill out the application and test the form layout across different viewport sizes.
