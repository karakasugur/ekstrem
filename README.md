# Ekstrem / Netly — public site

Tanıtım, gizlilik politikası ve hesap silme sayfaları. Bu depo herkese açıktır; uygulamanın kodu burada değildir.

| Dosya | Adres (yayından sonra) |
| --- | --- |
| `index.html` | https://karakasugur.github.io/ekstrem/ |
| `privacy.html` | https://karakasugur.github.io/ekstrem/privacy.html |
| `delete-account.html` | https://karakasugur.github.io/ekstrem/delete-account.html |

## Yayınlama

1. GitHub'da **public** yeni bir depo aç: adı `ekstrem` (README ekleme).
2. Bu klasördeki dosyaların hepsini yükle: **Add file → Upload files**, sonra **Commit changes**.
3. **Settings → Pages** içinde **Source: Deploy from a branch**, branch **main**, klasör **/(root)** seç ve **Save**.
4. Birkaç dakika sonra yukarıdaki adresler açılır.

## Yayından sonra

- Uygulamada `lib/core/constants/app_links.dart` içindeki `AppLinks.privacyPolicy`'yi `https://karakasugur.github.io/ekstrem/privacy.html` yap.
- Play Console: **Gizlilik politikası** alanına `privacy.html`, **Data safety → Hesap silme** alanına `delete-account.html` adresini gir.
- Gizlilik metni değişirse burayı ve uygulamadaki `docs/store/privacy_policy.md`'yi birlikte güncelle.

## Uç durumlar

- Depo private yapılırsa ücretsiz GitHub planında Pages çalışmaz ve sayfalar kapanır.
- Depo adı değişirse adresler de değişir; uygulama ve Play Console birlikte güncellenmeli.
- Sayfalardaki e-posta adresi ve geliştirici adı herkese açık görünür; uygulamaya özel bir adres açılınca üç sayfada da değiştir.
