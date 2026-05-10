# Online Course App — Django Final Project

A Django-based Online Course application with assessment/exam features.

## Features
- User registration, login, and logout
- Course listing and enrollment
- Lesson display with Bootstrap styling
- Exam/quiz system with multiple-choice questions
- Automatic grading and result display with Congratulations message
- Django admin with inline editing for Questions and Choices

## Models
- `Course` — online course with instructors and enrolled users
- `Lesson` — lessons belonging to a course
- `Question` — exam questions linked to a course/lesson
- `Choice` — answer choices for each question
- `Submission` — stores a learner's selected choices for grading
- `Enrollment` — links users to courses

## Setup

```bash
pip install django pillow
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## URLs
- `/` — Course list
- `/<course_id>/` — Course details and exam
- `/<course_id>/submit/` — Submit exam
- `/<course_id>/submission/<submission_id>/result/` — Exam results
