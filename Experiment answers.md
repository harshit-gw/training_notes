# Experiment answers



### Experiment 1a:

functional — Black-box

functional — Black-box

Non-functional — Black-box

functional — Black-box

functional — Grey-box

functional — Black-box

functional — Black-box

Non-functional — Black-box

functional — Black-box

functional — Black-box



Grey-box testing adds significant value because the API contract alone does not capture all important system behavior.


Experiment 1b:
---

1\. Functional — Either

2\. Functional — Automated

3\. Non-functional — Automated

4\. Non-functional — Automated

5\. Functional — Automated

6\. Functional — Automated

7\. Non-functional — Automated

8\. Non-functional — Either

9\. Functional — Automated

10\. Functional — Automated



Non-functional: 4 tests — 3, 4, 7, 8. (if security/privacy is treated as non-functional.)

US3 knowledge is required for Test 5.

Pure black-box tester may miss the waiter-list + WAITER business rule because they wouldn't have knowledge about the US.

8th is the main one because information leakage may require human judgment.



### Experiment 3a:

TC-PWD-001 — Too short



TC-ID: TC-PWD-001

Partition / Boundary: P1 — Too short (< 8)

Input: {"password": "Ab1!xyz"}

Expected: HTTP 400 — Password validation error



TC-PWD-002 — Valid length



TC-ID: TC-PWD-002

Partition / Boundary: P2 — Valid length (8–20)

Input: {"password": "Ab1!xyzw"}

Expected: HTTP 201 — Registration successful



TC-PWD-003 — Too long



TC-ID: TC-PWD-003

Partition / Boundary: P3 — Too long (>20)

Input: {"password": "Ab1!xyzw1234567890123"}

Expected: HTTP 400 — Password validation error

&#x20;

TC-PWD-004



TC-ID: TC-PWD-004

Partition / Boundary: Just below minimum

Input: {"password": "Ab1!xyz"}

Expected: HTTP 400 — Password validation error



TC-PWD-005



TC-ID: TC-PWD-005

Partition / Boundary: Minimum boundary

Input: {"password": "Ab1!xyzw"}

Expected: HTTP 201 — Registration successful



TC-PWD-006



TC-ID: TC-PWD-006

Partition / Boundary: Just above minimum

Input: {"password": "Ab1!xyzwq"}

Expected: HTTP 201 — Registration successful



TC-PWD-007



TC-ID: TC-PWD-007

Partition / Boundary: Just below maximum

Input: {"password": "Ab1!xyzw12345678901"}

Expected: HTTP 201 — Registration successful



TC-PWD-008



TC-ID: TC-PWD-008

Partition / Boundary: Maximum boundary

Input: {"password": "Ab1!xyzw123456789012"}

Expected: HTTP 201 — Registration successful



TC-PWD-009



TC-ID: TC-PWD-009

Partition / Boundary: Just above maximum

Input: {"password": "Ab1!xyzw1234567890123"}

Expected: HTTP 400 — Password validation error



Experiment 5a:
1,5,8 Acceptance Criterions are Testable as written





