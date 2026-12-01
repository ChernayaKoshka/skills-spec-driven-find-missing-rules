## ADDED Requirements

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception

### Requirement: Independent configuration approval
A configuration MUST be reviewed and approved by a second configuration analyst, never by the analyst who built it. (Source: Answer 1.)

#### Scenario: Another analyst approves the configuration
- **GIVEN** a configuration has been built by a configuration analyst
- **WHEN** a second configuration analyst reviews and approves it
- **THEN** the configuration is approved

#### Scenario: The builder attempts to approve the configuration
- **GIVEN** a configuration has been built by a configuration analyst
- **WHEN** that same analyst attempts to review and approve it
- **THEN** the configuration is not approved by that analyst

### Requirement: Dependent eligibility
A vision rider MUST cover dependents only when the group covers dependents on its medical plan, and MUST use the same age limit as that plan. (Source: Answer 2.)

#### Scenario: Dependents meet the medical-plan conditions
- **GIVEN** the group covers dependents on its medical plan
- **AND** a dependent meets that plan’s age limit
- **WHEN** the vision rider’s dependent coverage is determined
- **THEN** the dependent is covered under the rider

#### Scenario: The group does not cover dependents on its medical plan
- **GIVEN** the group does not cover dependents on its medical plan
- **WHEN** the vision rider’s dependent coverage is determined
- **THEN** dependents are not covered under the rider

#### Scenario: A dependent exceeds the medical-plan age limit
- **GIVEN** a dependent exceeds the age limit used by the group’s medical plan
- **WHEN** the vision rider’s dependent coverage is determined
- **THEN** the dependent is not covered under the rider

### Requirement: New-hire rider start
A new hire in a medical coverage waiting period MUST receive the vision rider when their medical coverage starts. (Source: Answer 3.)

#### Scenario: Medical coverage starts
- **GIVEN** a new hire is in a medical coverage waiting period
- **WHEN** their medical coverage starts
- **THEN** their vision rider starts

#### Scenario: Medical coverage has not started
- **GIVEN** a new hire is in a medical coverage waiting period
- **WHEN** their medical coverage has not started
- **THEN** their vision rider has not started

### Requirement: Go-live readiness
A vision rider MUST NOT go live until Fabrikam Vision Services accepts a synthetic test eligibility file and all eight standard test claims pay as expected. (Source: Answer 5.)

#### Scenario: Both go-live conditions are met
- **GIVEN** Fabrikam Vision Services has accepted a synthetic test eligibility file
- **AND** all eight standard test claims pay as expected
- **WHEN** go-live readiness is assessed
- **THEN** the rider is ready to go live

#### Scenario: A go-live condition is not met
- **GIVEN** Fabrikam Vision Services has not accepted the synthetic test eligibility file or one or more standard test claims do not pay as expected
- **WHEN** go-live readiness is assessed
- **THEN** the rider is not ready to go live

### Requirement: Group coverage ends before go-live
If a group’s coverage ends before go-live, the vision rider request MUST be canceled and Fabrikam Vision Services MUST be told to drop the group. (Source: Answer 6.)

#### Scenario: Group coverage ends before go-live
- **GIVEN** a vision rider request has not gone live
- **WHEN** the group’s coverage ends
- **THEN** the request is canceled
- **AND** Fabrikam Vision Services is told to drop the group

### Requirement: Mid-year allowances and frequency limits
For a vision rider that starts mid-year, allowances and frequency limits MUST start fresh on the rider’s effective date and MUST NOT be prorated. (Source: Answer 7.)

#### Scenario: Rider starts mid-year
- **GIVEN** a vision rider starts mid-year
- **WHEN** its allowances and frequency limits are applied
- **THEN** they start fresh on the rider’s effective date
- **AND** they are not prorated