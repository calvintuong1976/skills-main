<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# Skills For Real Engineers

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

My agent skills that I use every day to do real engineering - not vibe coding.

Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve.

These skills are designed to be small, easy to adapt, and composable. They work with any model. They're based on decades of engineering experience. Hack around with them. Make them your own. Enjoy.

If you want to keep up with changes to these skills, and any new ones I create, you can join ~60,000 other devs on my newsletter:

[Sign Up To The Newsletter](https://www.aihero.dev/s/skills-newsletter)

## Quickstart (30-second setup)

1. Run the skills.sh installer:

```bash
npx skills@latest add mattpocock/skills
```

2. Pick the skills you want, and which coding agents you want to install them on. **Make sure you select `/setup-matt-pocock-skills`**.

3. Run `/setup-matt-pocock-skills` in your agent. It will:
   - Ask you which issue tracker you want to use (GitHub, Linear, or local files)
   - Ask you what labels you apply to tickets when you triage them (`/triage` uses labels)
   - Ask you where you want to save any docs we create

4. Bam - you're ready to go.

## Why These Skills Exist

I built these skills as a way to fix common failure modes I see with Claude Code, Codex, and other coding agents.

### #1: The Agent Didn't Do What I Want

> "No-one knows exactly what they want"
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**. The most common failure mode in software development is misalignment. You think the dev knows what you want. Then you see what they've built - and you realize it didn't understand you at all.

This is just the same in the AI age. There is a communication gap between you and the agent. The fix for this is a **grilling session** - getting the agent to ask you detailed questions about what you're building.

**The Fix** is to use:

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) - for non-code uses
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) - same as [`/grill-me`](./skills/productivity/grill-me/SKILL.md), but adds more goodies (see below)

These are my most popular skills. They help you align with the agent before you get started, and think deeply about the change you're making. Use them _every_ time you want to make a change.

### #2: The Agent Is Way Too Verbose

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**The Problem**: At the start of a project, devs and the people they're building the software for (the domain experts) are usually speaking different languages.

I felt the same tension with my agents. Agents are usually dropped into a project and asked to figure out the jargon as they go. So they use 20 words where 1 will do.

**The Fix** for this is a shared language. It's a document that helps agents decode the jargon used in the project.

<details>
<summary>
Example
</summary>

Here's an example [`CONTEXT.md`](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md), from my `course-video-manager` repo. Which one is easier to read?

- **BEFORE**: "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **AFTER**: "There's a problem with the materialization cascade"

This concision pays off session after session.

</details>

This is built into [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md). It's a grilling session, but that helps you build a shared language with the AI, and document hard-to-explain decisions in ADR's.

It's hard to explain how powerful this is. It might be the single coolest technique in this repo. Try it, and see.

> [!TIP]
> A shared language has many other benefits than reducing verbosity:
>
> - **Variables, functions and files are named consistently**, using the shared language
> - As a result, the **codebase is easier to navigate** for the agent
> - The agent also **spends fewer tokens on thinking**, because it has access to a more concise language

### #3: The Code Doesn't Work

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that’s too big."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**: Let's say that you and the agent are aligned on what to build. What happens when the agent _still_ produces crap?

It's time to look at your feedback loops. Without feedback on how the code it produces actually runs, the agent will be flying blind.

**The Fix**: You need the usual tranche of feedback loops: static types, browser access, and automated tests.

For automated tests, a red-green-refactor loop is critical. This is where the agent writes a failing test first, then fixes the test. This helps give the agent a consistent level of feedback that results in far better code.

I've built a **[`/tdd`](./skills/engineering/tdd/SKILL.md) skill** you can slot into any project. It encourages red-green-refactor and gives the agent plenty of guidance on what makes good and bad tests.

For debugging, I've also built a **[`/diagnose`](./skills/engineering/diagnose/SKILL.md)** skill that wraps best debugging practices into a simple loop.

### #4: We Built A Ball Of Mud

> "Invest in the design of the system _every day_."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**The Problem**: Most apps built with agents are complex and hard to change. Because agents can radically speed up coding, they also accelerate software entropy. Codebases get more complex at an unprecedented rate.

**The Fix** for this is a radical new approach to AI-powered development: caring about the design of the code.

