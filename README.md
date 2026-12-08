
<p align="center">    
  <img src="https://img.shields.io/badge/aminbiography%20%7C%20Repository-25-skyblue?style=for-the-badge&labelColor=green" alt="aminbiography | Repository No. 24">
  <img src="https://img.shields.io/static/v1?label=Development&amp;message=AI-Assisted&amp;color=purple&amp;style=for-the-badge&amp;labelColor=green" alt="Development - AI-Assisted">
</p> 

---

# Registration Form 
## Responsive User Information Collection System

A responsive web-based registration form built with HTML5, CSS3, JavaScript, and PHP. The project provides a structured interface for collecting personal, academic, and contact information, with an active Formspree submission endpoint and a separate PHP-based email-processing implementation.

## Live Demo

[View Registration Form](https://aminbiography.github.io/registration-form/)

---

## Project Overview

The Registration Form is a web application interface designed to collect and organize user information through a structured set of input fields.

The frontend is developed using HTML5, CSS3, and JavaScript. Its layout uses CSS Flexbox to arrange related fields into rows, while a responsive media query adjusts the arrangement for smaller screens.

The form collects personal details, academic information, residential address, date of birth, and contact information. Its active HTML implementation submits form data to an external Formspree endpoint using the POST method.

The repository also includes a PHP script that demonstrates an alternative server-side approach to processing registration submissions and sending the collected information through email using PHP's `mail()` function.

The frontend and PHP processing script represent separate submission approaches in the current implementation. The active HTML form is configured for Formspree, while the PHP handler is not currently connected to it.

## Project Objectives

- Explore the core principles of HTML form structure and user input collection.
- Apply CSS3 styling and Flexbox techniques to organize form elements.
- Develop a responsive interface for personal, academic, and contact information.
- Examine browser-based form validation and JavaScript DOM manipulation.
- Experiment with HTTP POST requests and external form-processing services.
- Understand the structure of JavaScript Fetch API requests.
- Explore PHP-based server-side form processing and email delivery.
- Practice frontend and backend integration concepts through coding exploration, research, and practical experimentation.

## Key Features

- **Structured Registration Fields:** Collects personal, academic, residential, and contact information.
- **Personal Information Collection:** Includes first name, last name, nickname, and gender.
- **Academic Information:** Includes graduation course name and passing year.
- **Contact Information:** Collects email address and phone or WhatsApp number.
- **Date and Address Inputs:** Provides dedicated date and multiline address fields.
- **Responsive Form Layout:** Uses Flexbox and media queries to adapt the field arrangement.
- **Gradient Interface Design:** Applies purple-to-pink gradients to the heading and submit button.
- **Browser-Level Validation:** Uses HTML required attributes and an email input type.
- **JavaScript Validation Function:** Includes a custom `validateForm()` function for basic field checks.
- **Formspree Integration:** Configures the active form to submit data to an external endpoint.
- **PHP Email Processing:** Includes a separate PHP script that retrieves POST data and attempts email delivery.
- **Interactive Styling:** Provides hover effects for the heading and submit button.

## Registration Form Fields

The form contains the following input fields:

| Field | HTML Input Type | Purpose |
|---|---|---|
| First Name | `text` | Collects the user's first name |
| Last Name | `text` | Collects the user's last name |
| Nickname | `text` | Collects the user's nickname |
| Gender | `select` | Provides gender selection |
| Graduation Course Name | `text` | Collects academic course information |
| Passing Year | `number` | Collects the graduation passing year |
| Address | `textarea` | Collects residential address |
| Date of Birth | `date` | Collects the user's birth date |
| Email Address | `email` | Collects an email address |
| Phone/WhatsApp Number | `text` | Collects a contact number |

All ten fields are marked as required in the current HTML form. The gender dropdown currently provides Male and Female as selectable options.

---

## Functional Logic and Code Architecture

This section describes how the existing HTML, CSS, JavaScript, Formspree, and PHP components are organized and how their respective responsibilities work.

### 1. HTML Document Initialization

The application begins with a standard HTML5 document structure.

The document declares:

- `<!DOCTYPE html>` to identify the HTML5 document type.
- `<html lang="en">` to define the document language.
- `<meta charset="UTF-8">` to specify character encoding.
- `<meta name="viewport">` to configure the layout for different device widths.
- `<title>` to define the browser tab title.

The CSS is embedded within the `<style>` element in the document's `<head>` section, while the registration interface and JavaScript implementation are placed in the body.

### 2. Main Form Container

The `.container` class defines the main visual area of the registration form.

Its CSS properties include:

- `max-width: 800px` to limit the container width.
- `margin: 50px auto` to center the container horizontally.
- `padding: 20px` to create internal spacing.
- `background-color: #fff` to establish a white background.
- `border-radius: 8px` to round the container corners.
- `box-shadow` to create visual depth.

This container groups the registration heading and all form elements into a single interface.

### 3. Registration Heading and Gradient Styling

The `h2` selector styles the Registration Form heading.

It uses a linear gradient transitioning from purple (`#A020F0`) to pink (`#FF69B4`).

The heading also includes:

- Center-aligned text.
- White text color.
- Internal padding.
- Rounded corners.
- A shadow effect.

The `h2:hover` selector reverses the gradient direction when the pointer moves over the heading.

### 4. Form Layout and Field Organization

The `form` selector uses CSS Flexbox with a column direction.

```css
form {
    display: flex;
    flex-direction: column;
    gap: 20px;
}
```

This arrangement creates vertical spacing between the major form sections.

The `.row` class organizes related input fields horizontally.

```css
.row {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 20px;
}
```

The `.row > div` selector defines the width distribution of the field groups.

```css
.row > div {
    flex: 1 1 calc(50% - 10px);
}
```

This allows two related fields to share a row on wider screens while maintaining flexible sizing.

### 5. Input and Label Styling

The `label` selector displays field labels as block elements with bold text and bottom spacing.

The input styling targets:

- `input[type="text"]`
- `input[type="email"]`
- `input[type="number"]`
- `input[type="date"]`
- `select`
- `textarea`

These elements share common styling properties, including:

- Full available width.
- Internal padding.
- A light border.
- Rounded corners.
- Consistent font size.
- `box-sizing: border-box`.

The address textarea also uses `resize: vertical`, allowing users to adjust its height vertically.

### 6. Responsive Layout Logic

The application uses a CSS media query to adjust the form layout for smaller screens.

```css
@media (max-width: 768px) {
    .row > div {
        flex: 1 1 100%;
    }
}
```

**Execution behavior:**

1. The browser evaluates the viewport width.
2. When the viewport is wider than 768 pixels, related fields can appear side by side.
3. When the viewport width is 768 pixels or less, each field group occupies the full available row width.
4. The form therefore changes from a two-column arrangement to a single-column arrangement.

This responsive behavior improves the usability of the form across desktop and smaller-screen devices.

### 7. Browser-Level Form Validation

The HTML form uses the `required` attribute on its input elements and gender selection field.

This enables native browser validation before a normal form submission.

The email field uses:

```html
<input type="email" name="email" id="email" required>
```

The browser checks whether the entered value follows the expected email input format.

The passing-year field uses:

```html
<input type="number" name="passingYear" id="passingYear"
       min="1900" max="2024" required>
```

This restricts the browser's accepted numeric range to 1900–2024.

**Current limitation:** The maximum passing year is fixed at 2024 and should be updated when newer years are needed.

### 8. JavaScript Function: `validateForm()`

The JavaScript code defines a custom function named `validateForm()`.

Its purpose is to perform basic checks on selected form fields.

**Function implementation:**

```javascript
function validateForm() {
    const firstName = document.getElementById("firstName").value;
    const lastName = document.getElementById("lastName").value;
    const email = document.getElementById("email").value;

    if (!firstName || !lastName || !email) {
        alert("Please fill out all required fields.");
        return false;
    }

    return true;
}
```

**Logical execution:**

1. `document.getElementById()` locates the first-name input.
2. The `.value` property retrieves the entered first name.
3. The same process retrieves the last name and email address.
4. The `if` condition checks whether any of these three values are empty.
5. If a value is missing, `alert()` displays a warning.
6. `return false` indicates that the function should reject the submission when used as a form submission handler.
7. If all three values are present, `return true` indicates that the custom check has passed.

**Important implementation detail:** The active HTML form does not currently call `validateForm()` through its submit event. The function is defined in JavaScript, but the active form uses the Formspree action without connecting this custom function.

The browser's native HTML validation remains separate from this custom JavaScript function.

### 9. Form Submission Through Formspree

The active HTML form is configured as follows:

```html
<form action="https://formspree.io/f/xyzygelg" method="POST">
```

This configuration defines the external destination and HTTP request method.

**Submission logic:**

1. The user enters information into the registration fields.
2. The user selects the Submit button.
3. The browser performs its native HTML validation.
4. If the required-field and input-type checks pass, the browser prepares the form data.
5. The browser sends the form data to the configured Formspree endpoint using an HTTP POST request.
6. Formspree receives and processes the submission according to the configured service and account settings.

Formspree provides the active form-processing route in the current frontend implementation.

### 10. JavaScript Form Identifier

The JavaScript code declares a constant named `formId`.

```javascript
const formId = "xyzygelg";
```

This constant stores the Formspree form identifier.

The value is intended to identify the external form-processing endpoint.

However, the current Fetch API implementation constructs a URL that appends `formId` to an endpoint that already contains the identifier. This results in an incorrectly constructed URL.

### 11. JavaScript Fetch API Implementation

The source code includes a Fetch API request.

```javascript
fetch(`https://formspree.io/f/xyzygelg${formId}/submit`, {
    method: "POST",
    body: JSON.stringify(data),
    headers: {
        "Content-Type": "application/json"
    }
});
```

**Intended implementation concepts:**

- `fetch()` initiates an HTTP request.
- The URL identifies the external submission endpoint.
- `method: "POST"` specifies the request method.
- `JSON.stringify()` converts a JavaScript value into JSON text.
- The `Content-Type` header identifies the request body as JSON.

**Current implementation limitations:**

- The `data` variable is not declared in the source code.
- The endpoint URL duplicates the Formspree identifier.
- The request is executed immediately when the browser evaluates the script, rather than being connected to the form's submit event.
- No response handling is implemented through `.then()`, `.catch()`, or `async/await`.
- The active form already has its own Formspree action, so this Fetch API block is not the working form submission mechanism.

The Fetch API block should therefore be considered an incomplete implementation example rather than a functioning submission workflow.

### 12. PHP Script: `submit.php`

The repository includes a separate PHP script for processing registration data on the server.

Its purpose is to retrieve submitted form values, construct an email message, and attempt to send the collected information to a configured recipient.

The PHP implementation is independent of the active Formspree form action.

### 13. PHP POST Request Handling

The PHP script begins by checking the request method.

```php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    // Process submitted form data
}
```

**Logical execution:**

1. `$_SERVER["REQUEST_METHOD"]` retrieves the HTTP request method.
2. The conditional checks whether the request method is `POST`.
3. If the condition is true, the script proceeds to retrieve the submitted values.
4. If the request method is not POST, the email-processing block is skipped.

The current script does not explicitly return an HTTP 405 response for other request methods.

### 14. PHP Form Data Collection

The PHP script retrieves the submitted form fields using the `$_POST` superglobal array.

```php
$firstName = $_POST['firstName'];
$lastName = $_POST['lastName'];
$nicName = $_POST['nicName'];
$gender = $_POST['gender'];
$courseName = $_POST['courseName'];
$passingYear = $_POST['passingYear'];
$address = $_POST['address'];
$dob = $_POST['dob'];
$email = $_POST['email'];
$phone = $_POST['phone'];
```

Each array key corresponds to a `name` attribute in the HTML form.

**Data collection workflow:**

1. The browser submits the form fields as POST data.
2. PHP accesses the submitted values through `$_POST`.
3. Each value is assigned to a separate PHP variable.
4. The variables are subsequently used to construct the email message.

The current script assumes that all expected fields are present. It does not perform comprehensive server-side validation or sanitization before using the values.

### 15. PHP Email Configuration

The script defines the recipient and email subject.

```php
$to = "browsing.amin@gmail.com";

