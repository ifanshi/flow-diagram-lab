# Hospital Appointment and Test Results System – Pseudocode

START
READ patientID

PRINT "Select action"
PRINT "1 - Make Appointment"
PRINT "2 - View Test Results"
READ choice

IF choice == 1 THEN
    READ clinic
    DISPLAY doctor list
    LOOP
        DISPLAY available time slots
        READ selectedSlot
        IF slot available THEN
            CONFIRM appointment
            SEND SMS notification
            BREAK
        END IF
    END LOOP
END IF

IF choice == 2 THEN
    IF no test exists THEN
        PRINT "No test records found"
        END
    END IF

    IF test results ready THEN
        DISPLAY results
        PRINT "Download PDF?"
    ELSE
        PRINT "Results not ready"
    END IF
END IF

PRINT "Another action?"
READ answer
IF answer == YES THEN
    RESTART
END IF

END
