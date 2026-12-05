# 团队 Code Review 流程：学习笔记与讨论记录

> 状态：草稿（讨论进行中，见文末「待对齐问题」）
> 技术背景：纯 Java 项目、GitLab、现有 CI = JUnit + SonarQube + Coverity → 打镜像 → E2E

---

## 目录

1. [文章笔记：《彻底搞懂 Code Review：从本地审查到团队质量门禁》](#1-文章笔记)
2. [Matt Pocock code-review skill 与文章的对比](#2-matt-pocock-code-review-skill-与文章的对比)
3. [团队稳定 Review 的分层方案](#3-团队稳定-review-的分层方案)
4. [Matt skills 能做什么、不能做什么](#4-matt-skills-能做什么不能做什么)
5. [规范文件：CODING_STANDARDS.md / PR 模板 / CODEOWNERS](#5-规范文件)
6. [Java 项目落地建议](#6-java-项目落地建议)
7. [GitLab CI 中加入 AI Review](#7-gitlab-ci-中加入-ai-review)
8. [我们现有 CI 对照](#8-我们现有-ci-对照)
9. [待对齐问题（第一轮）](#9-待对齐问题第一轮)

---

## 1. 文章笔记

- 原文：《彻底搞懂Code Review：从本地审查到团队质量门禁》，作者 雷哥（雷哥AI 解决方案），2026-07-14
- 链接：https://articles.zsxq.com/id_sq32mjp2wlz9.html
- 以下为个人整理的要点笔记，非原文转载，完整内容请阅读原文。

### 1.1 核心观点

AI 让代码生成变快，但「代码写出来了」≠「可以安全进入团队代码库」。AI 生成的代码需要一套**独立的质量反馈机制**才能进入交付流程。

### 1.2 三个必须区分的概念

| 概念 | 回答的问题 | 方式 | 结果特点 | 执行者 |
|---|---|---|---|---|
| **Review** | 代码该不该这么写？漏了什么？有什么风险？ | 语义理解 + 工程判断 | 概率性，依赖上下文 | 人、Reviewer Agent |
| **Verification** | 是否通过明确、可执行的检查？ | 测试、编译、Lint、扫描 | 确定、可重复 | 测试框架、CI 工具 |
| **Gate（门禁）** | 能否 Push / Merge / Deploy？ | 汇总前两者，按规则放行 | 必须由系统强制 | 脚本、CI Required Check、分支保护 |

- 质量保障 = Review + Verification，两者互补而非二选一。
- 写在 SKILL.md 里「有严重问题别 Push」只是**流程约定**；由 CI 和分支保护真正阻止，才是**硬门禁**。

### 1.3 三个审查层次

1. **本地变更审查**：Push 前，看本分支相对目标分支的 Diff，快速拦截明显问题。
2. **PR 团队审查**：AI Reviewer + 模块负责人 + 团队成员，判断方案是否适合团队和长期架构。
3. **周期性代码健康审查**：按周/月/发版，看整个模块的技术债、重复实现、架构侵蚀。不塞进每次 Push。

### 1.4 七个审查维度

1. 需求与验收对齐（必须读 Spec，否则只能猜）
2. 行为正确性与边界条件
3. 接口与数据契约
4. 权限、安全与隐私
5. 架构与可维护性（防止「代码腐坏」）
6. 可靠性、并发与性能
7. 可测试性与交付完整性

格式、Import 排序等机械问题交给 Formatter / Lint / CI，不是人工 Review 重点。

### 1.5 问题闭环

- **严重度**：P0（必须修，禁止合并）/ P1（原则上必须修）/ P2（建议，可转技术债）/ Info
- **处理方式**：auto-fix / ask-user / defer / no-op（写明理由）
- 门禁看的不是「Reviewer 说通过了」，而是**所有阻塞问题都有明确处理结果**，且修改后重新 Review + Verification。

### 1.6 本地 vs 远程

- **Commit 前**：Format、staged Lint、基础静态检查（几十秒）。
- **Push 前**：需求 Reviewer + 代码质量 Reviewer（与编码 Agent 分离、用新上下文）→ 分类修复 → 重新 Review → 相关单测 / Type Check / Lint。
- **CI**：在干净环境中全量验证，设为 Required Check；PR 上可再跑一次 AI Review，关注最终 Diff。
- **合并与部署**：分支保护、冒烟、监控、回滚。

### 1.7 人类 Reviewer 的职责

工具检查「是否符合规则」，AI 帮助发现「可能存在的问题」，人负责决定「是否符合业务和团队长期利益」：需求合理性、架构方向、模块边界、权限与数据风险、迁移与事务、接口兼容、必要复杂度、关键决策记录。

### 1.8 文章推荐的三个工具

| 工具 | 定位 |
|---|---|
| [mattpocock/skills code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) | 定义「评什么」：Spec + 工程标准双轴 |
| [Cursor thermo-nuclear-code-quality-review](https://github.com/cursor/plugins/blob/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md) | 提高「评多深」：架构、抽象、可维护性 |
| [no-mistakes](https://github.com/kunchenguid/no-mistakes) | 解决「如何进入交付流程」：串起 review、测试、lint、PR、CI 门禁 |

---

## 2. Matt Pocock code-review skill 与文章的对比

**结论：方向一致，但 skill 只覆盖文章里「本地 Push 前 Review」这一小块。**

### 2.1 对得上的地方

| 文章 | Matt skill |
|---|---|
| 需求 Reviewer 与代码质量 Reviewer 分离 | Spec 轴 + Standards 轴两个子 agent 并行 |
| 独立上下文，避免自我合理化 | 子 agent 上下文隔离 |
| 没有需求依据只能猜 | 先找 spec，找不到就问；没有则跳过 Spec 轴 |
| 审查本分支相对目标分支的 Diff | `git diff <fixed-point>...HEAD`（三点，对比 merge-base） |
| 维度 1 需求对齐 | Spec 轴：漏做 / 多做（scope creep）/ 做错 |
| 维度 5 架构与可维护性 | Standards 轴：仓库规范 + 12 种 Fowler 代码坏味道 |
| 机械问题交给工具 | 「Skip anything tooling enforces」 |

### 2.2 文章有、skill 没有

1. Verification（不跑测试、Lint、Build）
2. Gate（只出报告，不阻止任何操作）
3. 闭环（无 P0/P1/P2、无处理方式分流、无「修完重审」）
4. 七维度中的安全、契约、并发、边界条件没有专门检查
5. 第二层（PR 团队审查）、第三层（周期健康审查）

### 2.3 skill 有、文章没强调

- 两条轴**刻意不合并、不重排**，防止一条轴的问题掩盖另一条。
- 仓库没有任何规范时，用 Fowler 坏味道兜底。

### 2.4 `/code-review` 实际读取的内容（来自源码）

- **输入**：`git diff <基准点>...HEAD` + commit 列表
- **Standards 轴**：仓库里所有描述「代码该怎么写」的文件；`CODING_STANDARDS.md`、`CONTRIBUTING.md` 存在时**必须**纳入；外加 12 种 Fowler 坏味道兜底（仓库规范优先）
- **Spec 轴**（按顺序找）：
  1. commit message 中的 issue 引用（`#123`、GitLab `!67`），通过 `/setup-matt-pocock-skills` 配置的 tracker 拉取
  2. 用户传入的 spec 路径
  3. `docs/`、`specs/`、`.scratch/` 下匹配分支名或功能的文件
  4. 都没有就问用户；确认没有则跳过 Spec 轴

---

## 3. 团队稳定 Review 的分层方案

核心原则：**不靠某个 AI 或某个人这次审得好不好**。能确定的交给机器，AI 负责发现问题，人负责做决策。

```
写下来的标准 ──┬──→ 本地：format/lint（秒级）+ AI 自审（分钟级）    软门禁
               ├──→ CI：测试/构建/扫描                              硬门禁 ✅ 必须过
               ├──→ AI MR Review：发现可能的问题                     建议，P0 必须回复
               ├──→ 人工 Review：业务、架构、风险决策                硬门禁 ✅ 必须批准
               └──→ 定期健康审查 → 反哺标准
```

### 第 0 步：把标准写下来

| 文件 | 内容 |
|---|---|
| `CODING_STANDARDS.md` | 需要判断的团队规范，人和 AI Reviewer 共用 |
| `CLAUDE.md` / `AGENTS.md` | 给 AI 的项目上下文（以导航为主，越短越好） |
| Issue 模板 / `docs/specs/` | 每个需求写清验收条件 |
| MR 模板 | 关联 issue、改了什么、怎么测的、风险点 |
| `CODEOWNERS` | 目录负责人，自动指派审查人 |

原则：同类 Review 意见反复出现，就沉淀成 Lint 规则或写进规范。

### 第 1 层：本地（软门禁）

- Commit 前：只做格式化（秒级）
- Push 前：AI Review（Spec + Standards）→ 修复 → 受影响的单测

### 第 2 层：MR + CI（硬门禁）

- CI 必须通过（Required）：测试、构建、静态分析、扫描
- AI Reviewer 自动在 MR 评论，按 P0/P1/P2 输出；**默认不阻塞**，只有 P0 要求必须回复
- 分支保护：禁止直推 main、CI 必须绿、CODEOWNER 批准、新提交使旧批准失效

### 第 3 层：人工 Review

- 人不评论格式和工具能发现的问题
- MR 控制在约 400 行以内
- 限定响应时间（如 24 小时内首轮回复）
- 评论标注 `blocking:` / `nit:`
- 作者在 MR 描述里写「我担心的点」

### 第 4 层：周期性健康审查

每月或发版前做深度审查，把高频问题沉淀为新规则，回到第 0 步。

### 测试分层跑法

| 环节 | 跑什么 |
|---|---|
| 本地 Push 前 | 受影响的测试 |
| MR 的 CI | 受影响的测试 + 关键路径；项目小就全量 |
| 合并到 main / 发版前 | **全量** |
| 每晚定时 | 全量 + E2E + 慢测试 |

「看起来无关」的测试也要有地方跑：公共函数、配置、依赖版本的改动可能影响其他模块，这是人判断不出来的。

### 起步顺序

1. 第 1 周：CI 跑测试 + 静态分析，开分支保护，要求 1 人批准
2. 第 2–4 周：`CODING_STANDARDS.md`、MR 模板、CODEOWNERS
3. 第 2 个月：接入 AI MR Review，只评论不阻塞，观察误报率
4. 之后：本地 hook、定期健康审查、持续把高频问题转为规则

---

## 4. Matt skills 能做什么、不能做什么

（基于 mattpocock-skills v1.3.1 源码）

| 需求 | Matt 能做吗 | 说明 |
|---|---|---|
| 本地两轴 Review | ✅ `/code-review` | Spec + Standards，子 agent 并行 |
| 把反复出现的问题沉淀成规则 | ✅ `/retro`（半自动） | 回看一次会话，建议加 Lint/hook/CI 或写进 `CODING_STANDARDS.md`；**只提建议，由人挑选**；不统计跨会话次数，不清理旧规则 |
| Commit 前 hook | ⚠️ `setup-pre-commit` | 仓库里有，但不在插件发布清单中；且只支持 JS/TS（Husky + lint-staged） |
| MR 上自动 AI 评论 | ❌ | `/code-review` 只在本地对话中输出；需要在 CI 中自己接 |
| 写 PR/MR 描述 | ✅ `/pr` | 自有格式：Summary / Evidence / Merge Danger（单向门 vs 双向门 + 影响范围）；**不读仓库自带的 PR 模板**，两者都用时需在 CLAUDE.md 中说明 |
| 选哪个 skill | ✅ `/ask-matt` | 导航用，需在消息开头单独输入 |

### `/retro` 的分类原则

- **机械性问题**（禁用 API、import 写法、文件位置）→ 确定性检查：Lint 规则、pre-commit hook、CI job。「能写成检查的就不写成文字」。
- **需要判断的问题** → 写进 `CODING_STANDARDS.md`，供 Reviewer 读取。
- 规范属于 **Reviewer**，不属于实现者：不要往 `CLAUDE.md` 里堆规则（它会加载进每次会话）。

### Matt 推荐的主流程

```
/grill-with-docs（澄清需求）→ /to-spec → /to-tickets → /implement（内含 /tdd）
→ /code-review → /pr → /retro
```

---

## 5. 规范文件

### 5.1 `CODING_STANDARDS.md`

- 不是 Matt 发明的，也没有 skill 会自动生成；是约定俗成的文件名，`/code-review` 会读取。首次由 `/retro` 建议创建。
- **只写需要人判断的规则**；能用工具查的不写。
- 超过约 1000 行时拆分，主文件里只放链接。

起步模板：

```markdown
# Coding Standards
<!-- 只写工具查不出来、需要判断的规则。格式/import/命名风格交给 lint。 -->

## 架构边界
- 业务逻辑放在 service 层，Controller 只做参数校验和调用。
- 模块之间只通过公开接口交互，不直接依赖其他模块的内部实现。

## 错误处理
- 对外 API 的错误统一返回 `{ code, message }`，不暴露内部异常。
- 外部调用（HTTP/DB）必须考虑超时和失败。

## 数据与权限
- 按 ID 查资源的接口，必须校验当前用户是否有权访问。
- 金额使用整数（分）或 BigDecimal，不使用浮点数。

## 测试
- 测试验证业务行为，而不是内部实现。
- 明确何时允许 mock、何时必须用真实依赖（如 Testcontainers）。
- 新增业务规则必须有测试，测试名描述业务场景。
- 不允许为了让测试通过而修改期望值迁就实现。

## 一律视为高风险（Review 时要慢看）
- 数据库迁移、删除数据、修改公共 API、发送外部消息。
```

### 5.2 测试规则放哪

| 测试规则 | 放哪 |
|---|---|
| 覆盖率阈值、不能下降 | CI（JaCoCo / SonarQube） |
| `*Test` / `*IT` 命名、目录结构 | 构建配置（Surefire / Failsafe） |
| 禁止 `Thread.sleep`、`@Disabled` 必须写原因 | Lint（Checkstyle / PMD / ArchUnit） |
| 测行为不测实现、mock 策略、新规则必须有测试、不许「改测试迁就实现」 | `CODING_STANDARDS.md` |

### 5.3 MR / PR 模板

- 是 GitHub / GitLab **自带功能**，不是 Matt 定义的。
- GitHub：`.github/pull_request_template.md`；GitLab：`.gitlab/merge_request_templates/*.md`。

### 5.4 CODEOWNERS

GitHub / GitLab 自带的「目录 → 负责人」配置：

```
# 路径                负责人
*                     @team-lead
/frontend/            @alice @bob
/backend/payments/    @carol
/db/migrations/       @carol @team-lead
```

作用：
1. 改了哪个目录，自动请对应负责人审查
2. 配合分支保护（GitLab 中「Code Owner approval」）成为硬门禁

> 注意：GitLab 的 Code Owners 强制审批和 Approval Rules 需要 Premium 及以上。

---

## 6. Java 项目落地建议

### 6.1 本地 hook：Spotless + Lefthook

- **Spotless**（Maven/Gradle 均可）：google-java-format 或 palantir-java-format；`ratchetFrom origin/main` 只检查改动文件，适合存量项目。
- **Lefthook**：单个二进制，不依赖 Node/Python；或用 Maven 插件 `git-build-hook-maven-plugin` 在构建时自动安装 hook。

```yaml
# lefthook.yml
pre-commit:
  commands:
    format:
      run: ./mvnw -q spotless:apply && git add {staged_files}
      glob: "*.java"

pre-push:
  commands:
    verify:
      run: ./mvnw -q -T1C verify -DskipITs   # 编译 + 单测 + 静态检查
```

| 环节 | 做什么 |
|---|---|
| Commit 前 | 只格式化（秒级，Java 编译太慢不放这里） |
| Push 前 | 编译、单测、Checkstyle/PMD |
| CI | 全部 + 集成测试（Failsafe）+ 静态分析 + 覆盖率 + 依赖漏洞扫描 |

另外推荐 **ArchUnit**：把架构规则写成单元测试（如「controller 包不能直接访问 repository 包」），把部分规范从文字变成会失败的检查。IDE 里可装 **SonarLint**，本地提前看到 SonarQube 问题。

### 6.2 受影响分析（只跑受影响的模块/测试）

前提：项目拆成 Maven/Gradle **多模块**。

| 方案 | 做法 | 成本 |
|---|---|---|
| Maven 原生 | `mvn -pl <改动模块> -amd verify`（`-amd` 连带下游模块） | 免费，需脚本算改动模块 |
| **gitflow-incremental-builder (GIB)** ⭐ | Maven 扩展，自动与目标分支 diff，只构建受影响模块 | 免费，Maven 首选 |
| Gradle 构建缓存 | 输入没变的任务直接复用结果 | 免费 |
| Develocity 预测性测试选择 | 机器学习预测可能失败的测试 | 商业 |

必须配合兜底：MR 跑受影响部分；**合并到 main、每晚、发版前跑全量**（反射、配置、资源文件改动可能被漏掉）。

---

## 7. GitLab CI 中加入 AI Review

两条路：

- **A. GitLab Duo Code Review**：GitLab 自带，需购买 Duo。
- **B. CI 中运行 Claude Code**：更灵活，可套用 Matt 的两轴审查。

```yaml
ai-review:
  stage: review
  image: node:20
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  allow_failure: true          # AI 评论不阻塞合并
  script:
    - npm install -g @anthropic-ai/claude-code
    - git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
    - |
      claude -p "审查 git diff origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME...HEAD。
      分两部分输出：Standards（对照 CODING_STANDARDS.md）和 Spec（对照 MR 描述里的需求）。
      每条标 P0/P1/P2，附文件和行号。只报真实问题。" > review.md
    - |
      curl --request POST --header "PRIVATE-TOKEN: $GITLAB_BOT_TOKEN" \
        --data-urlencode "body@review.md" \
        "$CI_API_V4_URL/projects/$CI_PROJECT_ID/merge_requests/$CI_MERGE_REQUEST_IID/notes"
```

要点：
- `ANTHROPIC_API_KEY`、`GITLAB_BOT_TOKEN` 放在 CI/CD Variables，勾选 Masked + Protected；token 用项目级 Access Token，只给 `api` 权限。
- 先 `allow_failure: true` 观察误报率。
- 上面是一条汇总评论；评论到具体行需要用 discussions API。

---

## 8. 我们现有 CI 对照

| 现有 | 层 | 管什么 |
|---|---|---|
| JUnit | Verification | 单元级行为 |
| SonarQube | Verification（规则） | 异味、重复、覆盖率、Quality Gate |
| Coverity | Verification（深度静态分析） | 空指针、资源泄漏、并发、安全缺陷 |
| 打镜像 + E2E | Verification（系统级） | 部署后整体能否运行 |

机器检查层已经很强。可能缺少：

1. **语义层 Review**（需求、架构、权限、业务逻辑）：AI Review + 人工 Review 补
2. **本地反馈**：SonarLint + Push 前 AI Review
3. **集成测试**（单测与 E2E 之间，如 Testcontainers）
4. **依赖漏洞扫描（SCA）**：Coverity / Sonar 社区版主要扫自有代码
5. **以上检查是否真的拦住合并**（见待对齐问题 Q5）

---

## 9. 待对齐问题（第一轮）

> 每题附推荐答案，回复「yes」即采纳推荐。

**Q1 首要目标**：最先解决哪个问题？A. AI 代码直接进 MR 无人认真审 / B. 人工 Review 慢 / C. 线上 bug 多 / D. 技术债堆积
➡️ 推荐 A：AI 代码进 MR 前有独立语义 Review，同时把 MR 门禁做硬。B、D 为次要目标。

**Q2 本次范围**：只对齐「本地开发 → MR → 合并 → 镜像/E2E」主链路，暂不讨论第三层健康审查和部署后监控回滚？
➡️ 是。

**Q3 团队与 AI 工具**：团队多少人？是否都用 Claude Code，还是混用多种工具？
➡️ 推荐流程不绑定特定 AI 工具：本地 AI Review 为推荐做法，MR 上的 AI Review 和 CI 门禁对所有人统一生效。（人数与工具待确认）

**Q4 需求来源**：需求和验收条件写在哪？GitLab Issue / Jira / Confluence / 口头？
➡️ 推荐以 GitLab Issue 为准，每个 MR 必须关联 Issue，Issue 写验收条件（Jira 则要求 MR 带 Jira 编号）。

**Q5 现有检查是否拦合并**：是否已开启「Pipelines must succeed」？Sonar Quality Gate 失败是否让 pipeline 失败？Coverity 高危是否失败？
➡️ 推荐三者都设为硬门禁；Coverity 只拦新增高危，存量暂不管。

**Q6 GitLab 版本**：Free / Premium / Ultimate？SaaS 还是自建？
➡️ 决定能否用 Approval Rules 和 Code Owners 强制审批，需先确认。

**Q7 统一术语**：团队采用 Review / Verification / Gate 三个定义？
➡️ 是。

**Q8 文档位置**：草稿先放在本目录，定稿后搬入团队仓库？
➡️ 是。
