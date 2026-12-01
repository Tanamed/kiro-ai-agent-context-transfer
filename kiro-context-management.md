# Kiro Context Management: CLI Compaction and Session Handoff

> เมื่อ Context ใกล้เต็ม เราจะทำงานกับ Kiro ต่ออย่างไร โดยไม่ต้องเริ่มคุย โปรเจกต์ใหม่ทั้งหมด?

Last updated: December 1, 2026  
Scope: Kiro IDE 1.x and Kiro CLI

## 1. ทำไมเราต้องสนใจ Context Window?

เวลาใช้ Kiro ทำ Solution Design 

ปัญหาหนึ่งของการทำงานลักษณะนี้คือ ยิ่งเราคุยกับ Agent นานเท่าไหร่ ข้อมูลใน Session ก็ยิ่งสะสมมากขึ้น ทั้ง Conversation History, Files, Tool Outputs และ Architecture Decisions ที่คุยกันไว้ระหว่างทาง

สุดท้ายเราก็จะเริ่มเข้าใกล้ข้อจำกัดที่เรียกว่า **Context Window**

Context Window คือปริมาณข้อมูลที่ AI Model สามารถนำมาประมวลผลได้ในแต่ละครั้ง โดยวัดเป็น Tokens ไม่ได้เกี่ยวข้องโดยตรงกับ RAM ของเครื่องหรือจำนวน Credits ที่เหลือ

เมื่อ Context เริ่มเต็ม ระบบอาจย่อประวัติการสนทนาเพื่อให้สามารถทำงานต่อได้ แต่รายละเอียดบางอย่างที่เราเคยคุยกันไว้อาจตกหล่นไปด้วย

สิ่งที่กังวลคือ จึงไม่ใช่แค่เรื่อง Context เต็ม แต่เป็นเรื่อง **Continuity ของงาน**

ถ้าเราต้องเปิด Session ใหม่ เราจะทำอย่างไรให้ Agent เข้าใจว่าเรากำลังทำอะไร ตัดสินใจอะไรไปแล้ว และควรทำอะไรต่อ โดยไม่ต้องกลับมาอธิบายทุกอย่างตั้งแต่ต้น?

บทความนี้จะพูดถึงสองวิธีที่สามารถนำมาใช้ได้

- Context Compaction ผ่าน Kiro CLI
- Session Handoff ผ่านไฟล์ `HANDOFF.md`

## 2. Context เท่าไหร่ถึงควรเริ่มจัดการ?

จริง ๆ แล้วไม่จำเป็นต้องรอให้ Context เต็ม 100% ก่อนค่อยจัดการ โดยเฉพาะโปรเจกต์ที่มีหลาย Components หรือมีเอกสารจำนวนมาก

ส่วนตัวผมแนะนำให้ใช้แนวทางประมาณนี้

| Context Usage | Recommended Action |
|---|---|
| 0–49% | ทำงานตามปกติ |
| 50–69% | เริ่มตรวจสอบ Context และบันทึกงานเมื่อจบ Milestone |
| 70–79% | เตรียม HANDOFF.md หรือพิจารณา Compaction |
| 80–89% | พิจารณา Compact หรือเริ่ม Session ใหม่หลังจบ Task ปัจจุบัน |
| 90% ขึ้นไป | หลีกเลี่ยงการเริ่ม Task ใหญ่ และรีบบันทึกสถานะงาน |

ตัวเลขเหล่านี้เป็นแนวทางที่ผมเสนอสำหรับการทำงาน ไม่ใช่ Official Threshold ที่ใช้ได้กับ Kiro ทุกเวอร์ชัน

เอกสารของ Kiro IDE รุ่น 0.x เคยระบุเรื่อง Compaction ที่ประมาณ 80% ขณะที่ IDE 1.x มี Automatic Compaction และ Kiro CLI 3.3 รองรับการตั้งค่า Compaction Threshold ได้ [1][2]

สำหรับผม ถ้า Context อยู่ที่ประมาณ **70–75%** และกำลังจะเริ่ม Task ใหม่ที่ต้องอ่าน Code, Documentation หรือ Logs จำนวนมาก ผมจะเริ่มเตรียม Handoff ไว้ก่อน

ไม่จำเป็นต้องรอให้เต็มแล้วค่อยแก้ปัญหา

## 3. เราจะรู้ได้อย่างไรว่า Context เริ่มมีปัญหา?

