# CSS ဆိုတာဘာလဲ? (Cascading Style Sheets)

**CSS** ဆိုတာ **Cascading Style Sheets** ရဲ့ အတိုကောက်ဖြစ်ပြီး HTML နဲ့ တည်ဆောက်ထားတဲ့ Web Page တွေကို **အရောင်အသွေး၊ စာလုံးဒီဇိုင်း၊ အကွာအဝေး၊ နေရာချထားမှု (Layout)** စသည်ဖြင့် လှပသပ်ရပ်အောင် အလှဆင်ဖို့ အသုံးပြုတဲ့ **Style Sheet Language** တစ်ခု ဖြစ်ပါတယ်။

> **အနှစ်ချုပ်:** HTML က Website ရဲ့ **အရိုးစု (Structure)** ဆိုရင် CSS က Website ရဲ့ **အလှအပနဲ့ ဒီဇိုင်း (Presentation & Design)** ဖြစ်ပါတယ်။

---

## ၁။ CSS ကို HTML ထဲ ထည့်သွင်းနည်း ၃ မျိုး

### (က) Inline CSS
HTML Tag တစ်ခုချင်းစီရဲ့ `style` attribute ထဲမှာ တိုက်ရိုက်ရေးသားနည်း ဖြစ်ပါတယ်။
```html
<h1 style="color: blue; font-size: 24px;">မင်္ဂလာပါ</h1>
```
- **အားနည်းချက်:** Code တွေ ရှုပ်ထွေးလာပြီး ပြန်ပြင်ရခက်တဲ့အတွက် အထူးလိုအပ်မှသာ သုံးသင့်ပါတယ်။

### (ခ) Internal CSS
HTML ဖိုင်ရဲ့ `<head>` အပိုင်းထဲမှာ `<style>` tag ဖွင့်ပြီး ရေးသားနည်း ဖြစ်ပါတယ်။
```html
<head>
  <style>
    h1 {
      color: blue;
      font-size: 24px;
    }
  </style>
</head>
```
- **သုံးသင့်သည့်နေရာ:** စာမျက်နှာတစ်ခုတည်းအတွက် သီးသန့် Style ရေးချင်တဲ့အခါ သုံးပါတယ်။

### (ဂ) External CSS (အကောင်းဆုံးနှင့် အသုံးအများဆုံးနည်း)
သီးခြား `.css` ဖိုင် (ဥပမာ `style.css`) တစ်ခုခွဲရေးပြီး HTML ရဲ့ `<head>` ထဲမှာ `<link>` tag နဲ့ ချိတ်ဆက်သုံးစွဲနည်း ဖြစ်ပါတယ်။
```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```
- **အားသာချက်:** CSS ဖိုင်တစ်ခုတည်းနဲ့ HTML စာမျက်နှာအများကြီးကို ထိန်းချုပ်နိုင်ပြီး Code တွေ သန့်ရှင်းသပ်ရပ်ပါတယ်။

---

## ၂။ CSS Syntax (ရေးသားပုံစံ)

CSS Rule တစ်ခုမှာ **Selector** နဲ့ **Declaration Block** ဆိုပြီး နှစ်ပိုင်း ပါဝင်ပါတယ်-

```css
p {
  color: #333333;
  font-size: 16px;
}
```
- `p` = **Selector** (ဘယ် HTML Element ကို အလှဆင်မလဲ ရွေးချယ်ခြင်း)
- `{ ... }` = **Declaration Block**
- `color` = **Property** (ဘာကို ပြောင်းလဲမလဲ — ဥပမာ အရောင်)
- `#333333` = **Value** (ဘယ်တန်ဖိုး ထားမလဲ)

---

## ၃။ အသုံးများသော CSS Selectors များ

