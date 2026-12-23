# الاستضافة الذاتية للخدمة

::: tip
في الأحوال العادية يكفي استخدام خدمة الطابع الزمني العامة مباشرة. ولا تلزم الاستضافة الذاتية إلا عند الحاجة إلى شهادة مخصّصة أو نشر خاص.
:::

## الطريقة الأولى: Cloudflare Workers (مُوصى به)

حل نشر Serverless مبني على TypeScript + Hono.

### الإعداد

عدّل `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # اختياري: RSA, EC-P256, EC-P384, EC-P521, SM2
```

### النشر

```bash
cd TSWorker
npm install
npm run deploy
```

## الطريقة الثانية: خدمة Windows المحلية

### الإعداد

عدّل `config.json`:

```json
{
  "listen_path": "/",
  "listen_addr": "localhost",
  "listen_port": "1003",
  "server_cert": "TSA.crt",
  "server_keys": "TSA.key",
  "server_fake": "true"
}
```

### التشغيل

```cmd
TimeStamping.exe
```

## الطريقة الثالثة: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## الحصول على شهادة TSA

توجّه إلى [الشهادة الجذرية العامة التجريبية لـ Pikachu](https://testca.524228.xyz/) لطلب شهادة طابع زمني عبر الإنترنت، أو استخدم XCA لإصدارها بنفسك.

متطلبات الشهادة:
- استخدام المفتاح: Digital Signature
- استخدام المفتاح الموسّع: الطابع الزمني (1.3.6.1.5.5.7.3.8)
- إعداد عنوان CRL أو OCSP
