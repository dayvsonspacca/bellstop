# Bellstop — Timed Online Exams at Scale

Run timed exams for tens of thousands of students who all start at the same minute, without losing an answer or a second.

## Context

Universities and certification bodies use Bellstop to run exams online. An instructor builds an exam from a question bank, schedules it for a fixed start window, and enrolls students; at 09:00 sharp tens of thousands of them open it at the same moment, answer within their time limit, and submit. Objective questions are graded automatically and results are released at a time the instructor chooses. What makes it hard: load is near zero before the start and then arrives in a few seconds; the time limit must be enforced by the system to the second, regardless of what the student's device does, and with extra time for students who are entitled to it; every answer a student saved must survive crashes and power cuts; most students submit in the last seconds, and nobody who submitted on time may be turned away; and no student may see questions before their own start, or anyone's score before the release time.

## Scale

- **Institutions and students**: 200 institutions, 3 million enrolled students.
- **Concurrency**: up to 150,000 students in exams at the same time. The largest single exam has 60,000 students sharing one start window.
- **Starts**: in the largest exam, 30,000 students start in the first 2 seconds of the window and all 60,000 within the first 10 seconds.
- **Answer saves**: each student saves about once every 30 seconds, so 5,000 saves/s at peak for up to 5 hours. The daily average is 400 saves/s.
- **Submissions**: in the largest exam, 40,000 students submit in the last 30 seconds before the deadline.
- **Results**: when results are released, 60,000 students check them within the first minute.
- **Data**:
  - question bank: 5 million questions, about 125 GB with images;
  - attempts: 10 million per year;
  - final answers and scores: kept 3 years, ≈ 150 GB;
  - history of every save: kept 90 days, ≈ 75 GB.

## Benchmark tiers

The Scale section describes production. The non-functional requirements and acceptance scenarios can be run at three tiers, so the system can be benchmarked at smaller numbers before it is run at full scale. Every tier uses the same targets: the latency limits, deadline precision, durability, fairness under failure, integrity and retention rules don't change. Only the load, the dataset and how failures are injected change. A tier is passed when every NFR and scenario holds at that tier's numbers. A reported result names the tier it ran at.

| | Tier 1 — Dev | Tier 2 — Bench | Tier 3 — Full scale |
| --- | --- | --- | --- |
| **Largest exam** | 3,000 students | 20,000 students | 60,000 students |
| **First wave**: students who start in the first 2 seconds (the rest of the exam starts within 10 seconds) | 1,500 | 10,000 | 30,000 |
| **Submissions in the last 30 seconds** | 2,000 | 13,000 | 40,000 |
| **Students in progress at once** | 5,000 | 50,000 | 150,000 |
| **Save load** (one save per student every 30 seconds) | about 170/s | about 1,700/s | 5,000/s |
| **Load run** | 15 minutes; power cut at minute 5 | 2 hours; power cut at minute 40 | 2 hours; power cut at minute 40 |
| **Dataset loaded** | 10,000 questions, 10,000 past attempts (under 1 GB) | 500,000 questions (≈ 12 GB with images), 3 million past attempts with answers and scores (≈ 15 GB), 90 days of save history (≈ 7.5 GB); ≈ 35 GB in total | The Scale numbers (≈ 350 GB) |
| **Power cut** | Kill every process of the system at once | Hard reset of the virtual machine(s) the system runs in, without a clean shutdown | Cut the power to every machine the system runs on |

Tier 1 checks behavior, not durability: killing processes leaves the operating system's buffers intact, so NFR4 and S4 are only proven at Tier 2 or 3.

## Functional requirements

**FR1 — Build an exam.** Instructors keep a question bank with four question types:
- **Single choice**: 2 to 6 options, one correct.
- **Multiple choice**: 2 to 10 options; the student must select exactly the correct ones.
- **Numeric**: a number, correct within a tolerance the instructor sets.
- **Essay**: up to 10,000 characters, graded by the instructor.

Each question has a point value. An exam has:
- 1 to 200 questions, either fixed or drawn at random from pools ("5 questions out of these 20");
- a start window of 1 to 120 minutes;
- a duration of 5 to 300 minutes;
- an option to shuffle question and option order;
- a results release time.

