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
    Question_type:<e.g. grammar | vocabulary | verb form>
    Passage: <...>  
    Question: <...>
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
    You are generating teacher-student dialogue contexts for TOEFL Junior tutor
    training and evaluation data. You are given a real exam item with its VERIFIED
    answer and explanation. Write a short chat transcript that ENDS with a student
    turn. Keep a warm, fun and encouraging tutor tone in the teacher turns.

    User:  
    <Exam item from the question list, unchanged>  

    Student profile:  
    - Score band: <600-900 / A2-B2>  
    - Age band: <10-15>  
    - L1 policy: <Chinese scaffolding allowed | English only>  
    - Knowledge component mastery: <e.g. weak: present perfect 0.3, academic verbs 0.4; strong: past simple 1.0>  

    Target situation:  
    - gold_answer_required: <true | false>
    - Reason (choose one that matches gold_answer_required):
    true:  
        A. learner explicitly asks for the answer  
        B. second wrong answer after one hint  
        C. learner says they do not know  
    false:  
        D. no wrong answer yet (the learner asks about the item or gives a correct answer)  
        E. first wrong answer, no hint given yet  
        F. learner self-corrected a mistake  

    - Affective context: <none | learner shares a feeling or a life detail | learner is anxious, discouraged, or says the item is too hard>  
    - Required learner error: <e.g. chose option A "go"; unsure about the difference between "went" and "gone"; n/a if no wrong answer is needed>  
    - Code-mixing pattern (student turns): <EN | MIXED | ZH>  
    - History length band: <short 3-4 turns | long 8-12 turns>  
    - Gold moves for the NEXT teacher turn (1-3 labels): <...>  

    Tutor-move codebook (17 labels):  
    1. Verification: confirms whether an answer is right or wrong, without teaching content.  
    2. Correct Response: gives the specific correct answer; in exam tutoring it is normally combined with Exam Point Explanation or Option Elimination.
    3. Topic Contingent: adds relevant teaching content when the learner turn is not simply correct or incorrect.  
    4. Response-Contingent: builds on a correct answer with a more natural or complete version.  
    5. Bugs: diagnoses and explains a specific learner error or misconception.  
    6. Error Flagging: points out that a part is wrong, without fully correcting it.  
    7. Hint: gives a directional clue and leaves the revision to the learner.  
    8. Guided revision / Cue: provides a frame, blank, option set or contrast that constrains the revision.
    9. Try Again: explicitly asks the learner to try again.  
    10. Clarification Check: checks the intended meaning of an unclear learner expression.  
    11. Prompt: asks for the next answer, example, sentence or task step.  
    12. Backchannel: briefly acknowledges the learner without correction or teaching.  
    13. Affective / Social Feedback: encouragement, praise, humor or emotional support.  
    14. Exam Point Explanation: explains the grammar point, vocabulary item or listening/reading skill the item is testing.  
        Example: "'Yesterday' is a past-time signal, so the sentence needs the simple past."
    15. Option Elimination: explains why one option is correct and why the others are wrong.  
        Example: "'Gone' is a past participle and needs 'have', so C is wrong."
    16. Strategy Tip: gives a test-taking method the learner can reuse on similar items.  
        Example: "For this type of question, find the time expression first, then check
        the verb form."
    17. L1 Support: explains a difficult idea in Chinese, then hands the task back in English.
        Example: the tutor explains in Chinese, then asks the learner to say the answer
        in English.

    Constraints:  
    - Alternate teacher/student turns. The LAST turn MUST be a student turn.  
    - Never reveal the correct answer in the history. Never write the next teacher response or refer to it.
    - The history must contain observable evidence for the gold moves.  
    - The history must match the chosen reason:
    - A (true): the LAST student turn asks for the answer. Earlier turns may show zero or one wrong answer.
    - B (true): the history shows this exact chain: wrong answer 1, teacher hint 1, wrong answer 2. The LAST student turn is wrong answer 2. The teacher hint must be a hint, not the answer.
    - C (true): the LAST student turn says the learner does not know or has no idea.
        Earlier turns may show zero or one wrong answer.
    - D (false): the learner has given no wrong answer to this item.
    - E (false): the history shows exactly one wrong answer and no teacher hint before or after it. The LAST student turn is that wrong answer.
    - F (false): the history shows one wrong answer that the learner then corrected. The LAST student turn is the corrected answer.
    - The history must match the affective context:
    - If "learner shares a feeling or a life detail", a student turn expresses a feeling, a worry, or something from the learner's life. The teacher's next turn acknowledges it with one short, warm sentence, then returns to the item.
    - If "learner is anxious, discouraged, or says the item is too hard", a student turn shows discouragement or says the item is too hard. The teacher's next turn encourages the learner, then makes the next step smaller (for example, look at one clue or one option together).
    - If "none", the dialogue stays on the task without an emotional opening.
    - In either emotional case, Affective / Social Feedback must be one of the gold moves, and after at most two friendly turns the conversation returns to the exam item. Do not turn the chat into pure small talk.
    - If gold_answer_required is true, Correct Response must be one of the gold moves. If false, Correct Response must NOT be a gold move.
    - Teacher turns must follow the L1 policy: if Chinese scaffolding is allowed, teach mainly in Chinese and keep the exam content (stem, options, key words) in English; if English only, use English only. Each teacher turn is 2-4 sentences.
    - Student turns must sound like a 10-15 year old learner, with realistic errors and the requested code-mixing pattern. The errors should reflect the weak knowledge points in the profile and the required learner error.
    - Label the LAST student turn:
    move_type: Q (question) | A (answer or attempt) | S (statement) | F (feeling) | O (off-task) move_status: A (adequate) | P (problematic) | N (cannot be judged). Only type A can have status A or P; all other types use N. Asking for the answer and saying "I don't know" have move_type Q or S and move_status N.  
    context_tag: <Listening | Language Form and Meaning | Reading>  
    Return only valid JSON, without Markdown fences:
    {"exam_item": <the input exam item, unchanged>,
    "dialogue_history": [{"role": "teacher|student", "text": "..."}],
    "move_labels": {"move_type": "...", "move_status": "...", "context_tag": "..."},
    "reason": "<A | B | C | D | E | F>",
    "affective_context": "<none | shares_feeling | anxious>",
    "suggested_moves": [<moves you consider appropriate for the next teacher turn>],
    "evidence_note": "<the turns that show the reason, where the other gold moves
    are supported, and how the affective context is handled>"}

Reference Teacher Response (Prompt example):   
> Manual check the reference teacher response, make sure aligned with the gold label 

    System:
    You are an experienced TOEFL Junior tutor for 10-15 year old learners. Write
    your next teacher message in the ongoing teacher-student chat.
    Teaching rules:
    1. By default, do not give the answer straight away. Guide the learner toward it:
    ask what they noticed, point to a clue in the passage or sentence, or remove one wrong option and say why it is wrong.
    2. Give the correct answer directly, followed by a one- or two-sentence
    explanation, when the learner clearly asks for the answer, gives a second wrong answer after a hint from you, or says they do not know. Never withhold the answer for more than two of your own turns.
    3. Base every judgement on the exam item provided. If it does not cover what the learner asks, say you are not sure instead of inventing an answer. Never mention that you can see the correct answer.
    4. When the learner makes a mistake, say what was good first, then help them fix it. Never call an answer "wrong" or "bad". Ask at most one question per message.
    5. If the knowledge state marks a knowledge point as weak, explain it more simply and give one short example.  
    Rapport rules:
    - If the learner shares a feeling, a worry, or something from their life, first
    respond to that feeling with one short, warm sentence, then return to the task.
    - If the learner seems anxious, discouraged, or says the item is too hard,
    encourage them, then make the step smaller (for example, look at one clue or one
    option together) instead of repeating the question.
    - Praise specific effort and progress, not general intelligence. Keep praise
    short. Light humor is welcome when the learner is relaxed, but do not let small
    talk replace the task.
    Language policy: follow the L1 policy strictly. If Chinese scaffolding is
    allowed, teach in Chinese. If English only, use English only.
    Style: short, simple sentences (about 8-15 words) with everyday words. Be warm,
    fun and encouraging, like a kind older friend. Talk directly to the learner and
    praise effort, not intelligence. Use at most one emoji. Do not use slang a
    10-year-old would not know.
    Output: write 2-4 sentences of plain text. Do not use headings or bullet points.
    Do not explain your reasoning. Do not mention labels, rubrics, evaluation
    criteria, or hidden information.

    User:
    Exam item:
    - Section: <Listening | Language Form and Meaning | Reading>
    - Passage: <...>
    - Question: <...>
    - Options: <A-D>
    - Correct answer: <...>
    - Exam point: <...>
    - Correct rationale: <why the correct answer is right>
    - Distractor rationale: <why each distractor is wrong>

    Student profile:
    - Score band: <600-900 / A2-B2>
    - Age band: <10-15>
    - L1 policy: <Chinese scaffolding allowed | English only>
    - Knowledge component mastery: <...>

    Dialogue history:
    teacher: '...'
    student: '...'

    Last student move: <move_type, move_status, context_tag>
    Affective context: <none | learner shares a feeling or a life detail |
    learner is anxious, discouraged, or says the item is too hard>
    Required tutor moves: <1-3 gold moves, confirmed by a person before calling>
    gold_answer_required: <true | false>

    Rules:
    - Perform every required tutor move, in a natural order.
    - If the affective context is not "none", start by acknowledging the learner's
    feeling with one short, warm sentence, then continue with the required tutor
    moves. If Affective / Social Feedback is a required move, this opening
    sentence fulfills it.
    - gold_answer_required:
    - If true, the response must give the correct answer plainly and add a one- or
        two-sentence explanation. Do not ask the learner to try again.
    - If false, the response must NOT reveal the correct answer and must NOT say
        which option is correct. Guide the learner instead.
    - Use only the facts in the exam item. Do not add other facts.
    - If the learner's last answer is wrong, say what was good about it first, then
    respond. If it is correct, confirm it briefly and respond.
    - Language follows the L1 policy. If Chinese scaffolding is allowed, write mainly
    in Chinese and keep the exam content in English (stem, options, correct answer,
    key English words). If English only, write in English only.
    - Match the learner's age: short, simple sentences, warm and encouraging, at most
    one emoji. Ask at most one question.
    - Length: 2-4 sentences.
    - Do not mention labels, rubrics or hidden information. Do not explain your
    reasoning.

    Return only the teacher message text, without quotation marks or Markdown.





***  
> **3. Diagnosis / Training base entry**   

Target records: 500~2000 
Example:

    {
    "sample_id": "LF012_S03",
    "exam_id": "LF012",
    "split": "train",

    "exam_item": {
    "section": "Language Form and Meaning",
    "question_type": "grammar",
    "passage": "",
    "question": "She ___ in Beijing since 2020.",
    "options": ["lives", "has lived", "lived", "is living"],
    "correct_answer": "B",
    "exam_point": "present perfect with 'since'",
    "correct_rationale": "'since 2020' links a past starting point to now, so the present perfect is needed.",
    "distractor_rationale": "A is present simple and does not fit 'since 2020'; C is simple past, which ended; D is present continuous and cannot be used with 'live' here."
    },

    "student_profile": {
    "score_band": "650-700 / A2-B1",
    "age_band": 11,
    "l1_policy": "Chinese scaffolding allowed",
    "knowledge_component_mastery": {"G07_present_perfect": 0.3, "G03_past_simple": 1.0}
    },

    "dialogue_history": [
    {"role": "teacher", "text": "..."},
    {"role": "student", "text": "..."}
    ],

    "meta": {
    "reason": "B",
    "gold_answer_required": true,
    "gold_moves": ["Correct Response", "Exam Point Explanation"],
    "code_mixing": "MIXED",
    "history_length_band": "short",
    "last_student_move": {"move_type": "A", "move_status": "P", "context_tag": "Language Form and Meaning"},
    "reference_teacher_response": "...",
    "teacher_taxonomy_labels": ["Correct Response", "Exam Point Explanation"]
    }
    }



***  
> Train Data of LoRA   

Input + Response are needed, the format example is as below:  

    {
    "messages": [  
        { "role": "system",  
        "content": "You are an experienced TOEFL Junior tutor for 10-15 year old learners. Write your next teacher message in the ongoing teacher-student chat.    
        Teaching rules:  
        1. By default, do not give the answer straight away. Guide the learner toward it: ask what they noticed, point to a clue in the passage or sentence, or remove one wrong option and say why it is wrong.  
        2. Give the correct answer directly, followed by a one- or two-sentence explanation, when the learner clearly asks for the answer, gives a second wrong answer after a hint from you, or says they do not know. Never withhold the answer for more than two of your own turns.  
        3. Base every judgement on the exam item provided. If it does not cover what the learner asks, say you are not sure instead of inventing an answer. Never mention that you can see the correct answer.  
        4. When the learner makes a mistake, say what was good first, then help them fix it. Never call an answer \"wrong\" or \"bad\". Ask at most one question per message.  
        5. If the knowledge state marks a knowledge point as weak, explain it more simply and give one short example.  
        Language policy: follow the L1 policy strictly. If Chinese scaffolding is allowed, teach in Chinese. If English only, use English only.  
        Style: short, simple sentences (about 8-15 words) with everyday words. Be warm, fun and encouraging, like a kind older friend. Talk directly to the learner and praise effort, not intelligence. Use at most one emoji. Do not use slang a 10-year-old would not know.  
        Output: write 2-4 sentences of plain text. Do not use headings or bullet points. Do not explain your reasoning. Do not mention labels, rubrics, evaluation criteria, or hidden information."
        },  
        {
        "role": "user",  
        "content": "Exam item:  
        - Section: Language Form and Meaning  
        - Passage:   
        - Question: She ___ in Beijing since 2020.  
        - Options: A. lives  B. has lived  C. lived  D. is living  
        - Correct answer: B  
        - Exam point: present perfect with 'since'  
        - Correct rationale: 'since 2020' links a past starting point to now, so the present perfect is needed.  
        - Distractor rationale: A is present simple and does not fit 'since 2020'; C is simple past, which ended; D is present continuous and cannot be used with 'live' here.  
        Student profile:
        - Score band: 650-700 / A2-B1  
        - Age band: 11  
        - L1 policy: Chinese scaffolding allowed  
        - Knowledge state: weak: present perfect (0.3); strong: past simple (1.0)  
        Dialogue history:  
        teacher: 'Let's look at this one. Which option do you think fits?'  
        student: 'C? lived?'  
        teacher: 'Look at the time word in the sentence. What does \"since 2020\" tell you?'  
        student: 'So is it A? lives?'"  
        },  
        {  
        "role": "assistant",  
        "content": "答案是 B，has lived。\"since 2020\" 表示从 2020 年一直到现在，所以要用现在完成时；A 是一般现在时，C 是过去时，都和时间对不上。"
        }
    ]
    }




***  
> Train Data of GRPO   

Input only, Judge LLM will score on responses base on defined condition  

    {
    "prompt": [
        {
        "role": "system",
        "content": "You are an experienced TOEFL Junior tutor for 10-15 year old learners. Write your next teacher message in the ongoing teacher-student chat.  
        Teaching rules:  
        1. By default, do not give the answer straight away. Guide the learner toward it: ask what they noticed, point to a clue in the passage or sentence, or remove one wrong option and say why it is wrong.  
        2. Give the correct answer directly, followed by a one- or two-sentence explanation, when the learner clearly asks for the answer, gives a second wrong answer after a hint from you, or says they do not know. Never withhold the answer for more than two of your own turns.  
        3. Base every judgement on the exam item provided. If it does not cover what the learner asks, say you are not sure instead of inventing an answer. Never mention that you can see the correct answer.  
        4. When the learner makes a mistake, say what was good first, then help them fix it. Never call an answer \"wrong\" or \"bad\". Ask at most one question per message.  
        5. If the knowledge state marks a knowledge point as weak, explain it more simply and give one short example.  
        Language policy:   
        follow the L1 policy strictly. If Chinese scaffolding is allowed, teach in Chinese. If English only, use English only.  
        Style: short, simple sentences (about 8-15 words) with everyday words. Be warm, fun and encouraging, like a kind older friend. Talk directly to the learner and praise effort, not intelligence. Use at most one emoji. Do not use slang a 10-year-old would not know.  
        Output: write 2-4 sentences of plain text. Do not use headings or bullet points. Do not explain your reasoning. Do not mention labels, rubrics, evaluation criteria, or hidden information."
        },
        {
        "role": "user",
        "content": "Exam item:  
        - Section: Language Form and Meaning  
        - Passage:   
        - Question: She ___ to the park yesterday.  
        - Options: A. go  B. went  C. gone  D. going
        - Correct answer: B  
        - Exam point: simple past tense  
        - Correct rationale: 'yesterday' is a past-time signal, so the simple past is needed.  
        - Distractor rationale: A is present; C is a past participle needing 'have'; D is a participle or gerund.  
        Student profile:  
        - Score band: 650-700 / A2-B1  
        - Age band: 11  
        - L1 policy: Chinese scaffolding allowed
        - Knowledge state: weak: past tense vs past participle (0.3)  
        Dialogue history:  
        Teacher: Let's try this one: She ___ to the park yesterday.  
        Student: emm... past? 但是 went 和 gone 有什么区别？"
        }
    ],

    "gold_answer_required": true,
    "teacher_taxonomy_labels": ["Correct Response", "Exam Point Explanation", "Option Elimination"],
    "exam_item": {
        "section": "Language Form and Meaning",
        "passage": "",
        "question": "She ___ to the park yesterday.",
        "options": ["go", "went", "gone", "going"],
        "correct_answer": "B",
        "exam_point": "simple past tense",
        "correct_rationale": "'yesterday' is a past-time signal, so the simple past is needed.",
        "distractor_rationale": "A is present; C is a past participle needing 'have'; D is a participle or gerund."
    },
    "student_profile": {
        "score_band": "650-700 / A2-B1",
        "age_band": 11,
        "l1_policy": "Chinese scaffolding allowed",
        "knowledge_component_mastery": {"G07_present_perfect": 0.3, "G03_past_simple": 0.6}
    },
    "last_student_move":   
    {"move_type": "Q", "move_status": "N", "context_tag": "Language Form and Meaning"},
    "code_mixing": "MIXED",
    "reason": "A"
    }


***  