This is built in to every layer of these skills:

- [`/to-prd`](./skills/engineering/to-prd/SKILL.md) quizzes you about which modules you're touching before creating a PRD
- [`/zoom-out`](./skills/engineering/zoom-out/SKILL.md) tells the agent to explain code in the context of the whole system

And crucially, [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) helps you rescue a codebase that has become a ball of mud. I recommend running it on your codebase once every few days.

### Summary

Software engineering fundamentals matter more than ever. These skills are my best effort at condensing these fundamentals into repeatable practices, to help you ship the best apps of your career. Enjoy.

## Reference

### Engineering

Skills I use daily for code work.

- **[diagnose](./skills/engineering/diagnose/SKILL.md)** — Disciplined diagnosis loop for hard bugs and performance regressions: reproduce → minimise → hypothesise → instrument → fix → regression-test.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** — Grilling session that challenges your plan against the existing domain model, sharpens terminology, and updates `CONTEXT.md` and ADRs inline.
- **[triage](./skills/engineering/triage/SKILL.md)** — Triage issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** — Find deepening opportunities in a codebase, informed by the domain language in `CONTEXT.md` and the decisions in `docs/adr/`.
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** — Scaffold the per-repo config (issue tracker, triage label vocabulary, domain doc layout) that the other engineering skills consume. Run once per repo before using `to-issues`, `to-prd`, `triage`, `diagnose`, `tdd`, `improve-codebase-architecture`, or `zoom-out`.
- **[tdd](./skills/engineering/tdd/SKILL.md)** — Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[to-issues](./skills/engineering/to-issues/SKILL.md)** — Break any plan, spec, or PRD into independently-grabbable GitHub issues using vertical slices.
- **[to-prd](./skills/engineering/to-prd/SKILL.md)** — Turn the current conversation context into a PRD and submit it as a GitHub issue. No interview — just synthesizes what you've already discussed.
- **[zoom-out](./skills/engineering/zoom-out/SKILL.md)** — Tell the agent to zoom out and give broader context or a higher-level perspective on an unfamiliar section of code.
- **[prototype](./skills/engineering/prototype/SKILL.md)** — Build a throwaway prototype to flesh out a design — either a runnable terminal app for state/business-logic questions, or several radically different UI variations toggleable from one route.

### Productivity

General workflow tools, not code-specific.

- **[caveman](./skills/productivity/caveman/SKILL.md)** — Ultra-compressed communication mode. Cuts token usage ~75% by dropping filler while keeping full technical accuracy.
- **[grill-me](./skills/productivity/grill-me/SKILL.md)** — Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)** — Compact the current conversation into a handoff document so another agent can continue the work.
- **[write-a-skill](./skills/productivity/write-a-skill/SKILL.md)** — Create new skills with proper structure, progressive disclosure, and bundled resources.

### Misc

Tools I keep around but rarely use.

- **[git-guardrails-claude-code](./skills/misc/git-guardrails-claude-code/SKILL.md)** — Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, etc.) before they execute.
- **[migrate-to-shoehorn](./skills/misc/migrate-to-shoehorn/SKILL.md)** — Migrate test files from `as` type assertions to @total-typescript/shoehorn.
- **[scaffold-exercises](./skills/misc/scaffold-exercises/SKILL.md)** — Create exercise directory structures with sections, problems, solutions, and explainers.
- **[setup-pre-commit](./skills/misc/setup-pre-commit/SKILL.md)** — Set up Husky pre-commit hooks with lint-staged, Prettier, type checking, and tests.

-----------------------oo0oo----------------------------------
Kỹ năng cho kỹ sư thực thụ
Các kỹ năng agent mà tôi dùng hằng ngày để làm công việc kỹ thuật thực sự – không phải “vibe coding”.

Phát triển ứng dụng thực tế là khó. Những cách tiếp cận như GSD, BMAD, và Spec-Kit cố gắng hỗ trợ bằng cách kiểm soát quy trình. Nhưng khi làm vậy, chúng lấy đi quyền kiểm soát của bạn và khiến lỗi trong quy trình khó khắc phục.

