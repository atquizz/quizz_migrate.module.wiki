Welcome to the quizz_migrate wiki!

```bash
drush sql-drop     -y
`drush sql-connect` < ../gc_master.sql

#drush sqlq            'truncate table field_data_quiz_body'
#drush sqlq            'truncate table field_revision_quiz_body'
#drush sqlq            'truncate table field_data_quiz_question_body'
#drush sqlq            'truncate table field_revision_quiz_question_body'
#drush sqlq            'truncate table field_data_field_question_reference'
#drush sqlq            'truncate table field_revision_field_question_reference'
#drush sqlq            'truncate table quiz_relationship'

drush en           -y quizz_cloze quizz_ddlines quizz_matching quizz_multichoice quizz_pool quizz_scale quizz_text quizz_truefalse
drush en           -y migrate migrate_ui quizz quizz_question quizz_migrate

drush mi quiz
drush mi quiz_revision
drush mi quiz_question_type
drush mi quiz_scale_collection
drush mi quiz_scale_collection_item
drush mi --group=quiz4x_question
drush mi --group=quiz4x_question_revision
drush mi quiz_relationship
drush mi quiz_relationship
drush mi quiz_result
drush mi quiz_answer
drush mi quiz_answer
drush mi --group=quiz4x_question_details
drush mi --group=quiz4x_question_extra
drush mi --group=quiz4x_answer_details
drush mi --group=quiz4x_settings

drush ms
drush uli
```
