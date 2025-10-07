# ER Diagram สำหรับระบบ Rule Engine

ER Diagram สำหรับระบบจัดการ Rule, Logic Expression และ Action ที่ยืดหยุ่นและขยายได้## คำอธิบาย Entity แต่ละตัว:

<p align="center">
<img width="959" height="627" alt="image" src="https://github.com/chavp/DataModeling/blob/main/docs/img/RuleNAction.drawio.png" />
</p>

### 1. **RULE** (กฎหลัก)
- เก็บข้อมูลกฎพื้นฐาน เช่น ชื่อ คำอธิบาย สถานะ และลำดับความสำคัญ
- มี status เช่น active, inactive, draft
- มี priority สำหรับกำหนดลำดับการประมวลผล

### 2. **LOGIC_EXPRESSION** (นิพจน์ตรรกะ)
- เก็บโครงสร้างของเงื่อนไขที่ซับซ้อน
- รองรับการซ้อนกันของเงื่อนไข (nested conditions)
- `expression_type`: simple, complex, composite
- `root_operator`: AND, OR, NOT

### 3. **EXPRESSION_ELEMENT** (องค์ประกอบนิพจน์)
- เก็บแต่ละส่วนของเงื่อนไข
- `element_type`: condition, operator, nested_expression
- รองรับการอ้อิงถึง expression อื่นผ่าน `child_expression_id`
- `parent_element_id` สำหรับสร้าง tree structure

### 4. **CONDITION_OPERATOR** (ตัวดำเนินการ)
- เก็บตัว operator เช่น =, !=, >, <, CONTAINS, IN, BETWEEN
- `applicable_types`: กำหนดว่า operator นี้ใช้กับ data type ไหนได้บ้าง

### 5. **ACTION** (การกระทำ)
- เก็บคำสั่งที่จะทำเมื่อ rule เป็นจริง
- `action_type`: send_email, update_database, call_api, execute_function
- `handler_class`: ชี้ไปที่ class หรือ function ที่จะทำงาน

### 6. **ACTION_PARAMETER** (พารามิเตอร์ของ Action)
- เก็บค่าพารามิเตอร์สำหรับแต่ละ action
- ยืดหยุ่นรองรับ parameter ที่หลากหลาย

### 7. **RULE_EXECUTION_LOG** (บันทึกการทำงาน)
- เก็บประวัติการประมวลผล rule
- ช่วยในการ debug และ audit

## ตัวอย่างการใช้งาน:

**Rule**: "ถ้ายอดขายมากกว่า 100,000 บาท และ ลูกค้าเป็นสมาชิก VIP ให้ส่งอีเมลแจ้งส่วนลด"

- **RULE**: rule_name = "VIP Sales Promotion"
- **LOGIC_EXPRESSION**: root_operator = "AND"
- **EXPRESSION_ELEMENT**:
  - Element 1: field_name="sales_amount", operator=">=", value="100000"
  - Element 2: field_name="customer_tier", operator="=", value="VIP"
- **ACTION**: action_type = "send_email", handler_class = "EmailService"
- **ACTION_PARAMETER**: 
  - parameter_name="template", value="vip_discount_promotion"
  - parameter_name="discount_rate", value="15"

***

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ตัวอย่าง Logic Expression แบบ COMPLEX และ COMPOSITE</h1>
<h2>1. SIMPLE Expression (เปรียบเทียบ)</h2>
<p>ก่อนอื่นมาดูแบบ SIMPLE เพื่อเข้าใจพื้นฐาน:</p>
<pre><code>Expression: age &gt; 18

LOGIC_EXPRESSION:
- expression_id: 1
- expression_type: "SIMPLE"
- root_operator: NULL

