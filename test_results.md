# TriageAI 0.2.0: test results

- PASS: Red flag at first question gives HOSPITAL NOW
- PASS: Every Stage 1 red flag: danger answer gives HOSPITAL NOW
- PASS: NOT SURE on every Stage 1 red flag gives HOSPITAL NOW
- PASS: NOT SURE on every condition red flag gives HOSPITAL NOW
- PASS: Every condition reachable from intake (system picker and all its questions)
- PASS: Every condition has 4 or more symptom questions
- PASS: Every record has all required fields
- PASS: Threshold: 0 yes gives care at home; 3 yes gives clinic today
- PASS: No drug name or dose anywhere in the file
- PASS: No network calls, external fonts, CDNs or analytics (static scan)
- PASS: Under 2 MB (13675 bytes)
- PASS: Questionnaire saves under zp_survey_v1 with version, timestamp, answers 1 to 20, and export content matches
- PASS: Session state saves and reloads (logic, stubbed storage)

Not tested here: behaviour on a real phone with the network off, a real phone restart, install ease, and clinical correctness. The "network off" and "restart" tests above are a static code scan and a stubbed-storage logic test.