An exam can be edited until its start window opens. After that, its content is locked.

**FR2 — Enrollment and accommodations.** An instructor enrolls students in an exam and can give an individual student extra time (0% to 100% of the duration) and their own start window. These settings can be changed until the student starts.

**FR3 — Start an attempt.** A student can start only during their start window and only once per exam. Starting creates the student's attempt:
- **Questions:** the student gets their own set of questions (drawn from the pools) and their own order, if shuffling is on. Reopening the attempt shows the same set in the same order.
- **Deadline:** the start time plus the duration × (1 + extra time).
- **Too early or too late:** a start before the window returns no question content. A start after the window closes is rejected.

**FR4 — Answer.** Until the deadline, the student can answer, change and clear answers to any of their questions, in any order. Each save is acknowledged. When the student reopens the attempt, they see exactly the answers last acknowledged. An attempt is active on one device at a time: opening it on a second device takes it over, and further saves from the first device are rejected.

**FR5 — Time.** The system keeps the time. The student can ask for the remaining time at any moment, and nothing the student's device does changes the deadline. Losing connection doesn't pause the clock. During an attempt, the instructor can grant 1 to 60 extra minutes to a student, which extends that student's deadline. Saves after the deadline are rejected. At the deadline, an attempt that wasn't submitted is submitted automatically with its last acknowledged answers.

**FR6 — Submit.** A student can submit before the deadline. After submitting, no answer can change. Submitting returns a confirmation with the submission time and the number of questions answered. Submitting twice returns the same confirmation.

**FR7 — Grading and results.** Objective questions are graded automatically. Essays get a score from the instructor between 0 and the question's points.
- **Release:** a student sees their score and their submitted answers only after the release time. If an essay is still ungraded at that time, the student sees their result as pending.
- **Corrections:** after the exam, the instructor can correct an answer key or annul a question (everyone gets its full points). All affected scores are recalculated.

**FR8 — Live view and audit.** During the exam, the instructor sees each enrolled student's status: not started, in progress (with time remaining and number of questions answered), submitted, or auto-submitted. For any attempt, the instructor can get its event log: start, every save (time and question), device takeovers, time extensions and submission.

## Non-functional requirements

**NFR1 — Start surge.** In the tier's largest exam (see Benchmark tiers; 60,000 students at Tier 3), the tier's first wave starts in the first 2 seconds and the rest within 10 seconds. All of them start successfully. The time from the start request to receiving the first question has p50 ≤ 200 ms and p99 ≤ 1 s.

**NFR2 — Save latency.** Saves (FR4) have p99 ≤ 150 ms. This is measured at the tier's save load, sustained for the tier's load run, with the tier's students in progress (Tier 3: 5,000 saves/s for 2 hours with 150,000 students).

**NFR3 — Deadline precision.** These hold even while the tier's last-30-second submissions arrive (40,000 at Tier 3):
- A save or submission that reaches the system at least 1 second before the student's deadline is accepted.
- One that reaches it 1 second or more after the deadline is rejected.
- Attempts not submitted show as auto-submitted within 5 seconds after their deadline.

**NFR4 — Durability.** An acknowledged save or submission is never lost, even if the power is cut immediately after the acknowledgment. After a restart, every student finds all their acknowledged answers.

**NFR5 — Availability and fairness under failure.** During scheduled exams, at least 99.95% of saves and submissions succeed. Killing any single process makes no save or submission fail for more than 10 seconds. If the system can't accept saves for more than 30 seconds, every attempt in progress during that time has its deadline extended. The extension is at least the length of the outage and at most the outage plus 1 minute.

**NFR6 — Results release and regrading.** Before the release time, zero requests return a score. Within 5 seconds after it, scores are visible. While every student of the tier's largest exam checks results in the first minute, result requests have p99 ≤ 500 ms. After an answer-key correction or annulment in the tier's largest exam, all affected scores are updated within 5 minutes.

