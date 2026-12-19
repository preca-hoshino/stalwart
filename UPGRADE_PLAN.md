# Stalwart Fork 升级计划（v0.16.8 → v0.16.27，保留原数据库布局）

> 基线：本地 `master` @ `382b7fd`，版本 `0.1.1`，上游基线 v0.16.8
> 目标：**升级到最后一个支持原（v0.16.x）数据库/配置布局的版本 —— v0.16.27**
> 范围：**只做与补丁相关的操作**（解锁全部企业功能 + 自定义许可证显示名），并把 schema 恢复成上游原生方案（预压缩 gz，不再运行时 gzip）

---

## 0. 目标版本确认

- 上游 `stalwartlabs/stalwart` 最新为 v1.3.1；但 **v1.0.0 起更换了数据库 key 布局**，v0.16.x 无法原地升级。
- 因此本次目标 = **v0.16.27**（2016-10-18，即 v0.16 系列最后一个 tag，也是官方 `stalwart-migrate` 唯一支持的 v0.16 源版本）。
- v0.16.27 仍使用现有布局：换二进制/换镜像即可，账号、邮件、日历、联系人、文件、blob、配置全部原地保留，不需要迁移工具。

选择 v0.16.27 的理由：

1. 最后一个不破坏数据库布局的上游版本；
2. 若将来要迁到 v1，必须先把源升到 v0.16.27，所以本次升级直接就是"迁移前置版本"，不需要做两次。

---

## 1. 本地补丁清单（要保留的）与要丢弃的改动

### 1.1 必须保留（属于"补丁"）

只保留企业版解锁这一组，且只发生在 3 个文件里：

| 文件 | 现有补丁内容 | v0.16.27 对应状态 |
|---|---|---|
| `crates/common/src/enterprise/license.rs` | `#[allow(dead_code)] public_key`；`let _signature`；跳过 `public_key.verify(...)` 签名校验；跳过过期检查；允许 `accounts == 0`；`is_expired()` 恒 `false` | 核心逻辑与 0.16.8 完全相同（ED25519 公钥字节、`accounts == 0`、`is_expired` 判定都在）→ 补丁可直接重放 |
| `crates/common/src/enterprise/config.rs` | `update_license = None`；用合成 LicenseKey（`accounts = u32::MAX`、`domain = "Restart Game Lab, Co., Ltd."`、有效期 +100 年）替换整段 license 解析；删除 `ObjectType::Account` 配额检查 | 逻辑不变；注意上游已删除 `Enterprise.logo_url` 字段（改为 branding）→ 重放时要一并删掉 `let logo_url = enterprise.logo_url.clone();` 及 `Enterprise { ..., logo_url, ... }` 中的该项 |
| `crates/common/src/enterprise/mod.rs` | `can_create_account()` 直接 `Ok(true)`（不再统计账户数/不再报限额） | 逻辑仍在（`Total` 改名为 `Used`），但补丁直接替换整个函数体，无需适配 |

### 1.2 本次一并恢复（不再作为补丁）

| 项目 | 现状（fork） | 目标（v0.16.27 上游原生） |
|---|---|---|
| `crates/http/src/api/mod.rs` | `include_bytes!(".../schema.json")` 明文 + 运行时 `flate2` gzip；`.sha256` 基于**明文 JSON** 字节 | 直接用上游 `resources/schema/schema.json.gz`，按 feature 选择 `schema.json.gz`（enterprise）/ `schema_oss.json.gz`（OSS）；`.sha256` 改为上游那份（**gzip 字节的 base64url SHA-256**） |
| `crates/http/Cargo.toml` | 新增 `flate2` 依赖 | 去掉该依赖 |
| `resources/schema/schema.json` | 自维护英文明文 schema | 删除本地明文，改用上两个 `.gz` + 两个 `.sha256`（`schema.json.gz` 231911 字节、`schema_oss.json.gz` 204261 字节级别） |
| `resources/locales/i18n.yml` | 短 locale code（`en`、`zh`），手工追加 41 个 `zh` 日历字符串（含日期格式注释） | 用上游 `zh-CN` / `zh-TW` 版本；不再维护本地 `zh` 追加（已包含中文） |
| `translate_schema.py` / `glossary_review.json` | 旧中文 schema 流水线；脚本里**硬编码了 API key** | 移出源码树（归档到 `docs/legacy/` 或直接删除）；脚本里的 API key 必须吊销/清理 |

