# 🟡 Batch 05 — Communication Protocols & Models

> **အဆင့်:** Intermediate
> **ကြာချိန်:** ၃ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-04 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Communication Protocols အသေးစိတ်
2. TCP/IP Model (4 Layers)
3. OSI Model (7 Layers)
4. TCP/IP နှင့် OSI နှိုင်းယှဉ်ချက်
5. Key Protocols အသေးစိတ်

---

## 1. Communication Protocols အသေးစိတ်

Computer network အားလုံးသည် **communication protocols** များကို လိုက်နာပါသည်။ Protocol ဆိုသည်မှာ network ပေါ်ရှိ node တိုင်းက data ကို share နှင့် receive လုပ်ရန် **လိုက်နာရမည့် စည်းမျဉ်းများ** ဖြစ်ပါသည်။

### Protocol Standards သတ်မှတ်သော အဖွဲ့အစည်းများ

| Organization | တာဝန် |
|-------------|---------|
| **IEEE** | Networking technology အတွက် global standards သတ်မှတ်ခြင်း |
| **IETF** | Internet protocol standards ဖန်တီးခြင်း |
| **W3C** | Web standards သတ်မှတ်ခြင်း |

### IEEE Standards အဓိက

| Standard | Name | ဖော်ပြချက် |
|----------|------|-------------|
| **IEEE 802.3** | Ethernet | Wired LAN standard |
| **IEEE 802.11** | WiFi | Wireless LAN standard |
| **IEEE 802.15** | Bluetooth | Personal area network |

---

## 2. TCP/IP Model (4 Layers)

**TCP/IP (Transmission Control Protocol / Internet Protocol)** သည် ယနေ့ network အများစုတွင် အသုံးပြုနေသော protocol suite ဖြစ်ပါသည်။

### Layer 4 ခု

```
┌────────────────────────────────────────────────┐
│              TCP/IP MODEL                       │
├────────────────────────────────────────────────┤
│                                                │
│  ┌──────────────────────────────────────────┐  │
│  │  4. APPLICATION LAYER                    │  │
│  │     HTTP, FTP, SMTP, DNS, SSH, POP3      │  │
│  │     → User application များအတွက်         │  │
│  │       network service ပေးခြင်း            │  │
│  ├──────────────────────────────────────────┤  │
│  │  3. TRANSPORT LAYER                      │  │
│  │     TCP, UDP                             │  │
│  │     → Error checking, flow control       │  │
│  │     → Data transfer ကို စီမံခြင်း         │  │
│  ├──────────────────────────────────────────┤  │
│  │  2. INTERNET LAYER                       │  │
│  │     IP, ICMP                             │  │
│  │     → Logical addressing, routing        │  │
│  │     → Packet forwarding                  │  │
│  ├──────────────────────────────────────────┤  │
│  │  1. NETWORK ACCESS LAYER                 │  │
│  │     Ethernet, ARP                        │  │
│  │     → Physical data transmission         │  │
│  │     → Same network ထဲတွင်                │  │
│  │       device များကြား data ပို့ခြင်း      │  │
│  └──────────────────────────────────────────┘  │
│                                                │
└────────────────────────────────────────────────┘
```

### Layer တစ်ခုချင်းစီ အသေးစိတ်

#### Layer 1: Network Access Layer (Data Link / Physical)

- **Ethernet** နှင့် **ARP** protocol များကို အသုံးပြုခြင်း
- Physical data transmission ကို စီမံခြင်း
- Network medium နှင့် interface လုပ်ခြင်း
- **Data Link Layer** သို့မဟုတ် **Physical Layer** ဟုလည်း ခေါ်ပါသည်

#### Layer 2: Internet Layer

- **IP (Internet Protocol)** ကို အဓိက အသုံးပြုခြင်း
- **ICMP (Internet Control Message Protocol)** — packet များ၏ addressing နှင့် routing ကို စီမံခြင်း
- Logical addressing နှင့် routing ကို တာဝန်ယူခြင်း
- Packet forwarding ပြုလုပ်ခြင်း

#### Layer 3: Transport Layer

- **TCP** နှင့် **UDP** protocol များကို အသုံးပြုခြင်း
- Error checking နှင့် flow control mechanism ပေးခြင်း
- Upper layer နှင့် lower layer ကြား data transfer ကို enable လုပ်ပေးခြင်း

| Protocol | ဖော်ပြချက် | Speed | Reliability |
|----------|-------------|-------|-------------|
| **TCP** | Connection-based protocol | နှေး | ✅ ပိုယုံကြည်ရ |
| **UDP** | Connectionless protocol | မြန် | ❌ Guaranteed transfer မရှိ |

**UDP** ကို အသုံးပြုသော နေရာများ —
- Video streaming
- Gaming platforms
- DNS lookups
- Time-sensitive applications

#### Layer 4: Application Layer

| Protocol | အသုံးပြုပုံ |
|----------|-------------|
| **HTTP** | Web browsing |
| **FTP** | File transfer |
| **POP3** | Email receiving |
| **SMTP** | Email sending |
| **DNS** | Domain name resolution |
| **SSH** | Secure remote access |

- User applications များအတွက် network services တိုက်ရိုက် ပေးခြင်း
- User applications ကို support လုပ်သော protocol အားလုံးကို စီမံခြင်း

---

## 3. OSI Model (7 Layers)

**OSI (Open Systems Interconnection) Model** ဆိုသည်မှာ data က network တစ်ခုထဲတွင် မည်သို့ ရွေ့လျားသည်ကို **7 layers** ဖြင့် သတ်မှတ်ထားသော standardized framework ဖြစ်ပါသည်။

