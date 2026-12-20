**Group 11 SSD**

**(Pseudocode)**



1--createBooking \& joinWaitingList--



START createBooking()

&#x20;  //STEP 1: Check student eligibility

&#x20;  SET has\_valid\_valid = checkSafetyCertificate(student\_id)

&#x20;  SET has\_unpaid\_fine = checkUnpaidFines(student\_id)



&#x20;  IF has\_valid\_cert == FALSE OR has\_unpaid\_fine == TRUE THEN

&#x20;      DISPLAY “Booking denied: Valid Safety certificate required and no unpaid fines allowed.”

&#x20;      RETURN NULL

&#x20;   END IF



&#x20;       //STEP 2: Check equipment status and time-slot conflict

&#x20;   SET item\_status = getEquipmentStatus(equipment\_id)

&#x20;   SET clash\_count = countOverlappingBookings(equipment\_id, start\_time, end\_time)



&#x20;   IF item\_status == "Available" AND clash\_count == 0 THEN 

&#x20;      INSERT new record INTO BOOKING (student\_id, equipment\_id, start\_time, end\_time, purpose, "Pending") 

&#x20;      RETURN new\_booking\_id 

&#x20;   ELSE



&#x20;       //STEP 3:Offer waiting list if slot is full

&#x20;       SET queue\_pos = countWaitingList(equipment\_id) + 1 

&#x20;       INSERT new record INTO WAITING\_LIST (student\_id, equipment\_id, queue\_pos, "Waiting") 

&#x20;       DISPLAY "Slot full. Added to waiting list at position: " + queue\_pos 

&#x20;       RETURN queue\_pos

&#x20;   END IF 

END 



\---------------------------------------------------------------------------



2--processApproval \& generateQRPass--



START processApproval(booking\_id, approver\_id, decision, remarks) 

&#x20;   UPDATE BOOKING 

&#x20;   SET approval\_status = decision, supervisor\_id = approver\_id WHERE booking\_id = booking\_id

&#x20;    IF decision == "Approved" THEN

&#x20;

&#x20;       // Generate Digital QR Access Pass and PDF slip 

&#x20;       SET qr\_token = generateUniqueToken(booking\_id) 

&#x20;       UPDATE BOOKING SET qr\_token = qr\_token 

&#x20;       WHERE booking\_id = booking\_id 

&#x20;       SET pdf\_slip = createPDFConfirmation(booking\_id, qr\_token) 



&#x20;       // Send approval confirmation and schedule return reminders 

&#x20;       CALL sendNotification(student\_id, "Booking Approved", pdf\_slip) 

&#x20;       CALL scheduleReminder(booking\_id, end\_time - 24 HOURS)  

&#x20;       CALL scheduleReminder(booking\_id, end\_time - 1 HOUR)   

&#x20;    ELSE



&#x20;       CALL sendNotification(student\_id, "Booking Rejected", remarks) 

&#x20;    END IF

&#x20;

&#x20;    RETURN TRUE 

END 



\---------------------------------------------------------------------------



3--verifyAndUnlockLocker \& recordRedturnAndPhoto--





START verifyAndUnlockLocker(qr\_token, locker\_slot)

&#x20;   SET booking = findBookingByToken(qr\_token)



&#x20;   IF booking != NULL AND booking.approval\_status == "Approved" AND current\_time <= booking.end\_time THEN

&#x20;       SEND "UNLOCK" signal TO IoT\_Locker\_Controller(locker\_slot)

&#x20;       INSERT pickup\_time = current\_time INTO LOCKER\_LOG (booking\_id)

&#x20;       UPDATE EQUIPMENT SET status = "Booked" WHERE equipment\_id = booking.equipment\_id



&#x20;       RETURN TRUE

&#x20;   ELSE



&#x20;       DISPLAY "Access Denied: Invalid or expired QR pass."

&#x20;       

&#x20;       RETURN FALSE



&#x20;   END IF



END





START recordReturnAndPhotos(booking\_id, barcode\_code, before\_photo, after\_photo)



&#x20;   // Confirm physical item existence and barcode match

