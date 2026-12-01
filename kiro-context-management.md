# Kiro Context Management: CLI Compaction and Session Handoff

> วิธีจัดการ Context Window เมื่อทำงานกับ Kiro ในโปรเจกต์ระยะยาว

Last updated: December 1, 2026 | Scope: Kiro IDE 1.x and Kiro CLI

## 1. ทำไม Context Window ถึงสำคัญ?

เวลาผมใช้ Kiro ช่วยออกแบบ Solution ผมไม่ได้ใช้แค่เขียน Code แต่ยังใช้วิเคราะห์ Requirements, ออกแบบ Architecture, อ่านเอกสาร และตรวจสอบ Security กับ Cost ด้วย เมื่อทำงานหลายรอบใน Session เดียว ข้อมูลจากบทสนทนา ไฟล์ และผลลัพธ์จาก Tools จะสะสมมากขึ้นเรื่อย ๆ

Context Window คือขอบเขตข้อมูลที่โมเดลสามารถประมวลผลได้ในหนึ่งรอบ โดยวัดเป็น Tokens ไม่ใช่ RAM หรือจำนวน Credits ที่เหลือ เมื่อพื้นที่เริ่มไม่เพียงพอ ระบบอาจต้องย่อข้อมูลเก่าเพื่อให้ทำงานต่อได้ แต่รายละเอียดบางอย่างอาจหายไปจากบริบทที่โมเดลใช้งาน

คำถามที่ผมสนใจคือ เราจะทำงานต่ออย่างไรโดยไม่ต้องอธิบายโปรเจกต์ใหม่ทั้งหมด และไม่สูญเสีย Architecture Decisions ที่สำคัญ?

## 2. Context เท่าไหร่ถึงควรจัดการ?

| Context usage | สิ่งที่ผมแนะนำ |
| --- | --- |
| 0–49% | ทำงานตามปกติ |
| 50–69% | ตรวจสถานะและบันทึกงานเมื่อจบ Milestone |
| 70–79% | เตรียม HANDOFF.md หรือพิจารณา Compaction |
| 80–89% | พิจารณา Compact หรือเปิด Session ใหม่หลังจบงานย่อย |
| 90% ขึ้นไป | หลีกเลี่ยงการเริ่มงานใหญ่และบันทึกสถานะโดยเร็ว หากยังทำได้ |

ตัวเลขนี้เป็นแนวทางที่ผมเสนอ ไม่ใช่ผล Benchmark หรือ Threshold ที่ Kiro รับประกันทุกเวอร์ชัน เอกสาร IDE 0.x เคยระบุการย่อบทสนทนาที่ 80% ส่วน IDE 1.x ใช้ Automatic Compaction และ CLI V3 รุ่น 3.3 รองรับการกำหนด Threshold ผ่าน Settings จึงควรตรวจค่าจริงของ Session ที่ใช้งาน [1][2]

สำหรับผม จุดที่เหมาะกับการเตรียมส่งต่องานคือประมาณ 70–75% โดยเฉพาะก่อนเริ่ม Task ที่ต้องอ่านไฟล์หรือ Logs จำนวนมาก ไม่จำเป็นต้องรอจน Context เต็ม

## 3. อาการที่ควรสังเกต

- Agent เริ่มถามข้อมูลที่เคยให้ไปแล้ว หรือเสนอแนวทางที่เคยปฏิเสธ
- ลืม Constraints เช่น AWS Region, Security Policy หรือ Budget
- ทำงานซ้ำ หรือสับสนว่างานไหนเสร็จแล้ว
- อ้างอิง Architecture หรือชื่อไฟล์เวอร์ชันเก่า
- ระบบแสดงข้อความเกี่ยวกับ Context Limit หรือ Compaction

อาการเหล่านี้ไม่ได้พิสูจน์ว่า Context เต็มเสมอไป เพราะอาจเกิดจาก Prompt, Model behavior หรือเอกสารที่ขัดแย้งกัน ควรตรวจ Context Usage และสถานะไฟล์จริงประกอบด้วย

## 4. Method 1: Context Compaction ผ่าน Kiro CLI

Compaction เป็นการลดพื้นที่ที่ประวัติการสนทนาใช้ โดยสรุปสาระสำคัญจากข้อความเก่า เพื่อให้ Agent สามารถทำงานต่อได้โดยใช้บริบทที่กระชับขึ้น [3][4]

### ขั้นตอน

เปิด Kiro CLI จาก Directory ของโปรเจกต์ หากติดตั้งและลงชื่อเข้าใช้แล้ว:

```bash
kiro-cli chat
```

ใน Interactive Chat ที่มีประวัติการทำงานอยู่ ให้พิมพ์:

```text
/compact
```