EXPRESSION_ELEMENT:
- element_id: 1
- expression_id: 1
- element_type: "condition"
- field_name: "age"
- operator_id: 3 ("&gt;")
- value: "18"
- data_type: "integer"
</code></pre>
<hr>
<h2>2. COMPLEX Expression (มีหลายเงื่อนไข)</h2>
<p><strong>กรณี:</strong> "อายุมากกว่า 18 ปี AND รายได้มากกว่า 30,000 บาท"</p>
<pre><code class="language-sql">Expression: (age &gt; 18) AND (income &gt; 30000)
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 100
expression_name: "Adult with Income Check"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type | field_name | operator_id | value   | sequence_order
-----------|---------------|-------------------|--------------|------------|-------------|---------|---------------
101        | 100           | NULL              | "condition"  | "age"      | 3 ("&gt;")     | "18"    | 1
102        | 100           | NULL              | "condition"  | "income"   | 3 ("&gt;")     | "30000" | 2
</code></pre>
<p><strong>คำอธิบาย:</strong></p>
<ul>
<li>มีเงื่อนไข 2 ตัวเชื่อมด้วย AND</li>
<li>ทั้ง 2 เงื่อนไขอยู่ใน level เดียวกัน (parent_element_id = NULL)</li>
<li><code>root_operator = "AND"</code> บอกว่าเงื่อนไขทั้งหมดต้องเป็นจริงพร้อมกัน</li>
</ul>
<hr>
<h2>3. COMPLEX Expression (มี Nested Logic)</h2>
<p><strong>กรณี:</strong> "อายุ 18-60 ปี AND (รายได้ &gt; 30,000 OR มีทรัพย์สิน)"</p>
<pre><code class="language-sql">Expression: (age &gt;= 18 AND age &lt;= 60) AND (income &gt; 30000 OR has_asset = true)
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 200
expression_name: "Eligible Adult Check"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type | field_name  | operator_id | value   | sequence_order
-----------|---------------|-------------------|--------------|-------------|-------------|---------|---------------
201        | 200           | NULL              | "operator"   | NULL        | AND         | NULL    | 1
202        | 200           | 201               | "condition"  | "age"       | 4 ("&gt;=")    | "18"    | 1
203        | 200           | 201               | "condition"  | "age"       | 5 ("&lt;=")    | "60"    | 2
204        | 200           | NULL              | "operator"   | NULL        | OR          | NULL    | 2
205        | 200           | 204               | "condition"  | "income"    | 3 ("&gt;")     | "30000" | 1
206        | 200           | 204               | "condition"  | "has_asset" | 1 ("=")     | "true"  | 2
</code></pre>
<p><strong>โครงสร้าง Tree:</strong></p>
<pre><code>        AND (201)
       /         \
   age&gt;=18    age&lt;=60
   (202)      (203)
                           
        OR (204)
       /        \
  income&gt;30K  has_asset=true
  (205)       (206)
</code></pre>
<hr>
<h2>4. COMPOSITE Expression (อ้อิงไปยัง Expression อื่น)</h2>
<p><strong>กรณี:</strong> "ลูกค้าที่มีคุณสมบัติครบ AND อยู่ในพื้นที่กรุงเทพ"</p>
<p>โดยมี Expression ย่อย 2 ตัวที่สร้างไว้แล้ว:</p>
<ul>
<li>Expression 100: ตรวจสอบคุณสมบัติพื้นฐาน (อายุและรายได้)</li>
<li>Expression 300: ตรวจสอบที่อยู่</li>
</ul>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<p><strong>Expression 100</strong> (สร้างไว้แล้วด้านบน):</p>
<pre><code>expression_id: 100
expression_name: "Adult with Income Check"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<p><strong>Expression 300</strong> (ตรวจสอบพื้นที่):</p>
<pre><code>expression_id: 300
expression_name: "Bangkok Area Check"
expression_type: "SIMPLE"
root_operator: NULL
</code></pre>
<p>EXPRESSION_ELEMENT สำหรับ Expression 300:</p>
<pre><code>element_id | expression_id | element_type | field_name | operator_id | value
-----------|---------------|--------------|------------|-------------|----------
301        | 300           | "condition"  | "province" | 1 ("=")     | "Bangkok"
</code></pre>
<p><strong>Expression 400</strong> (COMPOSITE - รวม 2 expression เข้าด้วยกัน):</p>
<pre><code>expression_id: 400
expression_name: "Qualified Bangkok Customer"
expression_type: "COMPOSITE"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT สำหรับ COMPOSITE:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type        | child_expression_id | sequence_order
-----------|---------------|-------------------|---------------------|---------------------|---------------
401        | 400           | NULL              | "nested_expression" | 100                 | 1
402        | 400           | NULL              | "nested_expression" | 300                 | 2
</code></pre>
<p><strong>คำอธิบาย:</strong></p>
<ul>
<li><code>element_type = "nested_expression"</code> บอกว่านี่คือการอ้อิงไปยัง expression อื่น</li>
<li><code>child_expression_id</code> ชี้ไปยัง expression ที่ต้องการนำมาใช้</li>
<li>สามารถนำ expression ที่สร้างไว้แล้วมาใช้ซ้ำได้ (Reusability)</li>
</ul>
<hr>
<h2>5. COMPOSITE ที่ซับซ้อนมาก</h2>
<p><strong>กรณี:</strong> "ลูกค้า VIP OR (ลูกค้าปกติที่มีคุณสมบัติครบ AND อยู่กรุงเทพ)"</p>
<pre><code class="language-sql">Expression: (customer_tier = 'VIP') OR 
            ((age &gt; 18 AND income &gt; 30000) AND province = 'Bangkok')
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<p><strong>Expression 500</strong> (ตรวจสอบ VIP):</p>
<pre><code>expression_id: 500
expression_name: "VIP Customer Check"
expression_type: "SIMPLE"
</code></pre>
<p>EXPRESSION_ELEMENT:</p>
<pre><code>element_id | expression_id | element_type | field_name      | operator_id | value
-----------|---------------|--------------|-----------------|-------------|-------
501        | 500           | "condition"  | "customer_tier" | 1 ("=")     | "VIP"
</code></pre>
<p><strong>Expression 600</strong> (COMPOSITE สุดท้าย):</p>
<pre><code>expression_id: 600
expression_name: "VIP or Qualified Bangkok Customer"
expression_type: "COMPOSITE"
root_operator: "OR"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type        | child_expression_id | sequence_order
-----------|---------------|-------------------|---------------------|---------------------|---------------
601        | 600           | NULL              | "nested_expression" | 500                 | 1
602        | 600           | NULL              | "nested_expression" | 400                 | 2
</code></pre>
<p><strong>โครงสร้างแบบ Tree:</strong></p>
<pre><code>Expression 600 (OR)
├── Expression 500: customer_tier = 'VIP'
└── Expression 400 (AND)
    ├── Expression 100: (age &gt; 18 AND income &gt; 30000)
    └── Expression 300: province = 'Bangkok'
