The Instantify system uses Firebase for data save and communication between applications.

Firebase is a powerful platform for app's backend, including data storage, user authentication, static hosting, and more!

When a teacher creates a new ID, that will be a personal or collaborate instance for creating questions, a child with the created ID as value will be initiated on the top level of Firebase. At the same time three more sub children will be added under ID and that is:   
   
* active_answers (the child that the android app will listen for)   
* answers (the child that all the student answers from app will be collected)   
* question_que (child that will hold all question created by teacher, that the teacher wants to save)   
* history (child that will hold finished sessions of active questions and answers for future developement)   


##Data structure & example data.

Instanify
` {`   
`"ID_001": {`   
    `"active_question": "Android or Apple?",`   
  `"answers": {`   
    `"mob_id_001": "word_1",`   
    `"mob_id_002": "word_2",`   
    `"mob_id_003": "word_1",`   
    `"mob_id_004": "word_2",`   
    `"mob_id_005": "word_1",`   
    `"mob_id_006": "word_2",`   
    `"mob_id_007": "word_1",`   
    `"mob_id_008": "word_2"`   
  `},`   
  `"question_que": {`   
    `"question_id_01": "question_1",`   
    `"question_id_02": "question_2"`   
  `},`   
`"history": {`  
`"question_01": {`   
`"mob_id_001": "word_1",`   
`"mob_id_002": "word_2",`   
`"mob_id_003": "word_1",`   
`},`   
`"question_02": {`   
`"mob_id_003": "answer1",`   
`"mob_id_001": "answer2"`   
`}`   
`}`   
`},`   
`"ID_002": {`   
`"active_question": "What's your name?",`   
`"answers": {`   
`"mob_id_001": "word_1",`   
`"mob_id_002": "word_2",`   
`"mob_id_003": "word_1",`   
`"mob_id_004": "word_2",`   
`"mob_id_005": "word_1",`   
`"mob_id_006": "word_2",`   
`"mob_id_007": "word_1",`   
`"mob_id_008": "word_2"`   
`},`   
`"question_que": {`   
`"question_id_01": "question_1",`   
`"question_id_02": "question_2"`   
`}`   
`}`
