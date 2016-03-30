## **Swift Operators**

Swift Operators are unary, binary or ternary.

### Swift Assignment Operators

    et fromAmount = 100
    let fxRate = 23.21
    let toAmount = (Double)(fromAmount) * fxRate
    print("the To Amount is \(toAmount)")

    let (position, salary) = ("Project Manager", 2626)
    print("position is \(position)")
    print("salary is \(salary)")

### Swift Arithmetic Operator

    print(2000+3000)
    print(3000 - 2000)
    print(20*30)
    print(30/20)
    print((Double)(30)/(Double) (20))
    print("Hello " + "You")
    print(100%3)
    print(-100%19)
    print(100%3.14)

### Swift Increment and Decrement Operator

    var age = 10
    age++ // it will be removed in Swift 3
    age += 1
    print(age)
    
    ++age // it will be removed in Swift 3
    age += 1
    print(age)

### Swift Unary Minus Operator
    let delta = 10
    let negativeDelta = -delta
    let positiveDelta = -negativeDelta
    print("negative delta = \(negativeDelta) & positiveDelta = \(positiveDelta)")

### Swift Comparison Operator

       /*
            Equal to (a == b)
            Not equal to (a != b)
            Greater than (a > b)
            Less than (a < b)             
            Greater than or equal to (a >= b)
            Less than or equal to (a <= b)”             
            Identity operators (=== and !==), which we use to test whether two object references both refer to the same    object instance                      
            Each of the above comparison operator returns a bool value
       */

    let distance1 = 10.43
    let distance2 = 12.32
    print(distance1 == distance2)   //false
    print(distance1 != distance2)   //true
    print(distance1 > distance2)    //false
    print(distance1 < distance2)    //true
    print(distance1 >= distance2)   //false
    print(distance1 <= distance2)   //true

    let message1 = "Hello World"
    let message2 = "Hello World"

    print(message1 == message2)     //true
    print(message1 != message2)     //false

    let alert1 = NSData()
    let alert2 = NSData()
    let alert3 = alert1

    print(alert1 === alert2)
    print(alert1 === alert3)

    print(alert1 !== alert2)
    print(alert1 !== alert3)

### Swift Ternary Conditional Operators
    let initialMessage = "Hello John!"
    let dateOfJoining = 2004
    let finalMessage = initialMessage + (dateOfJoining == 2004 ? "Congratulation on completing 10 Year": "You have a couple of years to complete a decade with xyz corp. ")

    print("finalMessage = \(finalMessage)")


### Swift Nil Coalescing Operators
     /*
        The nil coalescing operator a??b unwraps an optional a if it contains a value or returns a default value b if a is nil
        The expression a is always of type optional
        */

    let defaultTableColumnWidth = 100.0
    var userDefinedTableColumnWidth: Double?
    print("userDefinedTableColumnWidth = \(userDefinedTableColumnWidth)")

    let columnWidthToBeUsed = userDefinedTableColumnWidth ?? defaultTableColumnWidth
    print("column width to be used in the screen is = \(columnWidthToBeUsed)")

    userDefinedTableColumnWidth = 200.0
    let newColumnWidthToBeUsed = userDefinedTableColumnWidth ?? defaultTableColumnWidth
    print("column width to be used in the screen is = \(newColumnWidthToBeUsed)")

### Swift Closed Range Operators

    for i in 1...3 {
        print("i = \(i)")
    }