| Selector | ပုံစံ | ရှင်းလင်းချက် |
| :--- | :--- | :--- |
| **Element Selector** | `p { ... }` | `<p>` tag အားလုံးကို ရွေးသည် |
| **Class Selector** | `.card { ... }` | `class="card"` ပါတဲ့ Element အားလုံးကို ရွေးသည် (အကြိမ်များစွာ ပြန်သုံးနိုင်) |
| **ID Selector** | `#header { ... }` | `id="header"` ပါတဲ့ Element တစ်ခုတည်းကို ရွေးသည် (တစ်မျက်နှာမှာ တစ်ခုသာ ရှိသင့်) |
| **Universal Selector** | `* { ... }` | စာမျက်နှာထဲက Element အားလုံးကို ရွေးသည် |
| **Grouping Selector** | `h1, h2, p { ... }` | Element အများကြီးကို တစ်ပြိုင်နက် Style တူတူပေးသည် |
| **Descendant Selector** | `div p { ... }` | `<div>` အထဲမှာ ရှိသမျှ `<p>` အားလုံးကို ရွေးသည် |
| **Pseudo-class** | `button:hover { ... }` | Mouse တင်လိုက်တဲ့အချိန် (`:hover`), Focus ဖြစ်ချိန် (`:focus`) စတဲ့ အခြေအနေအလိုက် Style ပေးသည် |

---

## ၄။ Cascade, Specificity နှင့် Inheritance

CSS ရဲ့ **Cascading** ဆိုတဲ့ စကားလုံးဟာ Rule တွေ ထပ်နေတဲ့အခါ ဘယ် Style က အနိုင်ရမလဲဆိုတာကို ဆုံးဖြတ်ပေးတဲ့ စနစ်ဖြစ်ပါတယ်။

### Specificity (ဦးစားပေးအဆင့်)
Selector တစ်ခုတည်းကို Style နှစ်မျိုးပေးမိရင် ပိုတိကျတဲ့ Selector က အနိုင်ရပါတယ်-
1. **Inline Style** (`style="..."`) — အမြင့်ဆုံး
2. **ID Selector** (`#id`)
3. **Class / Pseudo-class / Attribute** (`.class`, `:hover`)
4. **Element Selector** (`p`, `div`) — အနိမ့်ဆုံး

*(အတူတူဖြစ်နေရင် အောက်ဆုံးမှာ ရေးထားတဲ့ Code က အနိုင်ရပါတယ်။ `!important` ကိုတော့ Code ထိန်းသိမ်းရခက်စေတာကြောင့် အရေးပေါ်မဟုတ်ရင် မသုံးသင့်ပါ။)*

### Inheritance (အမွေဆက်ခံခြင်း)
`color`, `font-family` လို Property တချို့ဟာ Parent Element (ဥပမာ `<body>`) မှာ ပေးလိုက်ရင် အထဲက Child Element တွေဆီ အလိုအလျောက် သက်ရောက်ပါတယ်။

---

## ၅။ CSS Box Model (အလွန်အရေးကြီးသော သဘောတရား)

HTML Element တိုင်းကို CSS က **လေးထောင့်သေတ္တာ (Box)** တစ်ခုအဖြစ် မြင်ပါတယ်။ အဲဒီ Box မှာ အလွှာ ၄ လွှာ ပါဝင်ပါတယ်-

1. **Content:** စာသား (သို့) ပုံ ရှိနေတဲ့ အတွင်းဆုံးအပိုင်း
2. **Padding:** Content နဲ့ Border ကြားက **အတွင်းဘက် အကွာအဝေး**
3. **Border:** Element ကို ပတ်ထားတဲ့ **ဘောင်မျဉ်း**
4. **Margin:** Border ရဲ့ အပြင်ဘက် တခြား Element တွေနဲ့ ခြားထားတဲ့ **အပြင်ဘက် အကွာအဝေး**

