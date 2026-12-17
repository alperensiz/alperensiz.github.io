# alperensiz.github.io

[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) temalı Jekyll blogu. `main` dalına her push'ta
GitHub Actions siteyi derleyip https://alperensiz.github.io adresine yayınlar.

## Yeni post ekleme

1. `_posts/` klasörüne `YYYY-AA-GG-baslik.md` adında bir dosya aç (örn. `_posts/2026-12-18-ilk-yazi.md`).
   Dosya adında tarih olmazsa post sitede çıkmaz.
2. En üste front matter koy. Hazır şablon: [`docs/post-template.md`](docs/post-template.md)

   ```yaml
   ---
   title: "Başlık"
   date: 2026-12-18 12:00:00 +0300
   categories: [tr]        # ya da [en]: sidebar'daki TR/EN butonları buna göre
   tags: [etiket1, etiket2]
   ---
   ```

3. Commit + push:

   ```sh
   git add _posts/2026-12-18-ilk-yazi.md
   git commit -m "post: ilk yazi"
   git push
   ```

4. Birkaç dakika içinde Actions sekmesinde "Build and Deploy" yeşil olur, yazı yayında olur.

Görseller: `assets/img/posts/` altına koy, postta `![açıklama](/assets/img/posts/dosya.png)` diye kullan.

Gelecek tarihli (`date` ileride olan) postlar o tarih gelene kadar yayınlanmaz.

## Notlar

- Arama motorları kapalı: `robots.txt` her şeyi engelliyor ve `_config.yml` içinde `seo.noindex: true`.
  Google'da görünmesini istersen ikisini de kaldır.
- Build kırmızı olursa: Actions → başarısız run → "Build site" ya da "Test site" adımının logu.
  En sık sebep: front matter'da YAML hatası ya da postta kırık bir iç link.

## Yerelde çalıştırma (isteğe bağlı)

Ruby 3.x + Bundler gerekir:

```sh
bundle install
bundle exec jekyll serve
```

Sonra http://127.0.0.1:4000