นอกจากดู Context Usage แล้ว ยังมีพฤติกรรมบางอย่างของ Agent ที่ควรสังเกต เช่น

- เริ่มถามคำถามที่เราเคยตอบไปแล้ว
- กลับมาเสนอ Solution ที่เราเคยตัดสินใจไม่ใช้
- ลืม Constraints เช่น AWS Region, Budget หรือ Security Requirements
- ทำ Task ที่เคยทำเสร็จแล้วซ้ำอีกครั้ง
- อ้างอิง Architecture หรือไฟล์เวอร์ชันเก่า
- เริ่มมีข้อความแจ้งเตือนเกี่ยวกับ Context Limit หรือ Compaction

อย่างไรก็ตาม อาการเหล่านี้ไม่ได้หมายความว่า Context เต็มเสมอไป บางครั้งอาจเกิดจาก Prompt ที่ไม่ชัดเจน เอกสารที่ขัดแย้งกัน หรือข้อจำกัดของ Model เอง

ถ้าเริ่มเจออาการเหล่านี้ ผมแนะนำให้ตรวจทั้ง Context Usage และสถานะของไฟล์ในโปรเจกต์ก่อนให้ Agent ทำงานต่อ

## 4. Method 1: Context Compaction with Kiro CLI

วิธีแรกคือการใช้ Compaction ของ Kiro CLI

แนวคิดของ Compaction ค่อนข้างตรงไปตรงมา คือการสรุปประวัติการสนทนาเดิมให้สั้นลง โดยพยายามเก็บข้อมูลสำคัญที่จำเป็นต่อการทำงานต่อไว้ [3][4]

แทนที่ Agent จะต้องใช้ Conversation History ทั้งหมด ก็สามารถทำงานต่อโดยใช้ Context ที่กระชับขึ้น

### How to use it

เริ่มจากเปิด Terminal ใน Project Directory และเรียกใช้งาน Kiro CLI

```bash
kiro-cli chat
```

เมื่อทำงานอยู่ใน CLI Session ที่มี Conversation History แล้ว สามารถใช้คำสั่ง

```text
/compact
```

สำหรับ Kiro CLI 3.3 ขึ้นไป สามารถเข้าไปตรวจสอบหรือกำหนด Compaction Threshold ได้ผ่าน

```text
/settings
```

จากนั้นเลือก Compaction [2]

สิ่งหนึ่งที่ต้องเข้าใจคือ `/compact` เป็นคำสั่งภายใน Kiro CLI ไม่ใช่ Shell Command

ถ้าเรากำลังทำงานอยู่ใน Kiro IDE แล้วเปิด Terminal ขึ้นมารัน Kiro CLI ใหม่ ไม่ได้หมายความว่า CLI จะได้รับ Conversation History จาก IDE Session เดิมโดยอัตโนมัติ

ส่วน Kiro IDE มี Automatic Compaction ของตัวเองอยู่แล้ว [5]

### What should we do after compaction?

หลังจาก Compact แล้ว ผมแนะนำให้ Agent ตรวจสอบสถานะของโปรเจกต์อีกครั้งก่อนเริ่มแก้ไข Code หรือ Architecture

ตัวอย่าง Prompt:

```text
Before continuing, summarize the current project objective,
confirmed architecture decisions, constraints, completed tasks,
pending tasks and test status.

Verify the information against the relevant project files.

Flag any missing or uncertain information before making changes.
```

เหตุผลคือเราไม่ควร Assume ว่าข้อมูลสำคัญทั้งหมดจะยังอยู่ครบหลัง Compaction

โดยเฉพาะ Architecture Decisions หรือ Constraints ที่ไม่ได้บันทึกไว้ในไฟล์ของโปรเจกต์

### Pros and Cons

**Pros**

- ใช้งานง่าย ไม่ต้องเตรียมไฟล์เพิ่มเติมทุกครั้ง
- เหมาะกับการทำ Task ปัจจุบันต่อ
- ลดปริมาณ Context ที่ใช้เก็บ Conversation History

**Cons**

- รายละเอียดบางอย่างอาจหายไประหว่างการสรุป
- ผู้ใช้ควบคุมไม่ได้ทั้งหมดว่าข้อมูลใดจะถูกเก็บไว้
- ไม่เหมาะกับการใช้เป็นแหล่งเก็บ Project Knowledge ระยะยาว

