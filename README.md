# MIT PE Bot

## Auth

You must manually copy cookie value from page request.

## Bot steps

1. Quick registration: https://eduapps.mit.edu/mitpe/student/registration/quick?wf=%2fregistration%2fhome
2. Get course ID
3. Go to: http://eduapps.mit.edu/mitpe/student/registration/quick?wf=%2Fregistration%2Fquick&course=<COURSE_ID>
4. Parse document for section ID
5.  Make POST request to https://eduapps.mit.edu/mitpe/student/registration/create with sectionId, mitId, wf (/registration/quick)
