# 🟢 Batch 03 — Network Types

> **အဆင့်:** Beginner
> **ကြာချိန်:** ၁-၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-02 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Network Types by Geographical Area
2. Network Types by Transmission Medium
3. Network Types by Communication Type
4. Network Types နှိုင်းယှဉ်ချက်

---

## 1. Network Types by Geographical Area

Network များကို **ဖုံးလွှမ်းသော ပထဝီဧရိယာ** အပေါ် မူတည်၍ ခွဲခြားပါသည်။

### 1.1 LAN (Local Area Network)

**LAN** ဆိုသည်မှာ **ရုံးတစ်ခု၊ ကျောင်းတစ်ခု သို့မဟုတ် ဆေးရုံတစ်ခု** ကဲ့သို့သော **ကန့်သတ်ထားသော ရုပ်ပိုင်းဆိုင်ရာ ဧရိယာ** အတွင်း computer များကို ချိတ်ဆက်ပေးသော network** ဖြစ်ပါသည်။

```
┌─────────────────────────────────┐
│         OFFICE BUILDING         │
│  ┌─────┐  ┌─────┐  ┌─────┐    │
│  │ PC1 │  │ PC2 │  │ PC3 │    │
│  └──┬──┘  └──┬──┘  └──┬──┘    │
│     │        │        │        │
│  ┌──┴────────┴────────┴──┐    │
│  │      Switch (LAN)     │    │
│  └──────────┬────────────┘    │
│          [Router]              │
└────────────┼──────────────────┘
             │ Internet
```

| Attribute | ဖော်ပြချက် |
|-----------|-------------|
| **ဧရိယာ** | အဆောက်အအုံ တစ်ခုအတွင်း |
| **ပိုင်ဆိုင်မှု** | သီးသန့်ပိုင် (privately owned) |
| **Speed** | မြန် (1 Gbps - 10 Gbps) |
| **ဥပမာ** | ရုံး network, ကျောင်း network |

### 1.2 WAN (Wide Area Network)

**WAN** ဆိုသည်မှာ **ဧရိယာကြီးမားသော ဒေသများ (တိုင်းပြည်များ၊ တိုက်များ)** ကြား computer များကို ချိတ်ဆက်ပေးသော network ဖြစ်ပါသည်။

| Attribute | ဖော်ပြချက် |
|-----------|-------------|
| **ဧရိယာ** | တိုင်းပြည် / တိုက် ကျော်လွန် |
| **ပိုင်ဆိုင်မှု** | စုပေါင်း / distributed ownership |
| **Speed** | LAN ထက် နှေး |
| **ဥပမာ** | Internet (ကမ္ဘာ့အကြီးဆုံး WAN) |

### 1.3 MAN (Metropolitan Area Network)

**MAN** ဆိုသည်မှာ **LAN ထက်ကြီးပြီး WAN ထက်ငယ်သော** network ဖြစ်ပါသည်။ မြို့တစ်မြို့ သို့မဟုတ် အစိုးရအဖွဲ့အစည်းများက ပိုင်ဆိုင်ပါသည်။

### 1.4 PAN (Personal Area Network)

**PAN** ဆိုသည်မှာ **လူတစ်ဦးတစ်ယောက်အတွက်** ဝန်ဆောင်မှုပေးသော network ဖြစ်ပါသည်။

- ထုတ်လုပ်သူတူသော device များ (iPhone နှင့် MacBook) ကို ချိတ်ဆက်ပေးခြင်း
- Content, text messages, emails, photos များကို device များကြား share နှင့် sync လုပ်ပေးခြင်း

### 1.5 Cloud Network

**Cloud Network** ဆိုသည်မှာ **WAN အမျိုးအစားတစ်ခု** ဖြစ်ပြီး networking resource များ (routers, firewalls, switches) ကို **virtualize** လုပ်ပြီး public သို့မဟုတ် private cloud platform များမှတစ်ဆင့် ပေးအပ်ပါသည်။

| Traditional WAN | Cloud Network |
|----------------|---------------|
| Physical infrastructure အပေါ် မူတည် | Virtualized resources |
| On-demand scalability နည်း | On-demand scalability များ |
| Manual management | Automation ပါဝင် |

### 1.6 SD-WAN (Software-Defined WAN)

**SD-WAN** ဆိုသည်မှာ **SDN (Software-Defined Networking) principles** ကို အသုံးပြုပြီး disconnected WAN network များကို **centralized management** ဖြင့် စီမံပေးသော virtualized WAN architecture ဖြစ်ပါသည်။

- Branch offices, remote workers, authorized devices များကို ချိတ်ဆက်ပေးခြင်း
- Network performance ကို optimize လုပ်ပေးခြင်း
- Multiple telecommunications infrastructures ကို ပေါင်းစည်းပေးခြင်း

---

## 2. Network Types by Transmission Medium

Network nodes များသည် **wired** (ကြိုးဖြင့်) သို့မဟုတ် **wireless** (ကြိုးမဲ့) connection များဖြင့် message များကို ပို့ဆောင်ပါသည်။

### 2.1 Wired Networks

Wired network device များကို **physical wires နှင့် cables** များဖြင့် ချိတ်ဆက်ပါသည်။