อีกเรื่องที่ควรระวังคือ พฤติกรรมของ Session อาจแตกต่างกันตาม CLI Version โดย Compaction ในรุ่นที่รองรับอาจสร้าง Session ใหม่ และสามารถกลับไปยัง Session เดิมผ่าน `/chat resume` ได้ [3]

และอย่าสับสนระหว่างสองคำสั่งนี้

```text
/compact
/clear
```

`/compact` ใช้สำหรับย่อ Context ส่วน `/clear` ใช้ล้างบริบทการสนทนา จุดประสงค์ต่างกัน

## 5. Method 2: Session Handoff with HANDOFF.md

สำหรับโปรเจกต์ที่ต้องทำงานหลายวัน หลายสัปดาห์ หรือมีหลาย Phase ผมชอบวิธีนี้มากกว่า

แนวคิดมาจากการส่งต่องานระหว่าง Engineer

สมมติว่า Engineer คนหนึ่งทำงานไว้ครึ่งทาง แล้วต้องส่งให้ Engineer อีกคนทำต่อ สิ่งที่คนใหม่ต้องการไม่ใช่บทสนทนาทั้งหมดที่เกิดขึ้น แต่เป็นข้อมูลว่า

- โปรเจกต์นี้กำลังทำอะไร
- มี Architecture Decisions อะไรบ้าง
- งานไหนทำเสร็จแล้ว
- งานไหนยังไม่ได้ทำ
- มีปัญหาอะไรที่ยังแก้ไม่ได้
- ขั้นตอนต่อไปคืออะไร

เราสามารถใช้แนวคิดเดียวกันกับ AI Agent ได้ โดยเก็บข้อมูลเหล่านี้ไว้ในไฟล์ `HANDOFF.md`

### Step 1: Export the current conversation

ใน Kiro IDE สามารถคลิกขวาที่ Chat Tab แล้วเลือก **Export Conversation** เพื่อเก็บประวัติการสนทนาเป็น Markdown ได้ในรุ่นที่รองรับ [6]

ถ้าต้องการเก็บรายละเอียดการสนทนาเดิมไว้ ควรทำก่อนเกิด Compaction

ผมมองว่าไฟล์ Export เป็น Historical Reference มากกว่าไฟล์ที่ต้องให้ Agent อ่านทุกครั้ง

เพราะถ้าเปิด Session ใหม่แล้วให้ Agent อ่าน Conversation History ทั้งหมด เราก็อาจกลับมาเจอปัญหา Context เต็มอีกครั้ง

และหากเป็น Customer Project อย่าลืมตรวจสอบข้อมูลภายในไฟล์ก่อนนำขึ้น Public GitHub

### Step 2: Create HANDOFF.md

ก่อนจบ Session เดิม ให้ Agent สร้างหรืออัปเดตไฟล์ `HANDOFF.md` ไว้ที่ Project Root

ตัวอย่าง Prompt ที่สามารถนำไปใช้ได้เลย

```text
Create or update HANDOFF.md at the project root.

Use the actual repository files, Git status and verified test results.

Include:
- Project objective and scope
- Confirmed architecture decisions and constraints
- Completed tasks
- Pending tasks
- Current branch and commit
- Uncommitted changes
- Test results and known issues
- Relevant project files
- Next actionable step

Distinguish verified facts from assumptions and untested work.

Do not include credentials or sensitive customer data.
Do not modify implementation files.
```

สิ่งสำคัญคือให้ Agent ตรวจสอบไฟล์และสถานะ Git จริง ไม่ใช่สรุปจาก Conversation History เพียงอย่างเดียว

เพราะบางครั้งสิ่งที่เราคุยกันว่าจะทำ กับสิ่งที่ Implement ไปแล้ว อาจไม่ตรงกัน

### Step 3: Start a new session

เมื่อได้ `HANDOFF.md` แล้ว ให้ตรวจสอบความถูกต้องก่อน จากนั้นเปิด Chat Session ใหม่ใน Kiro IDE

**ไม่จำเป็นต้องสร้าง Project ใหม่**

เรายังสามารถใช้ Workspace, Repository และ Project Files เดิมได้ทั้งหมด สิ่งที่เปลี่ยนคือ Conversation Session

จากนั้นอ้างอิงไฟล์ Handoff ใน Prompt

```text
#HANDOFF.md

Read the handoff and the relevant project spec and steering files.

Verify the current repository state against the handoff.

Summarize the next task and any discrepancies before proceeding.

Continue only from the next pending task.
```

