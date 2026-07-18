# Splunk Detection Queries

## Detect SPF Failures

index=email_logs "spf=temperror"

## Detect Missing DKIM Signatures

index=email_logs "dkim=none"

## Detect Suspicious Domain

index=email_logs "blog1seguimentomydomaine2bra.me"

## Detect Emails with High Spam Score

index=email_logs "SCL: 5"