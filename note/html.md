# HTML ဆိုတာဘာလဲ? (HyperText Markup Language)

**HTML** ဆိုတာ **HyperText Markup Language** ရဲ့ အတိုကောက်ဖြစ်ပြီး Website တွေ၊ Web Page တွေရဲ့ **အခြေခံဖွဲ့စည်းပုံ (Structure)** ကို တည်ဆောက်ဖို့အတွက် အသုံးပြုတဲ့ စံသတ်မှတ်ထားတဲ့ **Markup Language** တစ်ခု ဖြစ်ပါတယ်။

> **မှတ်ချက်:** HTML သည် Programming Language (ဥပမာ Python, JavaScript တို့လို Logic, Loop, Condition တွေ တွက်ချက်တဲ့ ဘာသာစကား) **မဟုတ်ပါ**။ Website ပေါ်မှာ ဘယ်နေရာမှာ ခေါင်းစဉ်ထားမလဲ၊ ဘယ်နေရာမှာ ပုံထည့်မလဲ စသည်ဖြင့် Browser ကို ညွှန်ကြားပေးတဲ့ **Markup Language** ဖြစ်ပါတယ်။

---

## ၁။ စကားလုံးတစ်လုံးချင်းစီ၏ အဓိပ္ပာယ်

- **HyperText (ဟိုက်ပါတက်စ်):** စာသားတစ်ခုကနေ တခြား Web Page တစ်ခုဆီကို Link တွေ (Hyperlinks) ကနေတစ်ဆင့် ချိတ်ဆက်သွားလာနိုင်တဲ့ စနစ်ကို ဆိုလိုပါတယ်။
- **Markup Language:** `<tag>` တွေကို အသုံးပြုပြီး စာသား၊ ပုံ၊ ဗီဒီယို စတဲ့ အကြောင်းအရာတွေကို Browser က နားလည်အောင် အမှတ်အသားပြု (Mark up) ရေးသားရတဲ့ ဘာသာစကား ဖြစ်ပါတယ်။

---

## ၂။ HTML, CSS နှင့် JavaScript ကွာခြားချက်

Web Development ကို လူ့ခန္ဓာကိုယ် (သို့မဟုတ် အိမ်တစ်လုံး) နဲ့ နှိုင်းယှဉ်ကြည့်ရင် အလွယ်တကူ နားလည်နိုင်ပါတယ်-

| နည်းပညာ | တာဝန် | ဥပမာ |
| :--- | :--- | :--- |
| **HTML** | ဖွဲ့စည်းပုံ (Structure / Skeleton) | အရိုးစု / အိမ်ရဲ့ အုတ်မြစ်နဲ့ နံရံများ |
| **CSS** | အလှဆင်ခြင်း (Styling / Design) | အသားအရေ၊ အဝတ်အစား / အိမ်ကို ဆေးသုတ်ခြင်း |
| **JavaScript** | လှုပ်ရှားမှုနှင့် လုပ်ဆောင်ချက် (Interactivity) | ဦးနှောက်နဲ့ လှုပ်ရှားမှု / မီးခလုတ်ဖွင့်ပိတ်ခြင်း |

---

## ၃။ HTML Document တစ်ခု၏ အခြေခံဖွဲ့စည်းပုံ (Basic Structure)

HTML ဖိုင်တိုင်း (`.html` ဖိုင်) မှာ အောက်ပါ အခြေခံဖွဲ့စည်းပုံ ပါဝင်ပါတယ်-

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Web Page</title>
</head>
<body>
  <h1>မင်္ဂလာပါ</h1>
  <p>ဒါကတော့ HTML စာမျက်နှာတစ်ခု ဖြစ်ပါတယ်။</p>
