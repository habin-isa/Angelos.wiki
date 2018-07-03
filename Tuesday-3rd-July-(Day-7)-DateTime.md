How to control time

    func testDateTime() {
        let currentDateTime = Date(timeIntervalSinceReferenceDate: 10)
        XCTAssertEqual("Message Sent 00:00 2001-01-01", dateTime.formatDate(currentDateTime: currentDateTime))
    }

class DateTime {
    
    func formatDate(currentDateTime: Date = Date()) -> String {
        let formatter = DateFormatter()
        formatter.dateFormat = "HH:mm yyyy-MM-dd"
        let myString = formatter.string(from: currentDateTime)
        let dateTime = "Message Sent " + myString
        return dateTime
    }
    
}
