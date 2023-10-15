Welcome to the ie-bank-infra wiki!
# 1-Overview

The IE Bank System's Software Requirement Specification (SRS) now offers comprehensive documentation, filling a previous void and introducing fresh functionalities. The existing model had shortcomings in areas like user data storage, welcoming users, and scalability.

## New Features Include:

- A welcome screen for users upon application initiation, enabling navigation across the application.
- A 'country' attribute for better customer segmentation and information.
- A mirrored User Acceptance Testing (UAT) setup, parallel to the production environment.
- Enhanced monitoring using Azure Monitor and Application Insights.
- Utilizing GitHub Actions for streamlined code management and productivity.
- Ultimately, the goal is to augment the IE Bank System's reliability, user experience, functionality, workflows, and address any existing challenges.

## Limitations
- Standard Restrictions: Resources are housed on Microsoft Azure, necessitating compliance with Azure's deployment blueprints and cloud-native application best practices. GitHub Actions orchestrate deployments to Azure.

- Temporal & Financial Constraints: Project completion is targeted for October 15th, 11:59 pm. Developers also have to operate within a defined resource group.

- Essential Tools:

- Backend: Python, specifically the Flask Framework, and PostgreSQL for persistent data.
- Frontend: Vue.js.
- Infrastructure: Bicep technologies for Azure deployment, with GitHub managing the codebase and facilitating deployment through GitHub Actions.
# 3- System Overview
## 3.1 Platform
The IE Bank software isn't insular but integrates various resources. Its design facilitates interaction with systems like PostgreSQL and Azure Cloud Platform.

 ### Elements:

- Frontend: Built using Vue.js for user interactions.
- Backend: Python-driven, primarily using Flask for managing API calls.
- Database: PostgreSQL for data storage.
- Azure Cloud Platform: Hosts resources and offers insights.
- GitHub: Acts as a code repository and enables automated deployment.
## 3.2 Architectural Blueprint

The backend adopts a modular structure in line with RESTful API principles:

- Flask Application: Manages HTTP requests.
- Database: PostgreSQL database, interfaced via Flask-SQLAlchemy and the psycopg2 library.
- Configurations: Implemented using python-dotenv to load environment variables.
- Testing: Utilizes the pytest framework with the pytest-cov for coverage analysis.
- A high-level interaction diagram of these components will be provided.
## System Architecture & Data Flow

### User Interaction
- **User Browser**: The starting point where users access the application.
  - **Connection via HTTPS**: Secure connection method to the frontend.
    - **Frontend (Vue.js)**: The web interface built using Vue.js.
      - **RESTful API**: API interface facilitating communication between frontend and backend.
        - **Backend (Flask Application)**: Server-side logic and processing.
          - **SQL Queries**: Queries made to interact with the database.
            - **Database (PostgreSQL)**: The primary data storage using PostgreSQL.

### Development & Deployment
- **GitHub**: Platform for version control and source code management.
  - **CI/CD**: Continuous Integration & Continuous Deployment pipeline.
    - **GitHub Actions**: Automation for CI/CD workflows.
      - **Deployment**: Process of releasing the updated application.
        - **Hosting on Azure Cloud Platform**: The cloud platform where the application and its backend are hosted.

##  3.3 Deployment Strategy & Setup
### Deployment Approach:
A CI/CD model facilitated by GitHub Actions ensures that code updates automatically modify Azure resources. The strategy comprises development, review, and deployment stages.

###  Environments:

- Local: For local feature development.
- Development: Cloud deployment with resource restrictions.
- User Acceptance: Mimics production but harnesses more potent Azure resources.

# 4-Functional Needs
### Existing Capabilities:
Add, query, update, or delete users based on UID.

###  New Features:
A Home Page and country attribute for each account.

### Data Sources:
User Inputs and API Calls.

### Data Validation Rules:
All account fields must be populated with valid data.
Only specific HTTP requests are entertained.

###  Processing Requisites:
Database interactions and error notifications.

### Outputs:
Relevant account info or error messages.

#5-Interface Essentials

## Primary Interfaces:

- Web User Interface: Built using Vue.js for user interactions.
- RESTful API: Acts as the bridge between backend and frontend.
- Database & Azure Cloud Interfaces: Direct interactions for backend functions.
- GitHub Interface: Manages the codebase.

# 6-Non-functional Prerequisites
## 6.1 System Upkeep and Assistance
### Maintenance Norms:
Periodic Updates: To ensure compatibility and functionality.
Real-time Monitoring: Via Azure tools.

