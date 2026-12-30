---
title: Hord — Privacy Policy
---

# Hord — Privacy Policy

_Last updated: December 29, 2026_

Hord is a personal library app for the movies, series, books and artworks you keep track of. This policy explains what happens to your information when you use it. The short version: **your library stays on your devices and, if you use iCloud, in your own private iCloud account; Hord has no accounts, no analytics and no advertising.**

## What Hord stores, and where

Everything you add to Hord is stored locally on your device, inside the app's own storage:

- your library (titles, statuses, ratings, dates, notes, book quotes, reading days and pages, lists),
- images you add yourself (book cover photos, artwork images),
- cover and poster images downloaded for your items,
- Artwork of the Day images and the artworks you mark as favorites,
- your settings (language, theme, goals, room layout).

The developer does not operate any server for Hord and never receives this information. You don't need to create any account or enter any key to use Hord.

**iCloud sync.** If you are signed in to iCloud on your device and iCloud is allowed for Hord, your library — including the cover photos and artwork images you added yourself — is kept in sync between your devices through your own private iCloud database (Apple's CloudKit). This data is stored by Apple under your Apple Account and is covered by [Apple's privacy policy](https://www.apple.com/legal/privacy/); the developer cannot see or access it. The days on which you mark series episodes as watched and the days you mark a book as read (used for the activity calendar) are kept as a small log in your own iCloud key-value storage, so the calendar matches on all your devices. The look of My Place (furniture, colors, light, your pet's name) and your yearly goals are kept there too. Downloaded posters and your other settings are not synced. To stop syncing, turn off iCloud for Hord in your device's iCloud settings.

**Widgets.** To show your upcoming releases, what you're in the middle of and your activity calendar, Hord writes a small summary (titles, progress and which kinds of items you finished or added on each day) to a folder on your device that only Hord's widgets can read. It never leaves your device.

## Information sent to other services

To find details and images for the things you add, Hord contacts the following services directly from your device:

| Service | When | What is sent |
|---|---|---|
| TMDB (The Movie Database) | Searching for, adding or opening a movie or series; searching for an actor or director and opening their page; recommendations and the "New" page (including its collections, and rows built around directors, creators and actors from movies and series you recently watched); checking the series you follow for new and upcoming episodes and showing them, together with what you're in the middle of, in the Home page showcase (images and summaries); showing the photo of the newest movie or series a friend added on the Friends page; keeping the details of your movies and series up to date (about once a day, in the background) | The title or name you search for, or the TMDB ID of the movie, series or person; for the "New" page rows above, the name of a director, creator or actor taken from your recently watched titles. Your watch history itself is not sent |
| Google Books | Searching for a book in the "Add Book" window and adding the book you chose; on the Search page, when Open Library finds only a few books; opening a book that is not in your library, adding a book, completing missing covers, or refreshing covers in Settings (to find a sharper cover) | The title, author, publisher or ISBN you search for, or the ID of the chosen book |
| Open Library | Searching for or adding a book; finding covers and summaries; completing missing book details in the background (for example after importing a file); book suggestions; showing a book's average community rating on its page (the result is kept on your device for two weeks) | The title, author, publisher, subject or ISBN of the book, or its Open Library ID |
| Wikipedia | When a book summary is missing | The book title and author |
| The Met Collection API (The Metropolitan Museum of Art) | Artwork of the Day, while the feature is on: about once a day, and when you browse past days | The ID of the artwork; nothing about you or your library |
| Wikidata | Opening a movie or series page, to show its awards (the result is kept on your device for up to 30 days) | The TMDB ID of the movie or series, and the Wikidata IDs of the awards to check |
| Wikidata and Wikipedia | Opening an Artwork of the Day, to show its story | The Wikidata ID and article title of the artwork or its artist |

Where a service requires one, Hord uses the app's own access key; every request identifies the app by name and version; they never include an identifier that names you.

As with any internet request, these services also see your IP address and basic technical information about the request. Hord never sends them your ratings, notes, statuses, dates or lists. Keeping details up to date means the services receive the IDs of items in your library one at a time, without anything that links them to you. Their handling of the requests is covered by their own privacy policies:
[TMDB](https://www.themoviedb.org/privacy-policy) · [Google](https://policies.google.com/privacy) · [Open Library / Internet Archive](https://archive.org/about/terms.php) · [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy) · [The Met](https://www.metmuseum.org/policies/privacy-policy)

**Artwork of the Day** is on by default. While it is on, Hord contacts The Met and Wikimedia even if you haven't searched for anything. You can turn it off at any time in Settings ▸ Library ▸ Artwork of the Day; hiding Artworks in the sidebar also turns it off. When it is off, Hord sends no requests to these services for it. Artwork images come from The Met's Open Access collection (CC0) and stories from Wikipedia (CC BY-SA).

Trailers open on YouTube (in your browser or the YouTube app) only when you tap them; Hord itself does not contact YouTube.

Streaming-availability information shown in Hord is provided by JustWatch through TMDB; Hord does not contact JustWatch directly.

## Photos and files

When you pick a photo or file (for example a book cover photo, an artwork image, or a file to import), Hord reads only the item you chose. Text and barcode recognition on cover photos happens entirely on your device. The same is true when you photograph a book page to save a quote: the text is read on your device, and the page photo is neither stored nor sent anywhere. If you save a quote card to your photo library, Hord only adds that image and never reads your photos.

## Backups, exports and sharing

Backups and exports are created only when you ask for them and are saved to the folder you choose. Shared images (such as a yearly summary card) leave the app only when you share them yourself. What happens to those files afterwards is up to you.

**Recommending to a friend.** When you tap "Recommend to a Friend" on a movie, series or book, Hord creates a link containing only that item's title, year, poster or cover address, author and ID, and hands it to the share sheet; you choose where it goes. The link points to a small page on this website that shows the title and an "Open in Hord" button. The item details are in the part of the address after "#", which browsers never send to the server, so the website does not record what was recommended.

**Taste card.** "Share My Card" (in Statistics) creates a link that contains the movies, series and books in your library with your ratings and statuses (finished, in progress, want to watch or read). It does not include your notes, dates, lists or artworks. It leaves your device only when you share it. The card is stored in the part of the link after "#", which browsers never send to a server, so the Hord web page does not receive or keep it. When you open a friend's card, the comparison is calculated on your device; nothing is uploaded, and the card is not saved in your library.

**Friends circle.** The circle is off until you turn it on in Settings ▸ Friends. When it is on, Hord keeps a "circle card" in a separate area of your own private iCloud database: the name you chose, a small profile photo if you add one, and the movies, series and books in your library with your ratings, statuses and notes, and the latest date for each (added, watched or read). Book quotes are added only if you turn on "Show to my friends" for that quote; the quote, its page number, the day you saved it and the note you wrote under it are then included. The photo is optional; it is cropped and shrunk on your device, its location and camera details are removed, and you can delete it at any time. In Settings ▸ Friends you can choose to leave out your ratings, your notes, or your watch and reading lists. Your artworks and your own lists are never included. The card is shared through Apple's iCloud sharing (CloudKit) only with the people you invite, read-only; nobody else can see it, and there are no public profiles. When a friend accepts your invitation, Hord also shares their card with you, so you see each other. To make this possible without asking for an email address, the friend's device leaves a short note in Hord's public iCloud database, containing the iCloud sharing link and two random-looking Apple identifiers (not your name or email); it is deleted automatically once the invitation is accepted. The link only works for the person it was shared with. Removing a friend stops sharing in both directions. Turning the circle off deletes your circle card from iCloud and leaves your friends' circles. The developer runs no server for this and cannot see your card or your friends' cards.

## What Hord does not do

- No account or sign-in.
- No analytics, tracking or advertising.
- No selling of your data, and no sharing with anyone except the friends you invite to your circle.
- No access to your location, contacts or microphone. Hord never reads your calendar; it only adds the release dates you choose to it.

## Children

Hord is made for a general audience and is not specifically designed for children. It does not collect personal information from its users.

## Deleting your data

Deleting an item removes it from your device. On iPhone and iPad, deleting the app removes the whole library, its images and your settings. On Mac, the library stays in the app's data folder after the app is moved to the Trash; delete that folder as well to remove it completely. If you use iCloud sync, deleting an item removes it from all your devices; to delete the copy in iCloud entirely, go to iCloud settings on your device (Manage Storage) and delete Hord's data.

## Changes

If this policy changes, the updated version will be published at this address with a new date.

## Contact

Questions about this policy: **hord.app@outlook.com**

---

# Hord — Gizlilik Politikası

_Son güncelleme: 29 Aralık 2026_

Hord; takip ettiğin film, dizi, kitap ve tablolar için kişisel bir kütüphane uygulamasıdır. Bu metin, uygulamayı kullanırken bilgilerine ne olduğunu açıklar. Kısaca: **kütüphanen cihazlarında ve iCloud kullanıyorsan kendi özel iCloud hesabında kalır; Hord'da hesap, analiz ya da reklam yoktur.**

## Hord neyi, nerede saklar

Hord'a eklediğin her şey cihazında, uygulamanın kendi alanında saklanır:

- kütüphanen (başlıklar, durumlar, puanlar, tarihler, notlar, kitap alıntıları, okuma günleri ve sayfaları, listeler),
- kendi eklediğin görseller (kitap kapağı fotoğrafları, tablo görselleri),
- kayıtların için indirilen kapak ve posterler,
- Günün Eseri görselleri ve favorilere eklediğin eserler,
- ayarların (dil, tema, hedefler, oda düzeni).

Geliştirici Hord için herhangi bir sunucu işletmez ve bu bilgileri hiçbir zaman almaz. Hord'u kullanmak için hesap açman ya da anahtar girmen gerekmez.

**iCloud eşitlemesi.** Cihazında iCloud'a giriş yaptıysan ve Hord için iCloud'a izin verdiysen, kütüphanen (kendi eklediğin kapak fotoğrafları ve tablo görselleri dahil) kendi özel iCloud veritabanın (Apple CloudKit) üzerinden cihazların arasında eşitlenir. Bu veriler Apple Hesabın altında Apple tarafından saklanır ve [Apple'ın gizlilik politikasına](https://www.apple.com/tr/legal/privacy/) tabidir; geliştirici bunları göremez, erişemez. Dizi bölümlerini izledi olarak işaretlediğin ve kitap okuduğunu işaretlediğin günler (etkinlik takvimi için) küçük bir günlük olarak kendi iCloud anahtar-değer depolamanda tutulur; böylece takvim bütün cihazlarında aynı görünür. Evim'in görünümü (eşyalar, renkler, ışık, evcil hayvanının adı) ve yıllık hedeflerin de orada tutulur. İndirilen posterler ve diğer ayarların eşitlenmez. Eşitlemeyi durdurmak için cihazının iCloud ayarlarından Hord'u kapat.

**Widget'lar.** Yaklaşan çıkışları, yarıda kalanları ve etkinlik takvimini gösterebilmek için Hord, cihazında yalnızca Hord widget'larının okuyabildiği bir klasöre küçük bir özet (başlıklar, ilerleme ve hangi gün hangi türde bir şeyi bitirdiğin ya da eklediğin) yazar. Bu özet cihazından çıkmaz.

## Başka hizmetlere gönderilen bilgiler

Eklediklerinin bilgilerini ve görsellerini bulmak için Hord, cihazından doğrudan şu hizmetlere bağlanır:

| Hizmet | Ne zaman | Ne gönderilir |
|---|---|---|
| TMDB (The Movie Database) | Film ya da dizi ararken, eklerken veya açarken; oyuncu ya da yönetmen ararken ve sayfasını açarken; öneriler ve "Yeni" sayfası (koleksiyonları ve son izlediğin film ve dizilerdeki yönetmen, yaratıcı ve oyunculara göre hazırlanan şeritleri dahil); takip ettiğin dizilerin yeni ve yaklaşan bölümlerini kontrol ederken ve bunları yarıda kalanlarla birlikte Ana Sayfa vitrininde gösterirken (görseller ve özetler); Arkadaşlar sayfasında bir arkadaşının eklediği en yeni film ya da dizinin fotoğrafını gösterirken; filmlerinin ve dizilerinin bilgilerini güncel tutarken (günde bir kez civarı, arka planda) | Aradığın başlık ya da isim veya filmin, dizinin ya da kişinin TMDB kimliği; yukarıdaki "Yeni" sayfası şeritleri için son izlediklerinden alınan bir yönetmen, yaratıcı ya da oyuncunun adı. İzleme geçmişinin kendisi gönderilmez |
| Google Books | "Kitap Ekle" penceresinde kitap ararken ve seçtiğin kitabı eklerken; Arama sayfasında, Open Library az kitap bulduğunda; kitaplığında olmayan bir kitabı açarken, kitap eklerken, eksik kapakları tamamlarken ya da Ayarlar'dan kapakları yenilerken (daha net kapak bulmak için) | Aradığın başlık, yazar, yayınevi ya da ISBN veya seçilen kitabın kimliği |
| Open Library | Kitap ararken veya eklerken; kapak ve özet bulurken; eksik kitap bilgilerini arka planda tamamlarken (örneğin dosyadan içe aktarmadan sonra); kitap önerilerinde; kitap sayfasında kitabın ortalama okur puanını gösterirken (sonuç cihazında iki hafta saklanır) | Kitabın adı, yazarı, yayınevi, konusu ya da ISBN'i veya Open Library kimliği |
| Wikipedia | Kitap özeti eksikse | Kitabın adı ve yazarı |
| The Met Collection API (The Metropolitan Museum of Art) | Günün Eseri, özellik açıkken: günde bir kez civarı ve geçmiş günlere bakarken | Eserin kimliği; seninle ya da kütüphanenle ilgili hiçbir şey |
| Wikidata | Film ya da dizi sayfasını açarken, ödüllerini göstermek için (sonuç cihazında en çok 30 gün saklanır) | Filmin ya da dizinin TMDB kimliği ve denetlenen ödüllerin Wikidata kimlikleri |
| Wikidata ve Wikipedia | Günün Eseri'ni açarken, eserin hikâyesini göstermek için | Eserin ya da sanatçının Wikidata kimliği ve madde adı |

Anahtar isteyen hizmetlere Hord uygulamanın kendi erişim anahtarıyla bağlanır; her istekte uygulamanın adı ile sürümünü bildirir; isteklerde seni tanımlayan hiçbir kimlik yer almaz.

Her internet isteğinde olduğu gibi bu hizmetler IP adresini ve isteğe ait temel teknik bilgileri de görür. Hord onlara puanlarını, notlarını, durumlarını, tarihlerini ya da listelerini hiçbir zaman göndermez. Bilgileri güncel tutmak, kütüphanendeki kayıtların kimliklerinin bu hizmetlere tek tek, seninle ilişkilendiren hiçbir bilgi olmadan gitmesi demektir. İstekleri nasıl işledikleri kendi gizlilik politikalarına tabidir:
[TMDB](https://www.themoviedb.org/privacy-policy) · [Google](https://policies.google.com/privacy) · [Open Library / Internet Archive](https://archive.org/about/terms.php) · [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy) · [The Met](https://www.metmuseum.org/policies/privacy-policy)

**Günün Eseri** varsayılan olarak açıktır. Bu özellik açıkken Hord, sen bir şey aramasan da The Met'e ve Wikimedia'ya bağlanır. İstediğin zaman Ayarlar ▸ Kütüphane ▸ Günün Eseri'nden kapatabilirsin; Tablolar'ı kenar çubuğunda gizlemek de özelliği kapatır. Kapalıyken Hord bu özellik için bu hizmetlere hiçbir istek göndermez. Eser görselleri The Met'in açık erişim koleksiyonundan (CC0), hikâyeler Vikipedi'den (CC BY-SA) gelir.

Fragmanlar yalnızca dokunduğunda YouTube'da (tarayıcında ya da YouTube uygulamasında) açılır; Hord YouTube'a kendisi bağlanmaz.

Hord'da gösterilen yayın platformu bilgisi TMDB üzerinden JustWatch tarafından sağlanır; Hord JustWatch'a doğrudan bağlanmaz.

## Fotoğraflar ve dosyalar

Bir fotoğraf ya da dosya seçtiğinde (örneğin kitap kapağı fotoğrafı, tablo görseli ya da içe aktarılacak dosya) Hord yalnızca seçtiğin öğeyi okur. Kapak fotoğraflarındaki yazı ve barkod tanıma tümüyle cihazında yapılır. Alıntı saklamak için çektiğin kitap sayfasında da böyledir: metin cihazında okunur, sayfanın fotoğrafı saklanmaz ve hiçbir yere gönderilmez. Bir alıntı kartını fotoğraflarına kaydedersen Hord yalnızca o görseli ekler, fotoğraflarını okumaz.

## Yedekler, dışa aktarma ve paylaşım

Yedek ve dışa aktarma dosyaları yalnızca sen istediğinde oluşturulur ve seçtiğin klasöre kaydedilir. Paylaşılan görseller (örneğin yıllık özet kartı) uygulamadan yalnızca sen paylaştığında çıkar. Bu dosyaların sonrasında ne olacağı senin elindedir.

**Arkadaşına öner.** Bir filmde, dizide ya da kitapta "Arkadaşına öner"e dokunduğunda Hord yalnızca o kaydın adını, yılını, afiş ya da kapak adresini, yazarını ve kimliğini içeren bir bağlantı oluşturup paylaşım penceresine verir; nereye gideceğini sen seçersin. Bağlantı bu sitedeki küçük bir sayfayı açar; sayfa kaydın adını ve "Hord'da aç" düğmesini gösterir. Kayıt bilgisi adresin "#" sonrasındaki kısmındadır; tarayıcılar bu kısmı sunucuya göndermez, yani site neyin önerildiğini kaydetmez.

**Zevk kartı.** İstatistikler'deki "Kartımı paylaş", kitaplığındaki film, dizi ve kitapları puanların ve durumlarıyla (bitti, devam ediyor, izlenecek / okunacak) içeren bir bağlantı oluşturur. Notların, tarihlerin, listelerin ve çizimlerin girmez. Bağlantı cihazından yalnızca sen paylaştığında çıkar. Kart, bağlantının "#" işaretinden sonraki kısmında durur; tarayıcılar bu kısmı hiçbir sunucuya göndermez, yani Hord'un web sayfası kartı almaz ve saklamaz. Bir arkadaşının kartını açtığında karşılaştırma senin cihazında hesaplanır; hiçbir şey yüklenmez, kart kitaplığına kaydedilmez.

**Arkadaş çevresi.** Çevre, Ayarlar ▸ Arkadaşlar'dan sen açana kadar kapalıdır. Açıkken Hord, kendi özel iCloud veritabanının ayrı bir bölümünde bir "çevre kartı" tutar: seçtiğin ad, eklersen küçük bir profil fotoğrafı ve kitaplığındaki film, dizi ve kitaplar; puanların, durumların, notların ve her birinin son tarihiyle (eklendi, izlendi ya da okundu). Kitap alıntıları yalnızca o alıntıda "Arkadaşlarım görsün"ü açarsan eklenir; alıntının metni, sayfa numarası, kaydettiğin gün ve altına yazdığın not birlikte gider. Fotoğraf isteğe bağlıdır; cihazında kırpılıp küçültülür, konum ve kamera bilgisi silinir, dilediğin zaman kaldırabilirsin. Ayarlar ▸ Arkadaşlar'da puanlarını, notlarını ya da izleme ve okuma listelerini karta katmamayı seçebilirsin. Tabloların ve kendi listelerin hiçbir zaman girmez. Kart, Apple'ın iCloud paylaşımıyla (CloudKit) yalnızca davet ettiğin kişilere, salt okunur olarak açılır; başka kimse göremez, herkese açık profil yoktur. Bir arkadaşın davetini kabul edince Hord onun kartını da sana açar; böylece birbirinizi görürsünüz. Bunun e-posta adresi sormadan yapılabilmesi için arkadaşının cihazı, Hord'un herkese açık iCloud veritabanına kısa bir not bırakır: iCloud paylaşım bağlantısı ve rastgele görünen iki Apple kimliği (adın ya da e-postan değil). Davet kabul edilince bu not kendiliğinden silinir. Bağlantı yalnızca paylaşıldığı kişide çalışır. Bir arkadaşını çıkarmak paylaşımı iki yönde de bitirir. Çevreyi kapatmak çevre kartını iCloud'dan siler ve arkadaşlarının çevrelerinden ayrılır. Geliştiricinin bunun için bir sunucusu yoktur; ne senin kartını ne de arkadaşlarınınkini görebilir.

## Hord'un yapmadıkları

- Hesap ya da oturum açma yok.
- Analiz, izleme ya da reklam yok.
- Verilerin satılmaz; çevrene davet ettiğin arkadaşların dışında kimseyle paylaşılmaz.
- Konum, kişiler ya da mikrofona erişim yok. Hord takvimini hiçbir zaman okumaz; yalnızca seçtiğin çıkış tarihlerini ekler.

## Çocuklar

Hord genel kullanıcılar için yapılmıştır; özel olarak çocuklara yönelik tasarlanmamıştır. Kullanıcılarından kişisel bilgi toplamaz.

## Verilerini silmek

Bir kaydı silmek onu cihazından kaldırır. iPhone ve iPad'de uygulamayı silmek tüm kütüphaneyi, görselleri ve ayarları kaldırır. Mac'te uygulama Çöp Sepeti'ne atıldıktan sonra kütüphane uygulamanın veri klasöründe kalır; tümüyle kaldırmak için o klasörü de silmek gerekir. iCloud eşitlemesi açıksa bir kaydı silmek onu tüm cihazlarından kaldırır; iCloud'daki kopyayı tümüyle silmek için cihazının iCloud ayarlarında (Depolamayı Yönet) Hord'un verilerini sil.

## Değişiklikler

Bu politika değişirse güncel sürüm yeni tarihle bu adreste yayımlanır.

## İletişim

Bu politikayla ilgili sorular için: **hord.app@outlook.com**
