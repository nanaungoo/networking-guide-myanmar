# 🟡 Batch 04 — Network Architecture & Topology

> **အဆင့်:** Intermediate
> **ကြာချိန်:** ၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-03 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Network Architecture ဆိုတာ ဘာလဲ
2. Peer-to-Peer (P2P) Architecture
3. Client-Server Architecture
4. Hybrid Architecture
5. Network Topology အမျိုးအစားများ

---

## 1. Network Architecture ဆိုတာ ဘာလဲ

**Network Architecture** ဆိုသည်မှာ **computer network အတွက် theoretical framework** ဖြစ်ပြီး **design principles နှင့် communication protocols** များကို ပါဝင်ပါသည်။

Architecture ဆိုသည်မှာ network ၏ **သီအိုရီ framework** ဖြစ်ပြီး topology ဆိုသည်မှာ **လက်တွေ့ အကောင်အထည်ဖော်ပုံ** ဖြစ်ပါသည်။

---

## 2. Peer-to-Peer (P2P) Architecture

**P2P Architecture** တွင် computer နှစ်လုံး (သို့) ထို့ထက်ပို၍ **"peers"** အဖြစ် ချိတ်ဆက်ထားပြီး network ပေါ်တွင် **တူညီသော power နှင့် privileges** ရှိပါသည်။

### P2P ၏ ထူးခြားချက်များ

```
┌──────────────────────────────────────────┐
│           P2P NETWORK                    │
│                                          │
│  ┌──────┐      ┌──────┐      ┌──────┐   │
│  │Peer A│←────→│Peer B│←────→│Peer C│   │
│  │Client│      │Client│      │Client│   │
│  │Server│      │Server│      │Server│   │
│  └──────┘      └──────┘      └──────┘   │
│                                          │
│  ❌ Central server မလိုအပ်                │
│  ✅ ကွန်ပျူတာတိုင်း client ရော           │
│     server ပါ ဖြစ်သည်                   │
└──────────────────────────────────────────┘
```

- **Central server** မလိုအပ်ပါ
- Computer တိုင်းသည် **client ရော server ပါ** ဖြစ်ပါသည်
- ကိုယ်ပိုင် resource များ (storage, memory, bandwidth, processing power) ကို **share** လုပ်ပါသည်

### P2P ဥပမာ

- Research organization တစ်ခုတွင် team member များက large dataset များကို workstation များကြား **တိုက်ရိုက် share** လုပ်ခြင်း
- BitTorrent file sharing

---

## 3. Client-Server Architecture

**Client-Server Network** တွင် **central server** (သို့) server အုပ်စုက resource များကို စီမံပြီး client device များကို service ပေးပါသည်။

### Client-Server ၏ ထူးခြားချက်များ

```
┌──────────────────────────────────────────┐
│       CLIENT-SERVER NETWORK              │
│                                          │
│  ┌──────┐  ┌──────┐  ┌──────┐           │
│  │Client│  │Client│  │Client│           │
│  │  A   │  │  B   │  │  C   │           │
│  └──┬───┘  └──┬───┘  └──┬───┘           │
│     │         │         │                │
│     └─────────┼─────────┘                │
│               │                          │
│        ┌──────┴──────┐                   │
│        │   SERVER    │                   │
│        │  (Central)  │                   │
│        └─────────────┘                   │
│                                          │
│  ✅ Client များကြား resource share       │
│     မလုပ်ပါ — server မှတစ်ဆင့်သာ       │
│     ဆက်သွယ်ပါ                           │
│  ✅ "Tiered architecture" ဟုလည်း       │
│     ခေါ်ပါသည်                          │
└──────────────────────────────────────────┘
```

### Client-Server ဥပမာ

Corporate environment တွင် employees (clients) များက central HR system (server) ကို အသုံးပြုပြီး —
- Personal data စီမံခြင်း
- Leave request တင်ခြင်း
- Internal document ကြည့်ရှုခြင်း

---

## 4. Hybrid Architecture

**Hybrid Architecture** သည် **P2P နှင့် Client-Server** နှစ်မျိုးလုံး၏ အစိတ်အပိုင်းများကို ပေါင်းစပ်ထားပါသည်။

```
┌──────────────────────────────────────────┐
│         HYBRID ARCHITECTURE              │
│                                          │
│  ┌─────────────────┐  ┌──────────────┐   │
│  │ Central Server  │  │ P2P File     │   │
│  │ (Authentication)│  │ Sharing      │   │
│  └────────┬────────┘  └──────┬───────┘   │
│           │                  │            │
│     ┌─────┴──────────────────┴─────┐     │
│     │     Local P2P Network        │     │
│     └──────────────────────────────┘     │
│                                          │
│  • Centralized services                  │
│    (user authentication)                 │
│  • P2P capabilities                      │
│    (local file sharing)                  │
└──────────────────────────────────────────┘
```

---

## 5. Network Topology အမျိုးအစားများ

**Network Topology** ဆိုသည်မှာ network ပေါ်ရှိ **node များနှင့် links များ၏ physical နှင့် logical arrangement** ဖြစ်ပါသည်။

- Hardware (routers, switches, cables)
- Software (apps, OS)
- Transmission media (wired, wireless)

အားလုံး ပါဝင်ပါသည်။

### 5.1 Bus Topology

