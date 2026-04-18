# Business Model: Commission & Payment Flow

## Commission Structure

### Base Commission (Percentage of Tailoring Service)

| Service Type | Price Range | Commission % | Example |
|--------------|-------------|--------------|---------|
| Simple alterations | ₹300-800 | 10% | ₹300 → ₹30 commission |
| Standard tailoring | ₹500-1,500 | 12% | ₹1,200 → ₹144 commission |
| Complex garments | ₹1,500-3,500 | 15% | ₹2,500 → ₹375 commission |
| Premium/Bridal | ₹3,500-10,000+ | 18% | ₹5,000 → ₹900 commission |
| Rush/Express (1-2 days) | Any | +5% bonus | Add 5% to base |

---

## Service Fees (Additional Revenue Streams)

### Platform Service Fees (100% to platform)
- **Home visit measurement**: ₹150-300
- **Online consultation**: ₹100-200

### Delivery Margins
- **Home delivery**: 30-50% margin (rest to logistics)
- **Same-day delivery**: 40-60% margin

### Tailor Premium Features (Optional)
- **"Super tailor" badge**: ₹200-500/month
- **"Featured placement"**: ₹500-1,000/month
- **"Analytics dashboard"**: ₹300-500/month

---

## Payment Flow & Escrow

### Stage-based Payment Model

#### 1. Booking Stage
- **What happens**: Customer selects service and confirms appointment
- **Payment**: Customer pays **50% deposit**
- **Display**: "Booking deposit: ₹[amount]"
- **Held in**: Customer's wallet/card (not yet released)

#### 2. Job Accepted Stage
- **What happens**: Tailor reviews and accepts the booking
- **Hold status**: 50% amount held in **escrow** (locked)
- **Display to Customer**: "Payment held in escrow until delivery"
- **Display to Tailor**: "Payment locked - Released after customer confirms"

#### 3. Production Stage
- **What happens**: Tailor begins work on customization/tailoring
- **Hold status**: 50% remains locked in escrow
- **50% balance due**: Collected from customer before delivery

#### 4. Delivery/Confirmation Stage
- **What happens**: Customer receives garment and confirms receipt
- **3-day dispute window**: Opens for customer to report issues
- **Display**: "3-day review period started - [date]"

#### 5. Payment Release Stage (After 3 days)
- **Automatic release**: 3 days after customer confirmation
- **Commission deduction**: Automatically calculated and deducted
- **Tailor payout**: Transferred to tailor's bank account
- **Platform keeps**: Commission + service fees

---

## Transparency on Every Screen

### Customer sees:
```
Service Type: Saree Blouse Tailoring
Base Service: ₹1,200
Custom Design: +₹400
Home Visit Fee: +₹250
────────────────
TOTAL YOU PAY: ₹1,850

Paying now (50%): ₹925
Remaining at delivery: ₹925
```

### Tailor sees:
```
CUSTOMER WILL PAY: ₹1,850

Platform Fee (12%): -₹222
────────────────
YOU WILL RECEIVE: ₹1,628
```

### Platform internal tracking:
```
Customer pays: ₹1,850
Platform commission: ₹222 (12%)
Tailor receives: ₹1,628
```

---

## Payment Methods

### Accepted Payment Methods
1. **Debit/Credit Card**
2. **UPI** (for India)
3. **Digital Wallets** (Apple Pay, Google Pay)
4. **Bank Transfer** (for tailor payouts)

### Security
- **Payment Gateway**: Razorpay or similar PCI-DSS compliant provider
- **Encryption**: All card data encrypted in transit
- **PCI Compliance**: No card data stored directly

---

## Dispute Resolution & Clawback

### Dispute Window (3 days after delivery)
- Customer can report issues during this period
- Platform reviews evidence (photos, communication)
- If dispute valid:
  - Full refund to customer
  - Deduction from tailor account (may go negative)
  - Platform eats service platform fees but keeps base commission

### Tailor Suspension
- Repeated dispute losses → Account suspension
- Minimum review period → 10 business days
- Reactivation requires deposit or payment plan

---

## Example Payment Flow (End-to-End)

### Scenario: Saree Customization
```
Customer books with Tailor

DAY 1 - BOOKING
├─ Service: Saree Blouse Tailoring
├─ Base: ₹1,200 (12% commission = ₹144)
├─ Custom Design: +₹400
├─ Home Visit: +₹250
├─ TOTAL: ₹1,850
├─ Customer pays: ₹925 (50%)
└─ Platform receives: ₹925

DAY 1 - ESCROW PLACED
├─ Tailor sees: "₹1,850 locked"
├─ Remaining ₹925 collected before delivery
└─ Commission breakdown shown

DAY 7 - DELIVERY
├─ Customer confirms receipt
├─ 3-day dispute window opens
└─ Platform status: "Awaiting confirmation"

DAY 10 - RELEASE
├─ No disputes → Automatic release
├─ Platform deducts commission: -₹144
├─ Tailor receives: ₹1,706
├─ Tailor gets payout via bank transfer
└─ Customer gets receipt

BREAKDOWN
Platform receives:
  - Commission: ₹144 (12%)
  - Service fee (home visit): ₹0 (included in base)
  - Total platform: ₹144
```

---

## Revenue Projections

### Assumptions
- **Monthly bookings**: 10,000
- **Average order value**: ₹1,500
- **Average commission**: 13%
- **Service fee adoption**: 60%
- **Premium feature adoption**: 10%

### Monthly Revenue
```
Commissions:
  10,000 bookings × ₹1,500 × 13% = ₹1,950,000

Service Fees:
  Home visits: 6,000 × ₹225 = ₹1,350,000

Premium Features:
  1,000 active tailors × ₹400 avg = ₹400,000

Total Monthly: ₹3,700,000
```

---

## Commission Protection Mechanisms

1. **Platform-only payments**: No cash/direct transfers visible
2. **Locked chat**: No phone numbers, emails, or external contact
3. **Job contracts**: Capture scope upfront, prevents additions without commission
4. **Review lock**: 3-day window prevents review manipulation
5. **Automatic payouts**: No manual approval delays
6. **Dispute escalation**: Platform arbitration, not direct negotiation