Session ใหม่สามารถเข้าถึงไฟล์ใน Workspace เดิมได้ แต่ไม่ได้หมายความว่า Agent จะอ่านทุกไฟล์และนำเข้ามาใน Context โดยอัตโนมัติ

สำหรับ Steering Files ก็ขึ้นอยู่กับ Inclusion Mode ที่กำหนดไว้

ดังนั้น หากมีไฟล์สำคัญที่ต้องการให้ Agent อ่าน ควรระบุให้ชัดเจนใน Prompt

### Example: HANDOFF.md for an AWS Bedrock POC

สมมติว่าเรากำลังออกแบบ Enterprise AI Solution บน Amazon Bedrock และต้องการเปลี่ยน Session ก่อนเข้าสู่ Implementation Phase

โครงสร้างไฟล์อาจเป็นแบบนี้

```markdown
# Project Handoff

## Objective

Design an AWS Bedrock-based enterprise AI solution.

## Repository State

- Branch: main (verify before continuing)
- Commit: record the verified commit SHA
- Uncommitted changes: verify using git status

## Completed

- Requirements documentation drafted
- Solution architecture drafted
- Architecture diagrams prepared

## Pending

- Validate external integration permissions
- Confirm PowerPoint template requirements
- Estimate AWS costs
- Implement the solution
- Perform functional and security testing

## Constraints

- Confirm service availability in the target AWS Region
- Follow the agreed security requirements
- Do not claim implementation or test success without evidence
- Do not publish credentials or customer information

## Next Step

Validate integration prerequisites before implementation.
```

ตัวอย่างนี้เป็นเพียง Sample Project State ไม่ใช่ผลการตรวจสอบ Repository จริง

สามารถนำ [HANDOFF.template.md](./HANDOFF.template.md) ไปปรับใช้กับโปรเจกต์อื่นได้

### Where should we keep HANDOFF.md?

สำหรับโปรเจกต์ทั่วไป ผมแนะนำให้เก็บไว้ที่ Project Root เพื่อให้หาได้ง่าย

```text
my-project/
├── .kiro/
│   ├── steering/
│   └── specs/
├── docs/
├── src/
├── README.md
└── HANDOFF.md
```

แต่ละไฟล์มีหน้าที่ต่างกัน

| File | Purpose |
|---|---|
| README.md | อธิบายว่าโปรเจกต์คืออะไรและใช้งานอย่างไร |
| Steering Files | กำหนด Rules, Standards และแนวทางการทำงาน |
| Requirements.md | อธิบายสิ่งที่ระบบต้องทำ |
| Design.md | อธิบาย Architecture และ Technical Design |
| Tasks.md | แสดงแผนงานและ Implementation Tasks |
| HANDOFF.md | บอกสถานะล่าสุดและสิ่งที่ต้องทำต่อ |

`HANDOFF.md` ไม่จำเป็นต้องเขียนข้อมูลทั้งหมดจาก Requirements หรือ Design ซ้ำอีกครั้ง แต่ควรอ้างอิงไปยังไฟล์เหล่านั้นเมื่อจำเป็น

### Pros and Cons

**Pros**

- สามารถตรวจสอบและแก้ไขข้อมูลที่ต้องการส่งต่อได้เอง
- ใช้ได้ทั้ง Kiro IDE, Kiro CLI และ AI Coding Agents อื่นที่อ่าน Markdown ได้
- สามารถเก็บประวัติการเปลี่ยนแปลงผ่าน Git ได้
- เหมาะกับโปรเจกต์ที่ต้องทำงานหลาย Phase

**Cons**

- ต้องอัปเดตไฟล์ให้ตรงกับสถานะของโปรเจกต์อยู่เสมอ
- หาก Handoff สรุปข้อมูลผิด Agent ตัวใหม่ก็อาจทำงานผิดทิศทาง
- ไม่ได้ Transfer Conversation History, Tool Permissions หรือ Runtime State ทั้งหมดไปด้วย

ข้อดีที่ผมชอบที่สุดคือ เราไม่ได้ฝาก Project Knowledge ทั้งหมดไว้กับ Conversation Session เดียว

## 6. CLI Compaction vs. HANDOFF.md

ทั้งสองวิธีแก้ปัญหา Context Management เหมือนกัน แต่เหมาะกับสถานการณ์ที่ต่างกัน

