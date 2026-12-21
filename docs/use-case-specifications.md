# Core use case specifications

This is a concise portfolio summary of the two textual use cases in the course deliverable.

## Book Lesson

**Primary actor:** Student.

**Precondition:** The student has an account and authenticates to the system.

**Main success path:**
1. The student logs in.
2. The student searches for available lessons and applies suitable filters.
3. The system displays matching lessons and their details.
4. The student selects a lesson and requests booking.
5. The system checks availability and schedule conflicts.
6. The system confirms the booking and updates the lesson's availability.

**Alternative paths:** Missing or invalid login information; no matching lessons; lesson already booked; a conflicting booking exists.

**Postcondition:** A successful booking is recorded for the student.

![Book Lesson sequence](images/book-lesson-sequence.png)

## Publish Lesson

**Primary actor:** Instructor. **Secondary actor:** Google Maps API.

**Precondition:** The instructor has a registered account.

**Main success path:**
1. The instructor logs in with email and password.
2. The instructor selects Publish Lesson.
3. The instructor enters the topic, date, time, duration, and price.
4. The instructor selects the meeting location using a map.
5. The system retrieves the location and validates the supplied data.
6. The system checks the instructor's published lesson schedule for overlaps.
7. The system creates and publishes the lesson.

**Alternative paths:** Missing or incorrect credentials; no meeting location selected; location service unavailable; missing lesson information; overlapping published lesson.

**Postcondition:** The published lesson is available for students to view and book.

![Publish Lesson sequence](images/publish-lesson-sequence.png)
