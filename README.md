# learning-management-system

A full-stack Learning Management System (LMS) built from scratch using PHP, MySQL, HTML, and CSS. The platform supports student registration and enrollment, role-based dashboards, security hardening, and real-time fee payments via Paystack.

## Key Features

- **User Authentication & Access Control:** Session-based login and registration with role-based separation for students and administrators, plus account suspension controls to block unauthorized dashboard access.
- **Security Hardening:** Includes CSS off-screen honeypot fields to filter automated bot sign-ups and email verification to validate new user accounts.
- **Admin Dashboard & Management:** Tracks system metrics (total students, active courses, pending approvals, and admin activity) with full CRUD panels to manage students and courses.
- **Paystack Payment Integration:** Integrates Paystack API endpoints (public/secret keys, callback verification, and JSON response handling) so students can pay fees via card, bank transfer, or USSD with automated balance and transaction tracking.
- **UI & Theme Customization:** Responsive forms and navigation with a built-in Dark Mode toggle and section-specific color themes.

## Technologies Used

- **Frontend:** HTML5, CSS3
- **Backend:** PHP
- **Database:** MySQL (relational schema with primary/foreign key constraints across `users`, `courses`, `enrolments`, `user_fees`, and `payment_history`)
- **Payment Gateway:** Paystack API
