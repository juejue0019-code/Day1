# Server ဆိုတာဘာလဲ?

**Server** ဆိုတာ Network (သို့မဟုတ် Internet) ပေါ်ကနေ တခြားကွန်ပျူတာတွေ၊ ဖုန်းတွေ (**Clients**) ဆီက တောင်းဆိုမှု (**Request**) တွေကို လက်ခံပြီး လိုအပ်တဲ့ Data၊ ဖိုင် (သို့) ဝန်ဆောင်မှုတွေကို ပြန်လည်ပေးပို့ (**Response**) ပေးတဲ့ **ကွန်ပျူတာ (Hardware) သို့မဟုတ် ပရိုဂရမ် (Software)** ဖြစ်ပါတယ်။

> **ဥပမာ:** စားသောက်ဆိုင်တစ်ခုမှာ စားသုံးသူ (User/Browser) က **Client** ဖြစ်ပြီး၊ မှာတဲ့အစားအစာကို ချက်ပြုတ်ပြင်ဆင်ပြီး ပြန်လာချပေးတဲ့ မီးဖိုချောင်နဲ့ စားပွဲထိုးက **Server** ဖြစ်ပါတယ်။

---

## ၁။ Client-Server Architecture (အလုပ်လုပ်ပုံ)

Website တစ်ခုကို ဖွင့်ကြည့်တဲ့အခါ အောက်ပါအဆင့်အတိုင်း အလုပ်လုပ်ပါတယ်-

1. **Client (Browser/App):** User က Browser မှာ `https://example.com` လို့ ရိုက်ထည့်လိုက်တဲ့အခါ **HTTP Request** တစ်ခု ပို့လိုက်ပါတယ်။
2. **DNS (Domain Name System):** Domain နာမည် (`example.com`) ကို Server ရဲ့ **IP Address** (ဥပမာ `93.184.216.34`) အဖြစ် ပြောင်းလဲရှာဖွေပေးပါတယ်။
3. **Server:** Request ကို လက်ခံရရှိပြီး လိုအပ်တဲ့ HTML/CSS/JS ဖိုင်တွေ (သို့) Database ထဲက Data တွေကို စုစည်းပါတယ်။
4. **Response:** Server က Browser ဆီကို **HTTP Response** (Data + Status Code) ပြန်ပို့ပေးပြီး Browser က Screen ပေါ်မှာ ပြသပေးပါတယ်။

---

## ၂။ Server အမျိုးအစားများ

| အမျိုးအစား | တာဝန် | ဥပမာ |
| :--- | :--- | :--- |
| **Web Server** | HTML, CSS, JS, Image ဖိုင်များကို Browser ဆီ ပို့ပေးသည် | Nginx, Apache, Caddy |
| **Application Server** | Backend Logic, API နှင့် Login စနစ်များကို လုပ်ဆောင်သည် | Node.js, PHP, Python, Go, Java |
| **Database Server** | Data များကို စနစ်တကျ သိမ်းဆည်းရှာဖွေပေးသည် | PostgreSQL, MySQL, MongoDB, Redis |
| **DNS Server** | Domain Name ကို IP Address အဖြစ် ပြောင်းပေးသည် | Cloudflare DNS, Google DNS |
| **Mail / File Server** | Email ပို့/လက်ခံခြင်းနှင့် ဖိုင်များ သိမ်းဆည်းခြင်း | Postfix, AWS S3 |

---

## ၃။ HTTP Methods နှင့် Status Codes

Client နဲ့ Server စကားပြောတဲ့အခါ **HTTP Protocol** ကို သုံးပါတယ်-

### အသုံးများသော HTTP Methods (ဘာလုပ်ချင်သလဲ)
- `GET`: Data ရယူရန် (ဥပမာ- Web page ဖွင့်ကြည့်ခြင်း)
- `POST`: Data အသစ်ပို့ရန် / ဖန်တီးရန် (ဥပမာ- Login ဝင်ခြင်း, Form တင်ခြင်း)
- `PUT` / `PATCH`: ရှိပြီးသား Data ကို ပြင်ဆင်ရန်
- `DELETE`: Data ကို ဖျက်ရန်

### အသုံးများသော HTTP Status Codes (အခြေအနေ ဘယ်လိုရှိသလဲ)
- `200 OK`: အောင်မြင်သည်
- `201 Created`: Data အသစ် ဖန်တီးမှု အောင်မြင်သည်
- `400 Bad Request`: Client ဘက်က ပို့လိုက်တဲ့ Data မှားယွင်းနေသည်
- `401 Unauthorized` / `403 Forbidden`: ခွင့်ပြုချက် (Login/Permission) မရှိပါ
- `404 Not Found`: ရှာနေတဲ့ စာမျက်နှာ/Data မရှိပါ
- `500 Internal Server Error`: Server ဘက်မှာ Error တက်နေသည်

---

## ၄။ Hosting နှင့် Cloud Server အမျိုးအစားများ

Website/Web App တွေကို ၂၄ နာရီ Online ပေါ်တင်ထားဖို့ Server ငှားရမ်းအသုံးပြုရပါတယ်-
- **Shared Hosting:** Server တစ်လုံးကို လူအများ မျှဝေသုံးစွဲခြင်း (ဈေးသက်သာ၊ Website အသေးများအတွက်)
- **VPS (Virtual Private Server):** Server တစ်လုံးကို Virtual ခွဲပြီး ကိုယ်ပိုင် OS နဲ့ စိတ်ကြိုက်ထိန်းချုပ်သုံးစွဲခြင်း (DigitalOcean, Linode, Hetzner)
- **Cloud / PaaS / Serverless:** Server စီမံခန့်ခွဲစရာမလိုဘဲ Code တင်ရုံဖြင့် Auto-scale လုပ်ပေးခြင်း (Vercel, Cloudflare Workers, AWS, Railway)
