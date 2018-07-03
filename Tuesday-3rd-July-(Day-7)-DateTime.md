**How to control time:**

Before you get too excited, this wiki simply explains how to control time for the purposes of testing in Swift.

In our program, we wrote the following code to add a formatted date to our message:

Then inside the class DateTime:
    
    func formatDate(currentDateTime: Date = Date()) -> String {
        let formatter = DateFormatter()
        formatter.dateFormat = "HH:mm yyyy-MM-dd"
        let myString = formatter.string(from: currentDateTime)
        let dateTime = "Message Sent " + myString
        return dateTime
    }

But how to test? We needed to control time somehow.

Date(timeIntervalSinceReferenceDate: 10) returns the date/time 00:00:00 UTC on 1 January 2001.
Basically, it sets the date and time to be the ultimate reference date, which can then be passed to our function in the test.

This allowed us to write the following test for our formatDate() function:

    func testDateTime() {
        let currentDateTime = Date(timeIntervalSinceReferenceDate: 10)
        XCTAssertEqual("Message Sent 00:00 2001-01-01", dateTime.formatDate(currentDateTime: currentDateTime))
    }