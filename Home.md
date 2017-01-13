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