```css
* {
  box-sizing: border-box;
}
```
> **Tip:** `box-sizing: border-box;` ထည့်ထားခြင်းအားဖြင့် `width` နဲ့ `height` သတ်မှတ်တဲ့အခါ Padding နဲ့ Border ကြောင့် Box အရွယ်အစား ပိုကြီးထွက်သွားတာမျိုး မဖြစ်တော့ဘဲ Layout ချရတာ ပိုတိကျစေပါတယ်။

---

## ၆။ Display နှင့် Layout နည်းပညာများ

### `display` Property
- `block`: စာကြောင်းတစ်ကြောင်းလုံး အပြည့်ယူသည် (ဥပမာ `<div>`, `<p>`, `<h1>`)
- `inline`: မိမိစာသားနေရာသာ ယူသည်၊ `width`/`height` ပေးမရ (ဥပမာ `<span>`, `<a>`)
- `inline-block`: ဘေးချင်းယှဉ်နေပြီး `width`/`height` ပေးလို့ရသည်
- `none`: Element ကို ဖျောက်ထားသည် (နေရာလည်း မယူတော့ပါ)

### Flexbox (`display: flex;`)
Element တွေကို **တစ်ကြောင်းတည်း (1D — Row သို့မဟုတ် Column)** အလိုက် အလွယ်တကူ နေရာချထား၊ ဗဟိုချိန် (Center) လုပ်ဖို့ သုံးပါတယ်။
```css
.container {
  display: flex;
  justify-content: center; /* အလျားလိုက် ဗဟိုချိန် */
  align-items: center;     /* ဒေါင်လိုက် ဗဟိုချိန် */
  gap: 16px;               /* တစ်ခုနှင့်တစ်ခု အကွာအဝေး */
}
```

### CSS Grid (`display: grid;`)
Element တွေကို **ဇယားကွက်ပုံစံ (2D — Rows နှင့် Columns နှစ်ခုလုံး)** နဲ့ ရှုပ်ထွေးတဲ့ Layout တွေ တည်ဆောက်ဖို့ သုံးပါတယ်။
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* ညီမျှသော Column ၃ ခု */
  gap: 20px;
}
```

---

## ၇။ Responsive Design နှင့် Units

ဖုန်း၊ Tablet နဲ့ Desktop Screen အရွယ်အစားအားလုံးမှာ Website လှပနေစေဖို့ Responsive Design ကို သုံးပါတယ်။

- **အသုံးများသော Units:**
  - `px` (Fixed size)
  - `%` (Parent element ရဲ့ ရာခိုင်နှုန်း)
  - `rem` (Root `<html>` font-size ပေါ် မူတည်သော အရွယ်အစား — Font နဲ့ Spacing တွေအတွက် အကောင်းဆုံး)
  - `vw` / `vh` (Browser Screen အကျယ်/အမြင့် ရာခိုင်နှုန်း)

- **Media Queries (`@media`):** Screen အရွယ်အစားအလိုက် CSS ပြောင်းလဲပေးခြင်း
```css
/* Screen အကျယ် 768px အောက် (ဖုန်း/Tablet) ရောက်ရင် */
@media (max-width: 768px) {
  .grid-container {
    grid-template-columns: 1fr; /* Column ၁ ခုတည်း ပြောင်းမည် */
  }
}
```

---

## ၈။ Browser က CSS ကို ဘယ်လို Render လုပ်သလဲ?

1. Browser က HTML ကို ဖတ်ပြီး **DOM** တည်ဆောက်သလို CSS ကို ဖတ်ပြီး **CSSOM (CSS Object Model)** ကို တည်ဆောက်ပါတယ်။
2. DOM နဲ့ CSSOM နှစ်ခုကို ပေါင်းစပ်ပြီး **Render Tree** ကို ဖန်တီးပါတယ်။
3. Element တစ်ခုချင်းစီရဲ့ အရွယ်အစားနဲ့ နေရာကို တွက်ချက် (**Layout**) ပြီး Screen ပေါ်မှာ အရောင်ခြယ် ပြသ (**Paint**) ပေးပါတယ်။
