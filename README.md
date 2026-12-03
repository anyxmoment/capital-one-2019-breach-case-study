# The 2019 Capital One Breach: A Cloud Security Case Study

A research report on the 2019 Capital One incident, where an attacker used a misconfigured web application firewall to reach AWS credentials and copy data from more than 700 S3 buckets.

## Attack chain

A ModSecurity WAF on EC2 could be tricked into server-side request forgery, which was used to call the instance metadata service (IMDSv1) and retrieve the IAM role credentials. The role had far more S3 access than a WAF needs, so the attacker could list and copy data at scale.

## Takeaways

SSRF was the way in, but excessive IAM permissions made it serious. The report also covers the shared responsibility model, IMDSv2, least privilege, and the monitoring gaps that let the activity go unnoticed for months.

## Full report

[Read the full report](reports/Capital-One-2019-Cyber-Incident-Report.pdf)

## What I learned

The biggest lesson was how small misconfigurations chain together, because no single weakness caused the breach. A WAF that could be tricked into SSRF, a metadata service that handed out credentials, and a role with far more S3 access than it needed all had to line up. It made least privilege, IMDSv2 and monitoring feel a lot more concrete to me.
