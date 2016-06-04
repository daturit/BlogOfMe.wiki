### Google map

// lib click tren man hinh roi detect toa do, xem view nao dang duoc chon
https://github.com/Flipboard/FLEX

// nhieu bai viet hay
http://mhorga.org/2016/04/18/using-metalkit-part-9.html

// popover
https://www.youtube.com/watch?v=Cb7JYIq2yyA

// shadow
http://mookid.dk/oncode/archives/3780

// ui text Field in tableview
https://www.andrewcbancroft.com/2015/02/12/custom-uitableviewcell-text-input-swift/

http://www.appcoda.com/google-maps-api-tutorial/

http://rshankar.com/datepicker-demo-in-swift/

https://github.com/huyphams

https://github.com/watsonbox/ios_google_places_autocomplete

http://atnan.com/blog/2012/01/12/avoiding-duplicate-symbol-errors-during-linking-by-removing-classes-from-static-libraries/

https://www.cocoacontrols.com/controls/kxmenu

https://github.com/sachinkesiraju/SKSplashView

https://github.com/hACKbUSTER/UberGuide-iOS



https://www.codementor.io/swift/tutorial/customize-parse-twitter-facebook-signup-login-view-animations

http://blog.revivalx.com/2015/02/23/uitableview-tutorial-in-swift-using-alamofire-haneke-and-swiftyjson/

https://github.com/noppefoxwolf/StackTableView

https://github.com/agusso/ASOXScrollTableViewCell

// openGL - view 3D

https://www.raywenderlich.com/12667/how-to-rotate-a-3d-object-using-touches-with-opengl
https://www.raywenderlich.com/tag/glkit

// fb login

https://www.youtube.com/watch?v=cpANieebE2M

// uber app
[14:17:27] Phạm Hiếu: có nhiều place gần nhau

[14:17:34] Phạm Hiếu: nó sẽ bị đè lên nhau

[14:17:56] Phạm Hiếu: cluster annotion là group lại

https://github.com/blackm00n/QTree-objc

[14:18:31] Phạm Hiếu: còn cái moving trên uber
[14:19:23] Phạm Hiếu: a thấy nó moving đúng trên “đường”
[14:19:31] Phạm Hiếu: khi ngã 3 nó quay đầu
[14:19:46] Phạm Hiếu: quẹo trái pải nữa
[14:20:10] Phạm Hiếu: a để ý tụi vinasun chưa làm được

[14:20:43] Le Anh Tuan: da. :)

[14:21:16] Phạm Hiếu: moving của cái annotion nhé

[14:21:33] Phạm Hiếu: chứ kg pải cái current anno đâu nhé

[14:21:39] Phạm Hiếu: ngâm kĩ


 Vãi các thánh :)), cái thay đổi ngôn ngữ như Foody rất là dễ, có điều hơi hack 1 chút. Đó là cái base view controller có 1 hàm reset, nó trả lại đôi tượng mới cho cái navigation. Như vậy ko cần khởi động lại app.

Ko biết cmt này có bị coi là vi phạm NDA ko trời.

cái này tuỳ vào hiện thực của mỗi người, một giải pháp có thể là hiện thực 1 base view controller luôn đăng ký observer custom của mình (ex. language changed), tại đó gán ngôn ngữ mới vào pending_language_update, trigger hàm update_language nếu viewcontroller đang visible, nếu ko khi viewwillappear xử lý pending_language_update nếu nó khác nil, tại hàm xử lý thì dùng solution hay trick gì tuỳ mỗi người, trick mình hay dùng là có 1 cái service riêng (singeton) chuyên localize uiview, khởi tạo bằng map class=>function, vd button thì set tittle for state, label thì set tittle... tại base controller khi view did load thì attach cái service này vào toàn bộ subview (đệ quy) để lưu lại giá trị gốc thì sau đó mình có thể dùng bất kì thư viện i18n nào với giá trị gốc đó, với cách này chỉ tốn côn viết base với i18n, còn code bên dưới k ảnh hưởng gì, view cũng k cần reload