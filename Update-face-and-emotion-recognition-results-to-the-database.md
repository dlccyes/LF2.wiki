## Prepare the environment

See [[Prepare the environment | Prepare the environment]] (but skip the Node part)

## Update database with your data

The functions for updating data is in [`jetson-nano/update_db.py`](jetson-nano/update_db.py). 

So you can put the face or emotion recognition code in `jetson-nano` and `import update_db.py` to use it.

There are 3 functions in it. Please refer to [`jetson-nano/generate_data.py`](jetson-nano/generate_data.py) for sample usage.

### log_emotion

The input for `log_emotion` is a 2D array. Each element consists of an emotion (string) and its confidence (integer). There can be duplicate emotions. 

Sample intput: `[['happy', 0.98], ['neutral', 0.87], ['neutral', 0.32]]`.

### log_attendance

The input for `log_attendance` is a json. Each element has a unique student id (string) as key and wearing mask or not (integer 0/1) as value. 

Sample input: `{'B08901000':1, 'B08901002':0, 'B08901001':1}`.

### log_student

The input for `log_student` is an array. Each element is an unique student ID. Set `recreate` to True if you want to delete the previous record before adding.

Sample input: `['B08901000', 'B08901011', 'B08901012', 'B08901013', 'B08901014', 'B07901111']`