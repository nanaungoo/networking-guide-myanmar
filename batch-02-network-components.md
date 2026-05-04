# 🟢 Batch 02 — Network Components

> **အဆင့်:** Beginner
> **ကြာချိန်:** ၁-၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. IP Address
2. Nodes
3. Routers
4. Switches နှင့် Switching Types
5. Ports
6. Gateways

---

## 1. IP Address

**IP Address (Internet Protocol Address)** ဆိုသည်မှာ **IP network ထဲရှိ device တိုင်းကို ပေးထားသော unique နံပါတ်** ဖြစ်ပါသည်။

### IP Address ၏ အခန်းကဏ္ဍ

- Device ၏ **host network** ကို ဖော်ပြခြင်း
- Network ပေါ်တွင် device ၏ **တည်နေရာ**ကို သတ်မှတ်ပေးခြင်း
- Device တစ်ခုမှ အခြား device တစ်ခုသို့ data ပို့သောအခါ data ၏ **"header"** တွင် sender နှင့် receiver နှစ်ခုလုံး၏ IP address ပါဝင်ခြင်း

### IP Address အမျိုးအစားများ

| Type | ဖော်ပြချက် | ဥပမာ |
|------|-------------|--------|
| **IPv4** | 32-bit, dotted decimal | 192.168.1.1 |
| **IPv6** | 128-bit, hexadecimal | 2001:0db8::1 |
| **Public IP** | Internet ပေါ်တွင် unique | ISP မှ ပေးခြင်း |
| **Private IP** | Local network အတွင်း | 192.168.x.x, 10.x.x.x |
| **Static IP** | ပြောင်းလဲခြင်း မရှိ | Server များအတွက် |
| **Dynamic IP** | DHCP မှ ပေးခြင်း | Client device များအတွက် |

---

## 2. Nodes

**Node** ဆိုသည်မှာ **data ကို receive, send, create သို့မဟုတ် store လုပ်နိုင်သော network connection point** ဖြစ်ပါသည်။

### Node ဆိုတာ အဘယ်နည်း

Node ဆိုသည်မှာ **network တစ်ခုထဲတွင် information ကို recognize, process နှင့် transmit လုပ်နိုင်သော မည်သည့် device ကိုမဆို** ဆိုလိုပါသည်။

### Node ဖြစ်နိုင်သော device များ

- Computers (desktop, laptop)
- Printers
- Modems
- Bridges
- Switches
- Servers
- Mobile devices

### Node တစ်ခုစီတွင် —

- **Identification** တစ်ခု ရှိရမည် (IP address သို့မဟုတ် MAC address)
- Network ကို **access** လုပ်နိုင်ရမည်

---

## 3. Routers

**Router** ဆိုသည်မှာ **network အမျိုးမျိုးကြား data "packets" များကို ပို့ဆောင်ပေးသော physical သို့မဟုတ် virtual device** ဖြစ်ပါသည်။

### Router ၏ လုပ်ဆောင်ပုံ

```
Network A ──→ [Router] ──→ Network B
                │
    1. Packet ကို လက်ခံရရှိသည်
    2. Packet အတွင်းရှိ data ကို analyze လုပ်သည်
    3. အကောင်းဆုံး transmission path ကို ဆုံးဖြတ်သည်
    4. Routing algorithm ကို အသုံးပြုပြီး packet ကို forward လုပ်သည်
    5. Destination node ဆီသို့ ရောက်ရှိသည်
```

### Router ၏ အဓိက လုပ်ငန်းတာဝန်များ

| Function | ဖော်ပြချက် |
|----------|-------------|
| **Routing** | Data ကို အကောင်းဆုံးလမ်းကြောင်းဖြင့် ပို့ခြင်း |
| **Packet Forwarding** | Packet များကို destination ဆီ ပို့ခြင်း |
| **NAT** | Private IP ကို Public IP အဖြစ် ပြောင်းပေးခြင်း |
| **Firewall** | Basic security filtering |
| **DHCP** | IP address များ ပေးဝေခြင်း |

---

## 4. Switches နှင့် Switching Types

### Switch ဆိုတာ ဘာလဲ

**Switch** ဆိုသည်မှာ **network device များကို ချိတ်ဆက်ပေးပြီး network တစ်ခုအတွင်း node-to-node communication ကို စီမံပေးသော device** ဖြစ်ပါသည်။

### Router နှင့် Switch ကွာခြားချက်

| Aspect | Router | Switch |
|--------|--------|--------|
| **လုပ်ဆောင်ပုံ** | Network အမျိုးမျိုးကြား data ပို့ခြင်း | Network တစ်ခုအတွင်း data ပို့ခြင်း |
| **Layer** | Network Layer (L3) | Data Link Layer (L2) |
| **Address** | IP address ကို အသုံးပြု | MAC address ကို အသုံးပြု |
| **Function** | Internetwork communication | Intra-network communication |

