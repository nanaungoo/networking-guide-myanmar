# 🟡 Batch 07 — Network Security

> **အဆင့်:** Intermediate
> **ကြာချိန်:** ၂ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-06 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. Network Security ဆိုတာ ဘာလဲ
2. VPN (Virtual Private Network)
3. Encryption
4. Access Control & MFA
5. Threat Detection & Response

---

## 1. Network Security ဆိုတာ ဘာလဲ

**Network Security** ဆိုသည်မှာ **network infrastructure နှင့် data ကို unauthorized access, misuse, attack များမှ ကာကွယ်ခြင်း** ဖြစ်ပါသည်။

### Network Security ဘာကြောင့် အရေးကြီးသနည်း

- Well-built networking solutions များသည် **ပိုမို resilient** ဖြစ်ပြီး
- Business များအတွက် **cybersecurity နှင့် network security** အတွက် ပိုမို option များ ပေးနိုင်ပါသည်

### Security Layer များ

```
┌─────────────────────────────────────────┐
│           DEFENSE IN DEPTH              │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  PERIMETER SECURITY             │    │
│  │  Firewall, IDS/IPS              │    │
│  ├─────────────────────────────────┤    │
│  │  NETWORK SECURITY               │    │
│  │  VPN, Segmentation, ACLs        │    │
│  ├─────────────────────────────────┤    │
│  │  APPLICATION SECURITY           │    │
│  │  WAF, API Security              │    │
│  ├─────────────────────────────────┤    │
│  │  DATA SECURITY                  │    │
│  │  Encryption, DLP                │    │
│  ├─────────────────────────────────┤    │
│  │  ENDPOINT SECURITY              │    │
│  │  Antivirus, EDR                 │    │
│  └─────────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

---

## 2. VPN (Virtual Private Network)

**VPN** ဆိုသည်မှာ **network endpoint နှစ်ခုကြား secure, point-to-point connection** ဖြစ်ပါသည်။

### VPN ဘယ်လို အလုပ်လုပ်သလဲ

```
┌─────────┐     Encrypted Tunnel     ┌───────────┐
│  User   │═══════════════════════════│VPN Server │──→ Internet
│ Device  │     (Encrypted)           │           │
└─────────┘                           └───────────┘

    ✅ User ၏ identity ကို ဖုံးကွယ်ပေးသည်
    ✅ Data ကို encrypt လုပ်ပေးသည်
    ✅ Access credentials ကို ကာကွယ်ပေးသည်
    ✅ Hacker များ မမြင်နိုင်အောင် လုပ်ပေးသည်
```

### VPN Types

| Type | ဖော်ပြချက် | Use Case |
|------|-------------|----------|
| **Remote Access VPN** | User မှ corporate network သို့ | Remote workers |
| **Site-to-Site VPN** | Office နှစ်ခုကြား | Branch offices |
| **SSL/TLS VPN** | Browser-based VPN | Quick access |
| **IPSec VPN** | Network layer encryption | Enterprise |

---

## 3. Encryption

**Encryption** ဆိုသည်မှာ **data ကို unreadable form အဖြစ် ပြောင်းလဲခြင်း** ဖြစ်ပြီး key ရှိသူများသာ ဖတ်နိုင်ပါသည်။

### Encryption Types

| Type | ဖော်ပြချက် | Use Case |
|------|-------------|----------|
| **Symmetric** | Key တစ်ခုတည်းဖြင့် encrypt/decrypt | Data at rest |
| **Asymmetric** | Public/Private key pair | Key exchange, digital signature |
| **End-to-End** | Sender မှ receiver အထိ | Messaging apps |

### Encryption Protocol များ

| Protocol | Layer | Use |
|----------|-------|-----|
| **SSL/TLS** | Application | HTTPS, secure web |
| **IPSec** | Network | VPN |
| **WPA3** | Data Link | WiFi security |
| **SSH** | Application | Remote access |

---

## 4. Access Control & MFA

### Access Control ဆိုတာ ဘာလဲ

**Access Control** ဆိုသည်မှာ **မည်သူက network ကို access လုပ်နိုင်သည်နှင့် မည်သည့် resource များကို အသုံးပြုနိုင်သည်ကို ထိန်းချုပ်ခြင်း** ဖြစ်ပါသည်။

### Access Control Models

| Model | ဖော်ပြချက် |
|-------|-------------|
| **DAC** (Discretionary) | Owner က access ကို ထိန်းချုပ်ခြင်း |
| **MAC** (Mandatory) | System policy ဖြင့် ထိန်းချုပ်ခြင်း |
| **RBAC** (Role-Based) | Role အပေါ် မူတည်၍ ထိန်းချုပ်ခြင်း |
| **Zero Trust** | "ဘယ်သူ့ကိုမှ မယုံပါနှင့်" — verify အမြဲလုပ်ခြင်း |

### MFA (Multifactor Authentication)

**MFA** ဆိုသည်မှာ **authentication factor တစ်ခုထက်ပို၍ တောင်းဆိုခြင်း** ဖြစ်ပါသည်။

```
Factor Types:
├── Something you KNOW    (Password, PIN)
├── Something you HAVE    (Phone, Token, Smart card)
└── Something you ARE     (Fingerprint, Face, Iris)
```

### Zero Trust Model

```
┌─────────────────────────────────────────────┐
│            ZERO TRUST                        │
├─────────────────────────────────────────────┤
│                                             │
│  Principle: "Never trust, always verify"    │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │ 1. Verify explicitly                  │  │
│  │    → Every access request is verified │  │
│  │                                       │  │
│  │ 2. Least privilege access             │  │
│  │    → Minimum necessary access only    │  │
│  │                                       │  │
│  │ 3. Assume breach                      │  │
│  │    → Design as if breach has occurred │  │
│  └───────────────────────────────────────┘  │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 5. Threat Detection & Response

