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
A vision rider configuration SHALL be reviewed and approved by a second configuration analyst who did not build the configuration.

Source: Product owner's answer 1.

#### Scenario: Reject self-approval
- **GIVEN** the configuration analyst who built the vision rider configuration submits it for approval
- **WHEN** approval is requested from that same analyst
- **THEN** the configuration SHALL NOT be approved

#### Scenario: Approve after independent review
- **GIVEN** a second configuration analyst reviews the vision rider configuration
- **WHEN** the second configuration analyst approves it
- **THEN** the configuration SHALL be approved

### Requirement: Dependent eligibility
A vision rider SHALL cover dependents when the group covers dependents on its medical plan and SHALL apply the same age limit that the medical plan uses.

Source: Product owner's answer 2.

#### Scenario: Eligible dependent
- **GIVEN** the group covers dependents on its medical plan
- **WHEN** a dependent meets the medical plan's age limit
- **THEN** the dependent SHALL be covered by the vision rider

#### Scenario: Ineligible dependent
- **GIVEN** the group covers dependents on its medical plan
- **WHEN** a dependent exceeds the medical plan's age limit
- **THEN** the dependent SHALL NOT be covered by the vision rider

#### Scenario: Group does not cover dependents
- **GIVEN** the group does not cover dependents on its medical plan
- **WHEN** a dependent is considered for the vision rider
- **THEN** the dependent SHALL NOT be covered by the vision rider

### Requirement: New hire waiting period
A new hire SHALL receive the vision rider when their medical coverage starts.

Source: Product owner's answer 3.

#### Scenario: New hire medical coverage starts
- **GIVEN** a new hire is in a waiting period for the vision rider
- **WHEN** their medical coverage starts
- **THEN** the vision rider SHALL start for the new hire

### Requirement: Go-live eligibility and claims
Before go-live, Fabrikam Vision Services SHALL accept a synthetic test eligibility file and the eight standard test claims SHALL pay as expected.

Source: Product owner's answer 5.

#### Scenario: Go-live readiness checks pass
- **GIVEN** Fabrikam Vision Services has received a synthetic test eligibility file
- **WHEN** the eligibility file is accepted and the eight standard test claims pay as expected
- **THEN** the vision rider SHALL be ready for go-live

#### Scenario: Eligibility test fails
- **GIVEN** Fabrikam Vision Services has received a synthetic test eligibility file
- **WHEN** Fabrikam Vision Services does not accept the eligibility file
- **THEN** go-live SHALL be held

#### Scenario: Standard claim test fails
- **GIVEN** all eight standard test claims have been submitted
- **WHEN** any claim does not pay as expected
- **THEN** go-live SHALL be held

### Requirement: Cancellation before go-live
When a group's coverage ends before go-live, the rider request SHALL be canceled and Fabrikam Vision Services SHALL be told to drop the group.

Source: Product owner's answer 6.

#### Scenario: Coverage ends before go-live
- **GIVEN** a rider request is pending before go-live
- **WHEN** the group's coverage ends
- **THEN** the request SHALL be canceled and Fabrikam Vision Services SHALL be told to drop the group

### Requirement: Mid-year allowances and frequency limits
A vision rider that starts mid-year SHALL NOT prorate allowances or frequency limits; they SHALL start fresh on the rider's effective date.

Source: Product owner's answer 7.

#### Scenario: Mid-year rider starts fresh
- **GIVEN** a vision rider starts mid-year
- **WHEN** the rider becomes effective
- **THEN** allowances SHALL start fresh and frequency limits SHALL start fresh

### Requirement: Partner file layout
Fabrikam MUST accept a standard file layout.

#### Scenario: Short-notice start needs approval
- **GIVEN** an eligibility file is sent
- **WHEN** Fabrikam receives the eligibility file
- **THEN** the eligibility at Fabrikam MUST be updated