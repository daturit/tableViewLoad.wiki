Như chúng ta đã biết Swift là ngôn ngữ mới, hiện đại và cũng không kém phần “hại não” cho những ai mới làm quen với ngôn ngữ này. Trong đó “?” và “!” chắc chắn là thứ mà làm nhiều anh em dev nhà ta bối rối. Bài viết này mình hy vọng sẽ giúp mọi người gỡ rối phần nào trong việc tìm hiểu “?” và “!” cũng như cách xài chúng ra sao.

**Đầu tiên chúng ta thử xem xét đoạn mã sau:**

    self.navigationController.pushViewController(someViewController, animated: true)

Đoạn mã trên đại khái sẽ dùng navigation controller push màn hình tới 1 UIViewController nào đó (someViewController), đây là cách chúng ta vẫn thường làm. Thế nhưng lỡ self.navigationController bị nil thì sao ?? Rõ ràng nếu trong trường hợp ở UIViewController mà chúng ta gọi đoạn code trên mà nó không có navigation controller thì app sẽ bị crash.