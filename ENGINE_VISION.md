# Engine Vision

## Project Name
RTS-Specialized Engine for Large-Scale Simulation

## Vision Statement
เอนจินนี้เป็นเกมเอนจินเฉพาะทางสำหรับ RTS ที่ออกแบบโดยให้ **simulation เป็นศูนย์กลางของระบบ** และมุ่งแก้ pain point ที่ universal game engine ไม่ได้ optimize มาเป็นค่าเริ่มต้น โดยเฉพาะในด้าน **large-scale simulation, formation movement, deterministic architecture, และ replay/debug/profiling สำหรับ simulation-heavy RTS**

เป้าหมายของเอนจินนี้ไม่ใช่การเป็น universal engine ตัวใหม่ แต่เป็นการสร้าง foundation สำหรับ RTS ขนาดใหญ่ที่ให้ความสำคัญกับ **ความเสถียรของ simulation, scalability ของ unit processing, และความสามารถในการตรวจสอบความถูกต้องของระบบ** มากกว่าความอเนกประสงค์แบบเอนจินทั่วไป

---

## Core Problem
Universal game engine อย่าง Unity, Unreal, และ Godot ถูกออกแบบมาเพื่อรองรับเกมหลายประเภท จึงให้ความสำคัญกับ workflow กว้าง ๆ, scene/object model, tooling ทั่วไป, และ rendering pipeline ที่รองรับ use case หลากหลาย แต่ไม่ได้ optimize ให้ **large-scale deterministic group warfare simulation** เป็นโจทย์หลักตั้งแต่ต้น

เมื่อใช้กับ RTS ที่มี unit จำนวนมาก ปัญหาสำคัญจึงมักเกิดในรูปแบบต่อไปนี้:

- object/scene-centric architecture มี overhead ต่อ unit สูง
- per-object tick/update ไม่เหมาะกับ simulation scale สูง
- movement และ pathfinding ของ unit จำนวนมากไม่ใช่ first-class abstraction
- formation movement มักต้องสร้างซ้อนทับบนระบบทั่วไป
- deterministic simulation, replay, และ desync/debug tooling ไม่ได้เป็นแกนกลางของ engine
- rendering representation มักผูกกับ gameplay representation มากเกินไป

ดังนั้น pain point หลักของ RTS ขนาดใหญ่จึงไม่ใช่แค่ "performance ต่ำ" แต่เป็น **ข้อจำกัดเชิงสถาปัตยกรรม** ที่ทำให้ engine ทั่วไปไม่เหมาะเป็นฐานที่ดีที่สุดสำหรับโจทย์นี้

---

## Project Goal
พัฒนา foundation ของ RTS-specialized engine ที่สามารถรองรับการออกแบบระบบต่อไปนี้ได้อย่างเป็นระบบ:

- fixed-timestep simulation
- deterministic core สำหรับ replay และ validation
- data-oriented unit storage
- large-scale batch processing
- formation-first movement pipeline
- simplified battlefield collision
- replay / checksum / profiling / debugging infrastructure
- render bridge ที่แยกจาก simulation state อย่างชัดเจน

เป้าหมายระยะแรกไม่ใช่การสร้างเกมสมบูรณ์ แต่คือการสร้าง **engine foundation ที่พิสูจน์ได้ว่ารองรับ RTS scale ได้ดีกว่า workflow เริ่มต้นของ universal engine ในโจทย์เฉพาะนี้**

---

## What This Engine Is
เอนจินนี้เป็น:

- RTS-specialized engine
- simulation-first engine
- architecture-driven project
- deterministic-minded simulation foundation
- movement/formation-centric engine
- tooling-aware engine ที่มอง replay/debug/profiler เป็นระบบหลัก ไม่ใช่ของเสริม

---

## What This Engine Is Not
เอนจินนี้ไม่ใช่:

- universal engine สำหรับทุก genre
- engine ที่แข่งขันกับ Unity/Unreal/Godot ทุกด้าน
- editor-first project
- rendering-first project
- physics-heavy battlefield simulation ที่ใช้ rigidbody เต็มรูปแบบเป็นแกน
- object-per-unit architecture
- project ที่เอา "ภาพสวย" มาก่อน "simulation correctness"

---

