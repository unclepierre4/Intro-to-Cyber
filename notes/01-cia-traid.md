# The CIA Triad

The CIA triad is the foundation of information security. Every control or attack can be understood by which of these three goals it protects or breaks.

## Confidentiality
Only authorised people can see the data.
- Example: a student's grades are visible only to that student and staff.
- Tools: passwords, encryption, access control.
- Broken by: data leaks, phishing, stolen passwords.

## Integrity
Data stays accurate and unaltered unless an authorised person changes it.
- Example: nobody can secretly change a grade.
- Tools: hashing, digital signatures, audit logs.
- Broken by: tampering, malware, unauthorised edits.

## Availability
Systems and data are accessible when needed.
- Example: the student portal works during registration week.
- Tools: backups, redundancy, load balancing.
- Broken by: DDoS attacks, ransomware, hardware failure.

## Quick check
A ransomware attack locks a university's files. Which goal is mainly hit?
Answer: Availability (and possibly Confidentiality if data is stolen).
