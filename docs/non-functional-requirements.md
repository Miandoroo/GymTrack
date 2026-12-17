# Non-functional Requirements

## Security

- NFR-01: The system shall use PDO prepared statements with bound parameters to prevent SQL injection.
- NFR-02: The system shall securely hash user passwords using PHP password_hash().
- NFR-03: The system shall protect state-changing requests against CSRF attacks.
- NFR-04: The system shall escape untrusted output to prevent XSS attacks.
- NFR-05: The system shall prevent blocked users from logging in or continuing to use existing authenticated sessions.

## Usability

- NFR-06: The system shall display clear validation error messages when users enter invalid data.
- NFR-07: The system shall provide consistent navigation across all pages.

## Accessibility

- NFR-08: The system shall allow keyboard navigation of all interactive elements.
- NFR-09: The system shall use semantic HTML and accessible form labels.
- NFR-10: The system shall provide sufficient text contrast according to WCAG 2.2 AA.

## Maintainability

- NFR-11: The application shall follow the MVC architectural pattern.
- NFR-12: The application shall separate data access and business logic using repository and service classes.
- NFR-13: The application shall follow consistent naming conventions and PSR-4 autoloading.

## Responsiveness

- NFR-14: The system shall provide a responsive interface for smartphones, tablets and desktop computers.

## Privacy

- NFR-15: The system shall enforce server-side authorization to ensure users can only access and modify their own private workout plans.
- NFR-16: The system shall restrict administrative functionality to authorized administrators.

## Performance

- NFR-17: The system shall use efficient database queries and appropriate indexes.

## Reliability

- NFR-18: The system shall validate user input on the server before storing data.
- NFR-19: The database shall enforce data integrity through appropriate constraints and foreign keys.