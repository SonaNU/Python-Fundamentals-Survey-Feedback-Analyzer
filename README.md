# Python-Fundamentals-Survey-Feedback-Analyzer

**Project Overview**

The **Survey Feedback Analyzer** is a Python-based project developed as part of Python Fundamentals. The project focuses on analyzing customer survey feedback using basic Python programming concepts.
It stores feedback data in a dictionary of lists, accepts additional user inputs, performs text cleaning, counts specific words, and generates useful insights from customer feedback.

**Objectives**

- Store survey feedback using a dictionary of lists.

- Collect additional feedback from users.

- Clean textual feedback by removing punctuation and extra spaces.

- Convert feedback text into lowercase.

- Count the occurrence of specific words in feedback entries.

- Calculate the average customer rating.

- Identify the longest feedback comment.

- Extract unique words from all feedback entries.

- Sort feedback entries based on ratings.

**Project Workflow**

**Step 1: Preloaded Feedbacks**

Created a dictionary of lists containing 10 predefined customer feedback entries with serial numbers, customer names, written feedback and ratings.

**Step 2: Add More Feedbacks**

- Asked the user how many additional feedback entries they wanted to add.

- Collected customer name, written feedback and rating.

- Validated ratings between 1 and 5.

- Automatically generated serial numbers.

- Appended new entries to the existing dictionary.

**Step 3: Text Cleaning**

Cleaned all feedback entries by:

- Removing punctuation marks (`.`, `,`, `!`, `?`).

- Removing unnecessary spaces.

- Replacing multiple spaces with a single space.

- Converting all feedback text into lowercase.

**Step 4: Word Count Insights**

Created a user-defined function named `count_word_in_feedbacks(word)` to count the number of feedback entries containing a particular word.Analyzed the following words:

- Good

- Poor

- Excellent

**Step 5: Final Summary and Insights**

- Final cleaned feedback dictionary.

- Average customer rating.

- Feedback with the longest comment.

- List of unique words used across all feedback entries.

Sorted feedback entries from highest to lowest rating using the `zip()` and `sorted()` functions.

**Conclusion**

This project helped me understand and apply fundamental Python programming concepts through a practical survey feedback analysis task. It provided hands-on experience in handling data using dictionaries and lists, performing text cleaning, creating functions and extracting meaningful insights from customer feedback.
The project demonstrates how Python can be used for basic data processing and analysis, which are important skills in Business Analytics and Data Analysis.
