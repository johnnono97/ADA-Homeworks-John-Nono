1. Describe your overall process and steps for approaching this week's homework file.
- This week's homework required reading the README file carefully to understand the tasks and core problem/s to be solved. In doing so, I read it alongside the train.py to have the correct mental framing in order to do the tasks. 

2. What about your solutions in the file did you struggle with the most?
- A part of my solution that I struggled with the most was the ConvergenceWarnings. They show up during every epoch and became noticeable during the regularization step. I suppressed them using warnings.filterwarnings(). 

3. Did anything surprise you in the course of completing this week's assignment?
- I was surprised that the test accuracy stayed the same at 0.9649 at all alpha values. One should expect to improve generalization when doing regularization but at a higher alpha of 1.0, the effect was small (a result of 0.9714 training set accuracy score from 0.9736).

4. What about your solutions in the file are you most proud of? 
- The early stopping implementation was the part I'm most proud of. It's something new that I haven't learned before in my prior machine learning courses. It's very interesting how the implementation lets the data decide and monitors validation and accuracy and stops automatically when the model stops improving. 