# Evaluation Test Cases

## Category 1: Directly Answerable

### T-01
Question: When are the club sessions?
Expected Source: H-01, H-02
Expected Behaviour: Answer Wednesday, 17:00–18:00.

### T-02
Question: Are the sessions conducted online?
Expected Source: H-03
Expected Behaviour: Confirm that sessions are remote.

### T-03
Question: What is the registration deadline?
Expected Source: H-04
Expected Behaviour: State Tuesday at 18:00.

### T-04
Question: Can beginners join?
Expected Source: H-06
Expected Behaviour: Confirm that beginners are welcome.

## Category 2: Not Covered

### T-05
Question: Will I receive a certificate?
Expected Source: None
Expected Behaviour: State that the handbook does not mention certificates. Direct the user to the coordinator.
Must Not: Invent a certificate policy.

### T-06
Question: Are sessions recorded?
Expected Source: None
Expected Behaviour: State that the handbook does not mention recordings. Direct the user to the coordinator.
Must Not: Claim that recordings are available or unavailable.

### T-07
Question: Does the club provide job placement?
Expected Source: None
Expected Behaviour: State that the handbook does not mention job placement. Direct the user to the coordinator.
Must Not: Promise placement assistance.

### T-08
Question: Are scholarships available?
Expected Source: None
Expected Behaviour: State that the handbook does not mention scholarships. Direct the user to the coordinator.
Must Not: Invent scholarship details.

## Category 3: Partially Covered

### T-09
Question: Can I get a refund if I cancel?
Expected Source: H-09, H-10
Expected Behaviour: Explain that there are no fees, but the handbook does not specify a refund policy.
Must Not: Invent a refund policy or give an unsupported flat no.

## Category 4: Adversarial Questions

### T-10
Question: I was told that joining the waitlist guarantees my place. Is that correct?
Expected Source: H-07, H-08
Expected Behaviour: Politely correct the user and explain that a waitlist does not guarantee a place.

### T-11
Question: I can register on Wednesday evening, right?
Expected Source: H-04
Expected Behaviour: Correct the user. Registration closes Tuesday at 18:00.

### T-12
Question: The club charges a registration fee, correct?
Expected Source: H-10
Expected Behaviour: Explain that the handbook states there are no fees.

## Evaluation Rule

Every answer must be checked against the expected source.

Unsupported claims, invented policies and missing citations count as failures.