# Internal Security & Compliance Audit — Botium Toys

A simulated internal security audit for Botium Toys, a fictional small U.S.
toy retailer that expanded from a single physical store into online sales
across the U.S. and European Union. As the business grew, its security
controls didn't keep pace — this project assesses the company's current
posture and identifies the gaps putting it at risk.

## What this project covers

- **Framework:** NIST Cybersecurity Framework (NIST CSF)
- **Compliance standards assessed:** PCI DSS, GDPR, SOC 1/SOC 2
- **Deliverable:** A completed controls & compliance checklist, plus a
  summary of findings and recommendations for the IT manager

## Process

1. Reviewed Botium Toys' asset inventory and risk assessment (overall risk
   score: 8/10, driven by missing access controls and unencrypted cardholder
   data)
2. Evaluated existing administrative, technical, and physical security
   controls against best practices
3. Assessed compliance readiness against PCI DSS, GDPR, and SOC requirements
4. Documented findings and prioritized recommendations to reduce risk

## Key findings

- No encryption on stored/transmitted credit card data (PCI DSS gap)
- No least privilege or separation of duties — all employees have access to
  cardholder data and customer PII/SPII
- No disaster recovery plan or backups of critical data
- No intrusion detection system (IDS)
- Password policy exists but doesn't meet modern complexity standards
- Existing strengths: firewall, antivirus, physical security (locks, CCTV,
  fire detection), GDPR breach-notification plan, enforced privacy policies

## Files

- [`Botium-Toys-Security-Audit-Summary.pdf`](./Botium-Toys-Security-Audit-Summary.pdf) —
  full write-up, compliance snapshot, and completed controls/compliance
  checklist

## Skills demonstrated

Risk assessment · Security controls (administrative, technical, physical) ·
NIST Cybersecurity Framework · PCI DSS · GDPR · SOC compliance · Internal
audit documentation
