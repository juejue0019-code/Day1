# JavaScript (JS) ဆိုတာဘာလဲ?

**JavaScript (JS)** ဆိုတာ Website တွေကို အသက်ဝင်လှုပ်ရှားစေပြီး User နဲ့ အပြန်အလှန် တုံ့ပြန်နိုင်အောင် (**Interactivity & Logic**) တည်ဆောက်ပေးတဲ့ **Programming Language** တစ်ခု ဖြစ်ပါတယ်။

> **မှတ်ချက်:** HTML နဲ့ CSS က Programming Language မဟုတ်ပေမယ့် **JavaScript ကတော့ စစ်မှန်တဲ့ Programming Language** ဖြစ်ပါတယ်။ တွက်ချက်မှုတွေ၊ အခြေအနေစစ်ဆေးမှုတွေ (`if/else`)၊ ထပ်ခါတလဲလဲ လုပ်ဆောင်မှုတွေ (`loop`) နဲ့ Server ဆီ Data ပို့/ယူတာတွေကို လုပ်ဆောင်နိုင်ပါတယ်။

---

## ၁။ JavaScript ကို ဘယ်နေရာတွေမှာ သုံးသလဲ?

- **Frontend (Browser):** ခလုတ်နှိပ်ရင် Menu ပွင့်လာတာ၊ Form စစ်ဆေးတာ၊ API ကနေ Data ယူပြီး Screen ပေါ် ပြတာ (React, Vue, Next.js စသည်)
- **Backend (Server):** **Node.js**, **Bun**, **Deno** တို့ကို သုံးပြီး Database ချိတ်ဆက်ခြင်း၊ API တည်ဆောက်ခြင်း
- **Mobile & Desktop Apps:** React Native (Mobile), Electron / Tauri (Desktop)

---

## ၂။ HTML ထဲ JavaScript ထည့်သွင်းနည်း

### (က) Internal JavaScript
HTML ဖိုင်ရဲ့ `<body>` အောက်ဆုံးနားမှာ `<script>` tag နဲ့ ရေးသားနည်း ဖြစ်ပါတယ်။
```html
<body>
  <h1 id="title">မင်္ဂလာပါ</h1>
  <script>
    console.log("Hello JavaScript!");
  </script>
</body>
```

### (ခ) External JavaScript (အကောင်းဆုံးနည်း)
သီးခြား `.js` ဖိုင် (ဥပမာ `app.js`) ခွဲရေးပြီး `<head>` ထဲမှာ `defer` attribute နဲ့ ချိတ်ဆက်သုံးစွဲနည်း ဖြစ်ပါတယ်။
```html
<head>
  <script src="app.js" defer></script>
</head>
```
> **Tip:** `defer` ထည့်ထားခြင်းဖြင့် HTML တစ်ခုလုံးကို Browser က ဖတ်ပြီးမှသာ JavaScript ကို Run ပေးမှာ ဖြစ်တဲ့အတွက် Element ရှာမတွေ့တဲ့ Error တွေကို ကာကွယ်ပေးပါတယ်။

---

## ၃။ Variables (ကိန်းရှင်များ) ကြေညာခြင်း

Data တွေကို သိမ်းဆည်းဖို့ `const`, `let` နဲ့ `var` တို့ကို သုံးပါတယ်-

```javascript
const siteName = "My Website"; // တန်ဖိုးပြန်ပြောင်းလို့မရ (အသုံးအများဆုံး)
let age = 20;                  // တန်ဖိုးပြန်ပြောင်းလို့ရ
age = 21;
```
- **`const`:** တန်ဖိုးကို ပြန်လည်သတ်မှတ် (Reassign) မလုပ်မယ့်အခါ အမြဲဦးစားပေး သုံးပါ။
- **`let`:** တန်ဖိုးပြောင်းလဲဖို့ လိုအပ်တဲ့အခါ သုံးပါ။
- **`var`:** ခေတ်ဟောင်းပုံစံ ဖြစ်ပြီး Bug ဖြစ်လွယ်တာကြောင့် ယခုခေတ်မှာ မသုံးသင့်တော့ပါ။

---

## ၄။ Data Types (ဒေတာအမျိုးအစားများ)

### Primitive Data Types (အခြေခံ)
1. **String:** စာသား (`"Hello"`, `'မင်္ဂလာပါ'`)
2. **Number:** ကိန်းဂဏန်း (`42`, `3.14`)
3. **Boolean:** မှန်/မှား (`true`, `false`)
4. **Undefined:** တန်ဖိုးမထည့်ရသေးသော Variable
5. **Null:** တန်ဖိုးဗလာဖြစ်ကြောင်း တမင်သတ်မှတ်ထားခြင်း
6. **BigInt / Symbol:** အလွန်ကြီးမားသော ကိန်းများနှင့် ထူးခြားသော Identifier များ

