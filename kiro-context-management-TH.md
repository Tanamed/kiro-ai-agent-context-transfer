# Kiro Context Management: CLI Compaction and Session Handoff

วิธีจัดการ Context Window ใน Kiro เพื่อให้สามารถทำงานต่อได้โดยไม่สูญเสียข้อมูลสำคัญของโปรเจกต์

Last updated: December 1, 2026  
Scope: Kiro IDE 1.x and Kiro CLI

## 1. เมื่อไหร่ควรจัดการ Context?

Context Window คือปริมาณข้อมูลที่ AI Model สามารถประมวลผลได้ในแต่ละครั้ง เมื่อทำงานใน Session เดิมเป็นเวลานาน Conversation History, Files และ Tool Outputs จะสะสมจนเข้าใกล้ Context Limit

| Context Usage | Recommended Action |
|---|---|
| 0–49% | ทำงานตามปกติ |
| 50–69% | บันทึกสถานะงานเมื่อจบ Milestone |
| 70–79% | เตรียม HANDOFF.md |
| 80–89% | Compact หรือเริ่ม Session ใหม่ |
| 90% ขึ้นไป | บันทึกสถานะงานและหลีกเลี่ยงการเริ่ม Task ใหญ่ |

ผมแนะนำให้เริ่มจัดการที่ประมาณ **70–75%** โดยเฉพาะก่อนเริ่ม Task ที่ต้องอ่านไฟล์หรือ Logs จำนวนมาก

ตัวเลขนี้เป็นแนวทางการใช้งาน ไม่ใช่ Official Threshold ของ Kiro ทุกเวอร์ชัน

### อาการที่ควรสังเกต

- Agent ถามข้อมูลที่เคยให้ไปแล้ว
- ลืม Requirements หรือ Architecture Decisions
- ทำ Task เดิมซ้ำ
- ลืม Constraints เช่น AWS Region, Security หรือ Budget
- อ้างอิงไฟล์หรือ Architecture เวอร์ชันเก่า
- มีข้อความแจ้งเตือนเกี่ยวกับ Context Limit

อาการเหล่านี้อาจเกิดจากข้อจำกัดของ Model หรือ Prompt ได้เช่นกัน ไม่ได้หมายความว่า Context เต็มเสมอไป

## 2. Method 1: Context Compaction (Kiro CLI)

Compaction เป็นการสรุป Conversation History ให้กระชับลง เพื่อให้ Agent สามารถทำงานต่อได้โดยใช้ Context น้อยลง

### Step 1 — Open Kiro CLI

เปิด Terminal ใน Project Directory

```bash
kiro-cli chat
```

### Step 2 — Compact Context

ภายใน CLI Session ที่กำลังทำงานอยู่ ให้ใช้คำสั่ง

```text
/compact
```

สำหรับ Kiro CLI 3.3 ขึ้นไป สามารถกำหนด Compaction Threshold ผ่าน

```text
/settings
```

จากนั้นเลือก Compaction

### Step 3 — Verify Context

ตรวจสอบว่า Agent ยังเข้าใจสถานะของโปรเจกต์ด้วย Prompt ต่อไปนี้

```text
Summarize the current project state, including:

- Project objectives
- Architecture decisions
- Requirements and constraints
- Completed tasks
- Pending tasks
- Known issues and test results

Verify against the actual project files before continuing.
```

### ข้อควรระวัง

- Compaction อาจทำให้รายละเอียดบางส่วนตกหล่น
- `/compact` ไม่ใช่ `/clear`
- การเปิด Kiro CLI ใหม่ไม่ได้รับ Context จาก IDE Session เดิมโดยอัตโนมัติ
- Kiro IDE มี Automatic Compaction ของตัวเอง
- พฤติกรรมของ Compaction และ Session Resume อาจแตกต่างกันตาม CLI Version

## 3. Method 2: Session Handoff (HANDOFF.md)

วิธีนี้เหมาะกับโปรเจกต์ระยะยาว หรือต้องการเริ่ม Session ใหม่โดยเก็บสถานะงานเดิมไว้

### Step 1 — Export Conversation (Optional)

ใน Kiro IDE รุ่นที่รองรับ

1. คลิกขวาที่ Chat Tab
2. เลือก **Export Conversation**
3. เก็บไฟล์ Markdown ไว้เป็น Reference

ไม่จำเป็นต้องให้ Session ใหม่อ่าน Conversation History ทั้งหมด

### Step 2 — Create HANDOFF.md

ใช้ Prompt นี้ใน Session ปัจจุบัน

```text
Create or update HANDOFF.md at the project root.

Include:
- Project objectives
- Architecture decisions
- Requirements and constraints
- Completed tasks
- Pending tasks
- Current Git branch and commit
- Uncommitted changes
- Known issues and test results
- Relevant files
- Next actionable step

Verify against actual project files and Git status.
Distinguish completed work from planned or untested work.
Do not include credentials or sensitive information.
Do not modify implementation files.
```

