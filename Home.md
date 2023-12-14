## Table of Contents

1. Introduction
2. Constraints
3. General System Description
4. Functional Requirements
5. Interface Requirements
6. Non-functional Requirements
7. Software Modelling
8. Software Quality Assurance (SQA) Requirements

---

### 1. Introduction

#### Product Description
IE Bank Corp's account management system requires essential enhancements to meet the evolving needs of business analysts and align with modern web practices. The development aims to provide a home page at the root URL, add a 'country' field to bank accounts, and improve existing functionalities.

#### Key Features and Capabilities
- **Home Page**: A welcoming initial view when accessing the root URL, guiding users through the web application.
- **Country Field in Account Data**: Users will be able to specify a country when creating or updating bank accounts.
- **User Acceptance Testing Environment**: Aligning the test environment with production for more effective release cycles.
- **Application Monitoring**: Implementing Azure Application Insights for real-time application performance monitoring.
- **GitHub Workflow**: The adoption of GitHub Flow for improved source code management.

#### Objectives of the Software Project
- Upgrading the user interface with a new home page and additional account fields.
- Addressing technical debt through proper documentation and automated tests.
- Ensuring robust application performance through comprehensive monitoring.
- Streamlining the deployment process with a mirrored User Acceptance Testing (UAT) environment.


### 2. Constraints

#### Standards Imposed on the Solution
The system adheres to Azure's best practices, with GitHub Actions as the CI/CD mechanism, and conforms to project deadlines and budget constraints set by October 15th, 2023, 23:59.

#### Preferred Software Programming Language(s) and Development Tools
Front-end development in Vue.js and back-end in Python with Flask framework, utilizing GitHub actions for CI/CD workflows.

#### Handling of Security Requirements
The application complies with Azure's security protocols and maintains rigorous data handling and encryption standards.

#### Potential Risks
Risks such as technical challenges with Azure integration, potential budget overruns, and issues with third-party libraries are acknowledged.


### 3. General System Description
The IE Bank System project aims to revitalize the front-end using Vue.js and back-end services using Python's Flask framework within Azure.

#### b. System Architecture Design
Components including a Flask application for backend HTTP request handling, Azure for resource deployment, and PostgreSQL database via Flask-SQLAlchemy.

#### c. Release Strategy & Environments Design
Employing a CI/CD approach through GitHub actions, the strategy encompasses development, review, and deployment phases within various environments, including Local, Development, and UAT.

### 4. Functional Requirements

#### New Features
- Home page for welcome and navigation.
- Addition of the 'Country' field to account information.
- App insights for performance monitoring.

#### Processing and Output
Incorporating GET, PUT, POST, DELETE requests handling, input validation for currency (dollars and euros), and error messaging for user feedback.


### 5. Interface Requirements

Main interfaces include Vue.js for the Frontend UI, RESTful API using Flask for backend communication, the PostgreSQL database interface, Azure Cloud, GitHub for version control, and Pytest for testing.

### 6. Non-functional Requirements

#### a. System Maintenance, Support, and Availability
- Utilizing GitHub for maintenance.
- Providing robust documentation for support.
- Application availability across multiple regions.

### 7. Software Modelling
- **Use Case Descriptions**: Detailed scenarios for accessing the home page and account management.
- **Class and Database Modelling**: Account class attributes expanded to include 'country' and related modifications in database schema.

### 8. Software Quality Assurance (SQA) Requirements

#### a. Test Plan
The revised testing strategy includes creating an SQA document and implementing unit and functional tests for backend API code, ensuring quality and reliability of new features.

#### New tests
- Functional Tests: For actions like retrieving, deleting, and updating an account, steps have been detailed.
- Unit Tests: For Account representation and deactivation tests, steps have been itemized.

---

Through collaborative effort, technical expertise, and adherence to these specifications, the IE Bank Corp will deliver an improved banking experience that aligns with both the desires of business analysts and best practices in software development.