## Support Framework:
Comprehensive guidelines for setup and troubleshooting.

# 7-Software Designing
## 7.1 Use Cases & Flowcharts
### Homepage Access
| Attribute  | Description |
|------------|-------------|
| Use Case   | Homepage Access |
| Summary    | The user views the IE Bank Homepage, navigating to either the skull section or the accounts segment. |
| Basic Flow | 1. User initiates and views the application. 2. User interacts with the Skull section. 2.1 The database's details are integrated into the site. 3. User interacts with the Accounts section. 3.1 The application retrieves all user data via its API. 3.2 The displayed data shows all users from the database. |
| Postconditions | The homepage is displayed to the user. |

### Add New account
| Attribute  | Description |
|------------|-------------|
| Use Case   | Account Registration |
| Summary    | User inputs a new account into the bank system with necessary details. |
| Basic Flow | 1. User navigates to the accounts page and selects the add account option. 2. A form appears for the user's input. 3. After completing the form, a request is sent to the backend to register a new user via API. 4. Backend acknowledges the successful user registration. 5. A request is made to retrieve all users from the backend. 6. Updated user information is showcased. |
| Postconditions | The new account details are visible and updated correctly. |

### Editing account 

| Attribute     | Description                                                                  |
|---------------|------------------------------------------------------------------------------|
| Use Case      | Altering the name of a pre-existing account                                  |
| Summary       | The user has the capability to modify the name linked to an existing account |
| Basic Flow    | 1. The user activates the edit feature on a given account.                   |
|               | 2. A modification form is presented to the user.                             |
|               | 3. User provides a fresh name and activates the save feature.                |
|               | 4. A check determines if the new name is valid.                              |
|               | 5. Upon valid name entry, the interface auto-updates and informs the backend. |
|               | 6. The backend processes the API request to amend the name.                  |
| Postconditions| The account's name is updated and reflects the change.                       |

##  7.2 Class Diagram
## Account Class Overview

The `Account` class offers a deeper look into the existing class of our program. The image below showcases six distinct attributes:

- Account_name
- Account_country
- Account_number
- Account_balance
- Account_currency
- Account_status

It's crucial to highlight that the `account_number` is composed of 20 random digits, guaranteeing each account has a unique identifier.

###Account Attributes

| Attribute       | Data Type |
|-----------------|----------|
| account_name    | String   |
| account_country | String   |
| account_number  | int      |
| account_balance | float    |
| account_currency| Char     |
| account_status  | String   |

## 7.3 Database Modelling

For this project, our database design is straightforward. We've structured a principal table for account storage, which encompasses the previously mentioned attributes:

- Account_name
- Account_country
- Account_number
- Account_balance
- Account_currency
- Account_status

Given that the model mirrors the `Account` class illustration provided earlier, there's no need for an additional visual representation.

## 8. Software Quality Assurance (SQA) Guidelines

### 8.1 Testing Blueprint

The blueprint for testing aligns with the stipulated prerequisites for the software's development. Our primary ambition with these tests is to maintain both the quality and consistency of the newly incorporated features. Two predominant testing strategies were employed: Unit Testing and Functional Testing.

**Unit Tests** primarily focus on examining individual attributes within the `Account` class. 

**Functional Tests**, on the other hand, validate the system routes to ensure they yield the expected response codes when executed properly. It's worth noting that these tests initiate automatically during the backend workflow execution, verifying the system's competence in data operations like retrieval, storage, or updates.

### Newly Incorporated Tests

#### Functional Test Additions:
**Delete Account Test**:

_Description_: This test ensures the delete function's efficacy and its capacity to generate the correct response code. 

_Steps_:
1. Initiate a Flask application.
2. Delete the '/accounts' route (DELETE method).
3. Confirm a 200 response code is received.

**Retrieve Account by ID Test**:

_Description_: This test validates if an account is accurately fetched using its ID.

_Steps_:
1. Initiate a Flask application.
2. Request the '/accounts' route (GET method).
3. Confirm a 200 response code is received.

#### Unit Test Additions:
**Account Repr Attribute Test**:

_Description_: Every account features a 'repr' attribute. This triggers an event specific to the invoked account, disclosing its origin ID.

_Steps_:
1. Initiate a Flask application.
2. Create a new Account instance.
3. Ensure the 'repr' method operates as intended.

**Account Deactivation Test**:

_Description_: This test ascertains the correct functioning of the account deactivation method.

_Steps_:
1. Initiate a Flask application.
2. Create a new Account instance.
3. Validate the 'deactivate' method's functionality.