| Cable Type | ဖော်ပြချက် | အသုံးပြုပုံ |
|------------|-------------|-------------|
| **Ethernet (Twisted Pair)** | ကြေးနီကြိုး | LAN connection |
| **Coaxial Cable** | ကြေးနီဗဟိုပြုကြိုး | Cable TV, older LAN |
| **Fiber-Optic Cable** | အလင်းဖြင့် data ပို့ခြင်း | High-speed backbone |

### Cable ရွေးချယ်ရာတွင် ထည့်သွင်းစဉ်းစားရန်

- Network **size** (အရွယ်အစား)
- **Speed** လိုအပ်ချက်
- Device များကြား **physical distance**

### 2.2 Wireless Networks

Wireless networks သည် **ကြိုးများ မလိုအပ်ပါ** — built-in antennae နှင့် sensors ပါသော device များကြား —

- **Infrared** transmission
- **Radio wave** transmission
- **Electromagnetic wave** transmission

ကို အသုံးပြုပါသည်။

| Wireless Type | Standard | Speed | Range |
|--------------|----------|-------|-------|
| **WiFi** | IEEE 802.11 | မြန် | အလယ်အလတ် |
| **Bluetooth** | IEEE 802.15 | အလယ်အလတ် | တို |
| **Cellular (4G/5G)** | 3GPP | မြန် | ကျယ်ပြန့် |
| **Satellite** | အမျိုးမျိုး | အလယ်အလတ် | ကမ္ဘာတစ်ဝိုက် |

---

## 3. Network Types by Communication Type

Network များသည် **data transmission dynamics** အမျိုးမျိုးဖြင့် data ကို ပို့ဆောင်ပါသည်။

### 3.1 Multipoint Networks

- Device **အများအပြား**က channel capacity နှင့် network links ကို **share** လုပ်ခြင်း
- ဥပမာ: Shared Ethernet

### 3.2 Point-to-Point Networks

- Network device များသည် **direct node-to-node link** ကို တည်ဆောက်ပြီး data ပို့ခြင်း
- ဥပမာ: Dedicated leased line

### 3.3 Broadcast Networks

- "Party" (device) အများအပြားက **one-way transmission** ကို **single sending device** မှ လက်ခံရရှိခြင်း
- ဥပမာ: Television stations, Radio stations

### 3.4 VPN (Virtual Private Network)

**VPN** ဆိုသည်မှာ **network endpoint နှစ်ခုကြား secure, point-to-point connection** ဖြစ်ပါသည်။

```
User Device ──→ [Encrypted Tunnel] ──→ VPN Server ──→ Internet
                  │
    User ၏ identity နှင့် data ကို
    hacker များ မမြင်နိုင်အောင်
    ကာကွယ်ပေးသည်
```

- **Encrypted channel** တည်ဆောက်ပေးခြင်း
- User ၏ **identity** နှင့် **access credentials** ကို ကာကွယ်ပေးခြင်း
- **Data transfer** ကို လုံခြုံစေခြင်း

---

## 4. Network Types နှိုင်းယှဉ်ချက်

### Geographical Area အလိုက်

| Type | ဧရိယာ | Speed | Owner | ဥပမာ |
|------|---------|-------|-------|--------|
| **PAN** | လူတစ်ဦး | အလယ်အလတ် | Individual | Phone + Laptop |
| **LAN** | အဆောက်အအုံ | မြန် | Private | Office network |
| **MAN** | မြို့ | အလယ်အလတ် | Government | City network |
| **WAN** | တိုင်းပြည်/တိုက် | အနှေး | Distributed | Internet |
| **Cloud** | ကမ္ဘာတစ်ဝိုက် | မြန် | Cloud provider | AWS, Azure |

### Transmission Medium အလိုက်

| Type | အားသာချက် | အားနည်းချက် |
|------|-------------|----------------|
| **Wired** | မြန်၊ လုံခြုံ | ကုန်ကျစရိတ်၊ တပ်ဆင်ရခက် |
| **Wireless** | လွယ်ကူ၊ ပြောင်းလွယ် | နှေး၊ interference |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. LAN, WAN, MAN, PAN ကို comparison table ဖြင့် နှိုင်းယှဉ်ပါ
2. Wired network နှင့် Wireless network ကွာခြားချက်ကို သင့် organization ဥပမာဖြင့် ရှင်းပြပါ
3. VPN ဆိုတာ ဘာကြောင့် အရေးကြီးသနည်း အချက် ၃ ချက်ဖြင့် ဖော်ပြပါ
4. SD-WAN နှင့် Traditional WAN ကွာခြားချက်ကို diagram ဖြင့် ရှင်းပြပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — Network Types](https://www.ibm.com/think/topics/networking)
- [IBM Think — SD-WAN](https://www.ibm.com/think/topics/sd-wan)
- [IBM Think — VPC](https://www.ibm.com/think/topics/vpc)
- [Cloudflare — What is a VPN?](https://www.cloudflare.com/learning/network-layer/what-is-a-vpn/)

---

**⬅️ [Batch 02 — Network Components](./batch-02-network-components.md)** | **➡️ [Batch 04 — Architecture & Topology](./batch-04-architecture-topology.md)**
