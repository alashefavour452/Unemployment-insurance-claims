# Unemployment Insurance Claims Platform

A decentralized social services platform built on the Stacks blockchain for processing unemployment benefit claims, verifying eligibility, tracking work search activities, and detecting fraudulent claims.

## Overview

This smart contract system provides a transparent and efficient solution for managing unemployment insurance claims from application through payment. It ensures compliance with work search requirements, maintains accurate eligibility records, and implements fraud detection mechanisms to protect program integrity.

## Key Features

### Benefit Claims Processing
- Submit unemployment benefit claims with personal and employment information
- Automated claim status tracking (pending, approved, denied, active, exhausted, suspended)
- Calculate weekly benefit amounts based on prior earnings
- Track claim duration and remaining benefit weeks
- Timestamp-based audit trail for all claim activities

### Eligibility Verification
- Record employment history and separation details
- Verify work history and qualifying wages
- Track reason for job separation (layoff, termination, voluntary)
- Maintain employer information for verification
- Document eligibility determination decisions

### Work Search Activity Tracking
- Log weekly work search activities (applications, interviews, networking)
- Track employer contacts with names and positions
- Record activity dates and types
- Verify compliance with minimum weekly search requirements
- Maintain complete work search history per claimant

### Fraud Detection System
- Flag suspicious claims for investigation
- Record fraud investigation findings
- Track investigation status and outcomes
- Suspend benefits during active investigations
- Document fraud determinations and penalties
- Permanent fraud record keeping for program integrity

### Payment Coordination
- Calculate payment amounts based on eligibility
- Track payment dates and status
- Monitor cumulative benefits paid
- Coordinate with payment processing systems
- Verify work search compliance before payment release

## Contract: unemployment-claims-processor

The main contract handles all core functionality including:
- Claims submission and processing workflow
- Eligibility determination and verification
- Work search activity logging and compliance
- Fraud detection and investigation management
- Payment calculation and tracking
- Administrative controls for claims processors

### Data Types

**Claims** contain:
- Claimant principal address
- Personal information (name, SSN last 4)
- Employment history (employer, wages, separation reason)
- Claim status and dates
- Weekly benefit amount
- Total weeks available
- Weeks paid counter

**Work Search Activities** include:
- Associated claim ID
- Activity type (application, interview, networking)
- Employer name and position
- Contact date
- Activity notes
- Verification status

**Fraud Reports** track:
- Associated claim ID
- Report reason and description
- Reporter information
- Investigation status
- Investigation findings
- Fraud determination outcome
- Resolution date

**Payments** record:
- Associated claim ID
- Payment amount
- Payment date
- Payment status
- Confirmation number
- Cumulative total paid

## Usage

### For Claimants
1. Submit unemployment claim with employment history
2. Log weekly work search activities (minimum required)
3. Certify eligibility bi-weekly or weekly
4. Track benefit payments and remaining weeks
5. Respond to verification requests

### For Claims Processors
1. Review and verify claim applications
2. Approve or deny claims based on eligibility criteria
3. Monitor work search compliance
4. Investigate fraud reports
5. Authorize benefit payments
6. Maintain system records and integrity

### For Employers
1. Verify employment history when requested
2. Provide separation information
3. Report fraudulent claims if detected

### For Fraud Investigators
1. Review flagged claims
2. Conduct investigations
3. Document findings
4. Determine fraud status
5. Recommend penalties or claim suspensions

## Technical Details

**Blockchain**: Stacks
**Language**: Clarity
**Contract Type**: Smart Contract

### Error Codes
- `u100`: Unauthorized access
- `u101`: Claim not found
- `u102`: Invalid claim status
- `u103`: Activity not found
- `u104`: Fraud report not found
- `u105`: Payment not found
- `u106`: Insufficient work search activities
- `u107`: Claim already exists
- `u108`: Invalid data provided
- `u109`: Fraud investigation active

## Security Features

- Role-based access control (processors vs. claimants)
- Read-only functions for public transparency
- Immutable record keeping on blockchain
- Authorization checks on all state-changing operations
- Sequential ID generation to prevent conflicts
- Fraud detection and investigation workflow
- SSN protection (last 4 digits only)

## Compliance & Auditing

All activities are permanently recorded on the blockchain, providing:
- Complete audit trail for program integrity
- Transparent claim status for oversight
- Verifiable work search compliance records
- Documented fraud investigations
- Comprehensive payment history
- Eligibility verification tracking

## Benefits Calculation

The system tracks:
- Prior quarterly wages
- Base period earnings
- Weekly benefit amount (WBA)
- Maximum benefit amount (MBA)
- Weeks of benefits available
- Partial unemployment adjustments

## Work Search Requirements

Claimants must:
- Conduct minimum weekly work search activities
- Log all employer contacts
- Provide activity details (employer, position, date)
- Maintain compliance for payment eligibility
- Respond to verification requests

## Fraud Prevention

The system implements:
- Identity verification at claim submission
- Employment history cross-referencing
- Work search activity validation
- Duplicate claim detection
- Suspicious pattern flagging
- Investigation workflow management
- Penalty tracking for fraud determinations

## Development

Built with Clarinet for local development and testing.

### Setup
```bash
clarinet new Unemployment-insurance-claims
cd Unemployment-insurance-claims
clarinet contract new unemployment-claims-processor
```

### Testing
```bash
clarinet check
clarinet test
```

## License

MIT License

## Support

For questions or issues, please open a GitHub issue in this repository.