Những kỹ năng này được thiết kế nhỏ gọn, dễ thích ứng, và có thể kết hợp. Chúng hoạt động với bất kỳ mô hình nào. Chúng dựa trên nhiều thập kỷ kinh nghiệm kỹ thuật. Hãy thử nghiệm, tùy biến theo cách của bạn, và tận hưởng.

Bạn có thể theo dõi các thay đổi và kỹ năng mới qua newsletter (hiện có ~60,000 dev đăng ký).
Khởi động nhanh (30 giây thiết lập)
1. Chạy trình cài đặt skills.sh:

bash
npx skills@latest add mattpocock/skills
2. Chọn kỹ năng bạn muốn và agent code mà bạn muốn cài. Đảm bảo chọn /setup-matt-pocock-skills.
3. Chạy /setup-matt-pocock-skills trong agent. Nó sẽ:

Hỏi bạn muốn dùng issue tracker nào (GitHub, Linear, hoặc file cục bộ)

Hỏi nhãn bạn áp dụng khi phân loại ticket (/triage dùng nhãn này)

Hỏi nơi lưu tài liệu được tạo

4. Xong – bạn đã sẵn sàng.

Vì sao những kỹ năng này tồn tại
Tôi xây dựng chúng để khắc phục các lỗi thường gặp với Claude Code, Codex, và các coding agent khác:

1. Agent không làm đúng ý bạn
Vấn đề: Sai lệch giữa mong muốn và kết quả.

Giải pháp: Dùng phiên “grill” để agent hỏi chi tiết.

/grill-me cho mục đích phi code

/grill-with-docs cho code, kèm tài liệu

2. Agent quá dài dòng
Vấn đề: Ngôn ngữ khác biệt giữa dev và domain expert.

Giải pháp: Tạo ngôn ngữ chung trong CONTEXT.md.

Giúp code ngắn gọn, dễ đọc, tiết kiệm token.

3. Code không chạy
Vấn đề: Thiếu vòng phản hồi.

Giải pháp: Dùng kiểm thử tự động, TDD.

/tdd hỗ trợ red-green-refactor.

/diagnose hỗ trợ debug có hệ thống.

4. Codebase trở thành “ball of mud”
Vấn đề: Agent tăng tốc coding nhưng cũng tăng tốc độ rối loạn.

Giải pháp: Quan tâm đến kiến trúc.

/to-prd kiểm tra module trước khi tạo PRD

/zoom-out cho cái nhìn toàn cảnh

/improve-codebase-architecture cứu codebase phức tạp

Tóm tắt
Nguyên tắc kỹ thuật phần mềm quan trọng hơn bao giờ hết. Những kỹ năng này cô đọng các nguyên tắc thành thực hành lặp lại, giúp bạn tạo ra ứng dụng tốt nhất trong sự nghiệp.

Tham chiếu
      Engineering (kỹ thuật)

diagnose — Chu trình chẩn đoán có kỷ luật cho bug khó và lỗi hiệu năng.

grill-with-docs — Phiên grill kèm cập nhật CONTEXT.md và ADR.

triage — Phân loại issue qua state machine.

improve-codebase-architecture — Tìm cơ hội cải thiện kiến trúc.

setup-matt-pocock-skills — Thiết lập cấu hình repo cho các kỹ năng khác.

tdd — Phát triển theo kiểm thử với vòng red-green-refactor.

to-issues — Chia kế hoạch thành các issue độc lập.

to-prd — Biến ngữ cảnh hiện tại thành PRD.

zoom-out — Cho cái nhìn tổng quan về code.

prototype — Tạo prototype nhanh để thử nghiệm thiết kế.

    Productivity (năng suất)

caveman — Chế độ giao tiếp siêu nén, tiết kiệm token.

grill-me — Phiên grill phi code.

handoff — Tóm tắt cuộc trò chuyện thành tài liệu bàn giao.

write-a-skill — Tạo kỹ năng mới với cấu trúc chuẩn.

    Misc (khác)

git-guardrails-claude-code — Thiết lập hook chặn lệnh git nguy hiểm.

migrate-to-shoehorn — Chuyển test sang @total-typescript/shoehorn.

scaffold-exercises — Tạo cấu trúc bài tập.

setup-pre-commit — Thiết lập Husky pre-commit với lint, Prettier, type-check, test.