### Network Threat အမျိုးအစားများ

| Threat | ဖော်ပြချက် |
|--------|-------------|
| **DDoS** | Server ကို traffic ဖြင့် ရိုက်ချခြင်း |
| **Man-in-the-Middle** | Communication ကြားတွင် ဝင်ရောက်ခြင်း |
| **Phishing** | အတု website/email ဖြင့် credential ရယူခြင်း |
| **Ransomware** | Data ကို encrypt လုပ်ပြီး ငွေတောင်းခြင်း |
| **SQL Injection** | Database ထဲသို့ malicious code ထည့်ခြင်း |
| **Zero-day Exploit** | မသိရသေးသော vulnerability ကို အသုံးချခြင်း |

### Detection & Response Tools

| Tool | အခန်းကဏ္ဍ |
|------|------------|
| **Firewall** | Traffic filtering |
| **IDS/IPS** | Intrusion detection & prevention |
| **SIEM** | Security event monitoring |
| **NDR** | Network detection & response |
| **SOC** | Security operations center |

### Incident Response Process

```
1. DETECT    → Monitoring system မှ alert ရရှိခြင်း
2. TRIAGE    → Severity level သတ်မှတ်ခြင်း
3. CONTAIN   → Threat ကို ထိန်းချုပ်ခြင်း
4. ERADICATE → Threat ကို ဖယ်ရှားခြင်း
5. RECOVER   → System ကို ပြန်လည် စတင်ခြင်း
6. LESSONS   → Post-incident review
```

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. VPN types ၃ မျိုးကို comparison table ဖြင့် နှိုင်းယှဉ်ပါ
2. Zero Trust model ၏ principle ၃ ခုကို သင့် organization တွင် မည်သို့ အကောင်အထည်ဖော်နိုင်မည်ကို ရေးပါ
3. MFA ဆိုတာ ဘာကြောင့် password တစ်ခုတည်းထက် ပိုလုံခြုံသနည်း ရှင်းပြပါ
4. Network attack အမျိုးအစား ၅ ခုအတွက် prevention method များ ရေးပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [IBM Think — Network Security](https://www.ibm.com/think/topics/network-security)
- [IBM Think — Cybersecurity](https://www.ibm.com/think/topics/cybersecurity)
- [IBM Think — Encryption](https://www.ibm.com/think/topics/encryption)
- [IBM Think — MFA](https://www.ibm.com/think/topics/multi-factor-authentication)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

**⬅️ [Batch 06 — Cloud Networking](./batch-06-cloud-networking.md)** | **➡️ [Batch 08 — Use Cases](./batch-08-use-cases.md)**