</code></pre>
<hr>
<h2>สรุปความแตกต่าง:</h2>

Type | คำอธิบาย | ตัวอย่าง
-- | -- | --
SIMPLE | เงื่อนไขเดียว | age > 18
COMPLEX | หลายเงื่อนไขใน expression เดียว | age > 18 AND income > 30000
COMPOSITE | รวมหลาย expression เข้าด้วยกัน | (Expression A) AND (Expression B)


<h2>ข้อดีของ COMPOSITE:</h2>
<ol>
<li><strong>นำกลับมาใช้ได้</strong> (Reusable) - Expression ย่อยสามารถใช้ซ้ำในหลาย Rule</li>
<li><strong>แยกจัดการง่าย</strong> - แต่ละ expression มีหน้าที่ชัดเจน</li>
<li><strong>ทดสอบง่าย</strong> - ทดสอบแต่ละส่วนแยกกันได้</li>
<li><strong>บำรุงรักษาง่าย</strong> - แก้ไข expression ย่อย ส่งผลกับทุก Rule ที่ใช้</li>
</ol>
</body></html><!--EndFragment-->
</body>
</html>


***

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ตัวอย่าง Logic Expression: ExpiryDate &gt; EffectiveDate</h1>
<p>นี่คือตัวอย่างการเปรียบเทียบ <strong>2 Fields กัน</strong> แทนที่จะเป็น Field กับ Value คงที่</p>
<hr>
<h2>1. SIMPLE Expression (เปรียบเทียบ 2 Fields)</h2>
<p><strong>กรณี:</strong> "วันหมดอายุต้องมากกว่าวันที่มีผล"</p>
<pre><code class="language-sql">Expression: ExpiryDate &gt; EffectiveDate
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 700
expression_name: "Valid Date Range Check"
expression_type: "SIMPLE"
root_operator: NULL
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | element_type | field_name       | operator_id | value            | data_type | compare_type
-----------|---------------|--------------|------------------|-------------|------------------|-----------|-------------
701        | 700           | "condition"  | "ExpiryDate"     | 3 ("&gt;")     | "EffectiveDate"  | "date"    | "field"
</code></pre>
<p><strong>คำอธิบาย:</strong></p>
<ul>
<li><code>value = "EffectiveDate"</code> คือชื่อ field ที่ต้องการเปรียบเทียบ</li>
<li>เพิ่มคอลัมน์ <code>compare_type</code> เพื่อบอกว่า value เป็น "field" หรือ "literal"</li>
</ul>
<hr>
<h2>2. COMPLEX Expression (มีหลายเงื่อนไขเกี่ยวกับวันที่)</h2>
<p><strong>กรณี:</strong> "ExpiryDate &gt; EffectiveDate AND ExpiryDate &lt;= CURRENT_DATE + 1 ปี"</p>
<pre><code class="language-sql">Expression: (ExpiryDate &gt; EffectiveDate) AND 
            (ExpiryDate &lt;= DATEADD(year, 1, CURRENT_DATE))
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 710
expression_name: "Valid Date Range with Max Period"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type | field_name      | operator_id | value               | data_type | compare_type
-----------|---------------|-------------------|--------------|-----------------|-------------|---------------------|-----------|-------------
711        | 710           | NULL              | "condition"  | "ExpiryDate"    | 3 ("&gt;")     | "EffectiveDate"     | "date"    | "field"
712        | 710           | NULL              | "condition"  | "ExpiryDate"    | 5 ("&lt;=")    | "CURRENT_DATE+365d" | "date"    | "expression"
</code></pre>
<hr>
<h2>3. COMPLEX Expression (ตรวจสอบความถูกต้องของช่วงวันที่ที่ซับซ้อน)</h2>
<p><strong>กรณี:</strong> "วันเริ่มใช้งานต้องไม่เป็นอดีต AND วันหมดอายุต้องห่างจากวันเริ่มต้นอย่างน้อย 30 วัน"</p>
<pre><code class="language-sql">Expression: (EffectiveDate &gt;= CURRENT_DATE) AND 
            (DATEDIFF(day, EffectiveDate, ExpiryDate) &gt;= 30)
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 720
expression_name: "Future Date with Minimum Duration"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type | field_name      | operator_id | value          | data_type | compare_type | function_name
-----------|---------------|-------------------|--------------|-----------------|-------------|----------------|-----------|--------------|---------------
721        | 720           | NULL              | "condition"  | "EffectiveDate" | 4 ("&gt;=")    | "CURRENT_DATE" | "date"    | "system"     | NULL
722        | 720           | NULL              | "function"   | NULL            | 4 ("&gt;=")    | "30"           | "integer" | "literal"    | "DATEDIFF"
</code></pre>
<h3>ตาราง FUNCTION_PARAMETER (เพิ่มเติม):</h3>
<pre><code>param_id | element_id | param_order | param_type | param_value
---------|------------|-------------|------------|----------------
7221     | 722        | 1           | "literal"  | "day"
7222     | 722        | 2           | "field"    | "EffectiveDate"
7223     | 722        | 3           | "field"    | "ExpiryDate"
</code></pre>
<hr>
<h2>4. COMPOSITE Expression (รวมเงื่อนไขหลายแบบ)</h2>
<p><strong>กรณี:</strong> "สัญญาที่มีอายุครบและยังไม่หมดอายุ"</p>
<p>ใช้ Expression ย่อย 2 ตัว:</p>
<ul>
<li>Expression 730: ExpiryDate &gt; CURRENT_DATE (ยังไม่หมดอายุ)</li>
<li>Expression 740: EffectiveDate &lt;= CURRENT_DATE (มีผลแล้ว)</li>
</ul>
<h3>Expression 730:</h3>
<pre><code>expression_id: 730
expression_name: "Not Expired"
expression_type: "SIMPLE"
</code></pre>
<p>EXPRESSION_ELEMENT:</p>
<pre><code>element_id | expression_id | element_type | field_name   | operator_id | value          | compare_type
-----------|---------------|--------------|--------------|-------------|----------------|-------------
731        | 730           | "condition"  | "ExpiryDate" | 3 ("&gt;")     | "CURRENT_DATE" | "system"
</code></pre>
<h3>Expression 740:</h3>
<pre><code>expression_id: 740
expression_name: "Already Effective"
expression_type: "SIMPLE"
</code></pre>
<p>EXPRESSION_ELEMENT:</p>
<pre><code>element_id | expression_id | element_type | field_name       | operator_id | value          | compare_type
-----------|---------------|--------------|------------------|-------------|----------------|-------------
741        | 740           | "condition"  | "EffectiveDate"  | 5 ("&lt;=")    | "CURRENT_DATE" | "system"
</code></pre>
<h3>Expression 750 (COMPOSITE):</h3>
<pre><code>expression_id: 750
expression_name: "Active Contract"
expression_type: "COMPOSITE"
root_operator: "AND"
</code></pre>
<p>EXPRESSION_ELEMENT:</p>
<pre><code>element_id | expression_id | element_type        | child_expression_id | sequence_order
-----------|---------------|---------------------|---------------------|---------------
751        | 750           | "nested_expression" | 740                 | 1
752        | 750           | "nested_expression" | 730                 | 2
</code></pre>
<p><strong>โครงสร้าง:</strong></p>
<pre><code>Expression 750: Active Contract (AND)
├── Expression 740: EffectiveDate &lt;= CURRENT_DATE
└── Expression 730: ExpiryDate &gt; CURRENT_DATE
</code></pre>
<hr>
<h2>5. ตัวอย่างที่ซับซ้อน: ตรวจสอบการต่ออายุสัญญา</h2>
<p><strong>กรณี:</strong> "สัญญาที่ใกล้หมดอายุภายใน 30 วัน AND มีระยะเวลาสัญญาอย่างน้อย 90 วัน"</p>
<pre><code class="language-sql">Expression: (DATEDIFF(day, CURRENT_DATE, ExpiryDate) &lt;= 30) AND
            (DATEDIFF(day, EffectiveDate, ExpiryDate) &gt;= 90)