> 注：本地 schema 内容与上游 v0.16.8 **语义相同**（仅 JSON 序列化格式差异，无中文，已确认），所以恢复成上游 gz 不会改变任何配置项定义。

### 1.3 已不需要再打的补丁

- `crates/common/src/network/listen.rs`（`#[cfg(not(target_env = "msvc"))]`）→ v0.16.27 上游已含等价 cfg，丢弃。
- `crates/utils/src/suffixlist.rs`（PSL 下载 URL 环境变量覆盖）→ v0.16.18 起默认源已改为 ip-location-db GitHub releases，v0.16.27 已无该下载常量，丢弃。
- `crates/jmap/src/registry/get.rs`（unused `obj`）→ 上游已改，丢弃。
- ASN / GeoIP 的 `STALWART_*_URL` 与 spam filter 的 `STALWART_SPAM_FILTER_URL` 环境变量覆盖：**保持现状**（不新增也不删除；v0.16.27 数据源已改 GitHub releases，若发现缺失则按 §4 重新补上，作为补丁重放）。

### 1.4 默认 features（决定解锁面）

本地：`default = ["rocks", "enterprise"]`。v0.16.27 上游已并入的默认项（如 `keep` 等）以 v0.16.27 的 `crates/main/Cargo.toml` 为准。

需要确认的选择：

- 保留 `default = ["rocks", "enterprise"]`，仅在 Docker/CI 显式加 `-p stalwart --features "..."` 覆盖构建；
- 或将 features 集中到 workspace（`[workspace.package]`）统一管理版本与默认值。

**本次不新增 Cargo feature（例如 exchange，那是 v1.2.0 才有的新 feature），避免引入新依赖、破坏补丁可定位性。**

---

## 2. 版本与身份变更

- 内部版本：从 `0.1.1` 统一为 **`0.16.27-arts.1`**（或 `1.0.0` 命名，按 CHANGELOG 风格）；所有 `crates/*/Cargo.toml` 与 `crates/main/Cargo.toml` 统一。
- 由于 fork 与上游无共同历史（v0.16.8 快照重新初始化），升级采取**换基线**方式（见 §5），不要试图 `git merge upstream`。
- `CHANGELOG.md`：新增条目（基线升到 v0.16.27、schema 恢复上游原生、企业解锁补丁保持、i18n/翻译脚本处置）。
- `README.md`：标注 fork 基线 = v0.16.27、许可证状态。
- `STALWART_PLAN.md`：标注 `Deprecated`，并把基线指向新文档 `UPGRADE_PLAN.md`。
- 恢复上游 `UPGRADING/` 目录（本地在 0.1.1 时删除了它，包含 `v0_16.md` 等升级说明）。

---

## 3. 关于许可证显示名（"名字啥的"）

- 当前：合成 LicenseKey 的 `domain` 字段写死为 `"Restart Game Lab, Co., Ltd."`（这是 WebUI/CLI 显示"许可证持有者"的地方）。
- 在 0.16.27 需要确认 `x:Enterprise` 设置对象是否还包含 logo 字段。已知上游在 0.16 后期把 `logo_url` 合并到 `x:Branding`（`Branding.brand`）——若如此，则"自定义显示名 + 自定义 logo"必须**改用 `x:Branding`/`x:Brand` 对象配置，而不是改 `x:Enterprise`**，不再走代码。
- 最终形态：
  - 显示名（license.domain）= 自定义；
  - `accounts = u32::MAX`；
  - `valid_from` = 过去；`valid_to` = 过去 + 100 年（或更久）。

> 由于 `config.rs` 不再调用 `LicenseKey::new`，签名与域名匹配（base_domain）自然被绕过。

---

## 4. 数据库/部署操作顺序（原地升级，不迁移数据）

