Welcome to the AC3.2-Unit5Mid-Retake wiki!

# Javascript ```null``` Handling

```swift
let bookDescription = dict["description"] as? String ?? nil
```

```swift
    func populate(from dict: [String:Any]) {
        guard let title = dict["title"] as? String, title != "",
            let author = dict["author"] as? String , author != "" else { return }
        
        let description = dict["description"] as? String ?? nil
        
        self.title = title
        self.describ = description
        self.author = author
    }
```

Another approach. The key points are first, not to exit the method at the null description
and second, actually, to get the ```NSNull``` to "fail" for our purposes. This is done via
the ```String``` cast.

```swift
extension Book {
    func populate(with dict: [String:Any]) {
        guard let title = dict["title"] as? String else { return }
        self.title = title
        
        if let author = dict["author"] as? String {
            self.author = author
        } else {
            self.author = nil
        }
        
        if let bookDescription = dict["description"] as? String {
            self.bookDescription = bookDescription
        } else {
            self.bookDescription = nil
        }
    }
}
```