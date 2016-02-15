Như chúng ta đã biết Swift là ngôn ngữ mới, hiện đại và cũng không kém phần “hại não” cho những ai mới làm quen với ngôn ngữ này. Trong đó “?” và “!” chắc chắn là thứ mà làm nhiều anh em dev nhà ta bối rối. Bài viết này mình hy vọng sẽ giúp mọi người gỡ rối phần nào trong việc tìm hiểu “?” và “!” cũng như cách xài chúng ra sao.

**Đầu tiên chúng ta thử xem xét đoạn mã sau:**

    self.navigationController.pushViewController(someViewController, animated: true)

Đoạn mã trên đại khái sẽ dùng navigation controller push màn hình tới 1 UIViewController nào đó (someViewController), đây là cách chúng ta vẫn thường làm. Thế nhưng lỡ self.navigationController bị nil thì sao ?? Rõ ràng nếu trong trường hợp ở UIViewController mà chúng ta gọi đoạn code trên mà nó không có navigation controller thì app sẽ bị crash.

Ta có thể hoàn toàn xử lý đoạn mã trên bằng cách thêm 1 đoạn check xem self.navigationController có đang là nil hay không để xử lý lỗi này. Nhưng Swift với tiêu chí giúp cho code chúng ta an toàn hơn đã giới thiệu cơ chế optional (?). Từ đó ta sẽ có đoạn mã sau:

    self.navigationController?.pushViewController(someViewController, animated: true)

Nếu quan sát thì đoạn mã này chỉ khác với đoạn mã đầu tiên là thêm vào 1 dấu “?”. Và đây cũng là điều bắt buộc trong Swift, nghĩa là về mặt thực tế đoạn mã đầu tiên sẽ không thể build được và XCode sẽ gợi ý cho ta chèn thêm “?” vào. Bởi vì thuộc tính navigationController trong UIViewController được khai báo như sau:

    public var navigationController: UINavigationController? { get }

**Vậy tóm lại “?” có nghĩa là gì:**

1. Trong khai báo biến, “?” có nghĩa là ta nói rằng biến đó có khả năng bị nil chứ không phải lúc nào cũng có giá trị (hoặc con trỏ gán vào). Trường hợp ở trên nếu UIViewController chạy độc lập thì biến navigationController của nó sẽ là nil.

1. Trong câu lệnh thông thường, dấu “?” xuất hiện báo hiệu rằng nếu biến đó đang là nil thì toàn bộ những gì sau “?” sẽ không được thực thi, app sẽ không crash.

1. “?” hoạt động như 1 màng mana shield (lá chắn phép trong game :D) bảo vệ cái biến đó. Vì thế sẽ có khái niệm wrapping và unwrapping mà khi tới “!” ta sẽ hiểu hơn.