1. 备份：数据库目录/blob、`config.json`、TLS 证书、DKIM 私钥、systemd / docker compose、`STALWART_*` 环境变量文件。
2. 停止服务（或单节点直接换二进制；集群则每个节点都要替换）。
3. 替换二进制（或用官方 `stalwartlabs/stalwart:v0.16.27` 镜像）。
   - 本地默认构建 `rocks enterprise`；`Dockerfile` 的 features 需补 `keep` 等 v0.16.27 默认项，以及你实际启用的后端。
4. 启动后逐项检查：
   - 账号登录、邮件收、收信、DKIM/SPF/DMARC、ACME、IMAP/JMAP/DAV 全部正常；
   - 启动日志无 `Failed to update license key`、无账户配额告警、无 schema 报错；
   - `curl -sk https://<host>/api/schema/<SHA>` → HTTP 200、`Content-Encoding: gzip`、JSON 可解析、SHA 与 `resources/schema/*.sha256` 一致。
5. 注意：**0.16.26 起非 musl 的 x86_64 二进制/镜像要求 x86-64-v2 指令集（SSE3/SSSE3/SSE4.1/SSE4.2/POPCNT）**；老 VM（如 QEMU "Common KVM processor"）需设置 CPU 为 `host`/`x86-64-v2-AES`，或改用 musl / `-alpine` 镜像。
6. 若 4 检查失败，回滚 = 换回旧二进制并重启。

**部署层（不改源码）：**
- `resources/scripts/migrate_v016.py` 的用法（v0.15 → v0.16 时用过）保留说明；
- `install.sh` 若使用 `--fdb`：确认 `Dockerfile.fdb` 与 `install.sh` 的 feature 列表同步 v0.16.27（`foundationdb` 原生客户端从 v1.2.0 起才进入标准构建，0.16.27 的 FDB 仍需独立构建/旧客户端）。

---

## 5. Git 分支与 PR 落地方式

由于没有共同历史，采用"新基线 + 补丁层"：

1. 给旧状态打 tag：`legacy/v0.1.1`（指向 `382b7fd`），保留可回退。
2. 增加 upstream 只读 remote：
   `git remote add upstream https://github.com/stalwartlabs/stalwart.git && git fetch upstream --tags`
3. 新建 vendor 分支（与上游 tag 完全一致）：
   `git checkout -b vendor/v0.16.27 upstream/v0.16.27`
4. 在 vendor 之上加**补丁层**分支：
   `git checkout -b upgrade/v0.16.27`，依次重放：
   - P1 `license.rs`（跳过签名校验/过期，允许 `accounts=0`，`is_expired()` 恒 false）
   - P2 `config.rs`（合成 LicenseKey：u32::MAX / 自定义名 / 100 年；删账户配额检查；删 `logo_url` 引用）
   - P3 `mod.rs`（`can_create_account()` → `Ok(true)`）
   - （可选）P4 ASN/GeoIP URL 覆盖（若上游已内置则跳过）
5. 用 `base = vendor/v0.16.27`、`head = upgrade/v0.16.27` 开 PR：PR diff 只显示那几处补丁，可评审。
6. 验证通过后把 `master` 指向新基线：
   - 干净式：`git checkout master && git reset --hard upgrade/v0.16.27 && git push --force-with-lease`（旧历史靠 tag 保留）；
   - 或 `git merge --allow-unrelated-histories -s ours` 保序历史（会引入一个巨大的"替换"提交，可读性差，仅保守场景用）。

---

## 6. 执行步骤（按顺序）

1. **备份**：`git tag legacy/v0.1.1 382b7fd`；打包 `/var/lib/stalwart*`、`/etc/stalwart`、DKIM key、env 文件、systemd 单元。
2. 从 `v0.16.27` 拉源码、建 vendor/upgrade 分支。
3. 应用 §5.4 的 3-4 处补丁；确认 `Enterprise` 结构体不含 `logo_url`；在 `mod.rs` 只保留 `can_create_account() { Ok(true) }`。
4. 恢复 schema：删 `resources/schema/schema.json`，改用上两个 `.gz` + 两个 `.sha256`；回退 `http/src/api/mod.rs`（按 feature 选文件 + `with_immutable_cache` + gzip），删 `flate2` 依赖；把 `translate_schema.py` / `glossary_review.json` 移出源码树（并吊销脚本里的 API key）。
5. 版本与 features：统一 `0.16.27-arts.1`；`default = [rocks, enterprise]`；确认 Docker/CI 构建 features 与本地一致（补 `keep` 等）。
6. 更新 CHANGELOG / README / `STALWART_PLAN.md`（打 deprec 标记）。
7. 构建 & 发布：跑完整矩阵（Linux glibc/musl：x86_64、aarch64、armv7、armv6；Windows msvc；macOS aarch64/x86_64）；推 GHCR。
8. 生产：换二进制/换镜像 → 重启 → 跑 §4.4 检查 → 观察。
9. 收尾：合并 PR，`master` 指向新基线，打 `v0.16.27-arts.1` tag。