</body>
</html>
```

### တစ်ခုချင်းစီ၏ လုပ်ဆောင်ချက်များ
1. `<!DOCTYPE html>`: ဒီဖိုင်ဟာ **HTML5** စံနှုန်းနဲ့ ရေးထားကြောင်း Web Browser ကို အသိပေးတာ ဖြစ်ပါတယ်။
2. `<html> ... </html>`: HTML စာမျက်နှာတစ်ခုလုံးကို ခြုံငုံထားတဲ့ **Root Element** ဖြစ်ပါတယ်။
3. `<head> ... </head>`: စာမျက်နှာနဲ့ ဆိုင်တဲ့ အချက်အလက် (**Metadata**) တွေ ထည့်တဲ့နေရာပါ။ Browser Screen ပေါ်မှာ တိုက်ရိုက်မမြင်ရပါဘူး။
   - `<meta charset="UTF-8">`: မြန်မာစာအပါအဝင် ဘာသာစကားမျိုးစုံ မှန်ကန်စွာ ပေါ်စေဖို့ သုံးပါတယ်။
   - `<meta name="viewport" ...>`: ဖုန်း၊ Tablet နဲ့ ကွန်ပျူတာ Screen အရွယ်အစားအလိုက် အဆင်ပြေအောင် ညှိပေးဖို့ သုံးပါတယ်။
   - `<title>`: Browser Tab ပေါ်မှာ ပေါ်မယ့် ခေါင်းစဉ် ဖြစ်ပါတယ်။
4. `<body> ... </body>`: Website ကို ဝင်ကြည့်သူ (User) တွေ မြင်တွေ့ရမယ့် စာသား၊ ပုံ၊ ဗီဒီယို၊ ခလုတ် အားလုံးကို ဒီအထဲမှာ ရေးရပါတယ်။

---

## ၄။ Tag, Element နှင့် Attribute ဆိုတာဘာလဲ?

### Element (အစိတ်အပိုင်း)
Opening Tag, Content နဲ့ Closing Tag တို့ စုပေါင်းထားတာကို **HTML Element** လို့ ခေါ်ပါတယ်။

```html
<p>ဒါက စာပိုဒ်တစ်ခုပါ။</p>
```
- `<p>` = **Opening Tag** (အဖွင့် Tag)
- `ဒါက စာပိုဒ်တစ်ခုပါ။` = **Content** (အကြောင်းအရာ)
- `</p>` = **Closing Tag** (အပိတ် Tag)

### Void / Self-Closing Elements
တချို့ Tag တွေမှာ Content မပါဝင်တဲ့အတွက် Closing Tag မလိုအပ်ပါဘူး-
- `<br>` (စာကြောင်းဆင်းရန်)
- `<hr>` (အလျားလိုက် မျဉ်းကြောင်းဆွဲရန်)
- `<img>` (ပုံထည့်ရန်)
- `<input>` (စာရိုက်ထည့်ရန် Box)

### Attributes (ဂုဏ်သတ္တိများ)
HTML Element တွေကို ထပ်ဆောင်းအချက်အလက် ပေးချင်တဲ့အခါ Opening Tag ထဲမှာ `name="value"` ပုံစံနဲ့ **Attribute** တွေ ထည့်ရေးရပါတယ်။

```html
<a href="https://www.google.com" target="_blank">Google သို့သွားရန်</a>
<img src="photo.jpg" alt="ရှုခင်းပုံ" width="300">
```
- `href`: Link သွားမယ့် URL လိပ်စာ
- `src`: ပုံဖိုင်တည်နေရာ (Source)
- `alt`: ပုံမပေါ်တဲ့အခါ (သို့မဟုတ် Screen Reader အတွက်) ပြမယ့် စာသား

---

## ၅။ အသုံးများသော HTML Tags များ

- **ခေါင်းစဉ်များ (Headings):** `<h1>` (အကြီးဆုံး) မှ `<h6>` (အသေးဆုံး) အထိ
- **စာပိုဒ် (Paragraph):** `<p>`
- **စာသားအလှဆင်ခြင်း (Text Formatting):**
  - `<strong>` (အရေးကြီးကြောင်း စာလုံးမဲ)
  - `<em>` (အလေးပေးကြောင်း စာလုံးစောင်း)
- **Link ချိတ်ခြင်း:** `<a href="...">...</a>`
- **ပုံထည့်ခြင်း:** `<img src="..." alt="...">`
- **စာရင်းများ (Lists):**
  - `<ul>` (Unordered List - အစက်လေးများဖြင့် စာရင်း)
  - `<ol>` (Ordered List - နံပါတ်စဉ်ဖြင့် စာရင်း)
  - `<li>` (List Item - စာရင်းဝင် အချက်တစ်ခုချင်းစီ)
- **ဇယားများ (Tables):** `<table>`, `<tr>` (Row), `<th>` (Header), `<td>` (Data cell)
- **Form နှင့် Input များ:** `<form>`, `<label>`, `<input>`, `<textarea>`, `<select>`, `<button>`
- **Container များ:**
  - `<div>` (Block-level container — စာကြောင်းအပြည့် နေရာယူ)
  - `<span>` (Inline container — စာသားနေရာသာ ယူ)

---

## ၆။ Semantic HTML (HTML5)

HTML5 မှာ ရိုးရိုး `<div>` တွေချည်း သုံးမယ့်အစား အဲဒီအပိုင်းဟာ ဘာအတွက်လဲဆိုတာ အဓိပ္ပာယ်ဖော်ပြပေးတဲ့ **Semantic Tags** တွေကို သုံးကြပါတယ်-

- `<header>`: Website ရဲ့ ထိပ်ဆုံးအပိုင်း (Logo, Title)
- `<nav>`: Menu bar / Navigation links များ
- `<main>`: စာမျက်နှာရဲ့ အဓိက အကြောင်းအရာ
- `<section>`: အကြောင်းအရာ အပိုင်းအခြားတစ်ခု
- `<article>`: သီးခြားဆောင်းပါး (သို့) Post တစ်ခု
- `<aside>`: ဘေးဘက် Sidebar အကြောင်းအရာ
- `<footer>`: စာမျက်နှာ အောက်ခြေ (Copyright, Contact info)

**Semantic HTML သုံးခြင်းရဲ့ အကျိုးကျေးဇူးများ:**
1. **SEO (Search Engine Optimization):** Google လို Search Engine တွေက Website ရဲ့ အကြောင်းအရာကို ပိုမိုတိကျစွာ နားလည်နိုင်တယ်။
2. **Accessibility:** မျက်မမြင်/အမြင်အာရုံချို့တဲ့သူတွေ သုံးတဲ့ Screen Reader တွေက စာမျက်နှာကို မှန်ကန်စွာ ဖတ်ပြနိုင်တယ်။
3. **Code Readability:** Developer တွေ Code ပြန်ဖတ်တဲ့အခါ ရှင်းလင်းလွယ်ကူတယ်။

---

## ၇။ Browser က HTML ကို ဘယ်လိုအလုပ်လုပ်စေသလဲ?

1. Browser က `.html` ဖိုင်ကို Server ကနေ (သို့မဟုတ် စက်ထဲကနေ) ဖတ်ယူပါတယ်။
2. HTML Tag တွေကို အပေါ်ကနေ အောက်ကို တစ်ကြောင်းချင်း ခွဲခြမ်းစိတ်ဖြာ (**Parse**) ပါတယ်။
3. ရလာတဲ့ Element တွေကို Tree ပုံစံ **DOM (Document Object Model)** အဖြစ် Memory ထဲမှာ တည်ဆောက်ပါတယ်။
4. CSS Styling တွေနဲ့ ပေါင်းစပ်ပြီး User မြင်ရမယ့် Screen ပေါ်မှာ **Render** လုပ်ပေးပါတယ်။
