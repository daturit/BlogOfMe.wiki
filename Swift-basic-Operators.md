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