$subject = "Registration Form Submission";
```

- `$to` identifies the configured email recipient.
- `$subject` defines the email subject line.

The recipient address is hardcoded in the current PHP implementation.

### 16. PHP Email Message Construction

The script creates a multiline message containing the collected registration information.

```php
$message = "
First Name: $firstName\n
Last Name: $lastName\n
Nic Name: $nicName\n
Gender: $gender\n
Graduation Course Name: $courseName\n
Passing Year: $passingYear\n
Address: $address\n
Date of Birth: $dob\n
Email: $email\n
Phone/WHATSAPP: $phone
";
```

The message combines the submitted values with descriptive labels.

The newline characters separate the information into readable lines.

This produces a plain-text email containing the registration details.

### 17. PHP Email Headers

The current implementation defines the sender header using the submitted email address.

```php
$headers = "From: $email";
```

This header is passed to PHP's `mail()` function.

**Security consideration:** Using untrusted user input directly in an email header can create email-header injection risks. A production implementation should use a trusted, server-configured sender address and a validated email address in a `Reply-To` header instead.

### 18. PHP Email Delivery Using `mail()`

The PHP script attempts to send the email using:

```php
if (mail($to, $subject, $message, $headers)) {
    echo "Thank you for registering. Your details have been sent.";
} else {
    echo "Sorry, there was an issue sending your data. Please try again.";
}
```

**Logical execution:**

1. PHP passes the recipient, subject, message, and headers to `mail()`.
2. The function attempts to hand the email to the server's configured mail system.
3. If the function returns `true`, the script displays a success message.
4. If the function returns `false`, the script displays an error message.

A successful return value indicates that the message was accepted for delivery by the configured mail system. It does not guarantee that the recipient received the email.

The PHP email handler requires a PHP-enabled hosting environment and a properly configured mail service.

---

## Application Execution Flow

The following diagram separates the active frontend submission route from the independent PHP processing implementation.

```mermaid
flowchart TD
    A[Open Registration Form] --> B[Display Registration Interface]
    B --> C[Enter Registration Information]
    C --> D[Select Submit]
    D --> E{Native HTML Validation}
    E -->|Invalid| F[Browser Displays Validation Message]
    F --> C
    E -->|Valid| G[POST Request to Formspree]
    G --> H[Formspree Processes Submission]

    I[Separate PHP POST Request] --> J[Check Request Method]
    J --> K[Retrieve Submitted Fields]
    K --> L[Construct Email Message]
    L --> M[Call PHP mail Function]
    M --> N{Mail Function Result}
    N -->|True| O[Display Success Message]
    N -->|False| P[Display Failure Message]