```
  ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐
  │Node1│   │Node2│   │Node3│   │Node4│
  └──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘
     │         │         │         │
  ═══╪═════════╪═════════╪═════════╪═══  ← Main Cable (Bus)
```

- Network node တိုင်းကို **main cable** တစ်ခုတည်းသို့ တိုက်ရိုက် ချိတ်ဆက်ထားခြင်း
- **ရိုးရှင်း**ပြီး **ကုန်ကျစရိတ်နည်း**ပါသည်
- Main cable ပျက်သွားပါက **network တစ်ခုလုံး ရပ်တန့်**သွားပါသည်

### 5.2 Ring Topology

```
  ┌─────┐       ┌─────┐
  │Node1│──────→│Node2│
  └─────┘       └─────┘
     ↑               │
     │               ↓
  ┌─────┐       ┌─────┐
  │Node4│←──────│Node3│
  └─────┘       └─────┘
```

- Node များကို **loop** ပုံစံဖြင့် ချိတ်ဆက်ထားခြင်း
- Device တိုင်းတွင် **neighbor အတိအကျ နှစ်ခု** ရှိပါသည်
- ကပ်လျက် node များ (adjacent pairs) ကို **တိုက်ရိုက်** ချိတ်ဆက်ထားပြီး
- ကပ်လျက်မဟုတ်သော node များကို **intermediary nodes** မှတစ်ဆင့် ချိတ်ဆက်ထားပါသည်

### 5.3 Star Topology

```
         ┌─────┐
         │Node1│
         └──┬──┘
            │
  ┌─────┐   │   ┌─────┐
  │Node2│───┼───│Node3│
  └─────┘   │   └─────┘
            │
  ┌─────┐   │   ┌─────┐
  │Node4│───┘   │Node5│
  └─────┘       └─────┘
         │
    ┌────┴────┐
    │  HUB    │  ← Central Hub
    └─────────┘
```

- **Single central hub** တစ်ခုမှတစ်ဆင့် node အားလုံးကို **တိုက်ရိုက်မဟုတ်ဘဲ** ချိတ်ဆက်ထားခြင်း
- Hub ပျက်သွားပါက network တစ်ခုလုံး ရပ်တန့်ပါသည်
- သို့သော် node တစ်ခု ပျက်သွားပါက အခြား node များ ထိခိုက်မှု မရှိပါ

### 5.4 Mesh Topology

Mesh topologies သည် node များကြား **overlapping connections** များဖြင့် သတ်မှတ်ထားပါသည်။

**Full Mesh:**
```
  ┌─────┐───────┌─────┐
  │Node1│       │Node2│
  └──┬──┘       └──┬──┘
     │    ╲   ╱    │
     │     ╲ ╱     │
     │      ╳      │
     │     ╱ ╲     │
     │    ╱   ╲    │
  ┌──┴──┐       ┌──┴──┐
  │Node3│───────│Node4│
  └─────┘       └─────┘
```

- **Full Mesh:** Network node တိုင်းက အခြား node တိုင်းကို ချိတ်ဆက်ထားခြင်း
  - **အမြင့်ဆုံး resilience** ရရှိခြင်း
  - ကုန်ကျစရိတ် များပြီး ရှုပ်ထွေးပါသည်

- **Partial Mesh:** Node အချို့သာ ချိတ်ဆက်ထားခြင်း
  - ပိုမို **ကုန်ကျစရိတ်သက်သာ**ပြီး ရိုးရှင်းပါသည်

### Mesh Network ၏ ထူးခြားချက်များ

- **Self-configuration** စွမ်းရည် ရှိခြင်း
- **Self-organization** စွမ်းရည် ရှိခြင်း
- Routing process ကို **automate** လုပ်ပေးခြင်း
- Network က **အမြန်ဆုံး၊ ယုံကြည်ရဆုံး data path** ကို ကိုယ်တိုင် ရှာဖွေပေးခြင်း

---

## Topology နှိုင်းယှဉ်ချက်

| Topology | အားသာချက် | အားနည်းချက် | Best For |
|----------|-------------|----------------|----------|
| **Bus** | ရိုးရှင်း၊ ဈေးပေါ | Single point of failure | Small, temporary networks |
| **Ring** | Equal access | Single point of failure | Token ring networks |
| **Star** | Easy to manage | Hub dependency | Office LANs |
| **Mesh** | High resilience | Complex, expensive | Critical infrastructure |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. P2P နှင့် Client-Server architecture ကို comparison table ဖြင့် နှိုင်းယှဉ်ပါ
2. Topology ၄ မျိုးအတွက် သင့် organization တွင် အသုံးပြုနိုင်သော ဥပမာများ ရေးပါ
3. Full Mesh နှင့် Partial Mesh ကွာခြားချက်ကို diagram ဖြင့် ရှင်းပြပါ
4. Star topology တွင် central hub ပျက်သွားပါက ဘာဖြစ်မည်ကို ရှင်းပြပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — Network Topology](https://www.ibm.com/think/topics/network-topology)
- [Cisco — Network Topologies](https://www.cisco.com/)
- [Cloudflare — Network Architecture](https://www.cloudflare.com/)

---

**⬅️ [Batch 03 — Network Types](./batch-03-network-types.md)** | **➡️ [Batch 05 — Protocols & Models](./batch-05-protocols-models.md)**