## Core Design Thesis
**Simulation must be the source of truth.**  
ระบบอื่นทั้งหมด เช่น rendering, animation, camera, UI, debug visualization, และ replay presentation ต้องเป็นชั้นที่ derive มาจาก simulation state ไม่ใช่เป็นเจ้าของ gameplay state เอง

**Fixed-timestep deterministic core is the foundation.**  
หากเอนจินไม่สามารถทำให้ simulation tick มีความคาดเดาได้, replay ได้, และตรวจสอบความถูกต้องได้ การขยายระบบอื่นในภายหลังจะทำได้ยากและเสี่ยงต่อการสะสมบั๊กที่ debug ไม่ได้

**Formation movement must be a first-class system.**  
ใน RTS ขนาดใหญ่ ปัญหาหลักไม่ได้อยู่ที่ unit เดี่ยวเคลื่อนที่ได้หรือไม่ แต่อยู่ที่ unit จำนวนมากเคลื่อนที่ร่วมกันได้ดีหรือไม่ ดังนั้น formation, group guidance, local avoidance, และ congestion handling ต้องถูกมองเป็นแกนของ engine ไม่ใช่เป็น behavior layer ที่แปะทีหลัง

**Tooling is part of the engine architecture.**  
Replay, checksum, profiler, deterministic validation, และ state inspection ต้องเป็นระบบหลักตั้งแต่ระยะแรก เพราะสิ่งเหล่านี้คือเงื่อนไขที่ทำให้การพัฒนา simulation-heavy engine มีความน่าเชื่อถือและขยายต่อได้จริง

---

## Primary Value Proposition
คุณค่าหลักของเอนจินนี้คือการออกแบบ architecture ให้เหมาะกับ RTS scale โดยตรง แทนที่จะดัดแปลง workflow ของ universal engine ให้พอใช้ได้

จุดเด่นที่คาดหวังคือ:

- รองรับ unit จำนวนมากด้วย batch-oriented simulation
- แยก simulation scale ออกจาก rendering scale
- ทำ replay/debug ได้จาก command stream และ checksum
- วาง movement/formation เป็นระบบหลักของเอนจิน
- ลด rework ที่มักเกิดเมื่อพยายามยัด RTS scale เข้าไปใน object-centric engine architecture

---

## Initial Success Criteria
ในระยะแรก โปรเจกต์นี้จะถือว่า "ไปถูกทาง" เมื่อสามารถพิสูจน์ได้ว่า:

1. simulation รันด้วย fixed tick ได้อย่างเสถียร
2. unit state ถูกเก็บในรูปแบบที่รองรับ batch processing
3. command สามารถ log และ replay ได้
4. replay แล้วตรวจสอบความสอดคล้องของ state ได้ด้วย checksum
5. simulation ทำงานแบบ headless ได้โดยไม่พึ่ง rendering object
6. architecture เปิดทางไปสู่ formation movement, deterministic validation, และ rendering bridge ในระยะถัดไป

---

## Non-Goals for the Early Stage
สิ่งที่ยังไม่ใช่เป้าหมายในระยะต้น:

- สร้าง editor เต็มรูปแบบ
- ทำภาพสวยหรือ presentation สมบูรณ์
- รองรับเกมหลายแนว
- ทำ multiplayer networking เต็มระบบทันที
- ทำ AI ขั้นสูงต่อ unit ตั้งแต่วันแรก
- ใช้ full physics engine เป็นแกนของ battlefield movement
- optimize ทุกอย่างก่อนมี deterministic baseline และ profiling ที่ดีพอ

---

## Guiding Principle
หลักนำทางของโปรเจกต์นี้คือ:

> สร้างเอนจินเฉพาะทางสำหรับ RTS โดยเริ่มจาก simulation correctness, deterministic foundation, และ observability ก่อน แล้วจึงค่อยขยายไปสู่ movement scale, formation behavior, rendering integration, และระบบขั้นสูงอื่นในภายหลัง

---

## One-Sentence Summary
เอนจินนี้คือ **RTS-specialized engine ที่ออกแบบให้ simulation เป็นศูนย์กลาง โดยมุ่งแก้ pain point ของ universal engine ในด้าน large-scale simulation, formation movement, deterministic architecture, และ replay/debug tooling เพื่อสร้าง foundation ที่เหมาะกับ RTS ขนาดใหญ่โดยเฉพาะ**