### Non-Primitive / Reference Types
- **Array (စာရင်း):** Data အများကြီးကို စုစည်းသိမ်းဆည်းခြင်း
  ```javascript
  const fruits = ["Apple", "Banana", "Mango"];
  ```
- **Object (အရာဝတ္ထု):** Key-Value ပုံစံဖြင့် အချက်အလက်များ သိမ်းဆည်းခြင်း
  ```javascript
  const user = {
    name: "Aung Aung",
    age: 22,
    isStudent: true
  };
  ```

---

## ၅။ Operators, Conditions နှင့် Loops

### နှိုင်းယှဉ်ခြင်း (Comparison)
- `===` (Strict Equality): တန်ဖိုးရော Data Type ပါ တူမှ `true` ပြန်သည် (အမြဲသုံးပါ)
- `==` (Loose Equality): Type မတူလည်း အလိုအလျောက် ပြောင်းစစ်တတ်၍ ရှောင်ကြဉ်ပါ

### အခြေအနေစစ်ဆေးခြင်း (`if / else`)
```javascript
const score = 85;

if (score >= 80) {
  console.log("ဂုဏ်ထူးဖြင့် အောင်မြင်ပါသည်");
} else {
  console.log("ကြိုးစားပါဦး");
}
```

### ထပ်ခါတလဲလဲ လုပ်ဆောင်ခြင်း (Loops & Array Methods)
```javascript
const numbers = [1, 2, 3, 4];

// for loop
for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}

// Modern Array method (.map)
const doubled = numbers.map((num) => num * 2); // [2, 4, 6, 8]
```

---

## ၆။ Functions (လုပ်ဆောင်ချက်များ)

Code တွေကို ထပ်ခါတလဲလဲ ပြန်သုံးနိုင်အောင် Function အဖြစ် စုစည်းရေးသားပါတယ်-

```javascript
// Function Declaration
function greet(name) {
  return `မင်္ဂလာပါ ${name}`;
}

// Arrow Function (ES6+ ခေတ်သစ်ပုံစံ)
const add = (a, b) => a + b;

console.log(greet("Su Su")); // မင်္ဂလာပါ Su Su
console.log(add(5, 3));      // 8
```

---

## ၇။ DOM Manipulation နှင့် Events

Browser ထဲမှာ HTML Element တွေကို လှမ်းကိုင်တွယ် ပြောင်းလဲတာကို **DOM (Document Object Model) Manipulation** လို့ ခေါ်ပါတယ်။

```html
<button id="btn">နှိပ်ပါ</button>
<p id="message">မနှိပ်ရသေးပါ</p>
```

```javascript
const button = document.querySelector("#btn");
const message = document.querySelector("#message");

button.addEventListener("click", () => {
  message.textContent = "ခလုတ်ကို နှိပ်လိုက်ပါပြီ!";
  message.style.color = "green";
});
```
- `document.querySelector(...)`: HTML Element ကို ရွေးချယ်ခြင်း
- `addEventListener("click", ...)`: User က Click နှိပ်တာ၊ စာရိုက်တာ (`input`) စတဲ့ **Event** တွေကို စောင့်ကြည့်ပြီး တုံ့ပြန်ခြင်း

---

## ၈။ Asynchronous JavaScript (`fetch` နှင့် `async/await`)

Backend Server ဆီကနေ Data လှမ်းတောင်းတဲ့အခါ အချိန်အနည်းငယ် စောင့်ရပါတယ်။ အဲဒီအချိန် Website ကြီး ရပ်တန့် (Freeze) မသွားစေဖို့ **Asynchronous** စနစ် (`Promise`, `async/await`) ကို သုံးပါတယ်-

```javascript
async function getUserData() {
  try {
    const response = await fetch("https://api.example.com/users");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error ဖြစ်သွားပါသည်:", error);
  }
}
```

---

## ၉။ JavaScript ဘယ်လိုအလုပ်လုပ်သလဲ?

1. Browser ထဲမှာ **JavaScript Engine** (ဥပမာ Chrome နဲ့ Node.js မှာ **V8 Engine**) ပါဝင်ပြီး JS Code တွေကို စက်နားလည်တဲ့ Machine Code အဖြစ် ချက်ချင်းပြောင်းလဲ (**JIT Compilation**) Run ပေးပါတယ်။
2. JavaScript ဟာ **Single-Threaded** ဖြစ်ပေမယ့် **Event Loop** စနစ်ကြောင့် Network Request တွေ၊ Timer တွေကို နောက်ကွယ်မှာ စောင့်ဆိုင်းပြီး တစ်ပြိုင်နက်တည်း လုပ်ဆောင်နိုင်သလို အလုပ်လုပ်ပေးပါတယ်။
