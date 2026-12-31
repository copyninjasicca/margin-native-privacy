# Margin Native Privacy Policy

Updated December 31, 2026.

## Developer collection

Margin Native has no app account, advertising SDK, analytics SDK, or developer-operated data collection endpoint in this build. The developer does not receive your reading content or usage metrics through the app. Before introducing developer collection, we will update these disclosures and obtain any required permission.

## Stored on your device

Imported books and dictionaries, reading positions, settings, saved words, notes, lookup history, generated AI analyses, and local text-to-speech audio caches are stored in the app’s local storage. Bundled offline voice models (Kokoro-82M and Supertonic-3) synthesize speech completely on-device and never upload reading text. Your API key is stored separately in the system Keychain and is not included in exported reading files. Device backups and files you place with a cloud file provider may be stored elsewhere under that service’s settings and policies.

## AI services you configure

New installations have no AI provider configured. Reading and offline dictionaries work without AI. After you configure a service and explicitly allow sharing, requested AI analysis sends the selected sentence or word, token positions, chapter heading and neighboring context as needed. Re-analysis can also send the previous AI result. Preparation sends sentences and selected words from the page range or book you choose and can continue in the background after you start it. The app does not automatically upload your whole library or saved notes for AI.

## Destination and permission

Model discovery, if you choose Fetch and confirm, sends API authentication and ordinary network information to the configured service, without reading content. Requests go directly over HTTPS to the API destination shown in AI settings, using your key for that service. The service receives the submitted content, authentication information, and ordinary network information such as your IP address. Content may contain personal information. The service’s own privacy, retention, training, and deletion practices apply; Margin Native does not promise that the service retains nothing or excludes training. Review that service’s policies before allowing sharing. Changing the connection requires permission again. Stop AI requests or remove the saved key in AI settings to block further requests; content already sent cannot be recalled.

## Export, sync and sharing

Export and Sync File are actions you choose. Reading files can contain the source document and generated analyses. Saved words and notes are included when you select the corresponding option. Sync runs when you press Sync Now; the file provider handles transfer between devices and may keep copies or versions. Anyone you share an exported file with can read its included content. API keys are not included.

## Your controls and deletion

Use Library to delete an imported book, the dictionary manager to remove imported dictionaries, and the notes actions to edit or delete notes. Vocabulary settings can pause recording, clear vocabulary history, and clear local TTS audio caches. AI settings can revoke sharing permission and remove the saved key. Book deletion does not clear all independent lookup history or AI cache files. Exported files, backups, file-provider versions, and content already received by an AI service must be managed separately. Contact your chosen AI service about its retained data. For app support or privacy questions, contact kevinwong19990101@gmail.com.

# 隐私政策

更新日期：2026 年 12 月 31 日。

## 开发者收集

此版本没有应用账户、广告或分析 SDK，也没有开发者数据收集接口。应用不会向开发者发送阅读内容或使用指标。如未来引入收集，会先更新说明并取得所需许可。

## 本机存储

导入的书籍和词典、阅读位置、设置、收藏、笔记、查词历史、AI 解析及本地朗读音频缓存保存在本机应用存储中。内置离线语音模型（Kokoro-82M 与 Supertonic-3）完全在本机合成语音，不会上传阅读正文。API key 单独保存在系统钥匙串，不随书包导出。设备备份或您交给云端文件提供方的文件，可能按对应服务的设置和政策另行保存。

## 您配置的 AI 服务

新安装不预设 AI 提供方，不使用 AI 也能阅读和离线查词。配置服务并明确允许分享后，按需解析会发送所选句子或单词、词位及所需的章节和相邻上下文；重新解析也可发送旧 AI 结果。预热会处理您选择的页范围或整书，启动后可能继续后台处理。应用不会为 AI 自动上传整个书库或收藏笔记。

## 目的地与分享许可

