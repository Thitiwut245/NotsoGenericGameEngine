# Technical Pillars

เอกสารฉบับนี้กำหนด “เสาหลักทางเทคนิค” ของ RTS-specialized engine เพื่อใช้เป็นข้อยึดในการออกแบบสถาปัตยกรรม การตัดสินใจเชิงระบบ และการประเมินว่าฟีเจอร์หรือแนวทางใดสอดคล้องกับเป้าหมายหลักของเอนจิน

---

## Pillar 1 — Simulation is the Source of Truth

### Principle
Simulation state คือแหล่งข้อมูลความจริงหลักของเอนจิน  
rendering, animation, UI, camera, replay visualization, และ debug overlays เป็นเพียงชั้นที่ derive มาจาก simulation เท่านั้น ไม่ใช่เจ้าของ gameplay state เอง :contentReference[oaicite:2]{index=2}

### Why It Matters
ถ้า gameplay logic ผูกกับ visual object หรือ frame presentation มากเกินไป จะเกิดปัญหา:
- headless execution ทำไม่ได้
- replay/debug ยาก
- determinism ยาก
- scaling simulation แยกจาก rendering ไม่ได้
- refactor architecture ภายหลังมีต้นทุนสูงมาก

### Architectural Implications
- simulation entity ต้องแยกจาก render entity
- simulation ต้องรันได้โดยไม่ต้องมีภาพ
- render proxy ต้องถูกสร้างจาก simulation snapshot
- game logic ห้ามอิง scene object โดยตรง
- debug/replay ต้องอ่านจาก command/state ไม่ใช่จากสิ่งที่เห็นบนจอ

### Design Rule
> ถ้าต้องเลือกระหว่าง “ความสะดวกของ visual workflow” กับ “ความชัดเจนของ simulation state” ให้เลือก simulation state ก่อนเสมอ

---

## Pillar 2 — Fixed-Timestep Before Frame-Rate Responsiveness

### Principle
simulation core ต้องอัปเดตด้วย **fixed timestep** และไม่ผูกผลลัพธ์กับ frame rate ของ rendering หรือความเร็วของเครื่องที่รันอยู่ :contentReference[oaicite:3]{index=3}

### Why It Matters
RTS ขนาดใหญ่ต้องการ:
- ผลลัพธ์ที่คาดเดาได้
- replay ได้
- profiling ได้เป็น phase
- deterministic validation ได้
- simulation budget ที่วัดได้จริง

ถ้าระบบหลักอัปเดตตาม frame rate:
- พฤติกรรมของเกมจะเปลี่ยนตาม performance
- debug ยาก
- replay ยาก
- networking แบบ deterministic/lockstep ยากมาก

### Architectural Implications
- ต้องมี simulation loop ที่แยกจาก render loop
- ทุกคำสั่งต้องถูกประมวลผลตาม tick
- state transition ต้องเกิดใน tick ที่ชัดเจน
- rendering มีหน้าที่ interpolate/extrapolate จาก simulation ได้ แต่ห้ามควบคุม simulation เอง

### Design Rule
> rendering ต้องปรับตัวตาม simulation ไม่ใช่ simulation ปรับตัวตาม rendering

---

## Pillar 3 — Deterministic Core by Design

### Principle
ส่วนแกนของ gameplay simulation ต้องถูกออกแบบให้ deterministic ในขอบเขตที่กำหนด หมายความว่า initial state เดียวกัน + command stream เดียวกัน ต้องให้ผลลัพธ์เดิมใน deterministic core :contentReference[oaicite:4]{index=4}

### Why It Matters
Deterministic core มีคุณค่าสูงมากต่อ:
- replay
- debugging
- regression testing
- desync detection
- networking model แบบ lockstep หรือ hybrid deterministic

ถ้าไม่มี deterministic core:
- bug reproduction จะยากขึ้นมาก
- test automation ของ simulation จะอ่อนแอ
- การขยายระบบในอนาคตจะเสี่ยงต่อ nondeterministic regressions

### Deterministic Scope
สิ่งที่ควรอยู่ใน deterministic core:
- command ingestion
- movement integration
- combat resolution
- gameplay RNG
- unit state changes
- economy/resource state
- formation state ที่กระทบ gameplay

สิ่งที่ไม่จำเป็นต้อง deterministic เต็ม:
- particles
- camera shake
- audio
- animation blending
- cosmetic effects
- debug drawing