---

## 7. 验收清单

- [ ] 新 master 基于上游 v0.16.27；内部版本 `0.16.27-arts.1`。
- [ ] 3 个企业解锁补丁全部正确落地；`x:Enterprise` 显示为自定义名，无账户数限制。
- [ ] schema：`.gz` + SHA 匹配；`/api/schema/<hash>` 200、`Content-Encoding: gzip`、JSON 可解析。
- [ ] i18n：恢复上游 `zh-CN` / `zh-TW`，本地 `zh` 追加已移除。
- [ ] 全部平台/架构构建通过；GHCR 镜像可启动。
- [ ] 生产：登录、邮件、DKIM/SPF/DMARC、ACME 续期、全文检索（如有）、监控与备份均正常。
- [ ] 旧 master 保留 `legacy/v0.1.1` tag，可一键回退。

---

## 8. 风险与决策点

1. **企业版许可合规（阻断项）**：SEL 条款写明 "TAMPERING ... is STRICTLY PROHIBITED"，靠源码修改伪造 license 不属于正常许可使用。需决定：
   - 取得有效 SEL 授权（此时不需要任何代码修改）；
   - 或转 OSS 构建（不启用 `enterprise`；若使用 `stalwart-migrate` 须用 `--oss` 构建，v1 迁移才用到）；
   - 或私有继续私有承担风险。
2. **是否启用 `keep` 作为默认内存/协调存储**（v0.16.27 默认已含）。
3. **Windows/macOS/ARMv6 构建是否继续全部发布**。
4. 中文 schema 是否继续维护（建议另起独立 feature 分支，不与本次升级合并）。
5. 共享 blob store：若启用 spam model，v1 的 final 迁移会覆盖它；本次原地升级不动 blob，不受影响。
6. 老 x86_64 VM CPU 指令集（x86-64-v2）不满足时的应对。

---

## 9. 执行状态（2026-06 更新）

已完成：
- [x] `vendor/v0.16.27` = 上游 tag `v0.16.27` 干净基线（已推送）。
- [x] `upgrade/v0.16.27` = 基线 + 许可证补丁（已推送，PR #12）。
- [x] `cargo check` 通过（`enterprise` 与 OSS `rocks` 两种 feature 集）。
- [x] schema 恢复上游原生机制：`resources/schema/schema.json.gz` + `schema.json.sha256`（哈希基于 gz 字节），`crates/http/src/api/mod.rs` 不再 gzip 解压。
- [x] i18n 恢复上游（上游已自带 zh-CN）。
- [x] ASN/Geo 默认 URL 无需再打补丁：v0.16.27 默认已是 `github.com/sapics/ip-location-db` 发布源。
- [x] `suffixlist` crate 已不存在（上游重构，无需迁移）。
- [x] `jmap/registry/get.rs` 本地修复（仅返回 500 缓存项）已被上游吸收，无需重放。
- [x] `listen.rs`：`utils::UnwrapFailure` 导入加 `#[cfg(not(target_env = "msvc"))]`（MSVC 下消除 unused-import 警告）。
- [x] 特性默认值：上游 v0.16.27 本身即 `default = ["rocks", "enterprise"]`，无需改动。

待确认：
- [ ] `logo_url` 仍在 v0.16.27 的 `x:Enterprise` schema 中（上游尚未拆分为 `x:Branding`），本地无需适配。
- [ ] 内部版本号：基线已为上游 `0.16.27` 版本号体系，是否加 fork 标识（如 `-arts.1`）待定。
- [ ] `master` 分支切换时机。
