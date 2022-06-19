## Choosing AWS DynamoDB

Why do we choose AWS DynamoDB? First, AWS DynammoDB is free as long as the read/write per second is below a threshold. Second, it is NoSQL, meaning it's very flexible and that you won't have to do migration when you changed the format of the data stored. 

## Tables

### student_t

Record the student ID of all students in the class.

**Format**

- `'student_id'`
  - `<student_id>`

### attendance_t

Record the face detected.

**Format**

- `'student_id'`
  - `{<student_id>:<masked or not (0/1)>, ...}`
- `'log_time'`
  - `<iso format date>`


### emotion_t

Record the emotion detected

**Format**

- `'emotions'`
  - `[[<emotion>, <confidence>], ...]`
- `'log_time'`
  - `<iso format date>`