### Architectural Implications
- update order ต้องนิ่ง
- random seed ต้องควบคุมได้
- ลดแหล่งกำเนิด nondeterminism
- ต้องมี checksum/state validation ตั้งแต่ระยะแรก
- ต้องมีขอบเขตชัดว่า subsystem ไหน deterministic และ subsystem ไหนไม่จำเป็นต้องเป็น

### Design Rule
> deterministic ไม่ใช่ “nice to have” สำหรับ core simulation แต่เป็นเงื่อนไขของความน่าเชื่อถือของ engine

---

## Pillar 4 — Data-Oriented State Layout for Hot Paths

### Principle
ข้อมูลของ unit จำนวนมากต้องถูกออกแบบเพื่อ throughput ไม่ใช่เพื่อความสะดวกแบบ object-per-unit  
state ที่ถูกแตะบ่อยใน simulation ต้องจัดเก็บในรูปแบบที่เอื้อต่อ contiguous access, predictable iteration, และ batch processing :contentReference[oaicite:5]{index=5}

### Why It Matters
RTS scale ทำให้ต้นทุนต่อ unit เล็ก ๆ สะสมจนกลายเป็น bottleneck ขนาดใหญ่  
ถ้าใช้ object-centric layout:
- cache locality แย่
- pointer chasing เยอะ
- virtual/script dispatch มี overhead สูง
- ยากต่อการ vectorize หรือ batch process

### Architectural Implications
- hot data ใช้ SoA หรือ dense storage
- แยก hot/cold data
- หลีกเลี่ยง allocation ต่อ unit ระหว่าง runtime หลัก
- update ควรเป็น system/phase-driven ไม่ใช่ per-object callback
- state layout ต้องสอดคล้องกับ phase ที่ประมวลผลจริง

### Hot Data Examples
- position
- velocity
- team id
- radius
- health
- order state
- target id
- alive flag
- formation membership

### Cold Data Examples
- display name
- cosmetic descriptor
- rare metadata
- editor-only info
- localized strings

### Design Rule
> model ข้อมูลจากมุมมองของ “ลูปที่รันบ่อยที่สุด” ไม่ใช่จากมุมมองของ object abstraction ที่สวยงามที่สุด

---

## Pillar 5 — Batch Processing Over Per-Object Ticking

### Principle
simulation ต้องทำงานแบบ phase-oriented batch processing ไม่ใช่ per-unit ticking model เป็นค่าเริ่มต้น :contentReference[oaicite:6]{index=6}

### Why It Matters
per-object ticking ไม่ scale ดีใน RTS เพราะมีต้นทุนแฝงจาก:
- dispatch overhead
- callback fragmentation
- ยากต่อ profiling แบบ phase
- ยากต่อ cache-friendly processing
- ยากต่อ deterministic ordering เมื่อระบบโตขึ้น

### Architectural Implications
แทนที่จะคิดว่า:
- “unit แต่ละตัวมี Update() ของตัวเอง”

ให้คิดว่า:
- “MovementSystem ประมวลผล unit ทั้งชุด”
- “CombatSystem ประมวลผล unit ที่เกี่ยวข้องเป็นกลุ่ม”
- “FormationSystem อัปเดต formation state ตาม phase”

### Design Rule
> ไม่มีสิ่งที่ชื่อว่า “tick everything individually by default”; มีแต่ “run the relevant phase over relevant data”

---

## Pillar 6 — Formation Movement is a First-Class System

### Principle
formation movement ต้องเป็น primitive ระดับ engine ไม่ใช่ behavior layer เสริมบน top ของ individual unit pathfinding :contentReference[oaicite:7]{index=7}

### Why It Matters
ใน RTS ขนาดใหญ่ ความท้าทายไม่ได้อยู่ที่ unit เดี่ยวเดินได้หรือไม่  
แต่อยู่ที่กลุ่ม unit จำนวนมากสามารถ:
- รักษารูปขบวน
- หลีกเลี่ยงการชนกัน
- เคลื่อนที่ผ่านคอขวด
- ลด traffic jam
- ไม่เกิด oscillation
- ไม่เกิด repathing storm

ถ้า formation ถูกทำเป็นของแถมทีหลัง ระบบ movement มักจะตีกันเอง

