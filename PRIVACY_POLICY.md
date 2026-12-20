# Şifacı Bot Gizlilik Politikası

**Yürürlük ve son güncelleme tarihi: 20 Aralık 2026**

## 1. Kapsam ve iletişim

Bu politika, Şifacı Bot’un Discord üzerinden sunduğu özellikler kapsamında işlenen veriler için geçerlidir. Gizlilik soruları ve veri talepleri, [Şifacı Destek Sunucusu](https://discord.gg/sifa-sifa-1559121995957018624) üzerinden özel destek talebi oluşturularak iletilebilir.

Bu politika, Bot’un Discord API’si üzerinden aldığı veya özelliklerini çalıştırmak için ürettiği verileri açıklar. Kullanıcı hesabı ve Discord hizmetlerinin kullanımı hakkında Discord tarafından işlenen veriler [Discord Gizlilik Politikası](https://discord.com/privacy) kapsamında açıklanır.

## 2. İşlenen veriler

Bot, kullanılan özelliğin sağlanması için gerekli verileri işler. Özelliğe bağlı olarak aşağıdaki veri türleri işlenebilir:

- **Discord ve sunucu tanımlayıcıları:** Kullanıcı, sunucu, kanal ve rol kimlikleri; etkileşimin tarihi; komut için gereken kullanıcı adı, sunucu takma adı, profil görseli veya hesap oluşturulma tarihi.
- **Komut girdileri ve ayarlar:** Komut seçenekleri, kullanıcı veya sunucu dil tercihleri, kanal ve rol seçimleri, moderasyon ve günlük kaydı ayarları, davet sayacı ve bilet yapılandırması, özel AutoMod kelime kuralları, özelleştirilmiş giriş/çıkış duyuru metinleri ve diğer sunucu ayarları.
- **Mesaj ve kullanıcı tarafından gönderilen içerik:** Mesaj içeriği yalnızca ilgili özellik çalışırken işlenebilir. Buna otomatik filtreler, AFK durumu ve kullanıcının belirttiği AFK nedeni, bilet ve itiraz metinleri, öneriler, hatırlatmalar, alıntı kartı oluşturulması, moderasyon işlemleri ve sunucu yöneticisinin açtığı mesaj günlükleri dahildir. Bot genel amaçlı bir sohbet arşivi oluşturmaz.
- **Güvenlik kontrolleri:** Serbest metin alanlarına girilen özelleştirilebilir içerikler, ilgili özellik çalıştırılırken otomatik kontrollerden geçer.
  - **Kontrollerin kapsamı:** Serbest metin alanlarında bağlantı/davet, hassas numara biçimleri ve kötüye kullanım göstergeleri denetlenir. Otomatik filtrede kelime kuralı tanımlanan alanda kelime/bağlantı kontrolü uygulanmaz; hassas numara kontrolü devam eder. Video, görsel veya emoji kaynağı bağlantısı isteyen komutlar bağlantıları kendi desteklenen kaynak ve biçim kontrolleriyle değerlendirir. Tek başına girilen IP adresleri engellenmez. Kontroller yanlış eşleşme yapabilir ve her ihlali belirleyemeyebilir.
  - **Teknik kayıtlar:** Reddedilen girişin metin içeriği Bot veritabanına kaydedilmez. Güvenlik olayını izlemek için teknik günlüğe eşleşme kodu, olay zamanı ve kullanıcı ile varsa sunucu kimlikleri yazılır. Günlüklerin saklama süresi 5. bölümde açıklanmıştır.
  - **Kritik olay bildirimi:** Kritik olarak sınıflandırılan olaylarda, inceleme ve gerektiğinde Bot erişimini elle yönetme amacıyla Bot’un yapılandırılmış işletmecisine hız sınırına tabi özel Discord bildirimi gönderilebilir. Bildirimde Discord’daki görünen kullanıcı adı veya hesap adı ve kullanıcı kimliği, sunucu/kanal adı ve kimliği, komut ya da form/alan kimliği, tespit kategorisi ve kural seviyesi bulunur. Gönderilen metin, eşleşen kelime veya hassas numara bildirimde yer almaz. Filtre eşleşmesi tek başına otomatik erişim engeli oluşturmaz.
- **Moderasyon kayıtları:** Uyarı, susturma/zaman aşımı, atma veya yasaklama gibi işlemlerin türü, nedeni, ilgili kullanıcı ve yetkili kimlikleri ile işlem tarihleri. Bu kayıtlar ilgili sunucunun yetkilileri tarafından görülebilir.
- **Davet ve katılım kayıtları:** Davet kodu ve davet eden kişi eşleştirilebildiğinde davet eden ve katılan kullanıcı kimlikleri, katılma/ayrılma zamanı, davet kodu ve hesabın oluşturulma zamanı. Hesabı 30 günden yeni olan üyeler yalnızca inceleme amacıyla şüpheli olarak işaretlenebilir; bu işaret tek başına otomatik yaptırım oluşturmaz.
- **Bilet, öneri, itiraz ve hatırlatma bilgileri:** Bu özellikler kapsamında gönderilen metin, durum bilgisi ve ilgili sunucu, kanal ve kullanıcı kimlikleri. Bilet görüşmeleri Discord’daki ilgili bilet kanalında da bulunabilir.
- **Seviye, ekonomi ve kullanım sayıları:** Özellikleri çalıştırmak için gereken seviye/XP, oyun veya ekonomi kayıtları. Sunucu paneli için mesaj, katılım ve ayrılma sayıları toplulaştırılır. `/profil` ve kullanıcı/mesaj menüsündeki istatistik görünümü için Bot, izinlerinin bulunduğu sunucu yazı kanallarındaki mesaj geçmişini sayaç oluşturmak amacıyla okuyabilir. Kullanıcı ve sunucu kimliğiyle günlük mesaj sayısı, ses kanalında geçirilen süre ve kanal kimliği saklanır; aktarımı sürdürebilmek için kanal başına son işlenen mesaj kimliği de tutulabilir. Mesaj metni veya mesaj eki saklanmaz. Uygulama etkinliği ve emoji kullanımı şu anda izlenmez.
- **Medya ve profil görselleri:** Dönüştürme komutuna yüklenen dosya, dosyanın işlenmesi için gerekli teknik bilgiler ve üretilen çıktı; profil/alıntı görseli komutlarında Discord’dan alınan avatar veya afiş. Görseller, istenen sonucu üretmek ve iletmek için işlenir; kalıcı profil görseli arşivi oluşturulmaz.
- **Teknik kayıtlar:** Hata ve çalışma günlüklerinde tarih, hata ayrıntısı ve sorunu incelemek için gerekli sınırlı teknik bağlam bulunabilir.

## 3. Verilerin kullanım amaçları

Veriler aşağıdaki amaçlarla, ilgili özellik için gerekli olduğu ölçüde kullanılır:

1. Komut ve sunucu özelliklerini sağlamak, sonuçları Discord’da göstermek veya istenen duyuruyu göndermek.
2. Sunucu yöneticilerinin seçtiği moderasyon, otomatik filtre, günlük kaydı ve erişim ayarlarını uygulamak.
3. Davet, bilet, öneri, seviye, ekonomi ve hatırlatma özelliklerinin kayıtlarını yürütmek.
4. Medya dosyasını istenen biçime dönüştürmek ve sonucu Discord’a iletmek.
5. Hizmetin güvenliğini ve sürekliliğini sağlamak, kötüye kullanımı önlemek, hataları gidermek ve veri silme taleplerini yerine getirmek.
6. Sunucuya ait toplu kullanım istatistiklerini göstermek.

Bot üzerinden işlenen kullanıcı verileri satılmaz ve reklam amacıyla kullanılmaz. Veriler yalnızca Bot özelliklerini sağlamak ve güvenli çalışmasını sürdürmek için işlenir. Kullanıcı mesajları genel amaçlı yapay zekâ veya makine öğrenimi modeli eğitmek için kullanılmaz.

## 4. Verilerin kimlerle paylaşılabileceği

- **Discord:** Komut yanıtları, biletler, moderasyon kayıtları, günlükler, davet duyuruları, oluşturulan dosyalar ve kritik güvenlik bildirimleri Discord üzerinden iletilir. Kritik güvenlik bildirimleri yalnızca Bot’un yapılandırılmış işletmeci hesabına özel mesaj olarak gönderilir. Sunucu kanallarındaki içerikleri, ilgili kanalları görüntüleme izni bulunan kişiler görebilir.
- **VPS barındırma sağlayıcısı:** Bot’un çalışması için gereken SQLite veritabanı, teknik günlükler ve işlem sürerken kullanılan geçici dosyalar Bot’un barındırıldığı sunucuda tutulur. Barındırma sağlayıcısı altyapıyı sunarken sınırlı teknik verilere erişebilir.
- **Harici bilgi kaynakları:** Döviz bilgisi ve ücretsiz oyun duyurusu özellikleri, ilgili istek sırasında ExchangeRate.fun, Frankfurter, Epic Games Store, Steam veya GOG gibi kaynaklardan bilgi alabilir. Bu özellikler için bu kaynaklara Discord kullanıcı kimliği veya mesaj içeriği gönderilmez.
- **Video ve görsel kaynakları:** Kullanıcının video indirme veya sunucuya görsel/emoji ekleme gibi özelliklerde sağladığı bağlantılar, istenen dosyayı almak için Bot’un barındırıldığı sunucudan ilgili platforma veya görsel kaynağına iletilebilir. Desteklenen video kaynakları arasında YouTube, X, Instagram, Facebook, Reddit, TikTok, Vimeo, Dailymotion, Twitch ve Streamable bulunabilir. Kaynak hizmet, bağlantıyı ve standart ağ isteği bilgilerini kendi koşul ve gizlilik uygulamalarına göre işleyebilir. Bot bu isteklerde Discord kullanıcı kimliğini ayrıca göndermez; bağlantının kendi içeriği veya parametreleri kaynağa iletilir.
- **GitHub:** Bu politika GitHub’da yayımlanır. GitHub, politika sayfasını ziyaret edenlerin teknik bilgilerini kendi gizlilik politikası kapsamında işleyebilir. Bot’un veritabanı GitHub’a gönderilmez.
- **Yasal zorunluluk:** Yürürlükteki hukuk gerektirirse gerekli veriler yetkili mercilere açıklanabilir.

Discord ve barındırma hizmetleri verileri farklı ülkelerde işleyebilir; bu hizmetlerin kendi koşulları ve gizlilik politikaları da geçerlidir.

## 5. Saklama süreleri ve silme

Saklama süresi, verinin türüne ve özelliğin çalışması için gerekip gerekmediğine bağlıdır:

- **Dönüştürme dosyaları:** Başarılı veya hatalı işlem tamamlandığında geçici girdi ve çıktı dosyaları silinir. Bot veya sunucu beklenmedik biçimde kapanırsa temizlik kesilebilir; artakalan geçici öğeler 24 saatten eski olduklarında, normalde altı saatte bir çalışan otomatik temizliğin sonraki turunda silinir. Bot kapalıysa veya dosyaya erişilemiyorsa bu süre uzayabilir.
- **Teknik günlükler:** 30 günden eski günlük dosyaları otomatik temizliğe alınır.
- **AFK kayıtları:** Kullanıcının AFK durumu, belirttiği neden ve başlangıç zamanı, kullanıcının sonraki mesajı işlendiğinde silinir.
- **Bot erişim kısıtlamaları:** Kritik güvenlik bildirimindeki işlem düğmeleri aracılığıyla Bot’un yapılandırılmış işletmecisi bir hesabın Bot’u kullanmasını elle kısıtlayabilir veya kısıtlamayı kaldırabilir. Bu işlem Discord sunucusunda yasaklama değildir. Kayıt; ilgili kullanıcının Discord kimliğini, işlemi yapan işletmecinin kimliğini, dahili neden kodunu ve işlem zamanını içerir. Kayıt, işletmeci tarafından kaldırılana veya ilgili veritabanı silinene kadar yerel veritabanında tutulur. Otomatik erişim kısıtlaması uygulanmaz.
- **Toplu istatistikler:** Sunucu ve zaman aralığına göre tutulan mesaj/katılım/ayrılma sayaçları en fazla yaklaşık 370 günlük dönem için saklanır. `/profil` için kullanıcı kimliğiyle ilişkilendirilen günlük mesaj, ses süresi ve kanal sayaçları, özellik çalıştığı ve tüm zamanlar istatistiği sağlandığı sürece yerel SQLite veritabanında saklanır. Komut ilk kullanıldığında, Bot’un erişebildiği kanal geçmişinden mesaj sayıları geriye dönük sayılabilir. Bu sayaçlarda mesaj metni veya ekleri bulunmaz. Veri talebi için destek sunucusundan özel talep açılabilir.
- **Hatırlatmalar:** Bekleyen hatırlatmalar teslim edilene veya iptal edilene kadar tutulur. Teslim edilmiş, iptal edilmiş veya başarısız hatırlatmalar 90 gün sonra silinir.
- **Biletler:** Kapatılan biletlerin varsayılan saklama süresi 5 gündür. Sunucu ayarını yöneten yetkililer bu süreyi 1–30 gün arasında belirleyebilir veya bileti daha uzun süre saklayabilir. Bilet kanalı Discord’daki sunucu izinlerine tabidir.
- **Moderasyon, davet, itiraz, öneri, seviye/ekonomi kayıtları ve sunucu ayarları:** Bu kayıtlar için tek bir genel otomatik silme süresi yoktur. İlgili özellik çalıştığı ve kayıt gerekli olduğu sürece saklanabilir; bazı özelliklerde sunucu yetkilileri kayıtları silebilir veya sıfırlayabilir. Silme talepleri 10. bölümde belirtilen kanal üzerinden iletilebilir.

Veri Bot’un belirtilen işlevleri için gerekli olmaktan çıktığında veya geçerli bir silme talebi alındığında, yasal saklama yükümlülüğü bulunmaması koşuluyla ilgili API verileri gereksiz gecikme olmadan silinir. Bot’un sunucudan kaldırılması, yerel veritabanındaki tüm kayıtları kendiliğinden ve derhâl silmeyebilir; kaldırma sonrasında silme talebi destek kanalı üzerinden iletilebilir. Bot hizmeti tamamen sona erdiğinde, yasal olarak tutulması gerekenler dışında API verileri silinir.

## 6. Gizlilik ve güvenlik önlemleri

Veritabanı ve çalışma dosyaları Bot’un barındırıldığı sunucuda tutulur; erişim hizmeti işletmek için gerekli hesaplarla sınırlandırılır. SQLite veritabanına uygulama düzeyinde şifreleme uygulanmaz; depolama sırasında şifreleme varsa bu, VDS sağlayıcısının ve işletim sistemi disk yapılandırmasının sağladığı korumaya bağlıdır ve Bot tarafından doğrulanmaz. Yetkisiz erişim, kayıp veya ifşayı önlemeye yönelik diğer teknik ve idari önlemler uygulanır. İnternet üzerinden sunulan hiçbir sistem için mutlak güvenlik garantisi verilemez. Yetkisiz erişim olayı yaşanırsa olayın etkisini azaltmak için işlem yapılır ve Discord’a/kullanıcılara yapılması gereken bildirimler yürürlükteki hukuk ve Discord Geliştirici Koşulları uyarınca gerçekleştirilir.

## 7. Kullanıcı talepleri ve hakları

Uygulanabilir veri koruma mevzuatının tanıdığı ölçüde kişisel verilere erişim, yanlış bilgilerin düzeltilmesi veya silinmesi, işlemenin kısıtlanması ya da işlemeye itiraz edilmesi talep edilebilir. Başvuru için [Şifacı Destek Sunucusu](https://discord.gg/sifa-sifa-1559121995957018624) üzerinden özel destek talebi oluşturulabilir. Başvurunun doğrulanması ve ilgili kaydın bulunabilmesi için Discord kullanıcı kimliği, ilgili sunucu ve talep edilen kayıt türü belirtilmelidir. Parola, token veya talep için gerekli olmayan hassas bilgiler paylaşılmamalıdır.

Sunucu ayarları, moderasyon kayıtları veya biletler gibi sunucuya ait veriler için başvurunun sunucu sahibi ya da yetkili bir görevli tarafından yapılması gerekebilir. Başvuru sırasında kişinin kimliği veya sunucu üzerindeki yetkisi doğrulanabilir. Bot’un Discord’a gönderdiği mesajların, dosyaların veya Discord tarafından tutulan kayıtların silinmesi için Discord ya da sunucu yöneticisinin ayrıca işlem yapması gerekebilir. Yasal saklama yükümlülüğü bulunan kayıtlar, bu yükümlülük devam ettiği sürece silinemeyebilir.

## 8. Çocuklara ilişkin bilgiler

Bot, Discord’un ve kullanıcının bulunduğu yerdeki mevzuatın gerektirdiği asgari yaşın altındaki kişilere yönelik değildir. Uygulanabilir yaş sınırını karşılamayan bir kişiye ait verinin işlendiği düşünülüyorsa destek sunucusu üzerinden bildirim yapılabilir.

## 9. Politika değişiklikleri

Bot’un özellikleri veya veri işleme biçimi değiştiğinde bu politika güncellenir. Güncel metin bu sayfada yayımlanır ve son güncelleme tarihi belgenin başında gösterilir. Kullanımdan önce güncel politikanın incelenmesi önerilir.

## 10. İletişim

Gizlilik soruları, erişim/düzeltme/silme talepleri veya güvenlik bildirimleri [Şifacı Destek Sunucusu](https://discord.gg/sifa-sifa-1559121995957018624) üzerinden özel destek talebi oluşturularak iletilebilir. Bu talepler herkese açık kanallarda paylaşılmamalıdır.

---

# English Version — Şifacı Bot Privacy Policy

**Effective and last updated: December 20, 2026**

## 1. Scope and contact

This policy covers data processed when you use features provided by Şifacı Bot on Discord. For privacy questions or data requests, open a private support ticket in the [Şifacı Support Server](https://discord.gg/sifa-sifa-1559121995957018624).

This policy describes data the Bot receives through the Discord API or generates to provide its features. Data Discord collects about your account and use of Discord is covered by [Discord’s Privacy Policy](https://discord.com/privacy).

## 2. Data processed

The Bot processes data required by the features you use. Depending on the feature, this may include:

- **Discord and server identifiers:** User, server, channel, and role IDs; interaction timestamps; and, when needed for a command, usernames, server nicknames, profile images, or account creation dates.
- **Command inputs and settings:** Command options, user or server language preferences, selected channels and roles, moderation and logging settings, invite-counter and ticket configuration, custom AutoMod keyword rules, customized join/leave announcement text, and other server settings.
- **Messages and user-submitted content:** Message content may be processed while a relevant feature is in use. This includes automated filters, AFK status and the reason entered by a user, ticket and appeal text, suggestions, reminders, quote-card generation, moderation actions, and message logs enabled by a server administrator. The Bot does not create a general-purpose archive of server chats.
- **Security checks:** Custom text entered into free-text fields is automatically checked while the relevant feature is used.
  - **Scope:** Free-text fields are checked for links/invites, sensitive-number patterns, and abuse indicators. Keyword/link checks do not apply to fields used to define AutoMod keyword rules; sensitive-number checks remain active. Commands that explicitly accept a media or image URL apply their own supported-source and format checks. Standalone IP addresses are not blocked. Checks may produce false positives and may not identify every violation.
  - **Technical records:** The Bot does not save rejected text in its database. To track a security event, the technical log records the finding code, event time, and user and, when available, server identifiers. The retention period for technical logs is described in Section 5.
  - **Critical-event notice:** For events classified as critical, a rate-limited private Discord notification may be sent to the Bot’s configured operator to review the event and, if warranted, manage Bot access manually. It contains the account’s Discord display name or username and user ID, server/channel names and IDs, command or form/field identifiers, finding category, and rule level. The submitted text, matched term, and sensitive number are not included. A filter match alone does not automatically restrict access.
- **Moderation records:** The type and reason for actions such as warnings, timeouts, kicks, and bans, along with the relevant user and moderator IDs and timestamps. These records may be visible to authorized staff in the relevant server.
- **Invite and membership records:** When an invite code and inviter can be matched, the inviter’s and joining member’s IDs, join and leave times, invite code, and account creation time. Members whose accounts are less than 30 days old may be marked as suspicious for review only; the label alone does not trigger an automatic punishment.
- **Tickets, suggestions, appeals, and reminders:** Text you submit while using the feature, its status, and related server, channel, and user IDs. Ticket conversations may also appear in the corresponding Discord ticket channel.
- **Levels, economy, and usage counts:** Level/XP, game, or economy records needed for those features. Server dashboard message, join, and leave totals are aggregated. For `/profil` and its user/message context menus, the Bot may read message history in server text channels it can access to count messages. It stores daily message counts, voice-channel time, and channel IDs associated with user and server IDs; it may also retain the last processed message ID per channel to resume the import. It does not store message text or attachments. App activity and emoji usage are not currently tracked.
- **Media and profile images:** A file uploaded for conversion, the technical details needed to process it, and the resulting file; and avatars or banners retrieved from Discord for profile or quote-image commands. Images are processed to produce and deliver the requested result; no permanent profile-image archive is created.
- **Technical logs:** Runtime and error logs may contain timestamps, error details, and limited technical context needed to investigate issues.

## 3. How data is used

Data is used only as necessary for the relevant feature, including to:

1. Provide commands and server features, show results in Discord, or send requested announcements.
2. Apply moderation, automated-filter, logging, and access settings selected by server administrators.
3. Maintain invite, ticket, suggestion, level, economy, and reminder features.
4. Convert a media file into the requested format and deliver the result through Discord.
5. Protect the service and keep it operating, prevent abuse, troubleshoot errors, and respond to deletion requests.
6. Display aggregated usage statistics for a server.

User data processed through the Bot is not sold or used for advertising. It is processed only to provide Bot features and maintain safe operation. User messages are not used to train general-purpose AI or machine-learning models.

## 4. Who may receive data

- **Discord:** Command responses, tickets, moderation records, logs, invite announcements, generated files, and critical safety alerts are transmitted through Discord. Critical safety alerts are sent as private messages only to the Bot’s configured operator account. People with permission to view a server channel may see content posted there.
- **VPS hosting provider:** The SQLite database, technical logs, and temporary files needed to run the Bot are stored on the server hosting the Bot. The hosting provider may have limited access to technical data while providing its infrastructure.
- **External information sources:** Currency information and free-game announcements may retrieve information from sources such as ExchangeRate.fun, Frankfurter, Epic Games Store, Steam, or GOG when those features are used. Discord user IDs and message content are not sent to those sources for these features.
- **Video and image sources:** For features that retrieve a video or an image/emoji from a URL supplied by a user, the Bot may send a request from its hosting server to the relevant platform or image host to obtain the requested file. Supported video sources may include YouTube, X, Instagram, Facebook, Reddit, TikTok, Vimeo, Dailymotion, Twitch, and Streamable. The source service may process the URL and standard network-request information under its own terms and privacy practices. The Bot does not separately send a Discord user ID with these requests; the URL and its parameters are sent as provided.
- **GitHub:** This policy is published on GitHub. GitHub may process technical information about visitors to the policy page under its own privacy policy. The Bot’s database is not sent to GitHub.
- **Legal requirements:** Data may be disclosed to competent authorities when required by applicable law.

Discord and hosting services may process data in countries other than your own. Their own terms and privacy policies also apply.

## 5. Retention and deletion

Retention depends on the type of data and whether it remains necessary for the feature:

- **Conversion files:** Temporary input and output files are deleted when a successful or failed conversion finishes. If the Bot or server stops unexpectedly, cleanup may be interrupted. Leftover temporary items are removed after they are more than 24 hours old, during the next scheduled cleanup, which normally runs every six hours. Cleanup may take longer if the Bot is offline or a file cannot be accessed.
- **Technical logs:** Log files more than 30 days old are queued for automatic cleanup.
- **AFK records:** A user’s AFK status, entered reason, and start time are deleted when the user’s next message is processed.
- **Bot access restrictions:** Through the controls in a critical safety alert, the Bot’s configured operator may manually restrict an account’s access to the Bot or remove the restriction later. This is not a ban from a Discord server. The record contains the affected user’s Discord ID, the operator’s ID, an internal reason code, and the action time. It remains in the local database until the operator removes it or the relevant database is deleted. No restriction is applied automatically.
- **Aggregated statistics:** Server-level message, join, and leave counts are kept for a rolling period of up to approximately 370 days. Member activity counters used by `/profil` are retained in the local SQLite database while the feature operates to support all-time statistics. When the command is first used, message counts may be backfilled from channel history accessible to the Bot. Records include counts and channel IDs, not message text or attachments. A data request can be submitted through the support server.
- **Reminders:** Pending reminders are kept until they are delivered or canceled. Delivered, canceled, or failed reminders are deleted after 90 days.
- **Tickets:** The default retention period for closed tickets is five days. Server staff who manage the settings can choose a period of 1–30 days or save a ticket for longer. Ticket channels remain subject to the server’s Discord permissions.
- **Moderation, invite, appeal, suggestion, level/economy records, and server settings:** There is no single automatic deletion period for these records. They may be kept while the relevant feature is active and the records remain necessary; server staff can delete or reset records in some features. To request deletion, use the support channel described in Section 10.

When data is no longer needed for the Bot’s stated features or a valid deletion request is received, the relevant API Data will be deleted without undue delay unless the law requires it to be retained. Removing the Bot from a server does not automatically delete every record from the local database immediately; you can submit a deletion request through the support server after removal. If the Bot service ends entirely, API Data will be deleted except for records that must be kept by law.

## 6. Privacy and security measures

The database and working files are stored on the server hosting the Bot, and access is limited to accounts needed to provide the service. The SQLite database is not encrypted at the application level. Any encryption at rest depends on the VPS provider and operating-system disk configuration and is not verified by the Bot. Other technical and administrative measures are used to reduce the risk of unauthorized access, loss, or disclosure. No internet-based system can guarantee absolute security. If unauthorized access occurs, steps will be taken to address its effects and any required notices to Discord or users will be made under applicable law and the Discord Developer Terms.

## 7. Your requests and rights

Where applicable data-protection law provides these rights, requests may be made to access, correct, or delete personal data, restrict its processing, or object to processing. Submit a private support ticket in the [Şifacı Support Server](https://discord.gg/sifa-sifa-1559121995957018624). To verify the request and locate the relevant record, include the Discord user ID, relevant server, and record type. Do not provide passwords, tokens, or sensitive information that is not needed for the request.

Requests concerning server settings, moderation records, or tickets may need to be submitted by the server owner or an authorized staff member. The requester’s identity or authority within the server may be verified. Removing messages or files already sent to Discord, or records controlled by Discord, may require action by Discord or a server administrator. Records subject to a legal retention obligation may not be deleted while that obligation applies.

## 8. Children

The Bot is not directed to people below the minimum age required by Discord or applicable local law. Suspected processing of data belonging to a person below the applicable minimum age may be reported through the support server.

## 9. Changes to this policy

This policy will be updated when the Bot’s features or data practices change. The current version and its last-updated date will be published on this page. Users are encouraged to review the current policy before using the Bot.

## 10. Contact

Privacy questions, access/correction/deletion requests, and security reports may be submitted through a private ticket in the [Şifacı Support Server](https://discord.gg/sifa-sifa-1559121995957018624). Such requests should not be posted in public channels.
