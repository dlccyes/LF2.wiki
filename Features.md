## Face Recognition

![](https://i.imgur.com/7W5aEJm.png)

## Emotion Recognition

![](https://i.imgur.com/GSGXw4c.png)

### Types of Emotions

- surprise
- happy
- neutral
- sad
- fear
- disgust
- contempt
- anger

## Frontend Dashboard

There are two versions of frontend available. The default one is written in Vue, and the other is written in vanilla HTML/JavaScript/CSS + jQuery, rendered with Flask's template. You can switch to the latter one by setting `VUE` to `false` (or just remove it) in your [environment variables](.env_bak).

There are many features:

**Theme switcher**

You can toggle the theme by clicking the moon button at the top right.

**Time slider**

You can easily change the scope of time to watch by dragging the slider at the top of the page.

**Attendance**

You can see the last recorded attendance as well as the attendance vs. time chart to see the attendance of your classroom over time.

**Emotion**

You can see the positivity of the classroom over time as well as the emotion cloud to get an idea of the general vibe of the classroom in the scope of time you selected.

**Leaderboard**

The attendance rank of students over the specified time range.

**Specific students**

Apart from seeing the overall condition of the classroom, you can also head to each student's page to see their attendance record. It also shows if the student is wearing a mask or not.

![](https://i.imgur.com/yXz8QOK.png)