# Palmcrest Dental Clinic – Appointment Automation

## Project Overview
This project was developed as part of TS Academy's AI and Automation training.

It automates appointment reminders and patient feedback requests for Palmcrest Dental Clinic using Make.com.

## Objectives
- Send appointment reminders to patients one day before their appointments.
- Request feedback from patients after completed appointments.
- Prevent duplicate emails.
- Track automation status using Google Sheets.

## Tools Used
- Make.com
- Google Sheets
- Gmail
- Google Forms
- Loom

## Workflow 1: Appointment Reminder
Runs daily and:
1. Finds appointments scheduled for the following day.
2. Selects appointments with Booked or Confirmed status.
3. Checks that a reminder has not already been sent.
4. Sends an appointment reminder email.
5. Updates the spreadsheet to record that the reminder was sent.

## Workflow 2: Patient Feedback
Runs daily and:
1. Finds appointments completed the previous day.
2. Checks that a feedback request has not already been sent.
3. Sends an email containing the booking ID and feedback form link.
4. Updates the spreadsheet to record that the feedback request was sent.
5. Stores submitted feedback in a separate Google Sheets response spreadsheet.

## Testing
Both workflows were tested using sample appointment records.

Testing covered:
- Eligible appointments.
- Cancelled appointments.
- Email delivery.
- Spreadsheet updates.
- Prevention of duplicate emails.

## Project Demonstration
See `documentation/loom-video-link.txt` for the video demonstration.

## Author
Daniel Ochuba

## Training
TS Academy – Aurora Cohort

