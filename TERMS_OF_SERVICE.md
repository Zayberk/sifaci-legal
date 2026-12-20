# Şifacı Bot Hizmet Koşulları

**Yürürlük ve son güncelleme tarihi: 20 Aralık 2026**

## 1. Kapsam ve Discord koşulları

Bu Hizmet Koşulları, Discord üzerinden sunulan **Şifacı Bot** hizmetinin (“Bot”) kullanımını düzenler. Bot, Discord Inc. tarafından işletilmez, desteklenmez veya onaylanmış sayılmaz.

Bot’un bir sunucuya eklenmesi, Bot ile etkileşim kurulması veya özelliklerinin kullanılması bu koşulların kabul edildiği anlamına gelir. [Discord Kullanım Koşulları](https://discord.com/terms), [Topluluk Kuralları](https://discord.com/guidelines), [Geliştirici Koşulları](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) ve [Geliştirici Politikası](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy) da geçerlidir. Bu metinler arasında çelişki olması hâlinde Discord’un koşulları ve yürürlükteki zorunlu hukuk hükümleri önceliklidir.

## 2. Tanımlar

- **Bot:** Şifacı adıyla Discord üzerinde çalışan uygulama ve sunduğu komutlar, menüler ve diğer özellikler.
- **Kullanıcı içeriği:** Kullanıcıların Bot’a ilettiği komut girdileri, mesajlar, dosyalar, biletler, öneriler ve diğer içerikler.
- **Sunucu yöneticisi:** Discord sunucusunda Bot’u ekleme, yapılandırma veya yönetme yetkisi olan kişi.
- **Hizmet sağlayıcı:** Bot’un çalışması için kullanılan Discord, VPS barındırma hizmeti ve ilgili özelliklerde başvurulan harici bilgi kaynakları.

## 3. Uygun kullanım

Kullanıcıların serbest metin girişleri, ilgili özellik çalışırken bağlantı ve davet bağlantıları, hassas numara biçimleri ve kötüye kullanım göstergeleri bakımından otomatik olarak kontrol edilebilir. Otomatik filtre kelime kurallarının tanımlandığı alanlarda kelime/bağlantı kontrolü uygulanmaz; hassas numara kontrolü devam eder. Video, görsel veya emoji kaynağı olarak bağlantı isteyen komutlar, bağlantıyı kendi desteklenen kaynak ve biçim kontrolleriyle değerlendirir. Tek başına girilen IP adresleri engellenmez. Kontroller yanlış eşleşme yapabilir ve her ihlali belirleyemeyebilir. Reddedilen giriş metni Bot veritabanına kaydedilmez; güvenlik olayını izlemek üzere teknik günlüğe eşleşme kodu, olay zamanı ve kullanıcı ile varsa sunucu kimlikleri yazılabilir. Kritik sınıfta değerlendirilen olaylar için Bot’un yapılandırılmış işletmecisine, yalnızca olayın incelenmesi ve gerekirse Bot erişiminin elle yönetilmesi amacıyla sınırlı sıklıkta özel Discord bildirimi gönderilebilir. Bildirim içeriği ve saklama ayrıntıları [Gizlilik Politikası](PRIVACY_POLICY.md) kapsamında açıklanır. Filtreyi aşmaya veya kötüye kullanmaya yönelik girişimlerde bulunulmamalıdır.

Bot kullanımında Discord kurallarına, yürürlükteki yasalara ve üçüncü kişilerin haklarına uyulmalıdır. Bot; dolandırıcılık, taciz, spam, yetkisiz erişim, güvenlik önlemlerini aşma, hizmeti bozma veya yasa dışı faaliyetler amacıyla kullanılamaz. Bot’un çalışmasına müdahale edilemez, API sınırları aşılamaz ve başka kullanıcıların verilerine yetkisiz erişim girişiminde bulunulamaz.

Bot’a yalnızca paylaşma ve işlenmesine izin verme hakkı bulunan içerikler gönderilmelidir. Medya dönüştürme özelliklerine zararlı yazılım, zararlı çalıştırılabilir içerik veya üçüncü kişilerin haklarını ihlal eden dosyalar yüklenmemelidir. Dosya biçimi ve medya kontrolleri riski azaltmaya yardımcı olur; tüm zararlı içeriklerin tespit edileceği garanti edilmez.

Bot, Discord parolası, kullanıcı erişim anahtarı veya Discord hesabına ait giriş bilgilerini talep etmez. Bu tür bilgiler Bot’a veya destek taleplerine iletilmemelidir.

## 4. Özellikler ve sunucu yönetimi

Bot; sunucu yönetimi ve moderasyon, otomatik filtreler, günlük kayıtları, bilet, rol seçimi, giriş/çıkış duyuruları, davet takibi, seviye ve ekonomi, hatırlatma, öneri, profil/alıntı görselleri ve medya dönüştürme gibi özellikler sunabilir. Özellikler sunucu yöneticisinin seçimine, Bot’a verilen izinlere, Discord API’sine ve teknik kullanılabilirliğe bağlıdır. Özellikler önceden bildirim yapılmaksızın değiştirilebilir, geçici olarak kapatılabilir veya sonlandırılabilir.

Sunucu yöneticileri Bot’un izinlerini, rol sırasını, kanal görünürlüğünü ve özellik ayarlarını yönetir. Bir sunucuda moderasyon, otomatik işlem, bilet veya günlük kaydı açıldığında ilgili işlemler sunucu ayarlarına göre yürütülebilir. Sunucu yöneticileri bu ayarları ve Bot’un oluşturduğu mesajların kimlerce görülebileceğini kontrol etmekle sorumludur.

Davet sayacı yalnızca etkinleştirildikten sonra Bot’un gözlemleyebildiği ve güvenilir biçimde eşleştirebildiği katılımları kaydedebilir. Hesabı 30 günden yeni üyeler için gösterilen “şüpheli” etiketi yalnızca inceleme uyarısıdır; bu etiket tek başına otomatik yaptırım uygulanmasına neden olmaz.

## 5. Kullanıcı içerikleri ve izin

Kullanıcı içeriğinin mülkiyeti kullanıcıda kalır. Bot kullanımı kapsamında gönderilen içerik; talep edilen özelliği sağlamak, sonucu oluşturup Discord üzerinden iletmek ve ilgili güvenlik/işleyiş kayıtlarını tutmak için gerekli olduğu ölçüde işlenebilir. Özellik gerektirdiğinde bu işlem, içeriğin Discord üzerinden iletilmesini kapsar; içeriğin satılması veya ilgisiz amaçlarla kullanılması anlamına gelmez. Video, görsel veya emoji işlemlerinde kullanılan bağlantı, dosyayı almak amacıyla ilgili kaynak hizmete iletilebilir; yalnızca herkese açık ve paylaşımına izin verilen bağlantılar kullanılmalı, URL’lere parola veya erişim anahtarı eklenmemelidir. Veri işleme uygulamaları [Gizlilik Politikası](PRIVACY_POLICY.md) içinde açıklanır.

Kullanıcı, gönderdiği içeriğin hukuka uygun olmasından, paylaşım hakkına sahip olmasından ve üçüncü kişilerin fikrî mülkiyet, gizlilik ve kişilik haklarını ihlal etmemesinden sorumludur. Bot’a hassas kişisel, sağlık, finans veya ödeme bilgileri gönderilmemelidir.

## 6. Yasa dışı kullanım, hizmet sınırları ve sorumluluk reddi

### Yasa dışı veya kurallara aykırı kullanım

Bot’un bir özelliğinin bulunması, o özelliğin yasa dışı veya Discord kurallarına aykırı amaçlarla kullanılmasına izin vermez ya da böyle bir kullanımı onayladığı anlamına gelmez. Bot’u kullanan kişi; komutları, yüklediği dosyaları, gönderdiği içeriği ve yaptığı işlemleri hukuka, Discord’un koşul ve kurallarına ve üçüncü kişilerin haklarına uygun kullanmaktan sorumludur. Bot hizmetinin sunulması, kullanıcıların içerik veya eylemlerinin onaylandığı anlamına gelmez. Yürürlükteki hukukun izin verdiği ölçüde, kullanıcıların kendi hukuka aykırı kullanımından Bot hizmetinin sağlayıcısı sorumlu değildir.

Bot, kullanıcıların gönderdiği her içeriği veya yaptığı her işlemi önceden incelemez ve bunların hukuka uygun olduğunu garanti etmez. Bir ihlal bildirimi destek sunucusuna iletilebilir; ihlal veya güvenlik riski tespit edilirse ilgili özellik ya da erişim sınırlandırılabilir. Bu bölüm, yürürlükteki zorunlu hukuk uyarınca sınırlandırılamayan sorumlulukları ortadan kaldırmaz.

### Hizmetin niteliği

Bot, mevcut olduğu ölçüde ve **“olduğu gibi”** sunulur. Kesintisiz veya hatasız çalışma, verilerin her durumda kurtarılabilmesi, moderasyon kararlarının doğruluğu ya da her davetin kesin biçimde eşleştirilmesi garanti edilmez. Discord API’si, internet bağlantısı, VPS barındırması, üçüncü taraf kaynaklar, sunucu izinleri ve kullanıcı cihazları hizmeti etkileyebilir.

Bot’un moderasyon ve güvenlik araçları yardımcı araçlardır; sunucu yöneticisinin değerlendirmesinin yerine geçmez. Hesap yaşı veya davet bilgisi tek başına bir kişinin kötü niyetli olduğunu kanıtlamaz. Bot tıbbi, hukuki, finansal veya profesyonel güvenlik danışmanlığı sunmaz.

Yürürlükteki zorunlu hukukun izin verdiği ölçüde, Bot hizmetinin sağlayıcısı hizmet kesintisi, veri kaybı, kullanıcı veya sunucu yöneticisinin ayarları, üçüncü taraf hizmetlerinin davranışı ya da dolaylı zararlardan sorumlu tutulamaz. Bu hüküm, yasalar uyarınca sınırlandırılamayan hak ve sorumlulukları ortadan kaldırmaz.

## 7. Erişimin kısıtlanması ve sona ermesi

Kritik bir güvenlik bildiriminin ardından Bot’un yapılandırılmış işletmecisi, bir hesabın Bot’a erişimini elle kısıtlayabilir veya sonradan yeniden açabilir. Bu işlem herhangi bir Discord sunucusunda yasaklama oluşturmaz; yalnızca filtre eşleşmesine dayanarak otomatik erişim kısıtlaması uygulanmaz.

Bu koşulları veya Discord kurallarını ihlal eden, Bot’un güvenliğini ya da çalışmasını tehlikeye atan kullanımlar için erişim sınırlandırılabilir. Bot’un hizmeti veya herhangi bir özelliği teknik, güvenlik, yasal ya da operasyonel nedenlerle durdurulabilir. Hizmet sona erdiğinde API verileri yürürlükteki Discord Geliştirici Koşulları ve gizlilik mevzuatı uyarınca silinir; yasal olarak tutulması gereken kayıtlar bu kapsamın dışındadır.

## 8. Değişiklikler

Koşullar güncellendiğinde yeni sürüm bu sayfada yayımlanır ve güncelleme tarihi değiştirilir. Değişiklik yürürlüğe girdikten sonra Bot kullanımının sürdürülmesi, yürürlükteki koşulların kabul edildiği anlamına gelir. Koşulları kabul etmeyen kullanıcılar Bot kullanımını sonlandırabilir ve sunucu yöneticisinden Bot’u kaldırmasını talep edebilir.

## 9. İletişim

Bu koşullar, Bot’un işleyişi veya olası bir ihlal bildirimi hakkında iletişim için [Şifacı Destek Sunucusu](https://discord.gg/sifa-sifa-1559121995957018624) üzerinden özel destek talebi oluşturulabilir. Gizlilik ve veri silme talepleri de aynı kanal üzerinden iletilebilir. Bu talepler herkese açık kanallarda paylaşılmamalıdır.

---

# English Version — Şifacı Bot Terms of Service

**Effective and last updated: December 20, 2026**

## 1. Scope and Discord terms

These Terms of Service govern the use of **Şifacı Bot** (the “Bot”), a service provided through Discord. The Bot is not operated, supported, or endorsed by Discord Inc.

By adding the Bot to a server, interacting with it, or using its features, you agree to these terms. The [Discord Terms of Service](https://discord.com/terms), [Community Guidelines](https://discord.com/guidelines), [Developer Terms of Service](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service), and [Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy) also apply. If these documents conflict, Discord’s terms and mandatory applicable law take precedence.

## 2. Definitions

- **Bot:** The application operating under the Şifacı name on Discord, including its commands, menus, and other features.
- **User Content:** Commands, messages, files, tickets, suggestions, and other content you submit to the Bot.
- **Server Administrator:** A person authorized to add, configure, or manage the Bot in a Discord server.
- **Service Provider:** Discord, the VPS hosting provider used to run the Bot, and external information sources used by certain features.

## 3. Acceptable use

Customizable text and form submissions may be automatically checked for links/invites, sensitive-number patterns, and abuse indicators. Fields used to define direct AutoMod keyword rules are exempt from keyword/link filtering, but remain subject to sensitive-number checks. Commands that expressly accept a media or image URL apply their own supported-source and format checks. Standalone IP addresses are not blocked by the free-text filter. Checks can produce false positives and are not guaranteed to detect every violation. Limited incident information may be sent to the Bot’s configured operator for a critical match; the submitted text and sensitive value are not included. You may not try to evade or abuse these checks.

You must comply with Discord’s rules, applicable laws, and the rights of others when using the Bot. You may not use it for fraud, harassment, spam, unauthorized access, bypassing security measures, disrupting a service, or illegal activity. You may not interfere with the Bot, evade API limits, or attempt to access another user’s data without authorization.

Submit only content that you have the right to share and that may lawfully be processed. You may not upload malware, malicious executable content, or files that violate another person’s rights to the media-conversion features. File-format and media checks help reduce risk, but do not guarantee that every malicious item will be detected.

The Bot will not ask for your Discord password, user access token, or Discord account login credentials. Do not send such information to the Bot or in a support request.

## 4. Features and server administration

The Bot may provide server management and moderation, automated filters, logs, tickets, role selection, join/leave announcements, invite tracking, levels and economy, reminders, suggestions, profile/quote images, media conversion, and other features. Availability depends on the choices made by server administrators, permissions granted to the Bot, the Discord API, and technical conditions. Features may be changed, temporarily disabled, or discontinued without prior notice.

Server administrators manage the Bot’s permissions, role hierarchy, channel visibility, and feature settings. If moderation, automated actions, tickets, or logging are enabled in a server, the related actions may run according to that server’s settings. Administrators are responsible for those settings and for controlling who can see messages created by the Bot.

Invite tracking records only joins observed after it is enabled and reliably matched by the Bot. The “suspicious” label shown for accounts less than 30 days old is for review only; that label alone does not trigger an automatic punishment.

## 5. User Content and permission

You retain ownership of your User Content. By using the Bot, you agree that your submitted content may be processed only to provide the feature you requested, generate and deliver its result through Discord, and maintain related safety and operational records. Where a feature requires it, this processing includes sending the content to Discord. A URL used to retrieve a video, image, or emoji may be sent to the relevant source service to obtain the requested file; use only public URLs that you are authorized to share, and do not include passwords or access tokens in a URL. This does not permit the sale of your content or use for unrelated purposes. The [Privacy Policy](PRIVACY_POLICY.md) explains how data is processed.

You are responsible for ensuring that your content is lawful, that you have the right to share it, and that it does not violate another person’s intellectual-property, privacy, or personal rights. Do not send sensitive personal, health, financial, or payment information to the Bot.

## 6. Illegal use, service limitations, and disclaimer

### Illegal or rule-violating use

The availability of a Bot feature does not permit or endorse using it for an illegal purpose or in violation of Discord’s rules. You are responsible for using commands, uploaded files, submitted content, and actions in compliance with the law, Discord’s terms and rules, and the rights of others. Providing the Bot does not mean that user content or actions are approved. To the extent permitted by applicable law, the party providing the Bot service is not responsible for a user’s own unlawful use of the Bot.

The Bot does not pre-screen every item of user-submitted content or every action, and does not guarantee that they are lawful. You may report a suspected violation through the support server. If a violation or security risk is identified, access to the relevant feature or the Bot may be restricted. Nothing in this section excludes liability that cannot be excluded under mandatory applicable law.

### Nature of the service

The Bot is provided **“as is”** and as available. Continuous or error-free operation, recovery of data in every circumstance, the accuracy of moderation decisions, and reliable matching of every invite are not guaranteed. The Discord API, internet connection, VPS hosting, third-party sources, server permissions, and user devices may affect the service.

The Bot’s moderation and safety tools are aids and do not replace a server administrator’s judgment. Account age or invite information alone does not prove that someone has malicious intent. The Bot does not provide medical, legal, financial, or professional security advice.

To the extent permitted by mandatory applicable law, the party providing the Bot service is not liable for service interruptions, data loss, settings chosen by a user or server administrator, actions of third-party services, or indirect damages. This provision does not limit rights or liabilities that cannot be limited by law.

## 7. Restriction and termination

After a critical safety alert, the Bot’s configured operator may manually restrict an account’s access to the Bot and may later remove that restriction. This does not ban the account from any Discord server, and the Bot does not apply an access restriction automatically based only on a filter match.

Access may be restricted for use that violates these terms or Discord’s rules, or threatens the Bot’s security or operation. The Bot or any feature may be discontinued for technical, security, legal, or operational reasons. If the service ends, API Data will be deleted in accordance with the applicable Discord Developer Terms and privacy laws, except for records that must be retained by law.

## 8. Changes

When these terms change, the revised version will be published on this page and the update date will be changed. Continuing to use the Bot after a change takes effect means that you accept the current terms. If you do not agree, stop using the Bot and ask a server administrator to remove it from the server.

## 9. Contact

For questions about these terms or the Bot, or to report a violation, open a private support ticket in the [Şifacı Support Server](https://discord.gg/sifa-sifa-1559121995957018624). Privacy and data-deletion requests can be sent there as well. Do not post such requests in public channels.
