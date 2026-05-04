# 🟢 Batch 01 — Networking အခြေခံ (Networking Fundamentals)

> **အဆင့်:** Beginner
> **ကြာချိန်:** ၁-၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Computer basics

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Computer Network ဆိုတာ ဘာလဲ
2. Networking ဆိုတာ ဘာလဲ
3. Communication Protocols ဆိုတာ ဘာလဲ
4. Data ဘယ်လို ရွေ့လျားသလဲ (Email ဥပမာ)
5. Networking ၏ သမိုင်းအကျဉ်း

---

## 1. Computer Network ဆိုတာ ဘာလဲ

**Computer Network** ဆိုသည်မှာ **computing device အမျိုးမျိုးကို ချိတ်ဆက်ထားသော system** ဖြစ်ပြီး၊ ၎င်း device များသည် အချင်းချင်း communicate လုပ်ပြီး resource များကို share လုပ်ကြပါသည်။

Network ဆိုသည်မှာ —

- **Traditional environment** (on-premises data center) မှ **cloud-based environment** အထိ ကျယ်ပြန့်စွာ ပါဝင်ပါသည်
- Device များသည် **physical connection** (ကြိုး) သို့မဟုတ် **wireless connection** (ကြိုးမဲ့) ဖြင့် ချိတ်ဆက်ပါသည်
- **Communication protocols** များကို အသုံးပြု၍ data ကို transmit နှင့် exchange လုပ်ပါသည်

### Network တစ်ခု ဖွဲ့စည်းပုံ

```
┌─────────────────────────────────────────┐
│          COMPUTER NETWORK               │
│                                         │
│  Device A ←──→ Switch ←──→ Device B     │
│     │                      │            │
│     └────── Router ────────┘            │
│                │                        │
│           Gateway ←──→ Internet         │
│                                         │
└─────────────────────────────────────────┘
```

---

## 2. Networking ဆိုတာ ဘာလဲ

**Networking** (သို့) **Computer Networking** ဆိုသည်မှာ **computing device နှစ်ခု (သို့) ထို့ထက်ပို၍ ချိတ်ဆက်ပြီး information နှင့် resource များကို transmit နှင့် exchange လုပ်နိုင်အောင် လုပ်ဆောင်ခြင်း** ဖြစ်ပါသည်။

ချိတ်ဆက်နိုင်သော device များတွင် —

- Desktop computers
- Laptops
- Mobile devices (ဖုန်းများ)
- Routers, Switches
- Applications (application များ)
- Servers, Printers စသည်တို့ ပါဝင်ပါသည်

### Networking ဘာကြောင့် အရေးကြီးသနည်း

Computer networks သည် **ဒီဂျစ်တယ် အတွေ့အကြုံ တိုင်း၏ backbone (ကျောရိုး)** ဖြစ်ပါသည် —

- **Personal communication** — email, messaging, video calls
- **Entertainment** — streaming, gaming, social media
- **Business operations** — cloud services, collaboration, data exchange
- **Global infrastructure** — internet, e-commerce, online services

---

## 3. Communication Protocols ဆိုတာ ဘာလဲ

**Communication Protocol** ဆိုသည်မှာ **network တစ်ခုတွင် data ကို မည်သို့ transmit သို့မဟုတ် exchange လုပ်ရမည်ကို သတ်မှတ်ထားသော စည်းမျဉ်းများ** ဖြစ်ပါသည်။

### Protocol ဘာကြောင့် လိုအပ်သနည်း

- Device အမျိုးမျိုး (Windows, Mac, Linux, iPhone) ကို **တစ်ခုတည်းသော စည်းမျဉ်း**ဖြင့် ချိတ်ဆက်ပေးခြင်း
- Data ကို **စနစ်တကျ** ပို့ဆောင်ပေးခြင်း
- **Error handling** နှင့် **flow control** ကို စီမံပေးခြင်း

### Protocol ဥပမာများ