### Architectural Implications
- formation ต้องมี state ของตัวเอง
- ต้องมี membership และ slot assignment
- navigation ต้องมี shared artifact ระดับกลุ่ม
- local avoidance ต้องทำงานร่วมกับ formation constraints
- movement pipeline ต้องคิดแบบ group-first ไม่ใช่ unit-first

### Suggested Movement Pipeline
1. global route
2. group guidance / corridor / shared field
3. local avoidance
4. formation correction
5. final movement integration

### Design Rule
> ใน RTS ขนาดใหญ่ “group motion quality” สำคัญกว่า “individual path optimality”

---

## Pillar 7 — Simplified Battlefield Physics

### Principle
battlefield movement และ collision ของ RTS ไม่ควรพึ่ง full rigidbody physics เป็น core ของ simulation เพราะมีต้นทุนสูง ควบคุมยาก และ determinism ยากขึ้นมาก :contentReference[oaicite:8]{index=8}

### Why It Matters
RTS ต้องการ:
- unit จำนวนมาก
- collision ที่เสถียร
- cost ต่อ unit ต่ำ
- movement ที่ควบคุมได้
- behavior ที่คาดเดาได้

full rigidbody physics มักให้สิ่งตรงกันข้ามในบริบทนี้:
- state เยอะ
- solver cost สูง
- ordering sensitivity สูง
- debugging ยาก
- deterministic ยาก

### Architectural Implications
แนวทางหลักควรเป็น:
- 2D ground-plane simulation
- disc/circle occupancy
- separation logic
- spatial hash / uniform grid
- soft collision
- simplified overlap resolution

### Design Rule
> physics ใน RTS ควรรับใช้ movement และ gameplay ไม่ใช่ครอบ movement ด้วยระบบ physics ทั่วไป

---

## Pillar 8 — Replay, Validation, and Profiling Are Core Infrastructure

### Principle
replay, checksum validation, phase profiling, และ inspection tools ต้องเป็นส่วนหนึ่งของ architecture ตั้งแต่ต้น ไม่ใช่เพิ่มทีหลังเมื่อเริ่มมีปัญหา :contentReference[oaicite:9]{index=9}

### Why It Matters
simulation-heavy engine ถ้าไม่มี observability จะเจอปัญหา:
- bug reproduce ยาก
- deterministic regression หาไม่เจอ
- optimize แล้วไม่รู้ว่าคอขวดจริงอยู่ตรงไหน
- state corruption ตรวจจับยาก
- movement/formation bug อธิบายยาก

### Required Early Tools
- command log
- replay runner
- state checksum/hash
- tick-by-tick validation hooks
- phase profiler
- state dump on mismatch
- debug counters สำหรับ movement/congestion

### Architectural Implications
- ทุก tick ควรมีจุดให้ instrumentation
- command ต้อง serialize ได้
- state ต้อง hash ได้
- phase cost ต้องแยกวัดได้
- test harness ต้องรัน headless replay ได้

### Design Rule
> ถ้าระบบหนึ่ง debug ไม่ได้ ก็ยังไม่ถือว่าระบบนั้นพร้อมสำหรับ scale

---

## Pillar 9 — Rendering is a Consumer, Not the Driver

### Principle
rendering เป็นผู้บริโภคข้อมูลจาก simulation ไม่ใช่ผู้กำหนดรูปแบบของ simulation architecture :contentReference[oaicite:10]{index=10}

### Why It Matters
simulation scale และ rendering scale เป็นคนละปัญหา  
unit ที่ simulate ได้จำนวนมาก ไม่จำเป็นต้อง render ด้วย fidelity เท่ากันทั้งหมด

ถ้า render representation ไปกำหนด sim representation:
- state จะบวม
- coupling สูง
- headless testing ทำได้ยาก
- optimize simulation แยกจาก visuals ยาก

### Architectural Implications
- render proxy ต้องถูกสร้างจาก sim snapshot
- culling/LOD/impostor เป็นเรื่องของ rendering bridge
- animation state สำหรับ render ต้องไม่เป็นเจ้าของ gameplay logic
- visual interpolation ต้องไม่แก้ simulation state ย้อนกลับ

### Design Rule
> first make the world correct, then make the world visible

---

## Pillar 10 — Parallelism Comes After Correctness