**NFR7 — Integrity and access.** Before a student starts, no request from them returns any question content, answer key or option text of that exam. Before the release time, no request from a student returns an answer key. A student can only read their own attempt, and only the questions assigned to it. With shuffling on, 1,000 attempts of a 30-question exam have at least 990 distinct question orders.

**NFR8 — Retention and deletion.** Final answers, scores and event-log summaries are retrievable for 3 years after the exam. Save histories are retrievable for 90 days and gone everywhere after 97 days. When an institution deletes a student, none of that student's attempts, answers or scores is retrievable by anyone after 24 hours. Exam-wide statistics computed afterward don't include them.

## Out of scope

- Proctoring: webcams, screen recording, locked-down browsers, plagiarism detection.
- Sign-up and identity providers: student and instructor accounts can be provisioned in advance.
- Any user interface, and rendering of formulas or media inside questions beyond storing and returning them.
- Rubrics, peer review and grade-book export.
- Generating the load and the data at the chosen tier's numbers is part of the work.

## Acceptance scenarios

**S1 — The 09:00 rush.**
Setup: An exam the size of the tier's largest exam (60,000 enrolled students at Tier 3), start window 09:00–09:15, 50 questions drawn from pools, shuffling on.
Action:
1. At 08:59:58, one student tries to start.
2. From 09:00:00, the tier's first wave starts within 2 seconds and the rest of the students by 09:00:10.
3. Every student reopens their attempt once.

Outcome:
- The early request is rejected and contains no question content.
- All starts succeed. Time to first question has p99 ≤ 1 s.
- Each reopened attempt shows the same questions in the same order as at start.
- At least 990 of any 1,000 attempts have distinct question orders.

**S2 — Extra time and the clock.**
Setup: A 120-minute exam. Student P has 25% extra time and starts at 09:03:00, so their deadline is 11:33:00.
Action:
1. At 11:20:00, the instructor grants P 10 extra minutes.
2. P saves an answer at 11:42:58.
3. P tries to save again at 11:43:02.
4. P doesn't submit.

Outcome:
- The save at 11:42:58 is accepted.
- The save at 11:43:02 is rejected.
- By 11:43:05, P's attempt shows as auto-submitted, containing the answer saved at 11:42:58.
- P's event log shows the time extension.

**S3 — The final-seconds avalanche.**
Setup: The tier's largest exam in progress, every attempt with a deadline of 11:00:00.
Action:
1. The tier's last-30-second submissions arrive between 10:59:30 and 10:59:59.
2. The rest of the students never submit.
3. After the deadline, 1,000 of them try to save again.

Outcome:
- Every submission that arrived by 10:59:59 is accepted and has a confirmation.
- By 11:00:05, every attempt that wasn't submitted is auto-submitted.
- Every save that arrives at or after 11:00:01 is rejected.
- No submitted attempt changes after its submission.

**S4 — Power cut mid-exam.**
Setup: The tier's students in progress, saving at the tier's save load.
Action: At the tier's power-cut time, cut the power to the whole system the way the tier specifies, keep it down for 3 minutes, then restart it and let students resume.
Outcome:
- Every save acknowledged before the cut is present when students reopen their attempts.
- Every attempt that was in progress gets a new deadline. The extension is between the measured outage length and that length plus 1 minute. The outage counts from the last acknowledged save to the first save accepted after the restart.

**S5 — Device takeover.**
Setup: Student Q has answered 12 questions on a laptop.
Action: Q opens the attempt on a phone, answers question 13 there, then the laptop tries to save question 14.
Outcome:
- The phone shows all 12 answers from the laptop.
- The laptop's save is rejected, and question 14 stays unanswered.
- The event log shows the takeover between the laptop's last save and the phone's first save.

**S6 — Release and an annulled question.**
Setup: The S1 exam was submitted by all its students, essays graded, results release at 18:00:00.
Action:
1. Students request their scores at 17:59:58.
2. All of them request them between 18:00:05 and 18:01:00.
3. At 18:05, the instructor annuls question 7 of pool A.

Outcome:
- The 17:59:58 requests return no score.
- The requests after 18:00:05 all return scores, with p99 ≤ 500 ms.
- By 18:10, every student who had that question has its full points included in their score. Students who didn't have it are unchanged.