### Step 3 — Start a New Session

กด `+` เพื่อเปิด Chat Session ใหม่ใน Kiro IDE โดยใช้ Project และ Workspace เดิม

**ไม่จำเป็นต้องสร้าง Project ใหม่**

จากนั้นใช้ Prompt:

```text
#HANDOFF.md

Read HANDOFF.md and the relevant steering and spec files.

Verify the current project state.
Identify any discrepancies.
Continue from the next pending task.
```

Session ใหม่สามารถเข้าถึงไฟล์ใน Workspace เดิมได้ แต่ไม่ได้อ่านทุกไฟล์โดยอัตโนมัติ จึงควรระบุไฟล์สำคัญให้ชัดเจน

### Example: HANDOFF.md

```markdown
# Project Handoff

## Objective
Design an enterprise AI solution using Amazon Bedrock.

## Architecture
- Amazon Bedrock
- AWS Lambda
- Amazon S3

## Completed
- Requirements drafted
- Architecture designed
- Solution diagrams prepared

## Pending
- Validate integration permissions
- AWS cost estimation
- Implementation
- Security and functional testing

## Repository State
- Branch: main
- Commit: verify current SHA
- Uncommitted changes: verify Git status

## Constraints
- Verify AWS Region availability
- Follow security requirements
- No credentials in source code

## Next Step
Validate integration prerequisites.
```

ตัวอย่างนี้เป็นสถานะโปรเจกต์สมมติ

สามารถใช้ [HANDOFF.template.md](./HANDOFF.template.md) เป็น Template สำหรับโปรเจกต์อื่นได้

## 4. Recommended Project Structure

```text
my-project/
├── .kiro/
│   ├── steering/
│   └── specs/
│       └── my-feature/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
├── docs/
├── src/
├── README.md
└── HANDOFF.md
```

| File | Purpose |
|---|---|
| README.md | Project overview |
| Steering | Rules and standards |
| requirements.md | Project requirements |
| design.md | Architecture and design |
| tasks.md | Implementation tasks |
| HANDOFF.md | Current project state and next steps |

HANDOFF.md ไม่จำเป็นต้องเก็บข้อมูลซ้ำกับ Steering หรือ Spec แต่ควรอ้างอิงไฟล์ที่เกี่ยวข้อง

## 5. Comparison

| Feature | CLI Compaction | HANDOFF.md |
|---|---|---|
| Supported tools | CLI | IDE / CLI |
| Setup effort | Low | Moderate |
| Context management | Automatic summary | Project state file |
| Information control | Limited | Higher |
| Git version control | No | Yes |
| Cross-agent portability | Limited | Yes |
| Risk | รายละเอียดตกหล่น | ข้อมูลไม่เป็นปัจจุบัน |
| Best for | Current task | Long-term project |

## 6. Recommended Workflow

```mermaid
flowchart TD
    A[Context usage increasing] --> B[Check Context Usage]
    B --> C{Continue current task?}
    C -->|Yes - CLI| D[Run /compact]
    C -->|New Session| E[Create HANDOFF.md]
    E --> F[Start New Session]
    D --> G[Verify Project State]
    F --> G
    G --> H[Continue Working]
```

## 7. Conclusion

- ใช้ `/compact` เมื่อต้องการทำงานต่อใน Kiro CLI
- ใช้ `HANDOFF.md` เมื่อต้องการเปิด Session ใหม่หรือเปลี่ยน Project Phase
- เก็บ Requirements, Architecture Decisions และ Constraints ไว้ใน Project Files
- ตรวจสอบ HANDOFF.md กับ Git และผลการทดสอบจริงเสมอ

ทั้งสองวิธีสามารถใช้ร่วมกันได้ และไม่รับประกันว่าจะรักษาข้อมูลได้ครบ 100%

**Conversation is temporary. Project knowledge should persist.**

## References

- [Kiro IDE — Context and Diagnostics](https://kiro.dev/docs/chat/diagnostics/)
- [Kiro CLI 3.3 — Compaction Settings](https://kiro.dev/changelog/cli/3-3/)
- [Kiro CLI — Context Management](https://kiro.dev/docs/cli/chat/context/)
- [Kiro CLI — Slash Commands](https://kiro.dev/docs/cli/reference/slash-commands/)
- [Kiro IDE — Slash Commands](https://kiro.dev/docs/chat/slash-commands/)
- [Kiro IDE — Automatic Compaction](https://kiro.dev/docs/hooks/types/)
- [Kiro IDE — Chat and Conversation Export](https://kiro.dev/docs/ide/chat/)