### Principle
multithreading และ jobification เป็นเป้าหมายสำคัญ แต่ต้องมาหลังจากที่ deterministic baseline, replayability, และ profiling มีความน่าเชื่อถือแล้ว :contentReference[oaicite:11]{index=11}

### Why It Matters
parallelism ช่วย throughput แต่เพิ่มความเสี่ยง:
- race condition
- nondeterministic ordering
- reduction order bugs
- synchronization overhead
- debug ยากขึ้นมาก

ถ้าข้ามขั้น correctness ไปหา performance เร็วเกินไป คุณจะได้ระบบที่เร็วขึ้นแต่เชื่อถือไม่ได้

### Architectural Implications
- เริ่มจาก single-thread deterministic core
- เก็บ phase boundaries ให้ชัด
- profile ก่อน parallelize
- parallelize ทีละ phase
- deterministic scheduling strategy ต้องชัดก่อนใช้จริง
- ต้องมี replay/checksum เทียบก่อน-หลังการ optimize

### Design Rule
> correctness first, throughput second

---

## Pillar 11 — Command-Centric Architecture

### Principle
command ต้องเป็น primitive หลักของ simulation layer ไม่ใช่เพียง input event ชั่วคราว เพราะ command คือฐานของ replay, deterministic execution, debugging, และ networking model ในอนาคต :contentReference[oaicite:12]{index=12}

### Why It Matters
ถ้า command ถูกมองแค่เป็น transient input:
- replay จะทำยาก
- scheduling จะไม่ชัด
- testing จะไม่เสถียร
- deterministic reasoning จะอ่อนลง

### Architectural Implications
- command ต้อง serialize ได้
- command ต้องมี tick target หรือ execution timing ชัดเจน
- command application order ต้องนิ่ง
- simulation ต้องรันได้จาก command log ล้วน ๆ เมื่อมี initial state เดียวกัน

### Design Rule
> command stream คือหนึ่งใน artifact หลักของ engine ไม่ใช่แค่สิ่งที่ใช้รับ input ชั่วคราว

---

## Pillar 12 — Scope Discipline Over Premature Complexity

### Principle
เอนจินนี้ต้องรักษา scope อย่างเข้มงวด โดยเริ่มจาก foundation ที่เล็กแต่พิสูจน์ได้ ก่อนขยายไปสู่ระบบขั้นสูง :contentReference[oaicite:13]{index=13}

### Why It Matters
pain point ของโปรเจกต์ประเภท engine คือการรีบทำหลายอย่างพร้อมกัน:
- graphics
- editor
- AI
- pathfinding
- multiplayer
- tooling

ผลคือ architecture ยังไม่นิ่ง แต่ complexity โตแล้ว

### Architectural Implications
ระยะต้นต้องเน้น:
- headless simulation
- fixed tick
- command log
- checksum
- profiler
- simple movement/separation

ยังไม่เน้น:
- advanced visuals
- full ECS framework ที่ใหญ่เกินจำเป็น
- advanced AI
- networking เต็มระบบ
- editor polish

### Design Rule
> prove the foundation before expanding the surface area

---

## Summary of Technical Pillars

เสาหลักทางเทคนิคของเอนจินนี้สรุปได้ดังนี้:

1. Simulation is the source of truth  
2. Fixed timestep before frame responsiveness  
3. Deterministic core by design  
4. Data-oriented layout for hot paths  
5. Batch processing over per-object ticking  
6. Formation movement is first-class  
7. Simplified battlefield physics  
8. Replay / validation / profiling are core infrastructure  
9. Rendering is a consumer, not the driver  
10. Parallelism comes after correctness  
11. Command-centric architecture  
12. Scope discipline over premature complexity :contentReference[oaicite:14]{index=14}

---

## Final Guideline
หากการตัดสินใจเชิง implementation ใดขัดกับ pillars เหล่านี้ ต้องตั้งคำถามก่อนเสมอว่า:

- ระบบนี้ทำให้ simulation truth เบลอหรือไม่
- ระบบนี้ลด determinism หรือไม่
- ระบบนี้ทำให้ replay/debug ยากขึ้นหรือไม่
- ระบบนี้ทำให้ state layout แย่ลงหรือไม่
- ระบบนี้เพิ่ม complexity ก่อน foundation จะนิ่งหรือไม่

ถ้าคำตอบคือ “ใช่” ต้องชะลอและทบทวนก่อนลงมือ