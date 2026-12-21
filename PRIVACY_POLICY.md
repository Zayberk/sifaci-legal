# Şifacı Bot Gizlilik Politikası

**Yürürlük ve son güncelleme: 21 Aralık 2026**

## 1. Kapsam ve iletişim

Bu politika, Şifacı Bot’un (“Bot”) Discord üzerinden sunduğu özellikler sırasında işlediği verileri açıklar. Bot, özellikleri sağlamak ve güvenli biçimde çalıştırmak için gerekli verileri işler; genel amaçlı bir sohbet arşivi oluşturmaz. Discord’un hesabınız ve Discord’u kullanımınız hakkında işlediği veriler [Discord Gizlilik Politikası](https://discord.com/privacy) kapsamındadır.

Gizlilik soruları ve veri talepleri için [Şifacı Destek Sunucusu](https://discord.gg/sifa-sifa-1559121995957018624) üzerinden özel destek talebi oluşturabilirsiniz.

## 2. İşlenen veriler ve kullanım amaçları

İşlenen veri, kullandığınız özelliğe bağlıdır:

- **Discord kimlikleri ve etkileşimler:** Kullanıcı, sunucu, kanal ve rol kimlikleri; komut/etkileşim zamanı ve gerektiğinde kullanıcı adı, sunucu takma adı, profil görseli veya hesabın açılış tarihi. Komutları yanıtlamak, ayarları uygulamak ve özellikleri sunmak için kullanılır.
- **Komutlar, ayarlar ve kullanıcı içeriği:** Komut seçenekleri; dil, kanal ve rol tercihleri; sunucu ayarları; özelleştirilebilir metinler; bilet, itiraz, öneri, hatırlatma ve ilgili özelliklere gönderilen içerik. Mesaj içeriği yalnızca ilgili özellik çalışırken işlenir. Bot genel sohbet geçmişini arşivlemez.
- **Moderasyon, günlük ve otomatik filtre verileri:** Sunucu yöneticilerinin açtığı özelliklere bağlı olarak işlem türü, neden, ilgili kullanıcı/yetkili kimlikleri ve zaman; filtre ayarları ve ilgili mesaj içeriği. Sunucu yetkilileri, seçilen kayıt kanalındaki mesajları görebilir.
- **Güvenlik denetimi:** Özelleştirilebilir serbest metinler; bağlantı/davet, hassas numara biçimleri ve kötüye kullanım göstergeleri bakımından otomatik denetlenebilir. Eşleşme yanlış olabilir. Reddedilen metin Bot veritabanına kaydedilmez. Kritik eşleşmede işletmeciye gönderilen özel Discord bildirimi; kullanıcı, sunucu ve kanal kimlik/adlarını, form ve alanı, eşleşme türünü ve kural seviyesini içerebilir; gönderilen metni, eşleşen ifadeyi veya hassas değeri içermez. Yalnızca kritik eşleşme nedeniyle otomatik erişim engeli uygulanmaz.
- **Kritik güvenlik eşleşmelerinin incelenmesi:** Gerekli hâllerde, eşleşen gönderim içeriğine yalnızca hizmetin kısıtlı işletim ortamında yetkili işletmeci tarafından erişilebilir. Bu içerik Discord bildirimlerine, uygulama veritabanına veya teknik günlük dosyalarına dahil edilmez. İşletim ortamına erişimin yönetimi Bot’u çalıştıran kişiye aittir.
- **Davet ve katılım:** Davet kodu güvenilir biçimde eşleştirilebildiğinde davet eden ve katılan kullanıcı kimlikleri, katılım/ayrılma zamanı, kod ve hesap açılış zamanı. Hesabı 30 günden yeni üyeler inceleme amacıyla işaretlenebilir; bu işaret tek başına otomatik yaptırım doğurmaz.
- **Üye etkinliği ve profil istatistikleri:** `/profil` özelliği, Bot’un erişebildiği sunucu metin kanallarındaki mesaj geçmişini sayım amacıyla tarayabilir. Kullanıcı ve sunucuyla ilişkilendirilmiş günlük mesaj sayısı, ses süresi ve kanal kimlikleri; geçmiş taramasını sürdürebilmek için kanal başına son işlenen mesaj kimliği tutulabilir. Mesaj metni ve ekleri kaydedilmez. Uygulama etkinliği ve emoji kullanımı şu anda izlenmez.
- **Bilet, hatırlatma, seviye ve ekonomi kayıtları:** İlgili özelliklerin çalışması için gereken içerik, durum, sayaç ve kullanıcı/sunucu/kanal kimlikleri.
- **Medya ve profil görselleri:** Dönüştürme için yüklenen dosya ve oluşturulan çıktı geçici olarak işlenir. Profil veya alıntı kartı özelliklerinde Discord’dan istenen profil görseli/afiş, yalnızca sonucu oluşturmak için alınır; kalıcı görsel arşivi oluşturulmaz.
- **Teknik günlükler:** Çalışma ve hata kayıtlarında zaman, hata ayrıntıları ve sınırlı teknik bağlam bulunabilir. Güvenlik filtresi günlüklerine eşleşme kodu, zaman ve ilgili kullanıcı/sunucu kimlikleri yazılabilir; gönderilen metin veya hassas değer yazılmaz.

### Ayrıcalıklı Gateway intentlerinin kullanımı

- **Server Members (`GuildMembers`):** Üye katılma, ayrılma ve güncelleme olaylarını alarak giriş/çıkış duyurularını, davet eşleştirmesini ve sunucu üye günlüklerini destekler. Bazı sunucu paneli istatistiklerinde güncel üye listesi geçici olarak alınarak insan üye/bot sayısı hesaplanır ve geçmiş katılım sayaçları eşleştirilir; bu işlem üye listesi arşivi oluşturmaz.
- **Message Content:** Bot, sunucu mesajlarından içerik alanlarını mesaj tabanlı spam/flood ve büyük harf kontrolleri için alıp işleyebilir. Sunucu yöneticisi mesaj düzenleme/silme günlüğünü açtığında, bu kayıtlardaki ilgili içerik de işlenebilir. İçerik, bu özelliklerin çalışması için gerektiğinde kullanılır; genel sohbet arşivi oluşturulmaz.
- **Presence (`GuildPresences`):** Bot bu intenti istemez; kullanıcıların çevrimiçi durumu veya etkinlik bilgisi için erişim kullanmaz.

Bu intentler, gerekli Discord olay ve veri alanlarının alınmasını sağlar; kendi başlarına kalıcı bir sohbet kaydı oluşturmaz.

## 3. Paylaşım ve üçüncü taraflar

Veriler aşağıdaki durumlarda ilgili hizmetlere iletilebilir:

- **Discord:** Komut yanıtları, duyurular, biletler, moderasyon kayıtları ve oluşturulan medya Discord’a gönderilebilir. Kanalı görebilen kişiler oradaki Bot mesajlarını görebilir. Kritik güvenlik bildirimi yalnızca Bot işletmecisinin Discord hesabına özel mesaj olarak gönderilir ve gönderilen metni içermez.
- **Barındırma altyapısı:** Bot’un veritabanı, teknik dosyaları ve geçici medya dosyaları Bot’un çalıştığı sunucuda tutulur. Sunucu sağlayıcısı altyapıyı işletirken teknik verilere erişebilir.
- **Harici kaynaklar:** Bir özellik dış kaynaktan bilgi veya medya istediğinde Bot ilgili kaynağa istek gönderebilir. Kullanıcının sağladığı medya bağlantısı, dosyayı almak için bağlantının bulunduğu hizmete iletilir. Bu hizmetlerin kendi gizlilik koşulları geçerlidir.
- **Yasal zorunluluk:** Yürürlükteki hukuk gerektirirse gerekli veriler yetkili mercilere açıklanabilir.

Bot verileri satmaz, reklam amacıyla kullanmaz ve kullanıcı mesajlarını genel amaçlı yapay zekâ modeli eğitimi için kullanmaz. Discord ve barındırma sağlayıcıları verileri kendi politikalarına göre, farklı ülkelerde işleyebilir.

## 4. Saklama ve silme

Veriler, ilgili özellik için gerekli olduğu süre boyunca saklanır. Uygulanan belirli süreler şunlardır:

- **Dönüştürme dosyaları:** Başarılı veya başarısız işlem tamamlandığında girdi ve çıktı dosyaları silinir. Beklenmedik kapanmada kalan geçici öğeler, Bot çalışıyorsa ve erişilebiliyorsa, 24 saatten eski olduklarında planlı temizliğin sonraki turunda kaldırılır.
- **Teknik günlükler:** 30 günden eski günlük dosyaları otomatik temizliğe alınır.
- **AFK kayıtları:** Kullanıcının sonraki mesajı işlendiğinde AFK durumu ve nedeni silinir.
- **Hatırlatmalar:** Bekleyen kayıtlar teslim veya iptale kadar tutulur; teslim edilmiş, iptal edilmiş ve başarısız kayıtlar 90 gün sonra silinir.
- **Kapatılan biletler:** Varsayılan süre 5 gündür. Sunucu ayarını yöneten yetkililer süreyi 1–30 gün arasında belirleyebilir veya kaydı daha uzun süre tutabilir.
- **Sunucu sayaçları:** Toplu mesaj/katılım/ayrılma sayaçları yaklaşık 370 günlük dönem için tutulur.
- **Profil etkinliği:** Üye bazındaki sayaçlar, tüm zamanlar istatistiğini sağlayabilmek için özellik etkin olduğu sürece tutulabilir. Bu sayaçlarda mesaj metni veya ekleri bulunmaz.
- **Diğer sunucu kayıtları:** Moderasyon, davet, seviye/ekonomi ve ayar kayıtları için ortak bir otomatik silme süresi yoktur; ilgili özellik için gerekli oldukları sürece saklanabilir ve bazıları sunucu yetkililerince silinebilir veya sıfırlanabilir.

Bot’un sunucudan kaldırılması yerel veritabanındaki kayıtları kendiliğinden hemen silmeyebilir. Silme talepleri destek sunucusundaki özel talep üzerinden iletilebilir. Discord’a gönderilmiş mesajların veya Discord’un kendi kayıtlarının silinmesi için ayrıca Discord ya da sunucu yöneticisinin işlem yapması gerekebilir.

## 5. Güvenlik

Bot’un SQLite veritabanı uygulama düzeyinde SQLCipher ile şifrelenir. Şifreleme parolası veritabanı dosyasından ayrı olarak işletim sistemi kullanıcı ortamında tutulur. Bot’un çalışma hesabına ve dosyalarına erişim, hizmeti yürütmek için gereken hesaplarla sınırlandırılır. Bu önlemler riski azaltır ancak her türlü yetkisiz erişimi veya veri kaybını önleyeceği garanti edilemez.

## 6. Talepler ve politika değişiklikleri

Uygulanabilir mevzuat kapsamında verilerinize erişme, yanlış bilgileri düzeltme veya silme talebinde bulunabilirsiniz. Başvuru için destek sunucusunda özel talep açın; ilgili Discord kullanıcı kimliğini, sunucuyu ve kayıt türünü belirtin. Sunucuya ait ayarlar, moderasyon kayıtları ve biletler için başvurunun sunucu sahibi veya yetkili bir görevli tarafından yapılması gerekebilir. Doğrulama ve yürürlükteki saklama yükümlülükleri uygulanır.

Bot’un özellikleri veya veri işleme biçimi değişirse politika güncellenir; güncel tarih bu sayfanın başında gösterilir.

---

# Şifacı Bot Privacy Policy

**Effective and last updated: December 21, 2026**

## 1. Scope and contact

This policy describes data processed when you use features provided by Şifacı Bot (the “Bot”) on Discord. The Bot processes data needed to provide its features and operate safely; it does not create a general-purpose chat archive. Data Discord processes about your account and use of Discord is covered by [Discord’s Privacy Policy](https://discord.com/privacy).

For privacy questions or data requests, open a private ticket in the [Şifacı Support Server](https://discord.gg/sifa-sifa-1559121995957018624).

## 2. Data processed and purposes

The data processed depends on the feature you use:

- **Discord identifiers and interactions:** User, server, channel, and role IDs; command/interaction times; and, when needed, usernames, server nicknames, profile images, or account creation dates. These support commands, settings, and Bot features.
- **Commands, settings, and user content:** Command options; language, channel, and role choices; server settings; customized text; and content submitted through tickets, appeals, suggestions, reminders, and related features. Message content is processed only while a relevant feature is in use. The Bot does not archive general server chat.
- **Moderation, logs, and automated filters:** Depending on server settings, action type and reason, relevant user/moderator IDs and timestamps, filter settings, and related message content. Server staff may see records posted in a selected logging channel.
- **Safety checks:** Custom free-text input may be checked for links/invites, sensitive-number patterns, and abuse indicators. A match may be incorrect. Rejected text is not saved in the Bot database. A private Discord notice to the operator for a critical match may include the user, server, and channel names/IDs, form and field, finding category, and rule level; it does not include the submitted text, matched phrase, or sensitive value. A critical match alone does not automatically block access.
- **Review of critical safety matches:** Where necessary, the matched submission may be accessed only by the authorized operator within the service’s restricted operating environment. This content is not included in Discord notices, the application database, or technical log files. The person operating the Bot is responsible for managing access to that environment.
- **Invites and membership:** When an invite code can be matched reliably, the inviter’s and joining member’s IDs, join/leave times, invite code, and account creation time. Accounts less than 30 days old may be flagged for review; the flag alone does not cause an automatic penalty.
- **Member activity and profile statistics:** The `/profil` feature may scan message history in server text channels accessible to the Bot to count messages. Daily message counts, voice time, and channel IDs associated with a user and server may be stored; the last processed message ID per channel may be kept to resume history processing. Message text and attachments are not saved. App activity and emoji usage are not currently tracked.
- **Tickets, reminders, levels, and economy:** Content, status, counters, and user/server/channel IDs needed to operate the relevant feature.
- **Media and profile images:** Uploaded conversion files and generated outputs are processed temporarily. Avatars or banners retrieved from Discord for profile or quote-card features are used to create the requested result; no permanent image archive is created.
- **Technical logs:** Runtime and error logs may contain timestamps, error details, and limited technical context. Safety-filter logs may contain a finding code, time, and relevant user/server IDs, but not submitted text or sensitive values.

### Use of privileged Gateway intents

- **Server Members (`GuildMembers`):** Receives member-join, member-leave, and member-update events to support join/leave announcements, invite matching, and server member logs. For some server dashboard statistics, the current member list is temporarily fetched to calculate human-member/bot counts and reconcile historical join totals; this does not create a member-list archive.
- **Message Content:** The Bot may receive and process message-content fields from server messages for message-based spam/flood and excessive-capitalization checks. When a server administrator enables message edit/delete logging, the relevant content in those records may also be processed. Content is used as needed for these features; the Bot does not create a general chat archive.
- **Presence (`GuildPresences`):** The Bot does not request this intent or use access to users’ online status or activity information.

These intents enable receipt of the necessary Discord events and data fields; they do not, by themselves, create a permanent chat record.

## 3. Sharing and third parties

Data may be sent to the following services when needed:

- **Discord:** Command responses, announcements, tickets, moderation records, and generated media may be sent through Discord. People who can view a channel can see Bot messages posted there. Critical safety notices are sent as private messages only to the Bot operator’s Discord account and do not contain submitted text.
- **Hosting infrastructure:** The database, technical files, and temporary media files are held on the server where the Bot runs. The hosting provider may access technical data as needed to operate its infrastructure.
- **External sources:** When a feature requests information or media from an external source, the Bot may send a request to that source. A media link provided by a user is sent to the service hosting the file so it can be retrieved. Those services’ own privacy terms apply.
- **Legal requirements:** Data may be disclosed to competent authorities when required by applicable law.

The Bot does not sell data or use it for advertising, and user messages are not used to train general-purpose AI models. Discord and hosting providers may process data in other countries under their own policies.

## 4. Retention and deletion

Data is retained for as long as it is needed for the relevant feature. The following periods apply:

- **Conversion files:** Input and output files are deleted when a successful or failed operation finishes. If the Bot stops unexpectedly, leftover temporary items are removed after they are more than 24 hours old during the next scheduled cleanup, provided the Bot is running and the files are accessible.
- **Technical logs:** Log files older than 30 days are queued for automatic cleanup.
- **AFK records:** AFK status and reason are deleted when the user’s next message is processed.
- **Reminders:** Pending records remain until delivery or cancellation; delivered, canceled, and failed records are deleted after 90 days.
- **Closed tickets:** The default retention period is five days. Server staff who manage the settings may choose 1–30 days or retain a record for longer.
- **Server counters:** Aggregated message, join, and leave counters are retained for a period of approximately 370 days.
- **Profile activity:** Member-level counters may be retained while the feature operates to support all-time statistics. They do not contain message text or attachments.
- **Other server records:** There is no single automatic deletion period for moderation, invite, level/economy, and settings records. They may be kept while needed for the relevant feature; server staff can delete or reset some records.

Removing the Bot from a server may not immediately delete records from its local database. Deletion requests can be submitted through a private support ticket. Deleting messages sent to Discord or records held by Discord may also require action by Discord or a server administrator.

## 5. Security

The Bot’s SQLite database is encrypted at the application level with SQLCipher. The encryption password is kept separately from the database file in the operating-system user environment. Access to the Bot’s running account and files is limited to accounts needed to operate the service. These measures reduce risk but cannot guarantee prevention of all unauthorized access or data loss.

## 6. Requests and policy changes

Where applicable law provides, you may request access to your data, correction of inaccurate data, or deletion. Open a private ticket in the support server and identify the relevant Discord user ID, server, and record type. Requests concerning server settings, moderation records, or tickets may need to come from the server owner or an authorized staff member. Verification and applicable retention obligations may apply.

This policy will be updated when the Bot’s features or data practices change. The current date is shown at the top of this page.
