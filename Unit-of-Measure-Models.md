# การออกแบบ Model Unit of Measure

ฉันจะออกแบบ Model สำหรับระบบหน่วยวัด (Unit of Measure) ที่ครอบคลุมและใช้งานได้จริง:

## 1. โครงสร้างพื้นฐาน

### ตาราง: unit_categories
```sql
- id (PK)
- code (unique)
- name
- description
- created_at
- updated_at
```

**ตัวอย่างข้อมูล:** Length, Weight, Volume, Area, Time, Temperature, Quantity

### ตาราง: units
```sql
- id (PK)
- category_id (FK)
- code (unique)
- name
- symbol
- is_base_unit (boolean)
- base_unit_id (FK, nullable)
- conversion_factor (decimal)
- conversion_offset (decimal, nullable)
- is_active (boolean)
- description
- created_at
- updated_at
```

**ตัวอย่างข้อมูล:**
- Category: Length → Base: Meter (m) → cm, km, inch, foot
- Category: Weight → Base: Kilogram (kg) → g, ton, pound, oz

## 2. ความสัมพันธ์และการแปลงหน่วย

### ตาราง: unit_conversions
```sql
- id (PK)
- from_unit_id (FK)
- to_unit_id (FK)
- conversion_factor (decimal)
- conversion_offset (decimal, nullable)
- formula (text, nullable)
- created_at
- updated_at
```

**สูตรการแปลง:**
- Linear: `target_value = (source_value × factor) + offset`
- Temperature: Celsius ↔ Fahrenheit ต้องใช้ offset

## 3. การใช้งานในธุรกิจ

### ตาราง: product_units
```sql
- id (PK)
- product_id (FK)
- unit_id (FK)
- is_base_unit (boolean)
- conversion_rate (decimal)
- is_purchasable (boolean)
- is_sellable (boolean)
- barcode (nullable)
- created_at
- updated_at
```

**ตัวอย่าง:** 
- น้ำดื่ม: ขายได้ทั้ง ขวด, แพ็ค (6 ขวด), ลัง (24 ขวด)

### ตาราง: unit_aliases
```sql
- id (PK)
- unit_id (FK)
- alias_name
- language_code
- is_active (boolean)
```

**ตัวอย่าง:**
- kg → กิโลกรัม, kilogram, キログラム
- m → เมตร, meter, metre

## 4. Features เพิ่มเติม

### Precision & Rounding
```sql
- unit_id
- decimal_places (integer)
- rounding_method (enum: ROUND, CEIL, FLOOR)
```

### Unit Groups (สำหรับ UI Grouping)
```sql
- id (PK)
- name
- display_order
- units (many-to-many)
```

## 5. Business Rules

**Validation Rules:**
- ต้องมี base_unit ในแต่ละ category
- conversion_factor > 0
- ห้ามแปลงข้ามหมวดหมู่ที่ไม่เกี่ยวข้อง
- ตรวจสอบ circular reference ใน conversion

**Use Cases:**
1. **Inventory Management:** คำนวณสต็อกในหน่วยฐาน
2. **Pricing:** ราคาต่อหน่วยที่แตกต่างกัน
3. **Reporting:** แสดงผลตามหน่วยที่ต้องการ
4. **E-commerce:** รองรับการซื้อขายหลายหน่วย

## 6. API Design Pattern

```javascript
// Convert between units
convertUnit(value, fromUnit, toUnit)

// Get available units for category
getUnitsByCategory(categoryCode)

// Get conversion rate
getConversionRate(fromUnit, toUnit)

// Validate unit compatibility
canConvert(fromUnit, toUnit)
```

***

# ตัวอย่าง Unit สำหรับ Money (สกุลเงิน)

## 1. โครงสร้างข้อมูล

### unit_categories
```sql
id: 4
code: 'CURRENCY'
name: 'Currency'
description: 'Monetary units and currencies'
```

### units (ตัวอย่างสกุลเงิน)

```sql
-- Thai Baht
id: 101
category_id: 4
code: 'THB'
name: 'Thai Baht'
symbol: '฿'
is_base_unit: false
base_unit_id: 102  -- อ้างอิงไปยัง USD (ถ้าใช้ USD เป็น base)
conversion_factor: 35.50  -- 1 USD = 35.50 THB (ตัวอย่าง)
is_active: true

-- US Dollar
id: 102
category_id: 4
code: 'USD'
name: 'US Dollar'
symbol: '$'
is_base_unit: true  -- ใช้เป็นหน่วยฐานในการแปลง
base_unit_id: null
conversion_factor: 1.00
is_active: true

-- Euro
id: 103
category_id: 4
code: 'EUR'
name: 'Euro'
symbol: '€'
is_base_unit: false
base_unit_id: 102
conversion_factor: 0.92  -- 1 USD = 0.92 EUR
is_active: true

-- Japanese Yen
id: 104
category_id: 4
code: 'JPY'
name: 'Japanese Yen'
symbol: '¥'
is_base_unit: false
base_unit_id: 102
conversion_factor: 149.50  -- 1 USD = 149.50 JPY
is_active: true

-- British Pound
id: 105
category_id: 4
code: 'GBP'
name: 'British Pound'
symbol: '£'
is_base_unit: false
base_unit_id: 102
conversion_factor: 0.79  -- 1 USD = 0.79 GBP
is_active: true
```