如果您选择「获取」并确认，模型列表查询仅向所配置服务发送 API 认证及常规网络信息，不发送阅读内容。解析请求使用您的 key，经 HTTPS 直接发送到 AI 设置所示的 API 目的地。服务会收到提交内容、认证信息及 IP 地址等常规网络信息，内容可能包含个人信息。服务自身的隐私、保留、训练及删除政策适用；Margin Native 不承诺服务零保留或不用于训练。允许分享前请查看该服务的政策。更改连接后需重新许可；在 AI 设置停止请求或删除 key，可阻止后续请求，但无法撤回已发出的内容。

## 导出、同步与分享

导出和同步由您主动选择。书包可以包含原文档及生成的解析；选择相应选项后还会包含收藏和笔记。点击 Sync Now 才执行同步，跨设备传输由文件提供方负责，可能保留副本或版本。获得导出文件的人可以读取其中内容；书包不含 API key。

## 控制与删除

可在书库删除导入书籍、在词典管理中移除词典，并编辑或删除笔记。朗读与词汇设置可暂停记录、清空词汇历史及清理本地朗读音频缓存；AI 设置可撤销分享许可及删除 key。删除书籍不会清空所有独立查词历史或 AI 缓存。导出文件、备份、文件提供方版本及 AI 服务已接收的数据需分别管理。服务保留的数据请联系对应 AI 服务；应用支持或隐私问题请联系 kevinwong19990101@gmail.com。


# Margin Native Support

Contact: kevinwong19990101@gmail.com

Margin Native reads imported PDF, EPUB and supported MOBI books, provides offline dictionaries and bundled offline text-to-speech (Apple, Kokoro-82M, and Supertonic-3), and optionally uses an AI service you configure. No AI service or API key is included for new installations.

For AI, use Library → Settings → AI. Supply a compatible HTTPS Chat Completions or Messages API endpoint, model ID and your API key. Model discovery requires a separate confirmation and is available only if the service supports its models endpoint. Not every provider or model supports the required structured JSON output. Provider charges and policies apply. Review the destination and sharing disclosure before choosing Allow.

For connection errors, check the endpoint, model ID, network and the service's account status. Reading, imported content and cached analyses remain usable without a connection. Do not email an API key or a private book. If reporting a bug, include the app version, device model and a short description; send only information you choose to share.

Use AI provider settings to stop future requests or remove the saved key. Use Library to delete imported books, the dictionary manager for dictionaries, note actions for individual notes, and Vocabulary settings to pause or clear lookup history. Exported files, backups, cloud-file versions and data already sent to an AI service must be managed separately. Deleting a book does not erase all independent history or AI caches.

# Margin Native 技术支持

联系邮箱：kevinwong19990101@gmail.com

Margin Native 支持导入 PDF、EPUB 及所支持的 MOBI 书籍，提供离线词典与内置离线朗读/听书（Apple、Kokoro-82M 与 Supertonic-3），并可选用您自行配置的 AI 服务。新安装不包含 AI 服务或 API key。

使用 AI 时，请前往「书库 → 设置 → AI」，填写兼容的 HTTPS Chat Completions 或 Messages API 地址、模型 ID 及 API key。「获取」模型列表需要单独确认，且要求服务支持对应的模型列表接口。并非所有服务或模型都支持本应用所需的结构化 JSON 输出；服务商可能收费，其政策适用。请先查看目的地和分享范围说明，再选择「允许」。

连接出错时，请检查 API 地址、模型 ID、网络及服务商账户状态。无网络时仍可阅读、使用已导入内容及缓存解析。请勿通过邮件发送 API key 或私人书籍。报告问题时可提供应用版本、设备型号及简短复现步骤，仅发送您自愿分享的信息。

可在 AI 服务商设置中停止后续请求或删除 key；在书库删除导入书籍，在词典管理中移除词典，通过笔记操作删除单条笔记，在词汇设置中暂停或清空查词历史。导出文件、备份、云端文件版本及已发送至 AI 服务的数据需分别管理。删除一本书不会清除所有独立历史或 AI 缓存。
