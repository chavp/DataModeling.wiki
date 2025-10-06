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
<p>มีคำถามเพิ่มเติมหรือต้องการดูตัวอย่างเพิ่มไหมครับ?</p></body></html><!--EndFragment-->
</body>
</html>