</code></pre>
<h3>ตาราง LOGIC_EXPRESSION:</h3>
<pre><code>expression_id: 760
expression_name: "Renewal Eligible Contract"
expression_type: "COMPLEX"
root_operator: "AND"
</code></pre>
<h3>ตาราง EXPRESSION_ELEMENT:</h3>
<pre><code>element_id | expression_id | parent_element_id | element_type | operator_id | value | compare_type | function_name | function_params
-----------|---------------|-------------------|--------------|-------------|-------|--------------|---------------|------------------
761        | 760           | NULL              | "function"   | 5 ("&lt;=")    | "30"  | "literal"    | "DATEDIFF"    | "day,CURRENT_DATE,ExpiryDate"
762        | 760           | NULL              | "function"   | 4 ("&gt;=")    | "90"  | "literal"    | "DATEDIFF"    | "day,EffectiveDate,ExpiryDate"
</code></pre>
<hr>
<h2>ปรับปรุง Schema เพื่อรองรับการเปรียบเทียบ Field</h2>
<h3>เพิ่มคอลัมน์ใน EXPRESSION_ELEMENT:</h3>
<pre><code class="language-sql">ALTER TABLE EXPRESSION_ELEMENT ADD COLUMN compare_type VARCHAR(20);
-- ค่าที่เป็นไปได้: 'literal', 'field', 'system', 'expression', 'function'

