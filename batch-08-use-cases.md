# 🔴 Batch 08 — Network Use Cases & Applications

> **အဆင့်:** Advanced
> **ကြာချိန်:** ၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-07 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Efficient Data Transfer
2. Network-Based Storage (SAN vs NAS)
3. Knowledge Sharing & Collaboration
4. Enterprise Network Design
5. Hybrid & Multicloud Networking

---

## 1. Efficient Data Transfer

Networking သည် **ဒီဂျစ်တယ် ဆက်သွယ်ရေး ပုံစံ တိုင်း**ကို enable လုပ်ပါသည် —

| Use Case | Description | Protocol |
|----------|-------------|----------|
| **Email** | စာပို့ခြင်း | SMTP, IMAP, POP3 |
| **Messaging** | အချိန်နှင့်တပြေးညီ စာပို့ခြင်း | WebSocket, XMPP |
| **File Sharing** | ဖိုင်များ မျှဝေခြင်း | FTP, SMB, NFS |
| **Video Calls** | ဗီဒီယို ခေါ်ဆိုခြင်း | WebRTC, SIP |
| **Streaming** | ဗီဒီယို/အသံ ကြည့်ရှုခြင်း | RTMP, HLS |

### Data Transfer Optimization

- **Compression** — data အရွယ်အစား လျှော့ချခြင်း
- **Caching** — frequently accessed data ကို ယာယီသိမ်းခြင်း
- **CDN** — content ကို user နှင့် ပိုနီးအောင် ပို့ခြင်း
- **Protocol Optimization** — TCP window sizing, connection pooling

---

## 2. Network-Based Storage

Networking မရှိဘဲ organization များသည် data ကို **individual data repository** များတွင် သိမ်းဆည်းရမည်ဖြစ်ပြီး big data ခေတ်တွင် ၎င်းသည် **မတတ်နိုင်**ပါ။

### SAN vs NAS

```
┌──────────────────────────────────────────────────┐
│              NETWORK STORAGE                      │
├────────────────────┬─────────────────────────────┤
│       SAN          │          NAS                 │
│  (Storage Area     │  (Network Attached          │
│   Network)         │   Storage)                  │
├────────────────────┼─────────────────────────────┤
│  High-speed block  │  File-level storage         │
│  storage           │  over standard network      │
│                    │                             │
│  → Databases       │  → File sharing             │
│  → Virtualization  │  → Collaboration            │
│  → Mission-critical│  → Backup                   │
└────────────────────┴─────────────────────────────┘
```

| Aspect | SAN | NAS |
|--------|-----|-----|
| **Storage Type** | Block storage | File storage |
| **Speed** | အလွန်မြန် | အလယ်အလတ် |
| **Protocol** | Fibre Channel, iSCSI | NFS, SMB/CIFS |
| **Use Case** | Mission-critical apps | General file sharing |
| **Cost** | ပိုမြင့် | ပိုသက်သာ |
| **Complexity** | ပိုရှုပ်ထွေး | ပိုရိုးရှင်း |

---

## 3. Knowledge Sharing & Collaboration

Networked data သည် —

- **Request နှင့် fetch** လုပ်ရ ပိုလွယ်ကူခြင်း
- User နှင့် client များက network device များထံမှ **ပိုမြန်သော response** ရရှိခြင်း
- Team များအတွက် **ပိုမိုလွယ်ကူသော collaboration** ဖြစ်ခြင်း
- Technology နှင့် enterprise များ ဖွံ့ဖြိုးတိုးတက်လာသည်နှင့်အမျှ **information sharing ပိုလွယ်ကူ**ခြင်း

---

## 4. Enterprise Network Design

### Enterprise Network Architecture

```
┌──────────────────────────────────────────────────────┐
│              ENTERPRISE NETWORK                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  INTERNET                                            │
│     │                                                │
│  ┌──┴──┐                                             │
│  │Edge │ ← Firewall, DDoS Protection                │
│  │Router│                                            │
│  └──┬──┘                                             │
│     │                                                │
│  ┌──┴──────┐                                         │
│  │  Core   │ ← Core Switch, Load Balancer            │
│  │ Network │                                         │
│  └──┬──┬───┘                                         │
│     │  │                                             │
│  ┌──┴┐┌┴──┐                                          │
│  │DMZ││LAN│ ← Server Zone, User Zone                 │
│  └───┘└───┘                                          │
│     │  │                                             │
│  ┌──┴┐┌┴──────┐                                      │
│  │WAN││Data   │ ← Branch offices, Data center        │
│  │   ││Center │                                      │
│  └───┘└───────┘                                      │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Design Principles

| Principle | ဖော်ပြချက် |
|-----------|-------------|
| **Redundancy** | Single point of failure ရှောင်ရှားခြင်း |
| **Scalability** | လိုအပ်သလို တိုးချဲ့နိုင်ခြင်း |
| **Segmentation** | Network ကို အပိုင်းများ ခွဲခြင်း (VLAN) |
| **Security** | Defense in depth approach |
| **Performance** | QoS, traffic management |

---

## 5. Hybrid & Multicloud Networking

### Hybrid Cloud Networking

Organization များသည် **on-premises infrastructure** နှင့် **cloud environment** များကြား **seamless connectivity** ကို ပိုမို လိုအပ်လာပါသည်။

```
┌─────────────┐          ┌─────────────┐
│  On-Premises│          │   Cloud     │
│  Data Center│←────────→│  (AWS/Azure)│
│             │  VPN /    │             │
│  ┌───────┐  │  Direct   │  ┌───────┐  │
│  │Legacy │  │  Connect  │  │Cloud  │  │
│  │Apps   │  │           │  │Native │  │
│  └───────┘  │           │  └───────┘  │
└─────────────┘           └─────────────┘
```

### Multicloud Networking

| Strategy | ဖော်ပြချက် |
|----------|-------------|
| **Single Cloud** | Provider တစ်ခုတည်း အသုံးပြုခြင်း |
| **Multicloud** | Provider အမျိုးမျိုး အသုံးပြုခြင်း |
| **Hybrid Cloud** | On-premises + Cloud ပေါင်းစပ်ခြင်း |

### Multicloud Challenge များ

| Challenge | Solution |
|-----------|----------|
| **Connectivity** | Cloud interconnect services |
| **Security** | Consistent security policy |
| **Management** | Unified management platform |
| **Cost** | FinOps practices |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. SAN နှင့် NAS ကို comparison table ဖြင့် နှိုင်းယှဉ်ပါ
2. Enterprise network architecture diagram တစ်ခု ဒီဇိုင်းဆွဲပါ
3. Hybrid cloud networking strategy တစ်ခု ရေးဆွဲပါ
4. Network-based storage solution ရွေးချယ်ရာတွင် ထည့်သွင်းစဉ်းစားရမည့် factor များကို စာရင်းပြုပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — SAN vs NAS](https://www.ibm.com/think/topics/san-vs-nas)
- [IBM Think — Hybrid Cloud](https://www.ibm.com/think/topics/hybrid-cloud)
- [IBM Think — Multicloud](https://www.ibm.com/think/topics/multicloud)

---

**⬅️ [Batch 07 — Network Security](./batch-07-network-security.md)** | **➡️ [Batch 09 — AI & Network Operations](./batch-09-ai-network-operations.md)**
