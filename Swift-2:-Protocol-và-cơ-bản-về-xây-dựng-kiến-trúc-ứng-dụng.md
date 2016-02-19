Bài này mình viết nhằm mở rộng cho bài Swift 2: Protocol trước đó. Các bạn có thể nên xem trước về Protocol để tiếp tục theo dõi bài viết này.

Protocol đóng vai trò quan trọng trong việc ẩn đi logic của các đối tượng, giúp chúng “**loose coupling**” (một nguyên tắc quan trọng trong việc xây dựng kiến trúc ứng dụng). Từ dó chúng ta có thể dễ dàng bảo trì (maintain), mở rộng (extend) cũng như tái sử dụng.


**Tôi không biết bạn là ai !! Nhưng tôi biết bạn có khả năng làm được cái tôi cần.**


Để giúp mọi người hiểu nguyên lý trên mình sẽ lấy ví dụ mối quan hệ kinh điển là Chủ Nợ và Con Nợ.

### 1. Hướng đối tượng cơ bản: biết tuốt về nhau, cứ có đối tượng là moi hết ra xài

    // Chủ Nợ vs Con Nợ
    // Chủ Nợ: có thể đòi nợ con nợ
    // Con Nợ: có thể mượn tiền chủ nợ

    // Theo cách viết thông thường ta có:

    // Class person là 1 super class cho 2 class Borrower (con nợ) và Lender (chủ nợ), mục dích của class này để minh họa cho việc tại sao nên dùng Protocol thay vì cứ đặt hết method vào superclass rồi extend ra.

    class Person {
        var name:String
        var age:Int
        var money:Int = 0
    
        init(name:String, age:Int) {
            self.name = name
            self.age = age
        }
    }

    // Chủ nợ
    class Lender:Person {
        var borrower:Borrower? // giả sử chủ nợ sẽ có 1 con nợ
    
        func requestPayment() {
            if let borrower = self.borrower {
                if borrower.money >= borrower.debt {
                    borrower.money -= borrower.debt
                    self.money += borrower.debt
                    borrower.debt = 0
                }
            }
        }
    }

    // Con nợ
    class Borrower:Person {
        weak var lender:Lender?
        // giả sữ con nợ thì có 1 chủ nợ thôi
        //weak ở đây để chống retain cycle vì 2 class tham chiếu vào nhau
        var debt:Int = 0
    
        func borrowMoney(lender:Lender,money: Int) {
        
            if lender.money >= money {
                
                lender.money -= money
                self.money += money
                debt = money
                
                self.lender = lender
                lender.borrower = self
            }
        
        }
    }

    // logic vay tiền và đòi tiền đâu đó trong project như sau

    // Khởi tạo các đối tượng chủ nợ và con nợ
    let lenderObj = Lender(name: "Teo", age: 22)
    lenderObj.money = 2000

    let borrowerObj = Borrower(name: "Ti", age: 18)

    // Mượn chủ nợ 1000
    borrowerObj.borrowMoney(lenderObj, money: 1000)
    // Một thời gian sau chủ nợ tới đòi tiền
    lenderObj.requestPayment()