ALTER TABLE EXPRESSION_ELEMENT ADD COLUMN function_name VARCHAR(50);
-- สำหรับ function เช่น DATEDIFF, DATEADD, CONCAT, etc.

ALTER TABLE EXPRESSION_ELEMENT ADD COLUMN function_params TEXT;
-- JSON string เก็บพารามิเตอร์ของ function
</code></pre>
<h3>ตัวอย่างค่าใน compare_type:</h3>

compare_type | คำอธิบาย | ตัวอย่าง
-- | -- | --
literal | ค่าคงที่ | value = "100"
field | ฟิลด์อื่นในระบบ | value = "EffectiveDate"
system | ค่าจากระบบ | value = "CURRENT_DATE", "CURRENT_USER"
expression | นิพจน์คำนวณ | value = "CURRENT_DATE+30d"
function | ใช้ function | function_name = "DATEDIFF"


<hr>
<h2>ตัวอย่าง Code การประมวลผล (Pseudo Code):</h2>
<pre><code class="language-python">def evaluate_condition(element):
    field_value = get_field_value(element.field_name)
    
    if element.compare_type == 'literal':
        compare_value = element.value
    elif element.compare_type == 'field':
        compare_value = get_field_value(element.value)
    elif element.compare_type == 'system':
        compare_value = get_system_value(element.value)  # CURRENT_DATE, etc.
    elif element.compare_type == 'function':
        compare_value = execute_function(element.function_name, 
                                        element.function_params)
    
    return apply_operator(field_value, element.operator_id, compare_value)
</code></pre>
<hr>
<h2>สรุป:</h2>
<p>สำหรับการเปรียบเทียบ <strong>ExpiryDate &gt; EffectiveDate</strong> คุณต้อง:</p>
<ol>
<li>✅ เก็บ <code>value = "EffectiveDate"</code> (ชื่อ field)</li>
<li>✅ เพิ่ม <code>compare_type = "field"</code> เพื่อบอกว่านี่คือการเปรียบเทียบกับ field</li>
<li>✅ ระบบต้องแปลงค่าจาก field ทั้ง 2 ตัวมาเปรียบเทียบกัน</li>
<li>✅ รองรับ data_type = "date" สำหรับการเปรียบเทียบวันที่</li>
</ol>
</body></html><!--EndFragment-->
</body>
</html>