คำสั่งนี้ใช้ใน Kiro CLI ไม่ใช่คำสั่ง Shell ทั่วไป และไม่ใช่คำสั่งสำหรับย่อประวัติของแชตใน Kiro IDE ที่เปิดอยู่ การเปิด CLI ใหม่จาก Terminal ของ IDE ไม่ได้หมายความว่าจะได้รับ Context ของ IDE Session เดิมโดยอัตโนมัติ

สำหรับ CLI V3 รุ่น 3.3 ขึ้นไป สามารถตรวจและกำหนดค่า Compaction Threshold ได้จาก `/settings` แล้วเลือก Compaction [2] ส่วน Kiro IDE จะจัดการ Compaction โดยอัตโนมัติ [5]

หลัง Compact ผมแนะนำให้ตรวจว่าข้อมูลสำคัญยังครบ โดยใช้ Prompt เช่น:

```text
Before continuing, summarize the current project objective,
confirmed architecture decisions, constraints, completed tasks,
pending tasks and test status. Verify against the relevant files.
Flag any missing or uncertain information before making changes.
```

### ข้อดีและข้อจำกัด

- ใช้งานง่าย เหมาะกับการทำงานต่อใน CLI ที่มีบริบทสะสมอยู่แล้ว
- ไม่ต้องเขียน Project State ใหม่ทั้งหมดทุกครั้ง
- รายละเอียดจากข้อความเก่าอาจถูกตัดออกจากสรุป และไม่รับประกันว่าจะเก็บทุก Decision ได้ครบ
- พฤติกรรมของ Session แตกต่างตาม CLI รุ่นที่ใช้ เอกสาร Context Management ระบุว่าการ Compact สามารถสร้าง Session ใหม่และกลับไปยัง Session เดิมได้ผ่าน `/chat resume` ในรุ่นที่รองรับ [3] จึงไม่ควรเหมารวมว่าจะใช้ Session ID เดิมเสมอ
- `/clear` ไม่ใช่ `/compact` เพราะเป็นการล้างบริบทสนทนา ไม่ควรใช้แทนกันหากยังต้องการข้อมูลเดิม

## 5. Method 2: Session Handoff ด้วย HANDOFF.md

สำหรับงานใน Kiro IDE ผมชอบแนวคิดการเก็บสถานะโปรเจกต์ไว้ในไฟล์ Markdown เพราะสามารถตรวจสอบและแก้ไขได้ด้วยตัวเอง ไม่ต้องพึ่งความจำของ Agent เพียงอย่างเดียว

### Step 1 — Export Conversation

ใน IDE คลิกขวาที่ Chat Tab แล้วเลือก **Export Conversation** เพื่อเก็บประวัติเป็น Markdown ตามเอกสาร Chat [6] ควรทำก่อน Compaction หากต้องการรักษารายละเอียดเดิม ทั้งนี้รูปแบบและชื่อเมนูอาจต่างกันตามรุ่น

ไฟล์ Export ใช้เป็น Historical Reference ไม่จำเป็นต้องให้ Agent อ่านทั้งหมดใน Session ใหม่ และไม่ควรนำขึ้น Public GitHub โดยไม่ตรวจข้อมูลลับก่อน

### Step 2 — สร้าง HANDOFF.md

ก่อนปิด Session เก่า ให้ Kiro สรุปสถานะลงในไฟล์ โดยใช้ Prompt:

```text
Create or update HANDOFF.md at the project root.
Use the actual repository files, Git status and verified test results.
Include:
- Project objective and scope
- Confirmed architecture decisions and constraints
- Completed and pending tasks
- Current branch, commit and uncommitted changes
- Test results and known issues
- Relevant files and the next actionable step
Distinguish verified facts from assumptions and untested work.
Do not include credentials or sensitive customer data.
Do not modify implementation files.
```

### Step 3 — เริ่ม Session ใหม่

ตรวจ HANDOFF.md ว่าตรงกับสถานะจริง แล้วกด `+` ในแผง Chat ของ Kiro IDE เพื่อเริ่มบทสนทนาใหม่ โดยใช้ Prompt:

```text
#HANDOFF.md
Read the handoff and the relevant project spec and steering files.
Verify the current repository state against the handoff.
Summarize the next task and any discrepancies before proceeding.
Continue only from the next pending task.
```

Session ใหม่สามารถเข้าถึงไฟล์ใน Workspace ได้ แต่ไม่ได้โหลดเนื้อหาของทุกไฟล์เข้ามาใน Context โดยอัตโนมัติ Steering ก็ขึ้นอยู่กับ Inclusion Mode จึงควรอ้างอิงไฟล์ที่จำเป็นอย่างชัดเจน

### ตัวอย่าง HANDOFF.md