### Switching Types ၃ မျိုး

**က) Circuit Switching**
- Network ထဲတွင် node များကြား **dedicated communication path** တစ်ခု တည်ဆောက်ပေးခြင်း
- အခြား traffic များ ထိုလမ်းကြောင်းကို ဖြတ်၍ မသွားနိုင်ပါ
- Transmission တိုင်းတွင် **full bandwidth** ရရှိခြင်း
- ဥပမာ: Traditional telephone network

**ခ) Message Switching**
- **Message တစ်ခုလုံး**ကို source node မှ destination node သို့ ပို့ခြင်း
- Switch တစ်ခုမှ တစ်ခုသို့ hop ခုန်ပြီး ပို့ခြင်း
- Store-and-forward approach

**ဂ) Packet Switching**
- Data ကို **independent components (packets)** များအဖြစ် ခွဲခြင်း
- Network resources ကို ပိုထိရောက်စွာ အသုံးပြုခြင်း
- Packet များသည် **ကွဲပြားသောလမ်းကြောင်း**များဖြင့် သွားနိုင်ပြီး destination တွင် ပြန်စုစည်းခြင်း
- ယနေ့ internet ၏ အဓိက နည်းပညာ

```
Circuit Switching:     Message Switching:      Packet Switching:
A ═══════ B            A ── S1 ── S2 ── B     A ─┬─ S1 ─┬─ B
(dedicated path)       (whole message)         │       │
                                               └─ S2 ──┘
                                               (split packets)
```

---

## 5. Ports

**Port** ဆိုသည်မှာ **network device များကြား specific connection** ကို ဖော်ပြပြီး unique number ဖြင့် သတ်မှတ်ထားပါသည်။

### Port နှင့် IP Address ဆက်စပ်ပုံ

```
IP Address = Hotel ၏ လိပ်စာ
Port       = Hotel အတွင်းရှိ အခန်းနံပါတ်
```

Computer များသည် **port number** ကို အသုံးပြုပြီး **မည်သည့် application, service သို့မဟုတ် process** က message ကို လက်ခံရမည်ကို ဆုံးဖြတ်ပါသည်။

### အသုံးများသော Port Numbers

| Port | Protocol | အသုံးပြုပုံ |
|------|----------|-------------|
| **20/21** | FTP | File transfer |
| **22** | SSH | Secure remote access |
| **25** | SMTP | Email sending |
| **53** | DNS | Domain name resolution |
| **80** | HTTP | Web browsing |
| **443** | HTTPS | Secure web browsing |
| **3306** | MySQL | Database |

---

## 6. Gateways

**Gateway** ဆိုသည်မှာ **network နှစ်ခုကြား communication ကို လွယ်ကူချောမွေ့စေသော hardware device** ဖြစ်ပါသည်။

### Gateway ၏ လုပ်ဆောင်ပုံ

- **Routers, firewalls** နှင့် အခြား gateway devices များသည် —
  - **Rate converters** — data speed ကို ညှိပေးခြင်း
  - **Protocol translators** — protocol အမျိုးမျိုးကြား translate လုပ်ပေးခြင်း
- **မတူညီသော network** များကြား (ဥပမာ — Windows computer မှ Linux server သို့) communicate လုပ်နိုင်အောင် ကူညီပေးခြင်း

### Gateway vs Router

| Aspect | Gateway | Router |
|--------|---------|--------|
| **Function** | Protocol conversion | Packet forwarding |
| **Layer** | All layers | Network layer |
| **Complexity** | ပိုရှုပ်ထွေး | ပိုရိုးရှင်း |
| **Use** | incompatible network များကြား | compatible network များကြား |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. IP Address ဆိုတာ ဘာလဲ IPv4 နှင့် IPv6 ကွာခြားချက်ကို table ဖြင့် နှိုင်းယှဉ်ပါ
2. Router နှင့် Switch ကွာခြားချက်ကို diagram ဖြင့် ရှင်းပြပါ
3. Packet Switching ဆိုတာ ဘာကြောင့် Circuit Switching ထက် ပိုထိရောက်သနည်း ရှင်းပြပါ
4. Port number 10 ခုကို ၎င်းတို့၏ protocol နှင့်တကွ စာရင်းပြုပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — Networking Components](https://www.ibm.com/think/topics/networking)
- [Cisco — What is a Router?](https://www.cisco.com/c/en/us/products/routers/what-is-a-router.html)
- [Cloudflare — What is an IP Address?](https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/)

---

**⬅️ [Batch 01 — Networking Fundamentals](./batch-01-networking-fundamentals.md)** | **➡️ [Batch 03 — Network Types](./batch-03-network-types.md)**
