EDUCATION DOMAIN DATASET PACK
Synthetic data for software and technical validation only; not real student evidence.

Population: 500 students, 5 courses, 8 learning resources, 8 skills.

Files:
students.csv — student entities
courses.csv — course entities
learning_resources.csv — learning-resource entities
skills.csv — skill entities
enrollments.csv — student-course relationships
academic_performance.csv — student predictors and target final_score
resource_access.csv — student-resource interactions
course_skills.csv — course-skill relationships
resource_skills.csv — resource-skill relationships
knowledge_graph_nodes.csv — unified graph nodes
knowledge_graph_edges.csv — unified graph edges

ML target: final_score
Candidate academic predictors: attendance_percentage, study_hours_per_week,
assignment_score, previous_score, lms_activity, class_participation.
Do not use student_id as a model feature. Derive graph features from the node/edge
and interaction tables, then join them to academic_performance.csv.

Suggested workflow: validate data -> build NetworkX graph -> derive graph features
-> join feature table -> train/test regression baseline -> cross-validation ->
SHAP explainability -> recommendation/decision-support logic.

All records are synthetic and generated with a fixed random seed (42).
