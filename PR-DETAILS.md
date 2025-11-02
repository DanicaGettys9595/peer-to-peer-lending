## Summary

This PR introduces the loan-coordinator smart contract that implements a complete peer-to-peer lending system with automated loan management, interest calculations, repayment tracking, and default handling mechanisms.

## Changes

### Contract: loan-coordinator.clar

A comprehensive 385-line Clarity smart contract implementing:

**Core Functionality:**
- Loan request creation with customizable terms (principal, interest rate, duration, collateral)
- Lender funding mechanism with platform fee deduction
- Automated repayment processing with partial and full payment support
- Default handling with collateral liquidation
- Risk scoring based on borrower history

**Data Structures:**
- Loan records with complete term tracking and status management
- Borrower statistics including credit scoring and loan history
- Lender statistics for portfolio tracking

**Key Features:**
- Automated interest calculations based on loan parameters
- Collateral management with automatic return on successful repayment
- Credit score adjustments based on loan performance
- Platform fee mechanism for revenue generation
- Overdue loan detection and default procedures

**Public Functions:**
- `create-loan-request`: Borrowers submit loan applications
- `fund-loan`: Lenders provide capital to approved loans
- `make-repayment`: Process borrower payments with interest
- `handle-default`: Execute default procedures for overdue loans
- `set-platform-fee`: Admin function to adjust platform fees

**Read-Only Functions:**
- `get-loan`: Retrieve loan details
- `get-borrower-stats`: View borrower credit profile
- `get-lender-stats`: Check lender portfolio performance
- `calculate-interest`: Compute total repayment amount
- `calculate-risk-score`: Assess borrower creditworthiness
- `is-loan-overdue`: Check loan status against due date
- `get-platform-fee`: Calculate platform fees

## Technical Details

**Status Management:**
- Pending: Loan request awaiting funding
- Active: Loan funded and repayment in progress
- Repaid: Loan successfully completed
- Defaulted: Loan overdue and in default

**Financial Logic:**
- Interest calculated as: (principal × rate × duration) / 1,000,000
- Platform fee: 2.5% default (adjustable by owner)
- Collateral held in contract until repayment or default

**Credit Scoring:**
- Base score: 500 points
- Defaults: -100 points per default (applied to credit calculation)
- Successful loans: +10 points per completion + +50 to stored score
- Score impacts risk assessment for future loans

## Testing

Contract passes `clarinet check` validation with no syntax errors.

## Impact

This contract enables trustless peer-to-peer lending on the Stacks blockchain, providing:
- Direct capital access for borrowers
- Yield opportunities for lenders
- Transparent credit history building
- Automated loan lifecycle management