| Comparison | CLI Compaction | HANDOFF.md |
|---|---|---|
| Supported tools | Kiro CLI | IDE, CLI and other AI Agents |
| Approach | Summarize existing context | Transfer project state |
| Effort | Low | Moderate |
| Information control | Limited | Higher |
| Git version control | ไม่ได้เก็บผ่าน Git โดยตรง | Supported |
| Cross-agent portability | Limited | Supported |
| Main risk | รายละเอียดตกหล่น | ข้อมูลในไฟล์ไม่ตรงกับสถานะจริง |
| Best for | ทำ Task ปัจจุบันต่อ | Long-term projects and new phases |

ถ้ากำลังทำ Task เดิมอยู่ใน CLI และ Context เริ่มเต็ม การใช้ `/compact` เป็นทางเลือกที่สะดวก

แต่ถ้ากำลังจะเปลี่ยนจาก Design Phase ไป Implementation Phase หรือกลับมาทำโปรเจกต์ต่อในวันถัดไป ผมจะเลือกใช้ `HANDOFF.md`

### Recommended Workflow

```mermaid
flowchart TD
    A[Context usage increasing] --> B[Check context and project state]
    B --> C{Current workflow}
    C -->|CLI and continuing current task| D[Run /compact]
    C -->|IDE or new project phase| E[Export conversation if needed]
    E --> F[Create and verify HANDOFF.md]
    F --> G[Start a new session]
    D --> H[Verify decisions and task state]
    G --> H
    H --> I[Continue working]
```

จริง ๆ แล้วเราไม่จำเป็นต้องเลือกเพียงวิธีเดียว

สำหรับ Task ที่มี Architecture Decisions สำคัญ ผมอาจสร้าง `HANDOFF.md` เก็บไว้ก่อน แล้วจึงใช้ `/compact` เพื่อทำงานใน CLI ต่อ

## 7. Final Thoughts

การทำงานกับ AI Coding Agent ในโปรเจกต์ระยะยาว ผมคิดว่าเราไม่ควรให้ Conversation History กลายเป็นที่เก็บความรู้หลักของโปรเจกต์

ลองนึกภาพว่าเราคุยกับ Agent มาหลายวัน มีการเปลี่ยน Architecture หลายครั้ง และตัดสินใจเรื่อง Security กับ Cost ไปแล้ว แต่ข้อมูลทั้งหมดอยู่ใน Chat เพียงอย่างเดียว

ถ้า Context ถูก Compact หรือเราต้องเปิด Session ใหม่ เราอาจต้องเสียเวลากลับมาอธิบายเรื่องเดิมอีกครั้ง

สำหรับผม วิธีจัดการจึงค่อนข้างง่าย

- ใช้ Compaction เมื่อต้องการทำ Task ปัจจุบันต่อ
- ใช้ HANDOFF.md เมื่อต้องการส่งต่อสถานะงานไปยัง Session ใหม่
- เก็บ Architecture Decisions, Requirements และ Constraints ไว้ใน Project Files
- ตรวจสอบ Git, Code และ Test Results จริง ก่อนเชื่อว่า Agent ทำงานเสร็จแล้ว

สิ่งที่ผมต้องการไม่ใช่ให้ AI จำทุกอย่างได้ตลอดเวลา แต่เป็นการออกแบบ Workflow ที่ทำให้ AI ไม่จำเป็นต้องจำทุกอย่างก็ยังสามารถทำงานต่อได้อย่างถูกทิศทาง

**Conversation is temporary. Project knowledge should persist.**

---

**Note:** Context Thresholds ในบทความนี้เป็นแนวทางเชิงปฏิบัติ ไม่ใช่ผล Benchmark การเปรียบเทียบ Token Usage, Credits หรือความแม่นยำระหว่างสองวิธี และพฤติกรรมของ Kiro อาจเปลี่ยนแปลงตาม Version ที่ใช้งาน

## References

Official Kiro Documentation — December 1, 2026

1. [Kiro IDE — Context and Diagnostics](https://kiro.dev/docs/chat/diagnostics/)
2. [Kiro CLI 3.3 — Compaction Threshold Settings](https://kiro.dev/changelog/cli/3-3/)
3. [Kiro CLI — Context Management](https://kiro.dev/docs/cli/chat/context/)
4. [Kiro CLI — Slash Commands](https://kiro.dev/docs/cli/reference/slash-commands/)
5. [Kiro IDE — Slash Commands](https://kiro.dev/docs/chat/slash-commands/) and [Automatic Compaction](https://kiro.dev/docs/hooks/types/)
6. [Kiro IDE — Chat and Conversation Export](https://kiro.dev/docs/ide/chat/)