| Protocol | အသုံးပြုပုံ |
|----------|-------------|
| **HTTP/HTTPS** | Web browsing |
| **SMTP/POP3/IMAP** | Email |
| **FTP** | File transfer |
| **TCP/UDP** | Data transmission |
| **IP** | Addressing & routing |
| **DNS** | Domain name resolution |
| **SSH** | Secure remote access |

---

## 4. Data ဘယ်လို ရွေ့လျားသလဲ — Email ဥပမာ

Email တစ်စောင် ပို့သောအခါ data ဘယ်လို ရွေ့လျားသည်ကို ကြည့်ကြပါစို့ —

### Step-by-step Process

```
Step 1: USER က email ရေးပြီး "Send" ကို နှိပ်သည်
         │
         ▼
Step 2: SMTP / POP3 protocol က sender ၏ wifi ဖြင့်
        message ကို network switches ဆီသို့ ပို့သည်
         │
         ▼
Step 3: Network switches တွင် data ကို compress လုပ်ပြီး
        အစိတ်အပိုင်းငယ်များ (segments) အဖြစ် ခွဲသည်
        နောက်ဆုံးတွင် bits (0 နှင့် 1 များ) အဖြစ် ပြောင်းသည်
         │
         ▼
Step 4: Network gateways က bit stream ကို
        recipient ၏ network ဆီသို့ ပို့သည်
        (data နှင့် communication protocol ကို လိုအပ်သလို convert လုပ်သည်)
         │
         ▼
Step 5: Recipient ၏ computer သို့ ရောက်သောအခါ
        protocol က data ကို receiver network ရှိ
        switches များဖြင့် ဖြတ်သန်းပို့ဆောင်သည်
         │
         ▼
Step 6: Network က original message ကို ပြန်တည်ဆောက်ပြီး
        recipient ၏ inbox ထဲတွင် ဖတ်နိုင်သော
        ပုံစံဖြင့် ရောက်ရှိသည်
```

### Data Transmission တွင် ပါဝင်သော အရာများ

| Component | အခန်းကဏ္ဍ |
|-----------|------------|
| **Protocol (SMTP/POP3)** | Data ပို့ပုံကို စည်းမျဉ်းသတ်မှတ်ပေးခြင်း |
| **WiFi** | Wireless connection ပေးခြင်း |
| **Network Switch** | Data ကို compress နှင့် segment လုပ်ခြင်း |
| **Gateway** | Network အမျိုးမျိုးကြား data ပို့ဆောင်ပေးခြင်း |
| **Bits (0/1)** | Data ၏ အခြေခံ ပုံစံ |

---

## 5. Networking ၏ သမိုင်းအကျဉ်း

```
1960s  → ARPANET — ပထမဆုံး computer network (US Dept. of Defense)
1970s  → TCP/IP protocol ဖန်တီးခြင်း
1980s  → Ethernet စံချိန်စံညွှန်း သတ်မှတ်ခြင်း
1990s → World Wide Web ပေါ်လာခြင်း၊ Internet ထွန်းကားခြင်း
2000s → WiFi ထွန်းကားခြင်း၊ Cloud computing စတင်ခြင်း
2010s → SD-WAN, Cloud networking, 5G
2020s → AI-powered networking, Edge computing, Zero Trust
```

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. Computer Network ဆိုတာ ဘာလဲ သင့်ဘာသာစကားဖြင့် ရှင်းပြပါ
2. Email တစ်စောင် ပို့သောအခါ data ဘယ်လို ရွေ့လျားသည်ကို diagram ဖြင့် ရေးဆွဲပါ
3. Communication Protocol ၅ ခုကို ၎င်းတို့၏ အသုံးပြုပုံနှင့်တကွ စာရင်းပြုပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — Networking](https://www.ibm.com/think/topics/networking)
- [Cisco Networking Basics](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/networking-basics.html)
- [Khan Academy — Internet 101](https://www.khanacademy.org/computing/computers-and-internet)

---

**⬅️ [Main README](./README.md)** | **➡️ [Batch 02 — Network Components](./batch-02-network-components.md)**