&#x20;   IF checkPresenceSensor(locker\_slot) == TRUE AND verifyBarcode(barcode\_code) == TRUE THEN

&#x20;       UPDATE LOCKER\_LOG 

&#x20;       SET return\_time = current\_time, sensor\_present = TRUE, 

&#x20;           before\_photo\_url = saveFile(before\_photo), after\_photo\_url = saveFile(after\_photo)

&#x20;       WHERE booking\_id = booking\_id



&#x20;       // Calculate overdue fine if returned late

&#x20;       IF current\_time > booking.end\_time THEN

&#x20;           SET late\_hours = CEILING(current\_time - booking.end\_time)

&#x20;           SET total\_fine = late\_hours \* fine\_rate

&#x20;           INSERT INTO FINE\_RECORD (booking\_id, student\_id, total\_fine, "Late Return", "Unpaid")



&#x20;       END IF







&#x20;       // Update equipment usage hours and trigger next waiting list student

&#x20;       UPDATE EQUIPMENT SET usage\_hours = usage\_hours + session\_hours, status = "Available"

&#x20;       CALL notifyNextInWaitingList(booking.equipment\_id)



&#x20;       RETURN "Return Completed"



&#x20;   ELSE



&#x20;       RETURN "Error: Item not detected in locker or barcode mismatch."



&#x20;   END IF

END



\---------------------------------------------------------------------------



4--calculateRiskScore \&sortRepairTickets--



START calculateRiskScore(equipment\_id, usage\_hours, fault\_count)



&#x20;   // Calculate weighted risk score (capped at 100)

&#x20;   SET risk\_score = MIN(100, ROUND((usage\_hours \* usage\_weight) + (fault\_count \* fault\_weight)))



&#x20;   IF risk\_score >= 80 THEN

&#x20;       SET risk\_level = "Critical"



&#x20;       // Automatically block new bookings and alert technician

&#x20;       UPDATE EQUIPMENT SET risk\_score = risk\_score, status = "Blocked" WHERE equipment\_id = equipment\_id

&#x20;       CALL sendNotification(technician\_id, "CRITICAL RISK ALERT", equipment\_id)



&#x20;   ELSE IF risk\_score >= 60 THEN

&#x20;       SET risk\_level = "High"

&#x20;       UPDATE EQUIPMENT SET risk\_score = risk\_score WHERE equipment\_id = equipment\_id



&#x20;   ELSE IF risk\_score >= 30 THEN

&#x20;       SET risk\_level = "Medium"

&#x20;       UPDATE EQUIPMENT SET risk\_score = risk\_score WHERE equipment\_id = equipment\_id



&#x20;   ELSE

&#x20;       SET risk\_level = "Low"

&#x20;       UPDATE EQUIPMENT SET risk\_score = risk\_score WHERE equipment\_id = equipment\_id



&#x20;   END IF



&#x20;   RETURN risk\_score

END



START sortRepairTickets(status\_filter)

&#x20;   FETCH all tickets FROM FAULT\_TICKET WHERE repair\_status = status\_filter

&#x20;   SORT tickets BY priority\_level ORDER ("Critical", "High", "Medium", "Low")

&#x20;   RETURN sorted\_tickets



END



\---------------------------------------------------------------------------



5--generateMonthlyReport--



START generateMonthlyReport(month, year, format)



&#x20;   SET total\_bookings = countBookingsByMonth(month, year)

&#x20;   SET top\_equipment = getMostUsedEquipment(month, year)

&#x20;   SET fault\_summary = getFaultSummaryByMonth(month, year)

&#x20;   SET total\_fines\_collected = sumFinesByMonth(month, year)



&#x20;   IF format == "PDF" THEN

&#x20;       SET report\_file = buildPDFReport(total\_bookings, top\_equipment, fault\_summary, total\_fines\_collected)



&#x20;   ELSE

&#x20;       SET report\_file = buildExcelReport(total\_bookings, top\_equipment, fault\_summary, total\_fines\_collected)



&#x20;   END IF



&#x20;   RETURN report\_file

END
--------------------------------------------------------------------------------------------------------------------