```

**Execution distinction:**

- The browser form currently follows the Formspree route.
- The PHP workflow is a separate implementation that can process POST requests when hosted and configured appropriately.
- The JavaScript custom validation and Fetch API blocks are not currently integrated into the active submission flow.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Document structure and registration fields |
| CSS3 | Visual design, layout, and responsive styling |
| JavaScript | DOM access, custom validation function, and Fetch API example |
| PHP | Server-side POST data retrieval and email processing |
| Formspree | External form submission service |
| GitHub Pages | Static website hosting for the live demonstration |

## Project Structure

```text
registration-form/
│
├── README.md
├── index.html
└── submit.php
```

### File Responsibilities

| File | Description |
|---|---|
| `index.html` | Contains the registration form, embedded CSS, and JavaScript |
| `submit.php` | Contains the separate PHP email-processing implementation |
| `README.md` | Project documentation and technical implementation guide |

## Getting Started

### Prerequisites

- A modern web browser.
- Git.
- A code editor such as Visual Studio Code.
- PHP installed if you want to test the PHP handler.
- A configured Formspree form if you intend to use the external submission service.

### 1. Clone the Repository

```bash
git clone https://github.com/aminbiography/registration-form.git
```

### 2. Navigate to the Project Directory

```bash
cd registration-form
```

### 3. Run the Frontend

Open `index.html` directly in a web browser.

Alternatively, use a local development server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

The frontend can be displayed through a static web server.

### 4. Test the PHP Handler

PHP must be installed and available in your environment.

Start the PHP development server from the project directory:

```bash
php -S localhost:8000
```

The PHP handler is available at:

```text
http://localhost:8000/submit.php
```

To process registration data through PHP, the form must be configured to submit to `submit.php` instead of Formspree.

**Important:** GitHub Pages supports static website hosting and does not execute PHP. The PHP handler must be deployed separately to a PHP-enabled server.

## Current Implementation Status

| Component | Current Status | Details |
|---|---|---|
| HTML registration form | Implemented | Contains all ten registration fields |
| CSS interface styling | Implemented | Includes container, form, input, and gradient styles |
| Flexbox field layout | Implemented | Organizes related fields into rows |
| Responsive media query | Implemented | Changes field groups to a single column at 768px |
| Native HTML validation | Implemented | Uses `required`, email, and number input constraints |
| `validateForm()` | Defined but disconnected | Checks only first name, last name, and email |
| Formspree submission | Configured | Active HTML form uses the Formspree POST endpoint |
| Fetch API request | Incomplete | Uses an undefined variable and incorrectly constructed URL |
| PHP POST handling | Implemented | Retrieves submitted fields when the request method is POST |
| PHP email processing | Implemented | Constructs a message and calls `mail()` |
| PHP integration with active form | Not connected | The active form does not submit to `submit.php` |
| Database storage | Not implemented | No database connection or registration storage exists |
| User authentication | Not implemented | No login or account management functionality exists |

## Testing and Verification

The following checks are useful when examining or extending the application.

### Frontend Testing

- Open the registration form in a desktop browser.
- Verify that all ten fields are displayed.
- Submit the form with required fields empty.
- Check the browser's native validation messages.
- Enter an incorrectly formatted email address.
- Test the passing-year minimum and maximum.
- Resize the browser window and verify the responsive layout.
- Test the heading and submit button hover effects.

### Form Submission Testing

- Verify that the active Formspree endpoint is configured correctly.
- Submit a test registration.
- Check the Formspree account for the submitted data.
- Verify the service's submission and notification settings.

### PHP Testing

- Deploy the PHP script to a PHP-enabled environment.
- Submit a POST request containing the expected field names.
- Verify that the server retrieves the submitted values.
- Check the PHP server's mail configuration and logs.
- Verify that the configured recipient receives the email.

The PHP workflow should be tested separately from the active Formspree submission route.

## Security Considerations

The form collects personal information, including names, contact details, address, and date of birth. These values should be handled carefully.

Before using the application for real registration data, consider the following improvements:

- Implement server-side validation for every submitted field.
- Sanitize and validate user-provided values before processing them.
- Validate email addresses using PHP's `FILTER_VALIDATE_EMAIL`.
- Use a trusted sender address instead of inserting raw user input into the `From` header.
- Use a validated `Reply-To` header when responding to registrants.
- Configure HTTPS for all form submissions.
- Add rate limiting and spam protection.
- Consider CSRF protection when implementing a custom backend.
- Avoid exposing service credentials or private configuration in public source code.
- Provide a privacy notice explaining how personal information is collected, processed, and retained.
- Restrict access to registration data and establish an appropriate retention policy.

The current implementation is a basic web form demonstration and should not be considered a production-ready registration management system.

## Potential Enhancements

The following improvements could extend the existing application:

### Frontend Improvements

- Connect `validateForm()` to the form's submit event.
- Implement comprehensive field-level validation.
- Add phone number format validation.
- Update the passing-year range dynamically.
- Add accessible inline error messages.
- Improve keyboard navigation and accessibility.
- Add a dedicated submission confirmation interface.
- Implement a properly structured Fetch API submission workflow with response handling.

### Backend Improvements

- Connect the HTML form to the PHP processing script.
- Add comprehensive server-side validation and sanitization.
- Replace PHP `mail()` with authenticated SMTP using PHPMailer.
- Store registration records in MySQL or PostgreSQL.
- Add unique registration reference numbers.
- Implement email confirmation.
- Add secure administrative access for managing registrations.
- Introduce spam protection and request rate limiting.

### Application-Level Improvements

- Separate CSS and JavaScript into dedicated files.
- Introduce a modular project structure.
- Add automated frontend and backend tests.
- Improve error handling and submission feedback.
- Implement data export functionality for authorized administrators.

These are proposed enhancements and are not part of the current implementation.

## Author

**Mohammad Aminul Islam**

Web Developer | Cyber Threat Intelligence Associate

- GitHub: [aminbiography](https://github.com/aminbiography/)
- Project Repository: [registration-form](https://github.com/aminbiography/registration-form)

## **License**

This project is licensed under the MIT License.

MIT License

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy\
of this software and associated documentation files (the "Software"), to deal\
in the Software without restriction, including without limitation the rights\
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell\
copies of the Software, and to permit persons to whom the Software is\
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all\
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR\
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,\
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE\
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER\
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,\
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE\
SOFTWARE.

---

#RegistrationForm #UserRegistration #WebForm #HTML5 #CSS3 #JavaScript #PHP #Formspree #FetchAPI #FormValidation #ResponsiveDesign #CSSFlexbox #DOMManipulation #HTTPPOST #EmailIntegration #WebDevelopment #FrontendDevelopment #BackendDevelopment #GitHubPages #CodingExploration #ResearchProject #MohammadAminulIslam

---