## 2. ตาราง Exchange Rates (สำหรับสกุลเงินโดยเฉพาะ)

เนื่องจากอัตราแลกเปลี่ยนเงินตราเปลี่ยนแปลงทุกวัน จึงควรมีตารางแยก:

### currency_exchange_rates
```sql
id: 1
from_currency_id: 102  -- USD
to_currency_id: 101    -- THB
rate: 35.50
effective_date: 2025-10-08
source: 'CENTRAL_BANK'
is_active: true
created_at: 2025-10-08 09:00:00
```

```sql
id: 2
from_currency_id: 101  -- THB
to_currency_id: 102    -- USD
rate: 0.02817  -- 1/35.50
effective_date: 2025-10-08
source: 'CENTRAL_BANK'
is_active: true
created_at: 2025-10-08 09:00:00
```

## 3. ตาราง Currency Configuration

### currency_configs
```sql
id: 1
currency_id: 101  -- THB
decimal_places: 2
min_unit: 0.01  -- สตางค์
rounding_method: 'ROUND_HALF_UP'
display_format: '{symbol}{amount}'  -- ฿1,000.00
thousand_separator: ','
decimal_separator: '.'
is_crypto: false
```

```sql
id: 2
currency_id: 104  -- JPY
decimal_places: 0  -- เยนไม่มีทศนิยม
min_unit: 1
rounding_method: 'ROUND'
display_format: '{symbol}{amount}'  -- ¥1000
thousand_separator: ','
decimal_separator: ''
is_crypto: false
```

## 4. ตัวอย่างการใช้งาน

### A. แปลงสกุลเงิน
```javascript
// แปลง 1,000 บาท เป็น USD
const thb = 1000;
const rate = getExchangeRate('THB', 'USD', '2025-10-08');
const usd = thb * rate; // 1000 * 0.02817 = 28.17 USD
```

### B. ตาราง Product Prices (ราคาหลายสกุลเงิน)
```sql
id: 1
product_id: 555
currency_id: 101  -- THB
price: 1500.00
is_default: true

id: 2
product_id: 555
currency_id: 102  -- USD
price: 42.25
is_default: false

id: 3
product_id: 555
currency_id: 104  -- JPY
price: 6315
is_default: false
```

## 5. Features พิเศษสำหรับ Currency

### A. Historical Exchange Rates
```sql
-- เก็บประวัติอัตราแลกเปลี่ยน
CREATE TABLE exchange_rate_history (
    id BIGINT PRIMARY KEY,
    from_currency_id INT,
    to_currency_id INT,
    rate DECIMAL(20,8),
    effective_date DATE,
    end_date DATE,
    source VARCHAR(50),
    created_at TIMESTAMP
);
```

### B. Currency Aliases
```sql
-- THB aliases
unit_id: 101
alias_name: 'บาท'
language_code: 'th'

unit_id: 101
alias_name: 'Baht'
language_code: 'en'

unit_id: 101
alias_name: 'タイバーツ'
language_code: 'ja'
```

## 6. Business Rules สำหรับ Money

### Validation Rules:
- ✅ อัตราแลกเปลี่ยนต้อง > 0
- ✅ effective_date ต้องไม่ซ้ำกันสำหรับคู่สกุลเงินเดียวกัน
- ✅ ตรวจสอบ decimal places ตาม currency config
- ✅ รองรับ inverse rate (THB→USD และ USD→THB)

### Use Cases:
1. **E-commerce Multi-currency**: แสดงราคาตามสกุลเงินของลูกค้า
2. **Financial Reporting**: รายงานในสกุลเงินหลักของบริษต
3. **International Payment**: คำนวณยอดชำระข้ามสกุลเงิน
4. **Accounting**: บันทึกบัญชีด้วยอัตราแลกเปลี่ยนวันที่ทำรายการ

## 7. API Examples

```javascript
// Get current exchange rate
getExchangeRate('THB', 'USD', '2025-10-08')
// Returns: 0.02817

// Convert amount
convertCurrency(1000, 'THB', 'USD', '2025-10-08')
// Returns: 28.17

// Format currency display
formatCurrency(1500.50, 'THB')
// Returns: "฿1,500.50"

// Get historical rate
getHistoricalRate('THB', 'USD', '2024-01-01')
// Returns rate for specific date
```
