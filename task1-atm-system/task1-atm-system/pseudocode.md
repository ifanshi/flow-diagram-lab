# ATM Cash Withdrawal System – Pseudocode

START
READ card
SET pinAttempts = 0

LOOP while pinAttempts < 3
    READ PIN
    IF PIN is correct THEN
        BREAK
    ELSE
        PRINT "Incorrect PIN"
        pinAttempts = pinAttempts + 1
END LOOP

IF pinAttempts == 3 THEN
    PRINT "Card blocked"
    END
END IF

LOOP
    PRINT "Select transaction"
    READ withdrawalAmount

    IF withdrawalAmount MOD 20 != 0 THEN
        PRINT "Amount must be multiple of 20"
        CONTINUE
    END IF

    IF withdrawalAmount > dailyLimit THEN
        PRINT "Daily limit exceeded"
        CONTINUE
    END IF

    IF withdrawalAmount > balance THEN
        PRINT "Insufficient balance"
        CONTINUE
    END IF

    DISPENSE cash
    PRINT receipt

    READ another
    IF another == "NO" THEN
        END
END LOOP