### OSI 7 Layers

```
┌────────────────────────────────────────────────┐
│              OSI MODEL                          │
├────────────────────────────────────────────────┤
│                                                │
│  Layer 7: APPLICATION      ← User interface    │
│  Layer 6: PRESENTATION     ← Data formatting   │
│  Layer 5: SESSION          ← Session mgmt      │
│  Layer 4: TRANSPORT        ← End-to-end        │
│  Layer 3: NETWORK          ← Routing           │
│  Layer 2: DATA LINK        ← Frames            │
│  Layer 1: PHYSICAL         ← Bits on wire      │
│                                                │
└────────────────────────────────────────────────┘
```

### Layer တစ်ခုချင်းစီ

| Layer | Name | ဖော်ပြချက် | Protocol ဥပမာ |
|-------|------|-------------|----------------|
| **7** | Application | User application များနှင့် တိုက်ရိုက် ဆက်သွယ်ခြင်း | HTTP, FTP, SMTP |
| **6** | Presentation | Data formatting, encryption, compression | SSL/TLS, JPEG |
| **5** | Session | Session တည်ဆောက်ခြင်း၊ ပိတ်ခြင်း | NetBIOS, RPC |
| **4** | Transport | End-to-end data transfer, error recovery | TCP, UDP |
| **3** | Network | Logical addressing, routing | IP, ICMP |
| **2** | Data Link | Physical addressing, frame ဖန်တီးခြင်း | Ethernet, ARP |
| **1** | Physical | Raw bits ကို cable ပေါ်တွင် ပို့ခြင်း | USB, Bluetooth |

### Mnemonic: အလွတ်ကျက်ရန်

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
(Application → Presentation → Session → Transport → Network → Data Link → Physical)

---

## 4. TCP/IP နှင့် OSI နှိုင်းယှဉ်ချက်

| Aspect | TCP/IP Model | OSI Model |
|--------|-------------|-----------|
| **Layers** | 4 | 7 |
| **Development** | Department of Defense | ISO |
| **Approach** | Practical (protocol-based) | Theoretical (reference model) |
| **Usage** | Internet, most networks | Education, troubleshooting |
| **Layer Detail** | Less detailed | More detailed |

```
         TCP/IP              OSI
┌──────────────────┐  ┌──────────────────┐
│   Application    │  │   Application    │
│                  │  │   Presentation   │
│                  │  │   Session        │
├──────────────────┤  ├──────────────────┤
│   Transport      │  │   Transport      │
├──────────────────┤  ├──────────────────┤
│   Internet       │  │   Network        │
├──────────────────┤  ├──────────────────┤
│   Network Access │  │   Data Link      │
│                  │  │   Physical       │
└──────────────────┘  └──────────────────┘
```

---

## 5. Key Protocols အသေးစိတ်

### Application Layer Protocols

| Protocol | Full Name | Port | အသုံးပြုပုံ |
|----------|-----------|------|-------------|
| **HTTP** | Hypertext Transfer Protocol | 80 | Web browsing |
| **HTTPS** | HTTP Secure | 443 | Secure web browsing |
| **FTP** | File Transfer Protocol | 20/21 | File transfer |
| **SSH** | Secure Shell | 22 | Secure remote access |
| **SMTP** | Simple Mail Transfer Protocol | 25 | Email sending |
| **POP3** | Post Office Protocol 3 | 110 | Email receiving |
| **IMAP** | Internet Message Access Protocol | 143 | Email access |
| **DNS** | Domain Name System | 53 | Name resolution |
| **DHCP** | Dynamic Host Configuration Protocol | 67/68 | IP assignment |

### Transport Layer Protocols

| Protocol | Connection | Reliability | Speed | Use Case |
|----------|-----------|-------------|-------|----------|
| **TCP** | Connection-based | ✅ Guaranteed | နှေး | Web, email, file transfer |
| **UDP** | Connectionless | ❌ Not guaranteed | မြန် | Streaming, gaming, DNS |

### Network Layer Protocols

| Protocol | အသုံးပြုပုံ |
|----------|-------------|
| **IP** | Addressing နှင့် routing |
| **ICMP** | Error reporting, diagnostics (ping) |
| **ARP** | IP address ကို MAC address အဖြစ် ပြောင်းခြင်း |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. TCP/IP model ၏ layer ၄ ခုကို OSI model ၏ 7 layers နှင့် တွဲချိတ်ပြီး diagram ရေးဆွဲပါ
2. TCP နှင့် UDP ကွာခြားချက်ကို table ဖြင့် နှိုင်းယှဉ်ပြီး ဘယ်အခြေအနေတွင် ဘယ် protocol ကို သုံးသင့်သည်ကို ရှင်းပြပါ
3. OSI 7 layers ကို အလွတ်ကျက်ပါ (Mnemonic အသုံးပြုပါ)
4. Email ပို့သောအခါ မည်သည့် protocol များ ပါဝင်သည်ကို ရှင်းပြပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — OSI Model](https://www.ibm.com/think/topics/osi-model)
- [IBM Think — Networking](https://www.ibm.com/think/topics/networking)
- [Cloudflare — What is TCP/IP?](https://www.cloudflare.com/learning/network-layer/tcp-ip/)

---

**⬅️ [Batch 04 — Architecture & Topology](./batch-04-architecture-topology.md)** | **➡️ [Batch 06 — Cloud Networking](./batch-06-cloud-networking.md)**
