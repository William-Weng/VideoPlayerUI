# VideoPlayerUI

![SwiftUI](https://img.shields.io/badge/SwiftUI-524520?logo=swift)
[![Swift-5.7](https://img.shields.io/badge/Swift-5.7-orange.svg?style=flat)](https://developer.apple.com/swift/)
[![iOS-17.0](https://img.shields.io/badge/iOS-17.0-pink.svg?style=flat)](https://developer.apple.com/swift/)
![TAG](https://img.shields.io/github/v/tag/William-Weng/VideoPlayerUI)
[![Swift Package Manager-SUCCESS](https://img.shields.io/badge/Swift_Package_Manager-SUCCESS-blue.svg?style=flat)](https://developer.apple.com/swift/)
[![LICENSE](https://img.shields.io/badge/LICENSE-MIT-yellow.svg?style=flat)](https://developer.apple.com/swift/)

使用SwiftUI實做一個簡單的影片播放器

## [運行畫面](https://peterpanswift.github.io/iphone-bezels/)

> [影片引用來源](https://www.youtube.com/watch?v=8Yy7Jzle338)

https://github.com/user-attachments/assets/3c3da5e6-64f8-4b2f-8b34-ac9be00b6490

## Info.plist
- 記得要設定，在Finder / iPhone才能拉影片進去，單層資料夾支援

```xml
<key>UIFileSharingEnabled</key>
<true/>
<key>LSSupportsOpeningDocumentsInPlace</key>
<true/>
<key>UISupportsDocumentBrowser</key>
<true/>
```

## 使用套件

| 名稱 | 功能 |
| --- | --- |
| [WWFileService](https://github.com/William-Weng/WWFileService) | 輕量、純 `Foundation` 的檔案工具集合，專門整理「資料夾、檔案、遞迴掃描、檔案資訊」這幾種常見需求 |
| [WWSimpleVideoPlayerViewUI](https://github.com/William-Weng/WWSimpleVideoPlayerViewUI) | 根據 Apple 的 `AVPlayerViewController` 與 `AVPlayer` 所開發的輕量影片播放器 |

