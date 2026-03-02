# Online Shopping Cart System – Pseudocode

START

READ userLogin
IF user not logged in THEN
    PRINT "Please login"
END IF

LOOP
    DISPLAY product categories
    READ selectedProduct

    IF stockAvailable(selectedProduct) == NO THEN
        PRINT "Out of stock"
        CONTINUE
    END IF

    ADD product to cart

    PRINT "View/Edit cart?"
    READ choice
    IF choice == YES THEN
        DISPLAY cart
    END IF

    PRINT "Continue shopping?"
    READ continueShopping
    IF continueShopping == NO THEN
        BREAK
    END IF
END LOOP

IF cartTotal < 10 THEN
    PRINT "Minimum order amount not reached"
    END
END IF

READ discountCode
IF discountCode valid THEN
    APPLY discount
END IF

IF cartTotal >= 40 THEN
    shippingFee = 0
ELSE
    shippingFee = 5
END IF

READ paymentMethod
PROCESS payment

PRINT "Order confirmed"
END
