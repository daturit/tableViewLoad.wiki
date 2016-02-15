Như chúng ta đã biết Swift là ngôn ngữ mới, hiện đại và cũng không kém phần “hại não” cho những ai mới làm quen với ngôn ngữ này. Trong đó “?” và “!” chắc chắn là thứ mà làm nhiều anh em dev nhà ta bối rối. Bài viết này mình hy vọng sẽ giúp mọi người gỡ rối phần nào trong việc tìm hiểu “?” và “!” cũng như cách xài chúng ra sao.

**Đầu tiên chúng ta thử xem xét đoạn mã sau:**

    self.navigationController.pushViewController(someViewController, animated: true)

Đoạn mã trên đại khái sẽ dùng navigation controller push màn hình tới 1 UIViewController nào đó (someViewController), đây là cách chúng ta vẫn thường làm. Thế nhưng lỡ self.navigationController bị nil thì sao ?? Rõ ràng nếu trong trường hợp ở UIViewController mà chúng ta gọi đoạn code trên mà nó không có navigation controller thì app sẽ bị crash.

Ta có thể hoàn toàn xử lý đoạn mã trên bằng cách thêm 1 đoạn check xem self.navigationController có đang là nil hay không để xử lý lỗi này. Nhưng Swift với tiêu chí giúp cho code chúng ta an toàn hơn đã giới thiệu cơ chế optional (?). Từ đó ta sẽ có đoạn mã sau:

    self.navigationController?.pushViewController(someViewController, animated: true)