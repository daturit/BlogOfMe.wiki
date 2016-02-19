### 1. Giới thiệu Protocol

Khi nói đến **Protocol** nghĩa là ta đang nói đến 1 cái gì đó _trừu tượng_. Vậy _trừu tượng_ là sao ? Thông thường ta sẽ biết được  “Con mèo kêu "meo meo". Con chó kêu "gâu gâu". Con vịt kêu "cạp cạp"” nhưng ta lại không thể dám chắc rằng “Vật nuôi thì kêu thế nào hoặc gia giầm thì kêu ra sao”. Vì thế ta gọi nó là _trừu tượng_, mặc dù ta luôn biết là vật nuôi hay gia cầm nào cũng có thể kêu được.

Trong thế giới lập trình cũng vậy, người ta quy các vấn đề / hành vi / thuộc tính mà được sử dụng trong rất nhiều các đối tượng khác nhau lập thành **protocol**. Để minh họa mình sẽ tạo một _protocol CanMakeSound _(có thể kêu được) và cách sử dụng **protocol** này.


    protocol CanMakeSound {
        func sound() // method trong protocol sẽ không có thân hàm (body), vì nó trừu tượng, có ghi cũng không biết ghi gì :D
     }


    // protocol có thể được adopted / implemented bởi 1 Struct
    struct Dog: CanMakeSound {

        // Lúc này method sound là bắt buộc phải được định nghĩa và có thân hàm.
        func sound() {
            print("Gau gau") // Ta biết được con chó nó kêu thế nào
        }

    }

    // protocol có thể được dùng với class
    class Cat: CanMakeSound {
    
        func sound() {
            print("Méo méo")
        }
    }

    // hoặc Enum cũng được
    enum DogStatus: CanMakeSound {
   
        case Normal, BeHungry
    
        func sound() {
            switch self {
                case .Normal:
                    print("Gâu gâu")
                case .BeHungry:
                    print("ấu ấu ...") // chỗ này mình tự chế để minh họa thôi :))
            }
            
        }
    }