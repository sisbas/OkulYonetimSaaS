# Production environment contract (#546)

Bu belge, production deployment'inin fail-closed güvenlik bootstrap'ini geçmesi için gereken ortam değişkenlerinin **adlarını** ve kapsamlarını kaydeder. Gizli değerler bu repoya YAZILMAZ; yalnızca Vercel Production scope'unda tutulur.

## Zorunlu Production değişkenleri

| Değişken | Kapsam | Kısıt / not |
| --- | --- | --- |
| NODE_ENV | Production | Vercel production deployment'ı açıkça `production` olarak ayarlar. |
| DATABASE_URL | Production | Neon entegrasyonu tarafından sağlanır; #546 kapsamında değiştirilmedi. |
| JWT_ACCESS_SECRET | Production | >= 32 karakter, benzersiz. Mevcut secret korundu. |
| JWT_REFRESH_SECRET | Production | >= 32 karakter, access secret'tan farklı. Mevcut secret korundu. |
| JWT_KEY_ID | Production | `^[A-Za-z0-9][A-Za-z0-9._-]{0,39}$`; token `kid` başlığı ve rotasyon sözleşmesi. #546 ile eklendi. |
| JWT_ISSUER | Production | Claim biçimi; `okul-yonetim-saas`. #546 ile eklendi. |
| JWT_ACCESS_AUDIENCE | Production | Claim biçimi; `okul-yonetim-saas-api`. #546 ile eklendi. |
| JWT_REFRESH_AUDIENCE | Production | Claim biçimi; `okul-yonetim-saas-refresh`. #546 ile eklendi. |
| AUDIT_HMAC_KEY | Production | >= 32 karakter. Mevcut anahtar korundu. |
| AUDIT_HMAC_KEY_ID | Production | `^[A-Za-z0-9][A-Za-z0-9._-]{0,39}$`. |
| KVKK_PSEUDONYM_KEY | Production | >= 32 karakter. Mevcut anahtar korundu. |
| KVKK_PSEUDONYM_KEY_VERSION | Production | `^[a-z0-9._-]{1,16}$`. |
| KVKK_CONTACT_KEY | Production | Tam 32 byte AES-256 anahtarı. Mevcut anahtar korundu. |
| KVKK_CONTACT_KEY_ID | Production | `^[a-z0-9._-]{1,32}$`. #546 ile eklendi. |

## Operasyon notları

- Eksik claim/key-id değişkenleri yalnızca Production scope'una eklenir; mevcut production secret'ları kopyalanmaz veya değiştirilmez.
- Preview/Development scope'ları ve veritabanı bağlantı değişkenleri bu değişikliğin dışındadır.
- Değişkenler eklendikten sonra yeni bir production deployment tetiklenmeli; `GET /api/v1/health` 200 dönmeli ve korumalı endpoint Nest JSON 401 döndürmeli (platform 500/404 değil).
- Runtime log'da `FATAL:` / bootstrap hatası bulunmamalıdır.

## Kanıt

- Sorun: https://github.com/sisbas/OkulYonetimSaaS/issues/546
- Bu belge yalnızca sözleşme kaydıdır; gizli değer içermez.
