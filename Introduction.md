## See it in action!  

- <http://lf2-classroom-monitor.us-east-2.elasticbeanstalk.com/>
- <http://flask-env.eba-ts5yjdi9.us-east-2.elasticbeanstalk.com/> (backup)
- <https://classroom-helper-lf2.herokuapp.com/> (Heroku backup)

## What is this?

By placing a Jetson Nano with a camera in front of the classroom, you'll be able to monitor your classroom with a web dashboard.

The program on Jetson Nano will take a shot periodically, do face & emotion recognition, and record the results to database. The webapp hosted on AWS will then pick up the new data and update the dashboard. From the dashboard, you'll know how many students have come to your class, and the general vibe of the classroom. With the positivity vs. time graph, you'll even know if your joke works!

## Motivation

For the courses that require attendance record, teachers will have to spend 5 minutes or more doing roll calls at the start of each class, which is a huge waste of time. After learning the power of Jetson Nano, we came up with an idea: why not let this tiny device take care of the boring routine, and let the teachers focus on teaching?

## Implementation

At the start of a class, each student's student id card will be scanned, and 2 photos will be taken: one with mask and one without mask. During the class, Jetson Nano will take a shot of the classroom periodically, do face & emotion recognition, and send the results to the cloud database.

Teachers can use the web dashboard, written in Vue & Flask, to check out the overall attendance, each specific student's attendance record, and even the general vibe of the classroom!

### Tech Stack

- Web: Flask & Vue
- Web hosting: AWS EC2 (with Elastic Beanstalk)
- Database: AWS DynamoDB
- Live Capuring: Jetson Nano
- Face & Emotion Recognition: AWS Rekognition

### System Architecture

![image](https://user-images.githubusercontent.com/32875990/173191876-3507e7af-45ea-43cc-99de-590827c723fd.png)

### Features

See [[Features]]