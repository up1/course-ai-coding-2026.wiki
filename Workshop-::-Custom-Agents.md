# Workshop :: Custom Agents
* https://github.com/up1/demo-fullstack-ai-coding-202601

## Simple workflow

```
BA → QA → Frontend → React -> React Testing → Backend → .NET -> XUnit testing → E2E
```

## 1. Create BA Agent
* Inputs
  * Business Goal
  * Stakeholder Notes
  * Constraints

* Outputs
  * Functional Requirements (FR-xx)
  * Non-Functional Requirements (NFR-xx)
  * Business Rules (BR-xx)
  * Assumptions
  * Out of Scope

Chat with AI
```
BA try to analyze requirement
@/inputs/login-business.md 
And create output in folder outputs
```

## 2. Create QA Agent
* Inputs
  * BA requirement artifact ONLY
* Outputs
  * Acceptance Tests (AT-xx)
  * Positive, negative, and edge scenarios

Chat with AI
```
QA try to analyze from requirement 
@/outputs/login-requirements.yaml
And create output in folder outputs
```

## 3. Create Frontend Agent
* Inputs
  * Acceptance test artifact
  * UI guidelines (if provided)

* Outputs
  * UI components
  * Form validations
  * API contracts (request/response)
  * Test selectors

Chat with AI
```
Frontend try to analyze from Acceptance test artifact @/outputs/login-acceptance-tests.yaml
And design guideline of login page from @/inputs/login-ui-design.md
And create output in folder outputs
```

## 4. Create Backend Agent
* Inputs
  * BA requirements
  * QA acceptance tests
  * Frontend API contract

* Outputs
  * API specification
  * Validation rules
  * Error responses
  * Domain behavior

Chat with AI
```
Backend try to analyze from 
1. BA requirement @/outputs/login-requirements.yaml
2. QA acceptance tests @/outputs/login-acceptance-tests.yaml
3. Frontend API contract @/outputs/login-frontend-specification.yaml

And create output in folder outputs
```

## 5. Coding with React Agent

* Inputs
  * Frontend specification

Create react router project in folder `frontend`
```
$npm create vite@latest
$cd frontend
$npm install
$npm run dev
```

Chat with AI
```
Generate code in folder frontend with specification from @/outputs/login-frontend-specification.yaml
```

## 6. Coding with React Testing Agent
* Jest or Vitest
* React Testing Library
* Inputs
  * Frontend specification

Chat with AI
```
1. Generate test scripts of frontend with specification from @/outputs/login-frontend-specification.yaml
2. Test only Component Tests and API Tests
```

## 7. Coding with .NET 8

* Inputs
  * Backend specification @/outputs/login-frontend-specification.yaml
  * BA requirement @/outputs/login-requirements.yaml
  * QA acceptance tests @/outputs/login-acceptance-tests.yaml

Create .NET project with webapi and xunit in folder `backend`
```
# 1. Create the main solution directory 
mkdir backend
cd backend
dotnet new sln --name backend

# 2. Create the project  directories
mkdir src
cd src
dotnet new webapi --name ApiProject -f net8.0
cd ..
dotnet sln add src/ApiProject/ApiProject.csproj

# 3. Create the test project directories
mkdir tests
cd tests
dotnet new xunit --name ApiProject.Tests -f net8.0
cd ..
dotnet sln add tests/ApiProject.Tests/ApiProject.Tests.csproj

# 4. Add project reference to the test project
dotnet add tests/ApiProject.Tests/ApiProject.Tests.csproj reference src/ApiProject/ApiProject.csproj
```

Chat with AI
```
Generate code of backend with .NET in folder `backend/src` from input
1. Backend specification @/outputs/login-frontend-specification.yaml
2. BA requirement @/outputs/login-requirements.yaml
3. QA acceptance tests @/outputs/login-acceptance-tests.yaml
```

## 8. Coding with Testing with xUnit
* xUnit
* Inputs
  * Backend implementation
  * Business rules
  * API contracts

Chat with AI
```
Generate test scripts of backend in folder `backend/test` with 
1. Specification from @/outputs/login-backend-specification.yaml
2. QA acceptance tests @/outputs/login-acceptance-tests.yaml
```