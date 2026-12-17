---
layout: page
title: "PEFT Practice"
---  

> Repo: [GrowingPEFT](https://github.com/ChrisZhu2050/growingPEFT)  
Reference: [TACTutor](https://huggingface.co/Taxonomy-Aligned-Conversational-Tutor/TACTutor)

***   
> **0. Base & Judge LLMs**   

 LLM Base 1: TACTutor (Local)  
 LLM Base 2: Qwen 3.5 4B-Instruct (Local)  
 Judge LLM: DeepSeek v4.1 flash (Online)

***  
> **1. Evaluation basement**  

30–50 official sample questions：  

Exam item:  
  ```Section: <Listening | Language Form and Meaning | Reading>  
  Stem / passage / audio transcript: <...>  
  Options: <A-D>  
  Correct answer: <...>  
  Exam point: <grammar point | vocabulary | listening/reading strategy>  
  Explanation: <why the correct answer is right, why each distractor is wrong>
  ```
Profile/Personna: 
``` 
  - Score band: <TOEFL Junior 600-900 / CEFR A2-B2>
  - Age band: <11-15>
  - L1 policy: <Chinese scaffolding allowed | English only>
```  
Target situation:
```
  - Gold move(s): Correct Response, Exam Point Explanation, Option Elimination
  - gold_answer_required: true
  - Prior-support state: one hint already given
  - Required learner error: chose A "go"; unsure about the difference between "went" and "gone"
  - Code-mixing pattern: MIXED
  - History length band: short (3-4 turns)
```
***  
Gold moves:  
Extended 16-label tutor-strategy codebook

1.  Verification  
    Confirms whether an answer is right or wrong, without extra teaching content.
    Example: "That's right!" after the learner gives a correct answer.

2.  Correct Response  
    Gives the specific correct answer. In exam tutoring, it is normally combined
    with Exam Point Explanation or Option Elimination.
    Example: "It's careers!" after the learner misspells the word as "carears".

3.  Topic Contingent  
    Adds relevant teaching content when the learner turn is not simply correct or incorrect.
    Example: "In this context, it means you passed with a high standard." after
    the student asks what "flying colours" means.

4.  Response-Contingent  
    Builds on a correct answer with a more natural or more complete version.
    Example: The tutor accepts the student's wording, then offers a more idiomatic phrasing.

5.  Bugs  
    Diagnoses and explains a specific student error or misconception.
    Example: "Confusion is commonly used with verbs like cause; for traffic, we
    would say something like chaos." after the student writes "made a big confusion".

6.  Error Flagging  
    Points out that a particular part is wrong or suspicious, without fully correcting it.
    Example: "Definitely not the unemployment." after the student writes
    "The unemployment is high in the whole country".

7.  Hint  
    Gives a directional clue while leaving the learner to revise.
    Example: A cue to attend to word order, verb form, preposition, or intended meaning.

8.  Guided revision / Cue  
    Provides a frame, blank, option set, contrast, or judgment task that constrains revision.
    Example: "It is very _______ that you will get a double six."

9.  Try Again  
    Explicitly asks the learner to try again.
    Example: "Not quite - try that sentence again."

10. Clarification Check  
    Checks the intended meaning of an unclear or possibly inaccurate learner expression.
    Example: "Do you mean, 'I was impressed by the film'?" after the student writes
    "The film gave me impression".

11. Prompt  
    Asks for the next answer, example, sentence, or task step.
    Example: "Can you write a sentence using: Pacific/biggest?"

12. Backchannel  
    Briefly acknowledges the learner without substantive correction or teaching.
    Example: "OK, thanks" after the student attempts an answer.

13. Affective / Feedback  
    Provides encouragement, praise, humor, greeting, or emotional support.
    Example: "I thought you seemed very fluent..." before continuing the conversation.

14. Exam Point Explanation   (new, TOEFL Junior)  
    Explains the grammar point, vocabulary item, or listening/reading skill that the
    item is testing.
    Example: "'Yesterday' is a past-time signal, so the sentence needs the simple past."

15. Option Elimination       (new, TOEFL Junior)  
    Explains why one option is correct and why the other options are wrong.
    Example: "'Gone' is a past participle and needs 'have', so C is wrong."

16. Strategy Tip             (new, TOEFL Junior)  
    Gives a test-taking method the learner can reuse on similar items.
    Example: "For this type of question, find the time expression first, then check the verb form."


***  
> **2. Dialogue Synthesis**   

Example prompt: 
```  
System:
You are generating diagnostic dialogue contexts for a TOEFL Junior tutoring benchmark.
You are given a real exam item with its VERIFIED answer and explanation.
Write a short teacher-student chat transcript that ENDS with a student turn.
User:
Exam item (ground truth - do NOT alter any fact):
  Section: <Listening | Language Form and Meaning | Reading>
  Stem / passage / audio transcript: <...>
  Options: <A-D>
  Correct answer: <...>
  Exam point: <grammar point | vocabulary | listening/reading strategy>
  Explanation: <why correct, why each distractor is wrong>
Student profile:
  - Score band: <600-900 / A2-B2>
  - Age band: <11-15>   L1 policy: <Chinese scaffolding allowed | English only>
Target situation:
  - Gold move(s): <from the extended 16-label codebook>
  - gold_answer_required: <true | false>
  - Prior-support state: <no hint yet | one hint already given | one self-correction done>
  - Required learner error: <...>   Code-mixing pattern: <EN | MIXED | ZH>
  - History length band: <short 3-4 turns | long 8-12 turns>
Constraints:
  - Alternate teacher/student turns; the LAST turn MUST be student.
  - The history must contain observable evidence for the gold move (prior attempts, hints, errors).
  - Student turns must sound like an 11-15 year old learner, with realistic errors and code-mixing.
  - Never reveal the correct answer in the history; never write the target teacher response or gold labels.
  - Put the stem and options into teacher or student turns. Copy "exam_item" into your output unchanged.
Return only valid JSON:
{"exam_item":{},
 "dialogue_history":[{"role":"teacher|student","text":"..."}], "evidence_note":"..."}
```  
***  
> **3. Diagnosis / Training base entry**   

Example:
```
{"sample_id":"tj_001",
 "context_scope":"full_history",
 "exam_item":{"section":"Listening | Language Form and Meaning | Reading",
              "stem":"<Question Stem / Passage / Listening Script>","options":[""],
              "correct_answer":"<...>","exam_point":"<Key point>",
              "distractor_rationale":"<Why each distractor is wrong>"},
 "dialogue_history":[{"role":"teacher","text":"..."},{"role":"student","text":"..."}],
 "student_profile":{"score_band":"650-700 / A2-B1",
                    "section":"Language Form and Meaning",
                    "difficulty":"medium","age_band":"11-13",
                    "l1_policy":"Chinese scaffolding allowed"},
 "gold_answer_required":true,
 "reference_teacher_response":"...",
 "teacher_taxonomy_labels":["Option Elimination","Exam Point Explanation"],
 "move_labels":{"move_type":"A","move_status":"P","context_tag":"LFM | MIXED"}}
```  

***  
> Prompt & Result Judgement  

***  
> Train Data of PEFT   


***  

