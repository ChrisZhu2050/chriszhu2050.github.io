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

    Section: <Listening | Language Form and Meaning | Reading>  
    Passage: <...>  
    Question (For reading): <...>
    Options: <A-D>  
    Correct answer: <...>  
    Exam point: <grammar point | vocabulary | listening/reading strategy>  
    Explanation: <why the correct answer is right, why each distractor is wrong>   

Profile/Personna: 

    - Score band: <e.g. TOEFL Junior 600-900>
    - Age band: <e.g. 10-15>
    - L1 policy: <e.g. Chinese scaffolding allowed | English only>  
    - kc_mastery: <e.g. G03_past_simple: 1.0, V05_academic_verbs:  0.4
    >


***  
Gold moves:  
Extended 17 tutor-strategy labels as in below Dialogue prompt.




***  

> **2. Dialogue & Response Synthesis**   

- Target dialogue number: 10 x real questiosn number (e.g. 10x50=500) 

Dialogue Synthesis(Prompt example): 

    System:
    You are generating diagnostic dialogue contexts for a TOEFL Junior tutoring benchmark.
    You are given a real exam item with its VERIFIED answer and explanation.
    Write a short teacher-student chat transcript that ENDS with a student turn. 
    keep a warm,fun and encouraging human tutor tone.

    User:
    <From exam question list>

    Student profile:
    - Score band: <0-900>
    - Age band: <10-15>
    - L1 policy: <Chinese scaffolding allowed>
    - knowledge component mastery: <>

    Target situation:  
    - gold_answer_required(~30% True): <true | false>
    - Prior-support state: <no hint yet | one hint already given | two hint already given | one self-correction done>
    - Required learner error: <e.g. chose option A "go"; unsure about the difference between "went" and "gone">
    - Code-mixing pattern: MIXED
    - History length band: <short 3-4 turns | long 8-12 turns>
    - 16 Gold moves: 
        1.  Verification  
        Confirms whether an answer is right or wrong without extra teaching content.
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

        14. Exam Point Explanation
        Explains the grammar point, vocabulary item, or listening/reading skill that the item is testing.
        Example: "'Yesterday' is a past-time signal, so the sentence needs the simple past."

        15. Option Elimination
        Explains why one option is correct and why the other options are wrong.
        Example: "'Gone' is a past participle and needs 'have', so C is wrong."

        16. Strategy Tip 
        Gives a test-taking method the learner can reuse on similar items.
        Example: "For this type of question, find the time expression first, then check the verb form." 

        17. L1 Support
        Uses Chinese to scaffold an explanation, then returns to English.
        Example: The tutor explains the concept briefly in Chinese, then asks the student to restate the answer in English.

    Constraints:
    - Alternate teacher/student turns; the LAST turn MUST be student.
    - The history must contain observable evidence for the gold move(s).
    - Student turns must sound like an 11-15 year old learner, with realistic errors and code-mixing.
    - Never reveal the correct answer in the history.
    - Never write the target teacher response or reference it in the history.
    - Label the LAST student turn:
        move_type: Q (question) | A (answer) | S (statement) | F (feeling) | O (off-task)
        move_status: A (correct) | P (wrong or needs repair) | N (cannot be judged)
        Only type A can have status A or P; all other types use N.
        context_tag: <Listening | Language Form and Meaning | Reading> | <MIXED>
    - If gold_answer_required is true, move_status must be P or N, never A.

    Return only valid JSON:
    {"exam_item": {the input exam item, unchanged},
    "dialogue_history": [{"role": "teacher|student", "text": "..."}],
    "move_labels": {"move_type": "...", "move_status": "...", "context_tag": "..."},
    "Recommended gold moves":"",
    "evidence_note": "..."}


Reference Teacher Response (Prompt example):   
> Manual check the reference teacher response, make sure aligned with the gold label 

    System:
    You are an experienced TOEFL Junior tutor for 10-15 year old learners.
    Write the teacher's next message in the chat below.
    Keep a warm,fun and encouraging human tutor tone.

    User:
    <Exam Item>

    Student profile:
    - Score band: <0-900>
    - Age band: <10-15>
    - L1 policy: <Chinese scaffolding allowed>
    - knowledge component mastery: <>

    Dialogue history:
    <the dialogue from above Step 2, ending with the student turn>

    Last student move: <move_labels from Step 2>
    Required tutor moves: <gold move(s) from Step 2, manual confirmation before calling>
    gold_answer_required: <true | false>

    Rules:
    - Perform every required tutor move, in a natural order.
    - Use only the facts in the exam ground truth. Do not add other facts.
    - Speaking style of response need to match the student's age，can stir up emotion of student.
    - Use Chinese only if the L1 policy allows it and the student used Chinese; 
    - Sound like a human tutor. Do not mention labels or rubrics.
    - Length: up to about 150 words when giving a worked explanation; 1-3 sentences otherwise.
    Return only the teacher message text.



***  
> **3. Diagnosis / Training base entry**   

Diagnosis records: 50  
Train records: 500  
Target records: ~2000 
Example:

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


***  
> Train Data of LoRA   

Input + Response are needed, the format example is as below:  

    {"messages": [
    {"role": "system", "content": "You are an experienced TOEFL Junior tutor for 11-15 year old learners. Write your next teacher message in the ongoing teacher-student chat. Respond naturally and pedagogically. Do not explain your reasoning. Do not mention labels, rubrics, or evaluation criteria."},
    {"role": "user", "content": "Student profile:\n  - Overall student achievement: TOEFL Junior 650-700 (A2-B1)\n  - Overall task level: Language Form and Meaning, medium\n\nDialogue history:\nTeacher: Let's try this one: The students ___ to the museum yesterday. Is it go, went, gone, or going?\nStudent: I think A, go? 为什么不能用 go？\nTeacher: Look at the word 'yesterday'. What does that tell us about the time?\nStudent: emm... past? 但是 went 和 gone 有什么区别？\n\nOutput: Only the next teacher message."},
    {"role": "assistant", "content": "Yes, 'yesterday' signals the past, so we need the simple past. 'Went' is the past form of 'go'. 'Gone' is a past participle; it needs 'have'. So the answer is B."}
    ]}



***  
> Train Data of GRPO   

Input only, Judge LLM will score on responses base on defined condition  

    {"prompt": [
    {"role": "system", "content": "You are an experienced TOEFL Junior tutor for 11-15 year old learners. Write your next teacher message in the ongoing teacher-student chat. Respond naturally and pedagogically. Do not explain your reasoning. Do not mention labels, rubrics, or evaluation criteria."},
    {"role": "user", "content": "Student profile:\n  - Overall student achievement: TOEFL Junior 650-700 (A2-B1)\n  - Overall task level: Language Form and Meaning, medium\n\nDialogue history:\nTeacher: Let's try this one: ...\nStudent: emm... past? 但是 went 和 gone 有什么区别？\n\nOutput: Only the next teacher message."}],
    "gold_answer_required": true,
    "teacher_taxonomy_labels": ["Correct Response", "Exam Point Explanation", "Option Elimination"],
    "exam_item": {"correct_answer": "B", "exam_point": "simple past tense", "distractor_rationale": "..."},
    "move_labels": {"move_type": "Q", "move_status": "N", "context_tag": "LFM | MIXED"},
    "student_profile": {"score_band": "650-700", "section": "Language Form and Meaning", "difficulty": "medium", "age_band": "11-13", "l1_policy": "Chinese scaffolding allowed"}}  

***  

