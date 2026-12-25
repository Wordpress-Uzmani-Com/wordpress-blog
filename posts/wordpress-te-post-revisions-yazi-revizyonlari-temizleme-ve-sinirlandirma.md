---
title: "WordPress'te Post Revisions (Yazı Revizyonları) Temizleme ve Sınırlandırma"
slug: "wordpress-te-post-revisions-yazi-revizyonlari-temizleme-ve-sinirlandirma"
date: "2026-12-25 10:00:02"
category: "Hız ve Performans"
canonical_url: "https://wordpressuzmani.com/blog/wordpress-te-post-revisions-yazi-revizyonlari-temizleme-ve-sinirlandirma"
cover_image: "https://wordpressuzmani.com/uploads/blog/wordpress-te-post-revisions-yazi-revizyonlari-temizleme-ve-sinirlandirma.jpg"
read_time: "3 dk"
tags: ["hız-ve-performans","post-revisions-temizleme"]
description: "WordPress sitenizi hızlandırmak için post revisions temizleme işlemlerini ve revizyon sınırlandırma ayarlarını bu teknik rehberle hemen."
---

# WordPress'te Post Revisions (Yazı Revizyonları) Temizleme ve Sınırlandırma

## Post revisions temizleme, veritabanı boyutunu küçülterek sorgu hızını artırmanın en etkili yoludur.

WordPress, her içerik düzenlemesinde otomatik olarak yeni bir kayıt oluşturur. Bu özellik hata payını düşürse de, zamanla wp_posts ve wp_postmeta tablolarında binlerce gereksiz satır birikmesine neden olur. Büyük ölçekli sitelerde bu durum, veritabanı sorgularının yavaşlamasına ve sunucu yükünün artmasına yol açar.

## Veritabanı üzerinde işlem yapmadan önce mutlaka tam yedek alın.

Herhangi bir SQL müdahalesinden önce sitenizin yedeğini almanız kritik önem taşır. Hosting panelinizdeki yedekleme araçlarını kullanabilir veya komut satırı üzerinden mysqldump ile veritabanı yedeğinizi alarak olası veri kayıplarının önüne geçebilirsiniz.

### SQL sorgusu ile eski revizyonları silme

Veritabanınızdaki gereksiz yükü kaldırmak için phpMyAdmin panelinde SQL sekmesine giderek aşağıdaki komutu çalıştırın. Tablo ön ekiniz 'wp_' değilse, sorgudaki tablo adını kendi ön ekinize göre güncellediğinizden emin olun.

```
DELETE FROM wp_posts WHERE post_type = 'revision';
```

## WordPress revizyon sınırlandırma ayarı, veritabanının tekrar kontrolsüzce şişmesini engeller.

Sürekli manuel temizlik yapmak yerine, WordPress'in tutacağı revizyon sayısını wp-config.php dosyası üzerinden sınırlayabilirsiniz. Bu ayar, veritabanı tablolarınızın gelecekte gereksiz büyümesini önler.

### wp-config.php yapılandırması

Sitenizin ana dizinindeki wp-config.php dosyasını açın ve aşağıdaki satırı `/* That's all, stop editing! Happy publishing. */` ibaresinden hemen önce ekleyin:

```
define('WP_POST_REVISIONS', 5);
```

Bu kod her yazı için en fazla 5 revizyon tutulmasını sağlar. Eğer revizyon özelliğini tamamen kapatmak isterseniz 5 yerine false değerini kullanabilirsiniz.

## Veritabanı tablolarını optimize ederek silinen verilerin ardından oluşan boşlukları (overhead) geri kazanın.

Veritabanından satır sildiğinizde MySQL bu alanı hemen boşaltmaz. phpMyAdmin üzerinden ilgili tabloları seçip 'Tabloyu optimize et' (Optimize table) seçeneğini kullanarak bu alanı geri kazanabilir ve sorgu performansını iyileştirebilirsiniz.

---

> 📌 **Orijinal Kaynak:** Bu makale ilk olarak [WordPress Uzmanı](https://wordpressuzmani.com/blog/wordpress-te-post-revisions-yazi-revizyonlari-temizleme-ve-sinirlandirma) üzerinde yayınlanmıştır.
>
> 🛠️ **WordPress Teknik Destek & Danışmanlık:** Hız optimizasyonu, güvenlik temizliği, sunucu yönetimi ve özel geliştirme ihtiyaçlarınız için [WordPress Uzmanı](https://wordpressuzmani.com) adresinden bize ulaşabilirsiniz.