```markdown
# Project Handoff

## Objective
Design an AWS Bedrock-based enterprise AI solution.

## Repository State
- Branch: main (verify before continuing)
- Commit: record the verified commit SHA
- Uncommitted changes: verify using git status

## Completed
- Requirements and architecture documentation drafted
- Architecture diagrams prepared

## Pending
- Validate external integration permissions
- Confirm PowerPoint template requirements
- Estimate AWS costs
- Implement and test the solution

## Constraints
- Do not claim implementation or test success without evidence
- Confirm service availability in the target AWS Region
- Do not publish credentials or customer information

## Next Step
Validate integration prerequisites before implementation.
```

ตัวอย่างนี้เป็นโครงสร้างสำหรับงาน Bedrock POC ไม่ใช่ผลตรวจสอบ Repository ล่าสุด สามารถใช้ [HANDOFF.template.md](./HANDOFF.template.md) เป็น Template สำหรับโปรเจกต์อื่นได้

### ข้อดีและข้อจำกัด

- ใช้ได้ทั้ง IDE, CLI และ Coding Agent อื่นที่อ่าน Markdown ได้
- ควบคุมได้ว่าข้อมูลใดจะถูกส่งต่อและตรวจสอบย้อนหลังได้
- ลดการนำประวัติสนทนาที่ไม่เกี่ยวข้องเข้าสู่ Session ใหม่
- Handoff ที่เก่าหรือสรุปผิดอาจทำให้ Agent ทำงานต่อผิดทิศทาง จึงต้องตรวจ Git และผลทดสอบจริง
- ไม่ได้ย้าย Chat History, Tool permissions หรือสถานะ Runtime ทั้งหมดไปด้วย

## 6. เปรียบเทียบทั้งสองวิธี

| หัวข้อ | CLI Compaction | HANDOFF.md + New Session |
| --- | --- | --- |
| เครื่องมือ | Kiro CLI | IDE และ CLI |
| วิธี | `/compact` | สรุปไฟล์และเปิด Session ใหม่ |
| การจัดการบริบท | ระบบสรุปประวัติเดิม | ผู้ใช้กำหนดข้อมูลที่ส่งต่อ |
| ความรวดเร็ว | ขั้นตอนน้อย | ต้องตรวจและอัปเดตไฟล์ |
| ความเสี่ยง | รายละเอียดอาจตกหล่นจากสรุป | Handoff อาจไม่ตรงกับสถานะจริง |
| เหมาะกับ | ทำ Task เดิมต่อ | เปลี่ยน Phase หรือส่งต่องานระยะยาว |

```mermaid
flowchart TD
    A[Context usage increasing] --> B[Check usage and project state]
    B --> C{Current workflow}
    C -->|CLI and continuing current task| D[Run /compact]
    C -->|IDE or new project phase| E[Export conversation if available]
    E --> F[Create and verify HANDOFF.md]
    F --> G[Start new session and reference handoff]
    D --> H[Verify decisions and task state]
    G --> H
    H --> I[Continue implementation]
```

## 7. Conclusion

สำหรับงานระยะสั้นใน CLI ผมจะเลือก `/compact` เมื่อยังต้องทำ Task เดิมต่อ ส่วนงาน Enterprise Solution ที่มีหลาย Phase ผมจะเลือก `HANDOFF.md` ก่อนเริ่ม Session ใหม่ เพราะต้องการให้ Architecture Decisions, Constraints และสถานะงานตรวจสอบได้จากไฟล์จริง

ทั้งสองวิธีใช้ร่วมกันได้ เช่น บันทึก Handoff ก่อน Compact หากงานมีข้อมูลสำคัญ สิ่งที่ต้องระวังคืออย่าคาดหวังว่า Compaction หรือ Handoff จะรักษาข้อมูลได้ครบ 100% และอย่าใช้ Chat History เป็นหลักฐานว่าระบบผ่านการทดสอบแล้ว

แนวทางและ Threshold ในบทความนี้เป็นข้อเสนอเชิงปฏิบัติ ยังไม่ได้ Benchmark เปรียบเทียบ Token, Credits หรือความถูกต้องของสองวิธี และไม่ได้อ้างว่าได้ทดสอบคำสั่งกับทุกเวอร์ชันของ Kiro

## References

Official Kiro documentation, consulted December 1, 2026:

1. [IDE 0.x reference](https://kiro.dev/docs/chat/diagnostics/)
2. [CLI 3.3 — Compaction threshold settings](https://kiro.dev/changelog/cli/3-3/)
3. [CLI Context Management](https://kiro.dev/docs/cli/chat/context/)
4. [CLI Slash Commands](https://kiro.dev/docs/cli/reference/slash-commands/)
5. [IDE Slash Commands](https://kiro.dev/docs/chat/slash-commands/) and [Automatic Compaction](https://kiro.dev/docs/hooks/types/)
6. [IDE Chat and Conversation Export](https://kiro.dev/docs/ide/chat/)
