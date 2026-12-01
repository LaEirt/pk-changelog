# 破壳有范 · 更新动态

公开更新摘要（自 2026-07 起）。业务源码在私有仓，本仓**仅日志**。

- 私有工程：[`LaEirt/pk`](https://github.com/LaEirt/pk)（需协作权限）
- 本页同步自私有仓根目录 `README.md` →「更新动态」
- 同步日：2026-12-01

---

## 更新动态

### 2026-12-01

- **订单与产品查询 · 快捷筛选**：全域订单可一键按今天到本年、平台、订单状态、售后和用户类型筛选；退款可切换下单/创建/更新时间后再选时间段和退款状态；用户交集可直接选下单时间段。
- **同事邮箱 · 通讯录查无按离职提示**：对不上企微通讯录的同事，在同事邮箱和用户管理里标「人工确认」，不自动停用。管理员账号不提示。
- **歧义订单 · 误显示「联系管理员」**：某同事第一次作为原归属人时，单上邮箱会被写空，本人看不到也确认不了。现在写单前先补同事邮箱；同事邮箱变更后，未同意的单每 10 分钟自动对齐。见 `ambiguous_order_plan.md` T21。
- **短视频 IP**：`日报.get_ip_categories` 在昵称同时含多个 IP 时取最靠前的。「陈聪心理学」归「陈聪」，不再归后面的「心理学」。
- **简称 / IP 兜底**：V2 按当前花名册叫法。去掉「咨询类」；心理学、家庭成长归到花名册里的 IP。陈聪高敏感家庭、常军线上导师班、李纬文未来三年财富课等简称改成花名册现名。

### 2026-11-30

- **工作台 · 经营分析组件预览**：侧栏、门户和制作台可打开「组件预览」，用示例数据一次看完已做好的图表和控件。

### 2026-11-28

- **工作台 · 售后退款统计**：商品管理侧栏单独入口；按个人中心同款图表看已完成退款（趋势 / 平台 / 店铺 / 商品 / 原因）与纠纷订单（商品 id + 名称）。点图进售后处理列表。
- **使用教程 · 图片查看**：全工作台共用同一查看器，按原图像素打开，滚轮缩放、按住拖动。进度条遮罩也收成通用组件。步骤截图改为从对象存储读取，仓库里的图片文件夹只留备份。
- **页面头与无权限提示**：管理页页头、无权限空态改为全站同一套组件，不再保留旧页头和旧空态。公告里的图片也走同一个查看器。
- **个人中心 · 个人订单加载**：订单可视化在首次进入和切换日期时，图表区显示进度条遮罩，不再只显示「加载中…」。

### 2026-11-27

- **个人中心 · 账户与安全体验升级**：新增安全态势总览条与快捷跳转，重排企业微信、手机验证、账户信息、登录会话、修改密码与权限范围卡片；改密支持强度进度与规则勾选反馈，权限范围支持按模块筛选与关键词检索，深浅色全覆盖。
- **企微解绑订单与身份隔离修复**：解绑企微带二次确认，同步清空缓存的同步姓名与订单/直播分析缓存；未绑定企微时（含管理员未切查看对象）不再回显旧姓名或旧订单明细，侧栏快照与顶部徽章准确回退待绑定门禁。
- **个人中心布局**：账户与安全卡片按内容撑开，「更换手机号」不再压住登录会话；未绑定企微时的引导卡落在指标条下方，不再盖住指标。
- **使用教程 · 个人中心**：按最新说明改写。从侧栏「分销订单」进入，先绑定企业微信，绑定后查看分销账号和订单；直播订单每天早上 9 点更新，月度结算文件在「我的文件」下载。步骤里的直播填报、分销账号、我的文件可直接点开。放大图片在页内关闭，不必用浏览器返回。
- **个人中心 · 直播可视化日期**：点「上月」后概览窗与趋势图改为上一自然月（11 月 27 日看到 10 月 1 日～10 月 31 日），不再停在本月。
- **个人中心 · 直播订单日期加载**：切换概览或明细日期后，图表和表格上立刻出现进度条遮罩，加载完成前保留上一屏结果。

### 2026-11-26

- **使用教程 · 分销账号**：按最新说明改写。所属领导在企微同意后，账号归属变更到申请人名下。未绑定公示和常见问题单独成块。
- **使用教程 · 个人中心**：个人订单、直播订单、导出任务、我的文件、账户与安全各自说明数据来源和用途。

### 2026-11-23

- **使用教程**：只走 `/workbench/tutorial`，代码在 `pages/tutorial/`。功能页顶栏问号打开对应教程。`/public` 不再转到教程，留给其它功能。
- **直播填报批量修改**：对话框按完整场次行预览；下面填了的列会立刻显示在上方表格里，留空的列保持原值。

### 2026-11-20

- **工作台深色模式**：查询卡片、表格和说明文字改跟主题色，不再出现浅底上的浅字；警告、成功、危险文字在深色下单独提亮，禁用按钮也能看清。

### 2026-11-19

- **城市心驿站 · 安全与全链路修复**：未登录邀请接口不再接受请求体手机号写留资；导出权限收口到 `store_ops_affiliate_export` 并与工作台按钮对齐；多分组计佣按推广官所属分组重匹配，避免跨组遮蔽；修复 `patch_bind` 缺 `verify_images` 报错与状态/自绑校验；落地页未登录也校验邀请码并展示邀请人。
- **城市心驿站 · 选品**：添加统计商品从「商品名称与简称」选，可按简称、全名、IP 或商品ID 对上成交。商品ID 只收花名册里有全名、且订单里出现过的编号。
- **短视频报表拉取与状态门禁**：新增 `log.rpa_run_status`（`is_success boolean`）与 `rpa.wechat_short_video.run_report_pull`（适配周报/上月/本年跨年回刷）；推送任务直接读布尔列，`False` 判失败且不触发 webhook。

### 2026-11-18

- **分销账号 · 包含查询与批量申请**：姓名/昵称按包含匹配；「一键申请绑定到我」在结果表上，勾选多行后每条各发起一条审批。未绑定公示点「申请绑定」会填入查询并勾上该账号。
- **歧义订单 · 去分销账号绑定带账号**：暂无运营同事时，跳转带上全域订单「带货人视频号」，分销账号页预填并查询；搜索结果展示该列。名称/简称是商品，不能当账号名。
- **短视频组推送**：取消日更。每周一 12:00 发上一周明细，每月 1 日 12:00 发上月明细、12:02 发本年明细（1 月、2 月本年至少回看三个月）。文件名带「微信短视频」。IP 用 `日报.get_ip_categories(达人昵称)`。不含直播。
- **咨询交付 · 人工补挂筛选**：快捷筛选同时认补挂登记；合并后订单类型变成「主订单（有绑定单号）」的 `-S1` 仍能筛出。
- **工作台补录导入**：文件列表底部吸底「开始导入」；微信短视频支持批量上传入库（`/catchup_import/commit/`），缺达人名可先批量填齐。
- **运维日志 schema**：`web.web_operation_log` 与 `web.celery_task_failure_log` 迁入 `log`（DDL `sql/ddl/log/20_move_web_app_logs.sql`）；`web` 留同名可更新视图，切流期间写入不等待进程全部重启。
- **RPA 迁入 Django**：`web/Django/rpa/`；微信入库同包 `importer.py`（原 `data_ingest` 已删）；cwd=`web/Django` 跑 `python -u -m rpa.<包>.run_daily`。
- **跑批日志 schema**：`log.rpa_run_log`（DDL `sql/ddl/log/`）；RunLogger 写库 + `files/logs` 镜像。
- **合并后清理**：删工作台采集代理表 `api_data.compass_agent_token`、退役 ECS/WS 脚本；去掉「数据接入」侧栏/RBAC/助手路由。短视频接入审计表随后也已删除。
- **微信罗盘短视频入库**：罗盘导出列「短视频名」映射「视频信息」；按月回填 CLI：`scripts/db/backfill_wechat_short_video_info_2026.py`。
- **微信罗盘按月拉数**：`python -u -m rpa.wechat_short_video.run_monthly --year 2026 --from-month 1 --to-month 9`。

### 2026-11-17

- **咨询交付 · 交付超分配份额**：快捷筛选 + 主表「交付超份额」提示（已交付 > 已保存分配次数）；**不**自动重算分配。见 `consult_delivery_plan.md` FLT-11 / AMT-17。
- **RPA 目录统一**：后迁入 `web/Django/rpa/`（见 2026-11-18）；当时路径为仓库根 `rpa/`。
- **微信罗盘 · 仅本机 RPA**：工作台「数据接入」页 / 采集代理 exe / WS 下线；现行日跑见 DAILY_RUN（`DAILY_RUN.md`）。
- **咨询交付 · 店铺改名防双行**：`update_consult_order` 按订单号幂等入库，避免 `微信-`→`视频号-` 改名后再插第二行；已清理现网 11 组重复单（交付流水迁到保留行）。

### 2026-11-16

- **工作台视频号纠纷单**：售后页提醒需关注纠纷；详情看进度；可举证/留言。Beat 每 5 分钟拉 `getcomplaintorder`，并对账推送 `channels_ec_complaint_update` 是否落库（现网推送仍常为空，靠宽表纠纷 id）。
- **工作台代发起售后**：视频号订单可在售后页代买家发起仅退款（`genaftersaleorder`）；查单后选原因/金额/补充说明，成功后进「待买家确认」。
- **商城买家路径**：上新按更新时间排序；课包就绪即可上课；订单可搜课名或订单号。个人中心一门课一行；推广首页复制带课名的链接，成交明细在下一页。「与老师对话」从「去上课」旁拆出，只给已绑定手机且该老师已开通范围的买家。
- **歧义订单金额分配**：双方归属人填齐后才出现；可按百分比或金额双向拆分商品金额；订单搜索与按钮同一行。
- **商城首页老师**：`#course_agent` 指向 Django 注册表，避免 `~/course_agent` 解析到空占位目录。
- **企微资金流水**：同一批重复关联单号先去重再 upsert，避免 `ON CONFLICT` 二次更新同一行失败。

### 2026-11-14

- **工作台 · 方案 0 查询控件**：主色 `#3b82f6`（hover `#2563eb`）、主钮扁平实心无渐变、按钮圆角 6px；筛选「查询 / 重置」+ 浅蓝可移除 chips「清除全部」。见 `web/nuxt-siwei-workbench/UI_DESIGN.md` §3.1 / §5.5 / §5.6.5。
- **小鹅通权益开通**：映射 / 赠课 / 排除拆成「筛选列表（分字段 `wb-search-box`）+ 新增录入（顶栏表单）」；开通查询区同口径收紧。见 `web/nuxt-siwei-workbench/pages/product_auto_deliver/`。
- **权益开通 / 花名册表排序**：配置三表与老师花名册支持表头排序，默认 `更新时间 DESC`（`ordering=-update_time`）。
- **开通排除名单**：新增改为从 `业务表.商品名称与简称` 远程 `el-select` 选商品名称，并预览简称 / IP（`GET …/exclude_goods_options/`）。
- **赠课录入下拉遮挡**：去掉 `teleported=false`，下拉挂到 body，避免被下方表格裁切。
- **歧义订单 T15**：`同事` 为空或「暂无运营同事」禁止提交，列表/新建引导至分销账号申请绑定。

### 2026-11-13

- Celery 开通失败修复：现网 `dw_entitlement.refresh_delivery_candidate_*` 对已是 `timestamp(0)` 的小鹅时间仍 `TRIM`，已按仓库 SQL 刷库；`siwei_product_deliver` / `siwei_giftcourse_deliver` 本地冒烟通过。
- SQL 清理：删除会回写坏 Beat 的 `_simplify_quanyu_sql.py` 与无引用 `_tmp_*` 一次性脚本；废弃薄包装 `小鹅通.ORDER_CLAIM` / `日报.UNDEFINED_ORDER` 与无引用 `用户产品包开通_with_userid_fallback.sql` 迁入 `sql/archive/retired/`（真源仍是 `业务表.ORDER_CLAIM` / `UNDEFINED_ORDER`）。
- 数仓字段类型 W1–W8 **现网对账**：主路径（微信 FakerOrder/流水、小鹅 ODS、抖音/小红书/快手/螳螂/星橙/海豚、直播总表、token、企微金额、predict/咨询 boolean 等）已是 `timestamp(0)` / 元 `numeric`；**其他银行收款仍 varchar**；Beat 热路径无硬冲突。权威状态见 `dw_field_types_rollout_plan.md`（勿再把历史「未执行 DDL」当现网类型）。
- 字段类型适配续：分销账号身份观测、售后 inbox 快手/小红书、小红书 ODS 回填脚本、螳螂对账、sql_eval 微信 explain；`sql-predicate-types` 正例改为现网 timestamp 口径。
- 直播填报适配现网时间列：`account_options` / 列表筛排 / 涵盖预览 / 达人密钥相关 SQL，对已是 `timestamp(0)` 的 ODS 与填报表时间列改为直接比较，去掉会报错的 `btrim(... )::timestamp` 与多余 `w1_as_timestamp0`。
- 数仓字段类型 W5：工行 `唯一符` 在改成 `timestamp(0)` 后，同一秒的不同写法会被收成同一个 `::text` 主键。改类型前留下原文，拼回的文字仍等于改类型前的 `::text`。原来就重复则预检打出样本并中止，不删行。不改抖音。仍不执行 DDL。
- Celery 近窗失败对齐：退款合并各支售后时间先 `w1_as_timestamp0` 再 `UNION`，已是 timestamp 的不 `::text`、不对空串 `NULLIF`。抖音售后写入同样收秒。直播总表开播/结束投影收到 `timestamp(0)` 并截断，不进位。未调用全域订单函数，未上 ECS，未执行改 ADS 的查询。
- 数仓字段类型 W4：`小鹅通订单总表.单价` 竖线各段不完全相同时，只留下等于同一行订单应收金额的那一段，收成元 `numeric(18,2)`，不再 `/100`。各段相同仍收成那一笔。没有一段等于应收则预检中止，不猜。未执行 DDL。
- 数仓字段类型 W5：改公域 ODS 列类型前，先卸下挡住它的生成列（农行转账 `唯一符` 等），改完按原表达式建回。`time::text` 原样拼回；建不回或拼出来对不上就整段中止。不改抖音。仍不执行 DDL。
- 数仓字段类型 W8 续：boolean 预检把忽略大小写的 `true` / `false` 和「是」「否」一起收成 boolean，其它值仍中止。未执行 DDL。
- 数仓字段类型 W8 续：改 boolean 前先卸掉 varchar 默认值；原来是「否」则改完默认 false，「是」则 true。未执行 DDL。
- 数仓字段类型 W8 续：依赖视图闭包按视图去重，同一视图只登记一次，外层仍先卸。临时表仍只碰 `pg_temp`。未执行 DDL。
- 数仓字段类型 W8 续：改咨询历史「交付时间」前，按依赖卸下并重建挡住它的视图（含 `v_hist_rows_parsed` 及其外层），不用 CASCADE。已是 `numeric(18,2)` 的 predict 金额重跑跳过，不再除以 100。apply 仍默认 dry-run。
- Beat「全域订单状态更新」撤销退款投影：抖音售后时间已是 `timestamp(0)`、微信和小鹅仍是文本时，各支先用 `w1_as_timestamp0` 对齐再 `UNION ALL`。已是 timestamp 的一侧不 `::text`。不改微信列，未执行 DDL。
- 数仓字段类型 W5 预检：农行 `交易时间` 的五位数字按 HMMSS 收成 `time`（`54006` → `05:40:06`，分或秒不在 00–59 仍中止）。只丢掉纯数字小数（`54006.0`）；`54006.xyz` 仍让预检中止。四位 HHMM、六位 HHMMSS、纯数字 0 和墙钟不改。不改已是 date 的列，不改抖音。仍不执行 DDL。
- 数仓字段类型 W5 预检：农行 `交易时间` 的四位合法时分（`1354` → `13:54:00`，小时 00–23、分钟 00–59）收成 `time`。越界四位和其它形态仍让预检中止。不改已是 date 的列，不改抖音。仍不执行 DDL。
- 数仓字段类型 W4 金额预检：`单价` 用 `|` 拼起来且每一段都是同一个元金额（如 `199.00|199.00`）收成这一笔，不再 `/100`。段金额不一致、空段、千分位逗号、百分号或其它非纯数字仍让预检中止。未执行 DDL。
- 数仓字段类型 W5 预检：快手等时间列里的纯数字 `0` / `0.0` / `00` 与空串一样收成 NULL。能解析的墙钟、农行 `000000` 午夜、星橙毫秒和快手运费只 `/100` 一次都不改。仍不执行 DDL。
- 数仓字段类型 W6（**未在生产执行 DDL**）：快手 / 小红书 / 企微审批的协议时间列旁路双写 `timestamp(0)`（毫秒整除截断）；快手金额原列仍是分，`*_yuan` 为元 `numeric(18,2)` 且只 `/100` 一次；星橙 `pay_amount` 改为元 `numeric(18,2)`，不再 `/100`。apply 默认 dry-run。支付宝 push 缺样本，本批跳过。
- 数仓字段类型 W4（**未在生产执行 DDL**）：`小鹅通.xiaoe_tech_order` 与 `小鹅通订单总表` 的业务时间收到 `timestamp(0)`（毫秒截断到秒，`--` / `0001` 为 NULL）；金额收到元 `numeric(18,2)`，不再二次 `/100`。apply 脚本默认 dry-run。
- 数仓字段类型 W8（**未在生产执行 DDL**）：predict `pred_*_amount` 改为元 `numeric(18,2)`（不 `/100`）；咨询历史「交付时间」日历日改 `date`、墙钟改 `timestamp(0)`，已是 `date` 不改；咨询单价改元 `numeric(18,2)`；严格是/否（是否合并、是否为投流商品）改 `boolean`。复合「咨询师分配金额」与多值「是否投流」不改。apply 默认 dry-run。
- W7 余项（**未在生产执行 DDL**）：`api_data.token` 的创建/过期/刷新过期收到 `timestamp(0)`；`token_remain_time` 改为 `bigint`（剩余秒，或小红书毫秒整数，不改成时间）。企微收款、退款、动账金额与账户余额收到 `numeric(18,2)` 元，不再 `/100`。已是 date 的列不改。直播开播/结束已上库，本批不改。
- 数仓字段类型 W5 抖音业务时间（**未在生产执行 DDL**）：`抖音订单` 的 `douyin_flow` / `douyin_order` / `douyin_refund` / `douyin_live_stream` 里仍是文本的业务时间收到 `timestamp(0)`，毫秒截断到秒。金额列不改、不再 `/100`。apply 脚本默认 dry-run。
- 数仓字段类型 W5（**未在生产执行 DDL**）：星橙、螳螂、快手、小红书、海豚、其他银行收款的 ODS 时间收到 `timestamp(0)`（毫秒截断到秒；星橙请求时间戳按毫秒换算，不当墙钟）；金额收到元 `numeric(18,2)`。快手运费 API 为分，只在写入 `/100` 一次。农行日期保持 `date`、钟点保持 `time`。apply 默认 dry-run。不含抖音。
- 数仓字段类型 W3（**未在生产执行 DDL**）：`微信订单.FakerOrder` 十个业务时间与 `wechat_flow.记账时间` 收到 `timestamp(0)`（毫秒截断到秒）；`wechat_flow.流水金额` 收到元 `numeric(18,2)`，不再二次 `/100`。apply 脚本默认 dry-run。
- 数仓字段类型第一批（**未在生产执行 DDL**）：Beat「全域订单 / 全域订单状态更新 / 视频号线索数合并」去掉时间空串与小鹅 `'--'` 文本比较；W1 打样把私域订单、撤销退款售后时间、日报歧义历史下单时间、`consult_refund` 收到 `timestamp(0)` 与金额 `numeric(18,2)` 元（写入不再 `/100`）。
- ODS 缺口补可空 `list_raw` / `detail_raw`（视频号罗盘与直播、企微成员部门、银行对账单、海豚/螳螂直播、抖音直播与短链、快手商品链接、星橙订单）。DDL 未上生产；新写入带原文，历史行仍可空。

### 2026-11-12

- 直播填报：筛选「直播账号」改为填报表去重（`filter_account_options`），与新增抽屉 ODS `account_options` 拆开；筛选平台与账号并排，选平台收窄账号。
- 直播填报：表头可排序；勾选多行可批量改列；操作列「编辑」整行开关（不再点格子进编辑）。见 `stream_pub_reporting_plan.md` / `stream_priv_reporting_plan.md`。
- 直播填报：新增抽屉「直播账号」按平台从 ODS `BETWEEN` 场次起止拉取（未来场次回退近窗；`GET /account_options/`），不再只读填报表历史。

### 2026-11-11

- 直播填报：有场次编辑权的普通用户可「新增直播记录」；「可填名单」仍仅管理员。
- 直播填报：月历可切换「仅手动填报 / 全部时段」（默认仅手动）；「涵盖预览 / 估算订单」仅在新增直播记录抽屉；商品匹配支持订单号带入与「名称 - 平台 - 店铺」。
- 直播填报：管理工具改为月历 + 抽屉新增；可选多商品绑定；填写后可只读预览本场涵盖订单。
- 归因：`web.直播场次商品` + `日报.直播订单汇总` 商品闸门（ID→名称→仅时间）与稳定决胜；DDL `sql/ddl/live_stream/`。
- 拉数 staging 统一 `temp` + 热点 `executemany`→`merge_via_copy`（W0–W3）；W4 银行/`临时查询` 杂物见 `ods_temp_schema_migration_plan`。
- 拉数规范：大批量 **MUST** `COPY`→`temp`→库内 UPSERT；ODS 整包 raw 主债清空（`list_raw`/`detail_raw`）。
- 抖店订单补 `用户昵称`；ADS 全域订单抖音支写入 `用户ID`/`用户昵称`；禁止局部 raw（§2.2.1）。

### 2026-11-10

- 快手售后工单根绝空类型：推送写入 `handlingWay`→`aftersale_type` 并归一 status；扫描用 `COALESCE(更新时间,创建时间)`；空类型可 ODS 回填重算动作。
- 售后列表商品图补齐：抖店宽表加 `商品图片`（List 同步 + 缺图开平补）；小红书订单一跳 `skuImage`；视频号/快手/小鹅通从 ODS 回填工单快照。
- 视频号售后可在工作台发起「协商售后」（对接 `merchantupdateaftersale`；需凭证原因引导去小店）；列表表增加商品名/缩略图。
- 售后详情：glass 决策壳 + sticky 操作条；「买家上下文」仅展示是否收货/货物状态（T18 仍禁昵称手机）；各平台 ODS 实数装配。
- 工作台「售后处理」落地详情页：列表进 `/aftersale/{id}`，展示商品/原单/物流与本台操作记录；抖店未发货同意走 type 401，并接拒绝原因列表。
- 视频号售后拉数补 update 近窗与 `deadline`/协商落库；小红书售后详情整包写入 `detail_raw`，并扩展售后推送 tag 触发补拉。
- 工作台「售后处理」从「数据查找」挪到「商品管理」。

### 2026-11-09

- 工作台「售后处理」的新待办发到企微群机器人（markdown，同一状态只发一次，超过 5 笔合并成一条）。需配置 `SIWEICHONGSU_AFTERSALE_WECOM_ROBOT_KEY`。
- 工作台新增「售后处理」：抖店、视频号、快手、小红书、小鹅通、螳螂的待处理售后合成一页，四家平台可在页上同意或拒绝。

> **公开访客请看**：[LaEirt/pk-changelog](https://github.com/LaEirt/pk-changelog)（本节省略同步过去；私有仓仍保留全文供协作者）。  
> **维护约定（权威）**：`.cursor/rules/agents-doc-router.mdc`（`agents-doc-router.mdc`） §B  
> 合并/推送**较大功能或工程变更**时，在本节**顶部**追加 `### YYYY-MM-DD` + 1～3 句；**与业务改动同批 commit并 push**，并运行 `python scripts/sync_pk_changelog.py`（或 `--push` / API）同步公开仓。  
> 琐碎 typo / 纯格式化不必登记。细节仍以 commit / `*_plan.md` 为准。

### 2026-11-05

- **跨平台上新 · 多规格 SKU**：编辑页可配最多 3 个规格类型与规格值（笛卡尔积出 SKU）；支持规格配图与 SKU 级上架开关。发布时微信 / 抖店 / 快手 / 小红书按官方多规格字段出站（不含小鹅通）。见 plan ACC-56～57。
- **跨平台上新 · 本店单独改多规格**：店级覆盖表按规格轴展开，可改本店售价/库存/配图/是否上架；规格编辑器改轴值会自动重算组合。见 plan ACC-58。

### 2026-11-02

- **跨平台上新 · 店级售价/库存**：各平台「本店怎么展示」可单独改 SKU 售价与库存（`sku_overrides`）；发布时合并后再出站四渠。见 plan ACC-55。
- **跨平台上新 · 小红书入参提示**：标题须 8–30 字（或 16–60 字符）、普通物流必选物流方案、描述 ≤500 字、按重运费须填重量；发品侧栏与发布拦截对齐平台 60103 / 物流模板类错误。见 plan ACC-54。

### 2026-10-31

- **跨平台上新 · 店铺反馈三项**：七天无理由新建默认「不支持」（仍可改）；素材库/选图按文件名序号排序；发布失败提示加长可关，多渠互不截断，列表可单店再上架。见 plan ACC-51～53。
- **公域直播填报 · 待填达人密钥**：公/私域拆成 `/stream_pub`、`/stream_priv`；有订单但未登记达人侧密钥时页内引导填写（验通再存、secret 不回传）；首次接入约 10 分钟后回填场次并刷入填报表。见 `stream_pub_reporting_plan.md`。
- **店铺真名 · 下游 ADS 跟着改**：店名同步除 ODS 与全域订单外，一并改写订单认领、歧义订单等仍保存「平台-店名」的表；`微信-` / `自有店铺` 等旧文案换成当前真名。退款汇总不再写死「快手-自有店铺」「小红书-自有店铺」。
- **工作台 RBAC · 默认包进 Group「员工」**：新注册加入该角色（组上 = 默认权限包）；存量用 `migrate_default_acl_to_employee_group` 迁组并清掉与组重复的直属 ACL；扩展权限仍可直属。见 `workbench_rbac.md` §3.1。

### 2026-10-30

- **分销账号 · 查询可申请未绑定账号**：上方「查询我的分销账号」整词命中公示里的带货人后即可「一键申请绑定到我」；同平台同昵称已在绑定表则不重复。见 `account_oa_approval_plan.md` OA-27。

### 2026-10-28

- **课程讲解 · 去掉根兼容别名**：`course_agent` 根目录不再提供 `service.py`/`vector_store.py` 等 sys.modules 再导出；调用方统一走 `access` / `chat` / `rag` 子包。
- **课程讲解 · 常军答法收口**：气泡禁比喻（勿用「心理带宽」类意象）、禁复述案例中的人名/地名/职业身份；人设 + system 硬规则已加。
- **课程讲解 · 常军连麦入库**：`常军连麦案例/` 18 份直播连麦清洗进 `live_calls`（pgvector；含 03～06 月补录）；注册表新增范围，授权须单独勾选。
- **课程讲解 · 资产单源（D20）**：注册表 / 人设 / 清洗稿只留 Django 包 `course_agent/`；商城 Nuxt 经别名读取，不再维护第二份内容树。
- **课程讲解 · 对话审计**：工作台智能体管理新增「对话审计」Tab，可按老师只读查看学员会话与消息（姓名/手机来自商城用户镜像）。
- **课程讲解 · 商城用户镜像**：业务库 `course_agent` 定时同步 shop 用户姓名/手机（Beat 5 分钟）；会话与授权列表可联查，不落 password。
- **课程讲解 · 常军域外硬拒**：荐股/翻倍等投资问模板拒答（不调模型、不标课内）；亲子 system 去掉财经口语，避免泄定投通识。
- **课程讲解 · 真流式出字**：商城对话 SSE 改为百炼 `stream=true` 边生成边推 token（不再等整段生成后再切块）；闸门仍在开流前判定。
- **课程讲解 · 语料上线**：李伟文 / 常军清洗稿入索引（pgvector）；黄金问召回约九成；商城对话与工作台试问台可课内召回。
- **课程讲解 · RAG 增强**：百炼允许 **对话 + Embedding + qwen3-rerank**；问句→tags/课次元数据预过滤；工作台「知识库试问台」；黄金问召回基线 `evaluate_course_agent_recall`（本仓跑批）。
- **课程讲解 · 自建 RAG**：对话召回改为百炼 **文本** Embedding + Postgres pgvector；已去掉课程云知识库兼容（无 KB_ID / sync）；上传后更新检索索引。
- **工作台 · 课程助手 / 知识库双页**：侧栏分入口；知识库页含文稿表、上传与检索索引状态。

### 2026-10-27

- **城市心驿 · 商城邀请绑定**：推广官「已绑定用户」计入已生效的邀请留资（不再只数锁客）；登录后只按账号手机绑定，停用邀请码不再占住新绑定；落地页绑定结束后清掉「待完成」提示。

### 2026-10-26

- **跨平台上新 · 抖店发货选项**：现货、全款预售、阶梯发货各自只出现对应字段（承诺发货 / 预售结束与发货时机 / 阶梯天数），出站不再三种模式串用同一组参数。支付方式改为货到付款、在线、两者。
- **跨平台上新 · 能接的平台能力**：抖店属性选项、ISBN 查标品、品牌前缀搜索、预售天数/结束时间、白底图与资质上传、编辑回填 SKU 库存；快手新建运费模板、品牌下拉、类目属性；微信头图视频上传后随商品发布。仍去后台的项在方案 §0.1 标为先不接。
- **跨平台上新 · 抖店运费模板**：新建页对齐抖店后台（阶梯/固定/包邮，直邮与中转各自的默认运费、指定地区、条件包邮，以及限售地区）。
- **跨平台上新 · 抖店编辑回填**：打开已同步商品时，用商品详情补上类目和运费模板（列表同步不带这两项；类目 id 为 0 不再当成已选）。
- **跨平台上新 · 抖店类目属性**：重要/其他按官方 `important_type` 分组，顺序跟 `sequence`；下拉、多选、日期、可自定义项按属性类型出控件。
- **跨平台上新 · 列表搜索**：关键词按空格拆开同时命中，纯汉字允许中间隔字（「常军 书」「常军书」都能找到「常军新书」）。
- **跨平台上新 · 抖店运费发货地**：新建模板的省/市改为官方 `address.getProvince` 与 `address.getAreasByProvince`（只取市级），下拉显示中文名。

### 2026-10-23

- **小红书店铺真名**：`token.shop_name`（oauth `sellerName`）+ ODS「店铺」裸名；`日报.全域订单` / 退款合并改为 `小红书-` || 店铺；工作台店铺下拉展示真名（对齐微信/抖音/快手）。
- **跨平台上新 · 小红书在售 Beat**：`getDetailItemList` 轻量入库 catalog + 差集下架；Beat `sync_xiaohongshu_shelf`（每半小时错峰 15/45 分）。
- **跨平台上新 · 列表免审改价库存与获客物料抽屉**：在售行「…」可免审/快捷改价库存（微信 `auditfree`、快手 `autopass`、抖店价库存）；获客物料抽屉取微信 H5/码/口令、抖店短链、快手商品链（小红书不接）。
- **跨平台上新 · 微信分享物料**：列表「…」可取商品 H5 短链 / 二维码 / 口令（官方三接口 → `微信订单.wechat_ec_*` ODS）；导入同步商品快照；弹窗复制与刷新。
- **跨平台上新 · 微信免审更新**：在售商品发布默认可走 `product/auditfree`（改价/库存/运费/限购等即时生效、不进审）；改标题/图/类目可选「完整更新」。竖版主图与纯色底图改为素材库点选，禁止手填 URL。

### 2026-10-22

- **抖店订单流量体裁**：按官方 `compass_source_content_type_*` 打标（商品卡含「推荐卡」、直播文案归直播间）；不再用标签下标。2026 年误记为「其他」的商品卡已回写 ODS 与 `日报.全域订单`。官方返回「其他」的单保持「其他」。
- **跨平台上新 · 列表筛选多选**：上新页「平台」「状态」支持多选（与店铺一致）；多选平台时店铺筛禁用（店键跨渠易撞）。
- **跨平台上新 · 货架来源**：列表区分「工作台 / 平台后台」；工作台上下架记录操作用户；筛选项同步。
- **跨平台上新 · 页内分区**：商品管理 → 跨平台上新 → 上新 / 素材库 / 审计日志；审计页可配置失败任务企微通知对象（已绑企微邮箱同事）；任务表支持表头排序（默认更新时间 desc）与状态/平台/动作多选筛选。
- **小红书消息推送 · 商品四类入库 + buyable 回写**：`msg_sku_*` / 拒审进 `小红书_push` evt；Celery 对已映射商品回读 `buyable`/`available` 写 `catalog`（C3：available 仍在售但 buyable=false → 列表「平台不可售」）。
- **跨平台上新 · 小红书类目/运费/物流 ODS**：对齐抖店，表 `小红书.xhs_ec_*`；Diff 改远程搜索类目；`xiaohongshu_options` 读库；Beat/ECS 全树同步（ACC-43）。
- **跨平台上新 · 小红书素材与 Diff**：`material.uploadMaterial`/`queryMaterial`/`updateMaterial`/`deleteMaterial`；发品 OSS→内链（方案 C）；运费/物流下拉看齐抖音。
- **跨平台上新 · 快手发品真调打通（至品牌资质）**：`image.upload` 改 multipart+本机 `imgBytes`；`item.new` 扁平 param + `skuProps` + 类目必填属性自动补；类目改可 OpenAPI 发品叶子。卡点：店未关联品牌资质（需网页版维护后填 `brand_id`）。
- **跨平台上新 · 快手素材上传**：3:4 / 白底 / 透明图改为点选上传 + 素材库（与抖店/微信同构），禁止手填 URL；发布时 `open.item.image.upload`（type 10/5/6）转存，并接入 material token.issue / verify / detail.get。
- **跨平台上新 · 快手 Diff 打磨**：进面板强制同步类目/运费；ICP 备案必填（默认粤 ICP 可改）；去掉表单项下说明；修复运费「店铺默认/指定模板」按钮被空 `template_id` 打回默认。
- **跨平台上新 · 快手辅接口**：类目 optional/全树、运费模板 list/detail/add/update、商家地址 CRUD、SKU 改价/改库存接入 Adapter + ODS 侧车 `kuaishou_options`（DDL 在 `sql/ddl/kuaishou/40–42_*`）。

### 2026-10-21

- **跨平台上新 · 快手商家页查漏**：Diff/adapter 补短标题、亮点、3:4 主图、划线价、日/累计限购、定点开售；`itemRemark` 对齐后台 20 字；类目属性 ICP 等仍后续。
- **跨平台上新 · 快手差字段对齐**：plan §3.1.3b 补跨渠字段关联表；Diff 增坏损包退；出站 `relItemId` + `servicePromise.brokenRefund`。
- **跨平台上新 · 小红书上下架落地**：Ark 真调 + `product.updateAvailability(skuId)`（缺省先 `getItemInfo`）；C3 `available≠buyable` 时本地仍在售并提示「平台不可售」。
- **跨平台上新 · 列表进页提速**：不再串行等各平台 `shop_options`（微信 `basics/info`）才拉列表；店名默认读本地 `token.shop_name`，`refresh=1` 才回源。
- **城市心驿 · 档位整表可改**：每一档都能改名称、锁期和顺序；没有推广官占用就可以删除。空库才写入起步四档。
- **城市心驿 · 老用户计佣按商品**：开关从档位移到分组里的每个商品，默认关。打开后左列算新用户、右列算老用户。见 `city_station_affiliate_plan.md` T1 / T20。
- **城市心驿 · 分组商品名称**：蓝块「简称」、橙块「全名」标在名称前面，用来区分对上方式。
- **跨平台上新 · 抖店货架全链路对齐**：官方状态机（在售=`0`+`check=3`；草稿 `check=1`→仓库中）；入队前 `peek` 纠分叉（假在售对齐成功；本地仓库但线上在售仍可下架）；`launch`/`setOffline` 后以详情写货架；列表上下架/关任务抽屉后自动刷新。

### 2026-10-22

- **快手店铺真名**：`token.shop_name` + ODS「店铺」裸名；`日报.全域订单` 快手支路改为 `快手-` || 店铺；ensure 改名同步 ADS/ODS/全域（对齐抖音/微信）。

### 2026-10-20

- **跨平台上新 · 抖店发品图转素材中心**：工作台 OSS 仍为选图真相；发布时经 `material.batchUploadImageSync` 转 `byte_url` 再进 `addV2`（与微信 mmec 同构；否决「库存抖店 URL」与全量同步映射）。见 plan §3.1.3a-2 / ACC-40。
- **抖店店铺展示真名**：`api_data.token.shop_name` 优先；手写 `SHOP_DISPLAY` 兜底；token 刷新/每日 ensure 发现改名则同步 ADS + ODS「店铺」列；上新店条/任务列表只展示真名。
- **微信小店真名 + 全域订单店名**：微信 `basics/info` nickname → `token.shop_name`（手写兜底）；ODS 存裸名；`日报.全域订单` 抖音/视频号店铺列改为 `平台 || '-' || 店铺`；ensure 同步 ADS/ODS/全域。

### 2026-10-17

- **跨平台上新 · 抖店多店类目开通检测**：对齐微信，按当前发品叶子标各店「已开通 / 无此类目」，批量勾选无权限店拦发布（`douyin_category_access` · ACC-34）。
- **跨平台上新 · 抖店资质 / 类目预测 / 商品推送**：侧车 `qualificationConfig` + DiffPanel `quality_list`；`GetRecommendCategory` 预测类目写入 `category_recommend_id`；推送 tag 400/417/425 回写货架（见 plan ACC-32/33）。
- **跨平台上新 · 微信 addproduct 选填补齐**：尺码表、主图视频、定时上架、SPU 发货、竖图/白底图进 DiffPanel 与出站。
- **跨平台上新 · 抖店发品侧车齐全**：类目 ODS 下拉 + `getCatePropertyV2` 属性表单 + `brand.list` 品牌；运费 ODS/CRUD；在售 `listV2` Beat；ECS 同步脚本。
- **跨平台上新 · 抖店在售同步**：`product.listV2` + `product.detail` 拉全量入 catalog（差集标 offline）；Beat `sync_douyin_shelf`（每小时 :05/:35）；ECS 脚本 `scripts/ecs/run_douyin_shelf_sync_ecs.py`（本地 IP 通常不在白名单）。
- **商品素材库 · 预览缩放**：滚轮对准光标缩放（1×～5×）+ 拖拽平移；发品选图预览同款。
- **文件夹侧栏 · 行内新建**：商品素材库、我的文件、短信短链分组共用资源管理器式行内命名（不再弹模态建夹/分组）；菜单标明父节点（如「在「常军」下新建子文件夹 / 子分组」）。

### 2026-10-16

- **短信推广 · 新建/编辑可选所属分组**：短链配置页可直接选主/子分组，不必先落到「未分组」再二次归类；列表批量「移到分组」下拉用缩进展示层级。
- **商城 · 王培霖下架**：首页老师介绍与运营台已知老师名单去掉王培霖；其在架商品软下架（`shelves=false`），买家列表/专场不可见。
- **工作台 · 咨询订单助理筛选改多选**：主表助理下拉可多选；query `assistant` 逗号分隔精确匹配。见 `consult_delivery_plan.md` FLT-10。
- **跨平台上新 · 抖店运费交互对齐微信**：发品面板「同步 / 新建 / 编辑」+ 选中规则摘要；新建对话框支持包邮/固定运费、发货地预设、从已有模板复制。
- **跨平台上新 · 抖店上架/预检**：上架改 `product.launchProduct`、下架 `setOffline`；publish 前 `publishPreCheck`；建品 `addV2` 仅草稿；另接 `sku.list`/`sku.detail`（见开放平台 14/5980·6503·82·566·252）。
- **跨平台上新 · 抖店运费 ODS**：`freightTemplate.list/detail/create/update/delete` → 表 `抖音订单.douyin_ec_freight_template`；发品下拉读 ODS（拉数须 ECS 白名单）。
- **跨平台上新 · 抖店面板对齐微信**：更多设置分「发货 / 保障 / 物流 / 文案」；出站 `addV2`，主图 `|` 拼接；补坏损包退、重量、白底图、类目属性 JSON。
- **跨平台上新 · 微信发布进审**：`保存并发布` 在 add/update 带 `listing=1`（官方建议），避免只写草稿却任务显示成功；仍为待发布则任务失败可重试。
- **跨平台上新 · 上下架防虚假**：仅「仓库中」可点上架；执行前校验微信非草稿/审中；审过推送对已 `listing=1` 的任务不再二次 listing 卡住。

### 2026-10-15

- **跨平台上新 · 批量勾选多店发布**：`shop_keys[]` 按店拆任务；保存写多店 diff。单店已发后再勾其它店：未建品用「保存并发布」，审中/轮询超时不可点「上架」。
- **跨平台上新 · 审中可重提 / 仅撤回**：改内容「保存并重新提交」会先撤回再 update；面板另有「仅撤回审核」（不重提）。
- **跨平台上新 · 微信审核可跨天**：短轮询未审完保持「审核中」（不再因约 10 分钟超时标失败）；审结推送通过后自动上架收尾。
- **跨平台上新 · 微信类目参数/资质**：发品面板按叶子类目展示必填 `attrs` 与 `product_qua_infos`（如家长教育：适用人群、讲师介绍等）；发布前校验，出站透传 addproduct，资质图转 mmecimage。

### 2026-10-14

- **跨平台上新 · 微信地址管理**：官方 address add/list/get/update/delete 入库 `微信订单.wechat_ec_address`（不用 Redis）；发品面板售后地址下拉/同步/新建；运费新建可从发货地址填省市区。
- **跨平台上新 · 微信运费模板**：官方 list/detail/add/update 入库 `微信订单.wechat_ec_freight_template`（不用 Redis）；发品面板可同步、下拉选、新建全国包邮。
- **跨平台上新 · 同步主流对齐**：列表/刷新只读本地；「从微信同步」与 Beat（30 分钟）对齐在售；推送改货架态。不再每次刷新打微信 HTTP。
- **跨平台上新 · P0～P3 主链路**：微信 sync 差集校准下架；抖店单品 `setOffline`；小鹅课 `bind_xiaoe` + `batch.update.state` 上下架；同店 `title_override` / 多店 `shop_keys`；微信商品推送回写货架态；任务失败可走 notify_hub（域闸默认关）。真店 UAT 另签。

### 2026-10-13

- **跨平台上新 · 微信选填补齐**：基础信息加短标题；微信差异「更多选填」含详情文案(`desc_info.desc`)、发货方式、品牌、售后、限购等，发布透传 addproduct。
- **跨平台上新 · 宽屏细调**：编辑页拉宽两列；基础信息加简介；按店可改标题/简介/主图/详情图；同平台批量「写到所选店」；发布出站用店级图/标题覆盖。
- **对公退款 · 超额提示**：校验改为对比「订单应付」，不再拿「商品剩余」当地板；退尾款至应付合计不再误报「退款已超额」。
- **跨平台上新 · 列表改一行一店**：列=平台/店铺/商品名称/状态/修改时间/操作；`GET` 返回 listing（不再一商品横铺多平台列）；筛选按平台→店铺联动。
- **跨平台上新 · 列表批量上下架**：勾选同平台多行 → `POST …/shelf_batch/`；混平台禁用；部分失败回 `errors[]`。
- **跨平台上新 · 编辑页上下布局**：基础信息置顶；勾选平台后才展开差异面板；取消左右双栏。
- **跨平台上新 · 店名**：编辑页店铺下拉用微信 `basics/info/get` 的 nickname（带头像）；列表进页拉在售 + 搜索/按标题排序。
- **跨平台上新 · 批量上下架**：同平台 `shop_keys[]` 多店各建任务；编辑页可切批量；新建/编辑窄屏改单栏防溢出。
- **跨平台上新 · 平台图标**：编辑页彩色图标（OSS→公开 CDN→本地）。
- **跨平台上新 UI**：列表空态、渠道 Tag 上下架；编辑页平台+店铺一体（本店上下架、底栏「保存并发布」），新建不二次跳转。
- **商品素材库（对标小鹅通）**：列表/网格切换、上传时间筛选、分页、多选批量移动/删除/下载、行内重命名；侧栏分组容量；BE list 分页 + batch API。
- **跨平台上新 P0–P1**：可插拔 `CatalogPort`/`CHANNEL_REGISTRY`；微信/抖店/快手（含 precheck）/小红书 mock 发布与分渠 Diff；独立商品素材库页；真店 UAT 另签。
- **跨平台上新 P0**：工作台「跨平台上新」支持微信小店草稿→发布→上下架编排（mock 绿测）；素材库与「我的文件」隔离；真店联调另签 UAT。

### 2026-10-12

- **工作台 · 角色批量加人**：候选人列表改用 `admin/users?fields=groups`（身份 + 已有角色），避免全量权限展开导致加载超时。
- **工作台 · 结算快照下载整批**：成功态批可从管理页「下载整批」拉 ZIP（总包 + 系统片；未注册进旁路夹）；不写同事盘、不发通知。见 `order_settlement_snapshot_plan.md` API-04b / FR-20。
- **微信小店 · FakerOrder 全空列清理**：现网全 NULL/空串列 DROP（含小写重复列），并从 `order/get` 拉数映射剔除；排除表见 `weixin_store_shop_doc_snapshot.md` §6.2.1（扫文档勿自动加回）。DDL：`sql/ddl/wechat/30_faker_order_drop_all_null_cols.sql`。
- **微信小店 · getorder 缺口列补齐**：对 9/10 月订单 live 抽样，命中率>10% 的 9 列写入 ODS（预估价、额外服务、电子面单密钥、分账是否已生成、内容类型、包裹配送方式、openfinderid、售后单列表等）。DDL：`sql/ddl/wechat/31_faker_order_add_gap_cols_gt10pct.sql`。
- **微信小店 · 全接口 ODS 列审计**：统一规则（全空 DROP 勿加回 / 文档缺口抽样>10% 入列）；售后 4 空列 DROP + 10 缺口入列，资金 3 空列 DROP，达人列表公众号 2 列 DROP。见 `weixin_store_shop_doc_snapshot.md` §6.2.0 / §6.7。DDL：`sql/ddl/wechat/32_wechat_ods_audit_drop_null_and_add_refund_gaps.sql`。

### 2026-10-10

- **短信推广 · 购后跟进双口径**：销售可「标记已加 / 撤销」；企微搜手机号加人（无落地 State）按手机号唯一匹配回填；待跟进与「已经加人」认链接归因 ∪ 跟进完成，不污染短链转化漏斗。见 `sms_landing_shortlink_plan.md` §5.6.1。
- **微信小店 · ODS 拉数对齐（P0–P2）**：罗盘商品列表补 `limit/offset` 分页（避免默认只拉 10 条）；资金流水对齐 `funds_type` 新枚举并落 `资金类型描述`/`同城门店id`；售后补状态枚举与类型/换货/券等扩列。DDL：`apply_wechat_flow_columns_202610.py` · `apply_wechat_order_refund_columns_202610.py`。
- **微信小店 · FakerOrder 对齐 getorder 07～08 新列**：修复企微导购键名 `wecom_guide_infos`；补商家备注色、偏远中转、风控、潮玩、代发单号、SN、贺卡等 14 列（`apply_wechat_faker_order_columns_202610.py`）。见 `weixin_store_shop_doc_snapshot.md` §6.2。
- **工作台 · 商品简称/IP 下拉改读花名册维表**：订单检索、我的订单/直播、花名册 meta、咨询补挂 options 统一走 `shared/fcn_catalog`（`业务表.商品名称与简称`），不再对全域订单做简称/IP 聚合。

### 2026-10-09

- **工作台 · 用户资料单一来源**：停用 `web_siwei_userprofile` 双写；姓名等以 `auth_user` 为准；停用戳迁到 `auth_user.deactivated_at`（个人文件清理 / 企微离职停用不变）。
- **工作台 · 咨询交付 · 银行混合收款人工补挂**：一笔银行收款含课+咨询时，可对源单「补挂咨询」生成独立咨询单（`订单类型=人工补挂`）；同源单支持一次多商品补录（`items[]`）；金额池自动算剩余；交付操作记录同步补挂/作废；合并审计新增「补挂记录」Tab。见 `consult_order_supplement_plan.md`。

- **城市心驿 · 推广官名单**：姓名与手机之间增加「推广分组」列——未分组琥珀色提醒；多组显示首组 +N，悬停看全部分组并可点进规则设置。
- **城市心驿 · 规则设置首屏**：带 `pool=` 深链时档位/列表/分组详情并行加载；分组详情批量查邀请码与费率，避免 N+1；侧栏「分销订单」摘要延后错峰，减少抢带宽。
- **工作台壳层错峰**：登录后 `user_info` 走 `lite`；登录热路径不再全量权限快照；顶栏公告/提醒/导出角标与侧栏摘要统一延后 idle；公告 Host 首屏不再重复打 `active_meta`；规则设置重面板异步分包。

### 2026-10-08

- **个人中心 · 直播订单筛选**：对齐「个人订单」——平台/店铺多选；订单状态、归因来源、简称支持包含/排除；新增店铺、商品名称、简称筛选项。
- **小鹅通直播打赏归类**：打赏仍进全域订单统计；`简称`/`IP` 固定为「直播打赏」（同名场次购票不受影响）。存量用 `apply_xiaoe_live_tip_shortname.py`。
- **退款总表双轨**：Beat 近窗 14 日（挂 `siwei_all_order_status_update`）+ heavy 全量自 `2022-08-01`（每日 04:20 `siwei_merge_refund_order_total_full`，约 3s），补 ODS 晚到导致的历史漏单。
- **数仓 Beat · ADS 主题函数归位**：`咨询部订单更新` / `私域数据一览` 从 `小鹅通.*` 迁到 `日报.*`（与写出表同 schema）；Celery `query_auto_run` 已改调用；部署 SQL 会 `DROP` 旧函数。
- **工作台公告 · 精确到人触达审计**：管理端「触达审计」可按用户查看末次触达、事件类型与确认/公告栏已读/不再提醒；支持搜用户、按事件筛、分页（`GET .../reach_users/`）。

### 2026-10-07

- **结算快照 · 取消每月自动 Beat**：不再每月 5 日自动出系统核对包；改由管理页手动生成。任务实现仍保留，运维可按需触发。
- **工作台公告管理**：修复受众「权限码/用户」加载超时（`admin/users?fields=picker` 轻量列表）；支持下线后重新发布；触达统计展示去重用户、转化率与按导航明细。
- **订单认领 · 对齐 ADS**：`UNDEFINED_ORDER` 会删掉「未填同事但 ADS 已有带货人视频号」以及企微残留行，避免认领汇总只增不减；存量可用 `purge_unclaimed_stale_vs_ads.py` 清理。
- **视频号达人直播 list 补漏**：日更由「昨天+今天」改为近 **7** 日重扫；周日 02:30 另跑近 **30** 日周补漏，避免 token/任务失败后永久漏场。

### 2026-09-24

- **矩阵 SCRM · 外部联系人 Beat 取消**：`matrix_scrm_external_user_sync` 不再每日 03:30 调度；token 刷新仍每小时；实现保留可手动触发。见 `matrix_scrm_external_user_pull_plan`（`matrix_scrm_external_user_pull_plan.md`）。
- **短信推广 · 每笔随机短码**：购后短信默认每条独立短码，打开可精确认出发送记录；活动固定短链仍可打开做同链观察。若需切回共用短码，改 `SMS_PROMO_SEND_CODE_MODE=shared` 后部署。
- **短信推广 · 权限分权**：落地短链/审计用「配置」读写；购后加人跟进用「跟进」读写。销售可只开跟进查看；运营预设仍含配置+跟进。旧一体码兼容。
- **落地短链列表**：左侧独立分组文件夹；勾选后可数字键快速分组，并批量启用/停用、开关发信、复制链接、标星。表内不再单独放标星列。上方打开/点击/加人随当前分组变化。
- **短信推广 · 任务与结果**：概览数字可点进对应结果（发送成功 / 失败 / 待回执 / 已加 / 还没加 / 应发未发）；发送记录用状态条切换；今天 / 近7天 / 近30天快捷日期。

### 2026-09-23

- **短信推广 · 短链数据页**：编辑页只改配置；买家预览和号池成效在独立数据页。发送详情「查看短链统计」直接打开这条短链的数据。任务与结果的筛选写入地址栏。
- **短信推广 · 是否已加**：客户联系「已添加」（`add_external_contact`）且 State 对上落地页会话时记为已加；该短链只有一条已受理发送时挂到这一条，列表显示「是」。
- **短信推广 · 短链列表可发现性**：左侧按活动标识分组；常看/最近；搜索联想；默认列变瘦。活动标识在编辑页「绑定商品」最上方可填，列表活动列可点「改」快捷保存。

### 2026-09-22

- **工作台 · 对公转账退款**：列表支持按付款银行 / 操作人 / 金额区间筛选；点表格审批·银行·操作人·订单号可快速套用筛选；按当前筛选汇总付款金额；新增/编辑可切换为手动输入新银行名。
- **短信推广 · 落地短链关联 UX**：号库/助教组与短链互相可点跳转；短链列表增加号池健康；挂载/引用抽屉看影响面。
- **短信推广 · 应发未发**：列表增加「判定」（真漏发 / 参数可修 / 内容拦截）；批量补发跳过内容拦截，确认框展示真漏发条数。
- **短信推广 · 购后加人跟进**：发送页默认「待跟进」；首屏已发/已打开/已加人/还没加/加人比例；一键复制手机号；运维能力降到「发送与异常」。
- **短信推广 / ADS**：`日报.全域订单` 主刷新 P0 直接投影 `商品id`（快手等），消除「首入空 ID → 编排跳过推水位」漏发；编排对空 ID+no_link 拦水位作双保险；ECS 已部署；批量补发无发送行路径补传 `goods_id`。

### 2026-09-21

- **数仓 · api_data legacy 清理 stage2**：卸除 `delivery_*` / `giftcourse_*` / 开通配置与退款历史留档 / 开通退款四函数；历史补进 `dwd_refund_archive`。见 `91_drop_unused_stage2.sql`。

### 2026-09-19

- **工作台 · 首屏性能 P0–P2**：SSR `user_info?lite=1` + capabilities 短缓存；hydrate 不再双拉；Element Plus 去掉全量图标注册；重表页 CSS 改页级；公告 inbox 去重、侧栏订单摘要 idle 错峰、助手/命令面板异步挂载；路由取消首屏 `appear` 淡入。
- **数仓 · schema 表落点 P9**：`抖音订单.同事_邮箱` 对账后迁入 `业务表.同事邮箱`（待确认×5）并 DROP；补 DROP `抖音直播`；`抖音订单` 现仅 ODS 宽表。见 `dw_schema_table_placement_plan.md` PL-17。

### 2026-09-18

- **城市心驿站 · 行操作收「更多」**：名单/分组不再外露「重命名」等小按钮；点行进详情，次要操作用 ⋯；详情点姓名改名。见 `city_station_affiliate_plan.md` T28 / T41。
- **城市心驿站 · 老用户计佣可配**：档位增加 `returning_accrue` 开关（种子默认仅 L0 开）；计佣/人工绑不再写死「只有 L0」。见 `city_station_affiliate_plan.md` T20 / §3.4。
- **工作台 · 咨询交付 · 单咨询师退款默认选人**：登记退款次数侧栏，候选仅一人时默认选中并保存自动写入，避免单人单「退款咨询师」空着。见 `consult_delivery_plan.md` REF-CONS-01/02。
- **工作台 · 咨询交付 · 分配含退款份额**：分配次数合计=理论咨询次数；退款计入退款咨询师（例曾 4.5+4.5=9）；金额按权重切；单价分母含退款；主表金额 tag 可拆「咨询+退款」。见 `consult_delivery_plan.md` AMT-14/16。
- **工作台 · 咨询交付 · 分配抽屉展示**：顶栏对称展示商品金额/咨询次数（理论）、退款金额/次数（可带退款咨询师）、分配目标与已分/还差。见 AMT-15。
- **工作台 · 咨询交付 · 导出列序**：本页/全部导出表头与主表一致，含「退款咨询师」「咨询师交付路径」（路径在保护期列前）。见 `consult_delivery_plan.md` EXP-ALIGN。
- **工作台 · 咨询交付 · 退款咨询师**：主表「退款次数」灰 tag 可带人名；多咨询师交付登记退款次数须选归属；交付路径部分退仅显式填写才带人名。见 `consult_delivery_plan.md` §3.14.1a。
- **工作台 · 咨询交付 · 交付路径列**：主表「咨询师交付路径」按人 tag（原下单 / 换入 / 部分退），扫表可见换师+部分退；见 `consult_delivery_plan.md` §3.14。
- **工作台 · 结算快照**：切片**含** `{姓名}_主播订单`（同事代播时主播仍需核对）；不再过滤主播列。见 `order_settlement_snapshot_plan.md` T5c / OS-01b。

### 2026-09-17

- **城市心驿站 · 锁客快捷筛选**：默认全量；「全部 / 未购 / 已购」按钮切片区间成交。见 T47。
- **城市心驿站 · 锁客 UAT 六宫格**：`seed_affiliate_bind_status_uat` 覆盖有效/已过期/已解除 × 未购/已购；已购取近 30 天组内 ADS **实付**单；列表与详情不默认只拉 `active`。见 T47 / Q-expire。
- **城市心驿站 · 详情家长操作**：邀约树点选后改为「改绑」跳转锁客 Tab；锁客列表仅 `affiliate_customer_bind`。见 T29 / T47。
- **城市心驿站 · 锁客单表**：视角「锁客未购 / 锁客已购」；再锁客复活已解除行（不合并 `affiliate_invite_lead`）。见 T47。
- **城市心驿站 · Q2–Q5 / Q-expire 拍板落地**：`/promo` 须本人手机；分享默认 `/p/{code}`（`PROMO_SHARE_URL_TEMPLATE` 可配外链）；部分退不冲回；无到期批提醒；不做链路双档费率。见 `city_station_affiliate_plan.md` §13.1。
- **工作台 · 咨询交付 · 保护期按人展示**：财务按每次交付咨询师判定；主表「咨询师保护期内」按人 tag；操作记录行级徽标；整单布尔仅作「是否含期内咨询师」筛选。见 `consult_delivery_plan.md` §3.13。
- **商城 → 全域订单**：新建主库 schema「破壳有范自建商城」；Beat `storefront_ads_sync`（120s）从 shop 灌 ODS；`日报.全域订单` UNION 平台/店铺均=`破壳有范自建商城`。见 `city_station_affiliate_plan.md` §4.1。

### 2026-09-16

- **公域自动开课 · 视频号补漏**：产品/赠课 match_queue 去重与已开通/已关闭结案；无效手机号结案；退款候选补「快手」；视频号常见课名映射；历史压掉约 3.9 万重复行。见 `xiaoe_delivery_improvement_plan.md` T13/T14 · `sql/ddl/dw_entitlement/`。
- **工作台 · 城市心驿站**：推广官/推广分组名单统一为**点行进入**；操作列均为重命名·启停·删除；分组支持硬删（有佣金拒删）。见 `city_station_affiliate_plan.md` CS-51。
- **工作台 · 城市心驿站**：推广分组列表/组内支持「重命名」（同名拒、空名拒）。见 `city_station_affiliate_plan.md` CS-50。
- **商城 · 一单多课开通漏课**：同外部单号被小鹅去重只落一门；改为行级 `{order_no}#{resource_id}`，开通后轮询 `permission.check` 全齐才标已开通（TB-T-DLV-01d）。
- **商城 · 退款关课漏权排查**：实扫发现历史单因小鹅 `40004`+瞬时无权益误标已关，重吊后已无权益；关课判定改为复探并禁止不明态标 closed。见 `storefront_toc_benchmark_plan.md` TB-T-DLV-11。
- **商城 · Element Plus 中文**：`defaultLocale=zh-cn`；订单详情/收银台 `el-page-header` 显式「返回」，避免英文 Back。
- **商城 · 时间展示去 ISO `T`**：订单详情/列表/售后/运营台等统一 `formatDateTime`，不再直接绑 `create_time` 带 `T`/毫秒串。
- **商城 · 主单/子单行 + 抖音式订单卡**：`user_order` 主单 + 强化 `user_order_item`（封面快照等）；列表 API 返回 `items[]`；个人中心「课程开通」主副图列表 + **分页**（`page_size=5`）。见 `storefront_order_line_model_plan.md`。
- **商城 · 版心加宽**：内容区 `--sf-container` 1200→1400px，宽屏两侧留白收窄。见 `UI_DESIGN.md`。
- **商城 · 多课单一单开通修复**：一单多课本就一条订单；修复开课任务 `FOR UPDATE`+`LEFT JOIN` 崩溃导致长期「开通中」，并补 pending 滞留补扫；列表展示「等 N 门课」与开通门数，长标题截断。见 `storefront_toc_benchmark_plan.md` §7。
- **商城 · 个人中心课程开通合卡**：「课程开通」与外渠订单号兑换并入同一模块；兑换记录改为单行空态，不再大块占位。见 `storefront_toc_benchmark_plan.md` UX-15 / 订单号开课。
- **商城 · 开课引导商品图文**：支付结果/订单详情开课动画展示商品名+封面；一单多课横滑并提示「正在开通 N 门课」。见 `storefront_toc_benchmark_plan.md` §7.4 / TB-T-FE-06。
- **商城 · 退款关课守卫**：全额退款吊权前查 `日报.全域订单`——其它渠道仍有同课有效单则不调小鹅关课（`kept_due_to_other_platform_entitlement`）。见 `storefront_toc_benchmark_plan.md` TB-T-DLV-11。
- **商城 · 个人中心去上课**：已开通网课在「课程开通」区块直接点「去上课」/「开始上课」；订单条有可上课时改显示「去上课」并优先角标。见 `storefront_toc_benchmark_plan.md` TB-TOC-PROF-08 · 课程交互层（`storefront_course_watch_plan.md`） T-CW-09。
- **商城 · 支付后查开通**：个人中心订单条新增「课程开通」，可主动刷新网课开通状态；慢开通时支付结果页引导去个人中心。见 `storefront_toc_benchmark_plan.md` TB-TOC-PROF-07。
- **商城运营台 · 外渠兑换按钮互斥**：已开通只显示「关闭课程」，不再叠「确认开通状态」（demo 无小鹅用户会 400）。见 `storefront_order_redeem_plan.md` OR-T-A03b。
- **商城开课支付链路**：支付入队改统一 CAS，避免双 worker 把已开通打成失败；无小鹅且无站内成片不再假「已开通」；对症历史 `connection already closed`。见 `storefront_toc_benchmark_plan.md` §7。
- **商城运营台 · 订单主动退款**：订单详情可无工单原路退款（有进行中售后仍走工单）；全额退款吊权。见 `storefront_ops_console_plan.md` §11.8.1。
- **商城支付结果页**：修复付款成功后长期停在「正在开通」——轮询延至开通终态、软超时换文案；结果接口对未入队开通 CAS 补漏。见 `storefront_toc_benchmark_plan.md` TB-T-FE-04 / TB-T-DLV-01b。
- **城市心驿 · 锁客少过滤 + 清 demo**：锁客 Tab 去掉档位/来源/计佣/状态筛，默认全量；`--wipe-demo` 单独执行不再自动重种。见 `city_station_affiliate_plan.md` T35。
- **城市心驿 · 普通用户邀请绑定**：个人中心侧栏增加「邀请绑定」，可填邀请码或查看已关联邀请人（推广官仍只见「我的推广」）。见 `city_station_affiliate_plan.md` CS-G11 / API-15b。
- **城市心驿 · 邀请互绑交互**：落地页登录回流、邀请人展示、绑成功/冲突 Toast；单用户仅关联一名推广官；推广官不可被另一推广官锁客；OAuth 登录后消费邀请 cookie。见 `city_station_affiliate_plan.md` T26 / CS-48。

### 2026-09-15

- **城市心驿 · 佣金流水筛选**：流水 Tab 恢复并扩展下单日/状态/推广官/平台/归因/档位/用户手机/订单号筛选；导出全部=当前筛条件下全部行。见 `city_station_affiliate_plan.md` T45。
- **城市心驿 · 佣金流水对账列**：流水列表/导出补档位、用户手机、归因方式、用户状态；默认每页 100。见 `city_station_affiliate_plan.md` T46。
- **矩阵 SCRM · 线索合并切 ODS**：`视频号线索数合并` 改读 `matrix_scrm_*`，**只写** `视频号线索数统计`；月表/总表已 DROP（P8.1）；添加来源/客户描述借微伴或空，客户主体默认「微信」。见 `matrix_scrm_external_user_pull_plan.md` S1。
- **矩阵 SCRM · 可替换列对账**：相对 2026-08 月表，企业成员/头像/性别/类型一致；标签维表仅覆盖 ~11% ref（P0，同事命中极低）；群聊偏空；备注/流失可漂移。见 api/index.md §4.1（`index.md`）。
- **城市心驿 · 商城文案**：邀请引导与「我的推广」对外称谓由「家长」改为「用户」（如发给用户 / 已绑定用户 / 用户订单）。
- **城市心驿 · 我的推广订单**：商城 `/promo` 用户订单改为读 ADS 组内成交（不再依赖已计提佣金流水），有绑客且已配分组课程即可看到成交。见 `city_station_affiliate_plan.md` API-16 / API-17。
- **城市心驿 · 批量设抽成**：规则设置组内可一次勾选多商品写入同一套档位抽成（`POST …/promo_goods/rates/batch/`）。见 `city_station_affiliate_plan.md` T44 / CS-45。
- **城市心驿 · 分组可见性**：加入分组可直接新建（起名+选课）；商城「我的推广」在未配好分组商品前不展示用户订单；运营台/计佣只认所属分组课程，不露出非推广单。见 `city_station_affiliate_plan.md` T43 / CS-44。
- **城市心驿 · 推广官重命名**：名单行操作与详情可改展示姓名（`PATCH display_name`，空名拒、最长 64）。见 `city_station_affiliate_plan.md` T41 / CS-43。
- **城市心驿 · 商城「我的推广」**：推广官端只展示绑定用户数与用户订单（掩码手机），**不**返回/展示佣金奖励；入口文案「看看邀请进度」。见 `city_station_affiliate_plan.md` CS-G7 / API-16。
- **城市心驿 · 商城「我的推广」修复**：修复 `/store/promo/me/` 因 datetime 序列化失败整页空白；可用 `seed_affiliate_demo --demo-ledger-for-code` 写入演示流水。见 `city_station_affiliate_plan.md` §3.8 / API-16。
- **城市心驿 · 下线默认抽成**：规则设置去掉「默认抽成」Tab；计佣只认组内商品档位费率；`/affiliate/rate_matrix/` 已移除。见 `city_station_affiliate_plan.md` §3.2 / API-06。
- **城市心驿 · 佣金流水导出**：数据看板「佣金流水」对齐工作台标准导出（本页/全部 × CSV/XLSX）；全部走 `/affiliate/commissions/export/?format=`，对账导出同步支持 xlsx。见 `city_station_affiliate_plan.md` API-10e / CS-42。
- **城市心驿 · 锁客核实贴图**：新建/改绑备注区支持 Ctrl+V 粘贴与选图；上传工作台 OSS `affiliate/bind_notes/`；文字或截图至少其一。见 `city_station_affiliate_plan.md` §6.5.2。
- **城市心驿 · 佣金流水财务列**：数据看板「佣金流水」与对账导出补充 **商品金额**、**分佣比例**、**原生订单状态**（ADS 售后）；流水状态与佣金分列，便于财务用金额×比例核账。见 `city_station_affiliate_plan.md` T42。
- **城市心驿 · 人/组缝合 + 锁客导入**：组内/建组可「用手机号现场加人」；组没人可去名单新建或导入并 `from_pool` 返回该组；人详情芯片进组、未入组可加入。推广官/锁客导入弹窗都有预览表；锁客模板仅「被绑用户手机号 + 绑定码」。见 `city_station_affiliate_plan.md` T36 / T38。
- **城市心驿 · 商城状态文案**：推广官名单「商城」列未绑账号时显示 **未注册**（原「待注册」）。见 `city_station_affiliate_plan.md` T34。

### 2026-09-14

- **城市心驿 · 锁客绑定日期 / 原文 2.5**：工作台锁客填「从哪天算起」，到期日只读、无计佣开关；L0 老用户仍计佣，L1+ 老用户不计；先成交后补绑可按买家手机重跑锁窗（不改已计提）。见 `city_station_affiliate_plan.md` T20 / T37 / T39。
- **城市心驿 · 每商品 L0–Ln 费率 + demo**：规则设置添加商品后立刻配齐当前启用档；引流/进阶是两个商品两张表。`seed_affiliate_demo --wipe` 已按绑定日 + 全档费率重种。见 plan T40。
- **城市心驿 · 锁客筛栏分栏**：买家手机与推广官拆开，并加档位 / 来源 / 计佣 / 状态；详情「去锁客」按推广官 ID 精确带出，不再用混搜框。见 `city_station_affiliate_plan.md` T35。
- **城市心驿 · 钻取 Tab 视觉**：进入分组/推广官后，用带左箭头的 Tab 条返回上级（深色下划线标当前位置），不再用蓝色文字链当引导。见 `city_station_affiliate_plan.md` T29。
- **城市心驿 · 推广官详情 / 邀请落地 ToC**：详情空绑客不再指向已隐藏的「锁客」Tab，改为可点链接切过去并带上手机筛选。商城 `/p/:code` 记下邀请后停在确认页，按未登录 / 未绑手机 / 已就绪给出下一步，不再闪一下就跳走。见 `city_station_affiliate_plan.md` T26 / T29。
- **城市心驿 · 推广官钻取对齐规则设置**：点姓名进入详情时隐藏名单筛选、批量条和 Tab 头，只留面包屑返回；切页带动画。详情补充商城绑定一句说明（已注册未绑定会在对方登录个人中心时自动绑上）。见 `city_station_affiliate_plan.md` T29。
- **城市心驿 · 邀请码自发绑定**：家长打开 `/p/:code` 会记下邀请；登录、注册或绑手机后按买家手机写入邀请留资（此前 cookie 写下后从未消费）。推广官用同手机登录仍自动回填商城账号。见 `city_station_affiliate_plan.md` T26。
- **下载任务 · 大文件超时**：导出任务「下载」原先走全局 axios 15s，销售订单等大 Excel 易超时并误提示「缩小筛选」；下载单独放宽至 180s。见 `workbench_async_export_plan.md`。
- **shop 库整理**：DROP 已切源遗留 `product_info.xiaoe_product_*`（约 39MB）与空壳 `public.用户信息`；`user_info` 商城/城市心驿表全部保留。脚本 `scripts/db/cleanup_shop_unused_tables.py`。
- **商城 · 登录态绑邮箱**：个人中心邮箱行新增「去绑定 / 换绑」，邮件 6 位验证码（冷却 60s）；手机号 OTP 进站的空邮箱账号可补绑邮箱用于密码登录/找回。见 `storefront_toc_benchmark_plan.md` TB-T-DLV-10。
- **城市心驿 · 邀请码不可见修复**：运营按手机号建档/导入的推广官 `user_id` 为空，商城个人中心看不到「我的推广」；现登录后按手机号自动匹配回填（审计 `promoter_auto_bind`，已绑他人不抢占）。见 `city_station_affiliate_plan.md` T26。
- **城市心驿 · 运营台绑商城账号**：推广官详情可按手机号绑定/解绑商城买家；名单显示 **待注册 / 已注册 / 已绑定** 与商城用户名；新建/导入时若手机号已注册则自动填。见 `city_station_affiliate_plan.md` T34。
- **城市心驿 · 数据看板可视化**：概览工具条改为近 7 天/本月/近 30 天快捷档；KPI 卡对齐个人中心经营分析；图表改用 ECharts（日佣金趋势、Top 条形、平台/档位/锁客来源环形）。见 `city_station_affiliate_plan.md` FR-10。

### 2026-09-11

- **城市心驿 · 推广官行内停用/删除 + 分页**：名单操作列可停用、删除（有佣金或有效锁客不能删）；**各档位表格内翻页**，不是整页一条分页。见 `city_station_affiliate_plan.md` T33。
- **城市心驿 · 文档审计对齐**：plan/索引与实现对齐——**P0+P1 核心已落地**；三枢纽 + **推广分组 pool**；花名册选品 **UI+BE 门禁**（禁手填 `match_*`、重复 409、分组重名校验、绑客前释放过期锁客）；档位 FE 仅名称+月数（自动 `L{n}_custom`）；统计/矩阵文案去 ADS/槽位术语；移除废弃 FE API helper。UAT / CS-02/04/10/11/16-20/23 仍 open。见 `city_station_affiliate_plan.md`。
- **城市心驿 · 选品禁手填**：新建分组与组内添加/更换统计商品统一花名册拼音选品（`CsaFcnProductPicker`），对上键由系统带出，避免手填对不上订单。见 `city_station_affiliate_plan.md` T4/T32。
- **城市心驿 · 分组主路径**：规则设置改为「进入分组 → 推广官 → 家长 → 订单」；新建三步：起名 → 选推广官 → 关联统计商品。见 `city_station_affiliate_plan.md` T32。
- **城市心驿 · 每组单独设档**：规则设置展开分组可增删本档费率行，列表只展示本组已配档；批量添加不默认塞满全部档。见 `city_station_affiliate_plan.md` T31。
- **城市心驿 · 50 人 demo 分镜**：`seed_affiliate_demo` 扩至 50 名；花名册档位表格；详情绑客少树多表；启停/无码/零绑客/多笔商品/绑客>20。见 `city_station_affiliate_plan.md` T30。
- **城市心驿 · 绑客成交商品明细**：推广官详情 / 锁客表可展开家长，查看区间内每笔商品、金额与支付时间；demo 优先绑多笔成交买家。见 `city_station_affiliate_plan.md` T30。
- **城市心驿 · 推广官详情用户树图**：树图仅用于详情里邀请码下的家长（≤20）；档位花名册始终表格。见 `city_station_affiliate_plan.md` T29。
- **城市心驿 · 推广官树图 / 详情卡片**：点姓名打开详情看邀请码下家长购买。见 `city_station_affiliate_plan.md` T29。
- **城市心驿 · 档位分组看绑客成交**：推广官按档位分组，行上直接看绑客数与区间成交；规则设置分组行内展示各档费率。见 `city_station_affiliate_plan.md` T29。
- **城市心驿 · 推广官即时筛选 / 批量操作**：名单去掉「查询」按钮，输入与下拉即时拉数；勾选后可批量改档、启用、停用、签发主码。见 `city_station_affiliate_plan.md` T28。
- **城市心驿 · 三枢纽导航**：侧栏只留「数据看板 / 推广官 / 规则设置」，流水·锁客·矩阵·档位·审计改为页内 Tab；看板增加被绑人成交与多维图表。见 `city_station_affiliate_plan.md`。
- **城市心驿 · 自建档位 / 禁多级 / 审计导出**：运营可增删自定义档位码；API 硬拒绝上下线分佣字段（传销合规）；工作台「操作审计」可查可导出 CSV。见 `city_station_affiliate_plan.md`。
- **城市心驿 · 全退冲回**：Beat 不再只扫 `支付时间` 水位；已计提订单在 ADS 变为「购买后退款」或 `商品金额=0` 后会补冲回，且同一订单只冲一次。对账 KPI 按计提+冲回净值。见 `city_station_affiliate_plan.md` CS-06。
- **城市心驿 · L0–L3 + 批量费率分组 + demo 链路**：档位扩至 `L3_partner`；推广分组支持批量添加并按组配 L0–L3 费率；`seed_affiliate_demo` 绑定真实 ADS「常军亲子谈判」并探测计提。见 `city_station_affiliate_plan.md`。

### 2026-09-10

- **城市心驿 · 运营台补齐**：花名册多选入推广池、默认费率矩阵页、佣金流水改归因、邀请码停用；计提单测 CS-01/03/06–09 green。见 `city_station_affiliate_plan.md`。
- **商城 · 城市心驿站推广（P0）**：运营台落在**思维工作台**侧栏「城市心驿」（推广官/商品/锁客/统计对账）；Beat 扫 `日报.全域订单` 仅新用户计佣；买家 `/promo`、`/p/:code` 与个人中心邀请码引导（无提现）。见 `city_station_affiliate_plan.md`。
- **SQL 目录统一**：`sql/` 顶层收成 `beat/`（原 celery_periodic）· `ddl/`（平台/落点 DDL）· `common/` · `eval/` · `archive/`；规则已对齐 `api_pull_spec` §2.5（`api_pull_spec.md`） · `sql-optimization.mdc`；入口 `sql/README.md`（`README.md`）。
- **商城运营台 · 课程商品小鹅可选**：`xiaoe_resource_id` 可选关联；课包键=独立 `product_id`；编辑页可开「关联小鹅通开课」并同步看课方式，保存后同页上传成片。见 course_watch plan §3.2（`storefront_course_watch_plan.md`）。
- **商城运营台 · 商品看课状态**：商品列表明确「站内视频 / 小鹅通看课 / 待补传·待上架」，可一键跳转课时上传。见 course_watch plan（`storefront_course_watch_plan.md`） §3.2。
- **商城运营台 · 课时视频上传 ToC**：`/store/admin/courses` 对齐抖音/视频号「选课→传片→上架」三步；大拖拽区、进度条、中文状态（待上传/待上架/已上架）。见 course_watch plan §3.2（`storefront_course_watch_plan.md`）。
- **商城 · 课包运营 + 站内看课（CW-2/CW-3）**：运营台可上传 mp4 / 标上架；买家有成片时「开始上课」进 `/course/watch`，无成片仍「去上课」跳小鹅。方案 storefront_course_watch_plan（`storefront_course_watch_plan.md`）。
- **抖音小程序 P1.5**：底部 Tab（首页 / 我的课程 / 我的）+ `GET …/my_courses/` · `…/me/`；按 `openid`/`anonymous_code` 列已开通课。见 购后 plan（`douyin_miniprogram_phone_fulfillment_plan.md`） · `web/douyin-miniprogram/`（`douyin-miniprogram`）。
- **抖音小程序规格升级**：**取消薄履约**，改为 ToC 壳（首页 / 我的课程 / 我的 + 领课 / 播放）；API-MP-06/07 与阶段 P1.5。见 购后 plan（`douyin_miniprogram_phone_fulfillment_plan.md`）。
- **抖音领课 ToC**：开通页三步进度 + 底栏授权；播放页「视频置顶 + 目录」、自动第一讲 / 下一讲连播（网课目录式，非短视频流）。见 `web/douyin-miniprogram/`（`douyin-miniprogram`） · 课程交互层 §6.2（`storefront_course_watch_plan.md`）。
- **抖音购后 P1（播课预研）**：共享 `course_play` + `GET/POST …/douyin-mp/catalog|play_token/`；小程序新增 `pages/player`。课包运营单源见 `storefront_course_watch_plan.md`；授权壳见 购后 plan（`douyin_miniprogram_phone_fulfillment_plan.md`）。默认 `COURSE_PLAY_MOCK` 假播链，生产关 mock 并配 OSS。资质卡住期间真机联调暂停，商城路径独立交付（见上条 CW-2/3）。
- **课程交互层（规划）**：自有课包 OSS `courses/` + 共享 `catalog`/`play_token`，串联商城 HTML5 与抖音小程序看课；运营上传落 `/store/admin`。见 `storefront_course_watch_plan.md`；抖音授权壳仍见 购后 plan（`douyin_miniprogram_phone_fulfillment_plan.md`）。
- **咨询交付 · 漏单补丁**：`update_consult_order` 不再只收「上月 1 日～今天」。银行收款等晚进全域订单、下单日已出月窗的咨询单会按「主表尚无该订单号」补入。见 `consult_appointment_plan.md` §2.3 · ETL-MISS-01。
- **抖音小程序 · 领课履约预研（P0b）**：`/api-data/douyin-mp/` 提供 `phone_bind` / `url_link` / `order_context`；小程序 `pages/fulfill` 授权开通。成功态不跳小鹅；站内看课为 P1。见 `douyin_miniprogram_phone_fulfillment_plan`（`douyin_miniprogram_phone_fulfillment_plan.md`）。
- **矩阵 SCRM 标准拉数（UAT）**：网关 `open.matrixscrm.com/bimatrix_scrm`；Header `token`；首轮 `robot=61` / `external_user≈25万` 入 `微信订单.matrix_scrm_*`（合并仍读月表；字段对照见 api/index（`index.md`））。见 `matrix_scrm_external_user_pull_plan`（`matrix_scrm_external_user_pull_plan.md`） · `integrations/矩阵SCRM`（`README.md`）。

### 2026-09-09

- **数仓 · 表落点 P8（微信侧）**：`视频号线索数合并` 改为逐月表 upsert（修 Celery `ON CONFLICT` 重复键整点失败）；DROP 冻结副本 `微信订单.用户rfm`；月表仍保留。见 `dw_schema_table_placement_plan.md` PL-16。
- **数仓 · 表落点 P7（非微信后置）**：小鹅孤儿 DWS/留档与微伴`查询结果`→`临时查询`；DROP `抖音直播`/试验表/`xiaoe_tmp_usr_full*`；**微信订单 schema 延后**。见 `dw_schema_table_placement_plan.md` PL-15～16。
- **数仓 · 表落点 P3–P6 已现网**：小鹅 DWS→`日报`、银行 `支付宝*`→`临时查询`、停写 `直播订单划分`；**P6 已去掉** P2/P3/P4 兼容 VIEW（`业务表.同事表` / seed / Beat 函数改指物理 schema）。见 `dw_schema_table_placement_plan.md` PL-11～PL-14。
- **认领/歧义 · ADS 归属防漂移**：`日报.全域订单` Beat 汇总层优先覆盖「已同意歧义 / 认领汇总」同事（与实时同步同序），避免 60s UPSERT 冲掉运营归属。部署：`deploy_quanyu_order_fn.py`。见 `order_claim_realtime_sync_plan.md` §4.3.1。
- **数仓 · 跨渠维落点 P0–P2 已切流**：`同事` / 分组 / 曾用名 / 身份 / 别名物理表在 schema `分销账号`；热路径 FQTN 指向 `分销账号.*`（P6 后无 `抖音订单.*` 兼容 VIEW）。见 `dw_schema_table_placement_plan.md`。
- **分销账号 · ID 匹配续推**：过期同昵称可安全续期（`--nick`）；ADS 写路径 `LIKE` 字面 `%` 已转义，避免绑定保存后同步崩溃。近 90 天同事纠偏已 `--execute`。缺绑定（陈聪系等）仍需人工，不猜同事。见 `account_stable_id_match_plan.md` SID-08 / SID-14。

### 2026-09-08

- **分销账号 · 过期昵称关窗**：同平台账号 ID 下，按订单别名「最近见到」定现行名，旧昵称长期行标「旧账号名」并关结束日（18 行）。更名后暂无主因仍是缺绑定/过期，不是「ID 已有现行绑却进认领」。见 `account_stable_id_match_plan.md` SID-16。
- **分销账号 · 官方 ID 补全**：身份维观测加上小红书订单 `kolId`；视频号空 `finder_id` 只回退 `sph*` 账户 ID（`wx*` 带货达人仍留给 W3）。全平台空 ID 绑定可拆成各渠官方 ID 行，不猜同事。见 `account_stable_id_match_plan.md` SID-00f / SID-15。
- **分销账号 · 平台账号 ID**：工作台账号一览增加「平台账号 ID」列（空为「待补全」）；新增/编辑可「从订单建议」。ID 不变则改名不断链。后端已接列表/写入/建议与更名期窗、ADS 窄同步；存量 align CLI 近 90 天已 `--execute`。见 `account_stable_id_match_plan.md` API-AS-01～04 · SID-08/11。
- **全域订单 Beat 已恢复**：W1.3 把抖音 `达人ID` 写进底稿时未加双引号，PostgreSQL 找不到列，`siwei_all_order` 从 17:52 起连续失败。已改为 `btrim("达人ID")` 并重部署函数。见 `account_stable_id_match_plan.md` T8。
- **分销账号 · 直播账号id 不是直播间**：视频号槽位是达人 `sph*`；小鹅通仍是直播间 `l_*`（场次汇总要用）。抖音空槽先补 `达人ID` 再匹配同事。见 `account_stable_id_match_plan.md` T12。

### 2026-09-07

- **提醒文案 · 结算纯人工**：结算文件就绪/同步/财务定稿的标题与正文不再自动拼结算月；预览与实际发送与编辑框一致。见 `workbench_notify_hub_plan.md` NH-14。
- **短信推广 · 未打开补发误发修复**：短信正文仅短码、无法带 `?sl=` 时，首发后同短链的落地页打开也算「已打开」，避免再补发 2～3 次。见 `sms_landing_shortlink_plan.md` SL-T-59b。
- **企微推送 · `evt_unknown` 积压抽表**：客户联系/客户群/标签、获客助手、应用关注/取消关注落入专用 `evt_*`（`企业微信_push`）；提供历史回填脚本。见 `wecom_bank_schema_governance_plan.md` WG-02f。

### 2026-09-07

- **课程讲解 · P4 流式对话**：`Accept: text/event-stream` 时边出字；课内回答带「来自哪一档课」标签；检索/生成模型名写在代码里。未购课仍先拒、不会先流出再收回。见 `course_tutor_agent_plan.md` CT-72～74。
- **工作台助手 · P3**：同样支持流式；模型胡编的未知按钮不再出现。见 `workbench_guide_agent_plan.md` §0.5。

### 2026-09-05

- **智能体 · 吸收 OpenMAIC 模式（规格，未改代码）**：课程助手 P4 定为 SSE 流式、`cite_scope` 动作、分阶段模型；原始稿解析优先 AliDocMind。工作台助手 P3 同构 SSE + 未知 Action 丢弃（已完结 plan 未开闸）。不嵌课堂产品、不换百炼。见 `course_tutor_agent_plan.md` D11 · `workbench_guide_agent_plan.md` §0.5。
- **工作台 · 全IP预览 Soft 表头（DASH-I-35）**：排行/明细蓝条章节标题；明细与交叉表蓝表头；热力色块圆角；排行前三勋章条；页签加粗下划线。见 `bi_dashboard_improvement.md`。
- **工作台 · 全IP大盘对照加深（DASH-I-34）**：月销组合图默认虚线金额线与仅折线标数；KPI 按次级分组定色；平台数量堆积可横排；种子草稿自动补丁。见 `bi_dashboard_improvement.md`。
- **认领实时同步 · 商品名同批重算简称/ip**：`order_claim_sync_order_nos` 在有产品名称时写 ADS `简称`/`ip`；回填认领侧卡死简称存量。见 `order_claim_realtime_sync_plan.md` T-SYNC-06b。
- **企微补商品 · 简称/ip 漏写修复与存量回填**：`wecom_product_fill` 窄更新 ADS 时正确重算简称/ip（修参数绑定）；回填 19 单企微 ADS 卡在「其他分组」的行。见 `wecom_unclaimed_decouple_plan.md` WU-12。
- **工作台登录 · 企微角标晚到不再冲掉已输入账号密码**：登录页角标首屏即展示，邮箱表单保活并回填已输入内容。见 `wework_oauth_login_plan.md` WW-FE-09。

### 2026-09-04

- **抖店云 · 入云解密运行时**：方案 B 已在抖店云 ECS 解出明文回写 `douyin_order_cloud`（成长室/心理店；破壳有范当日查看次数用尽）。见 `douyin_cloud_decrypt_plan.md`。

### 2026-09-03

- **工作台 · 企微离职/禁用自动停用账号**：通讯录 `change_contact`（`delete_user` / 状态退出或禁用）与日级 sweep 将绑定 `auth_user` 置 `is_active=False`（不自动复职；无绑定时邮箱唯一命中兜底）。见 `wecom_leave_auto_suspend_plan.md`。

### 2026-09-02

- **歧义订单 · 漏同步补跑 + 批量同意 stampede 修复**：补跑 26 单已同意未进 ADS 的秒级同步；写锁占用落 `skipped` 日志并 Celery 重试；批量同意改为串行。见 `order_claim_realtime_sync_plan.md` T-SYNC-05c。
- **歧义订单 · 原归属锁定 / 管理员代审 / 离职展示**：提交时原归属人只读（须等于全域订单同事）；`wb_admin` 可代同意/驳回并可改待确认单归属与备注；原归属账号停用或邮箱作废时列表 `展示状态=联系管理员`（库内仍为待原归属确认）。见 `ambiguous_order_plan.md` T18–T20。
- **工作台 · 制作台 Soft 样式未生效修复（BI-TOC-08）**：`bi-editor.css` 改为非 scoped，字段/样式/分析子组件才能吃到 Soft TOC 与字段架样式。见 `bi_toc_ux.md`。
- **工作台 · 经营分析右栏 Soft 深度（BI-TOC-07）**：字段/样式/分析三面统一分段轨、TOC 毛玻璃、折叠卡片、字段架与底部「更新看数」层级；空态更清晰。见 `bi_toc_ux.md`。
- **订单认领 · 企微填报同步简称/IP**：企微页签改商品名称后 ADS 同批写 `简称`/`ip`（同源 `get_sales_report_categories`）。见 `wecom_unclaimed_decouple_plan.md` WU-11。
- **歧义订单 · 归属人树下拉串台**：新建/行内「新归属人」误显示「导出全部」CSV/xlsx 选项；改为 `WbSsrSafeTreeSelect` 且每字段独立 `popper-class`，导出菜单亦隔离浮层。
- **订单认领 · 企微页签列筛选**：筛选区新增带货人 / 同事 / 商品名称 / 用户昵称 / 买家手机号 / 直播标题（子串）；导出全部沿用同条件。见 `wecom_unclaimed_decouple_plan.md` WU-10。

### 2026-09-01

- **短信推广 · 落地短链列显隐**：列表「列设置」可自定义隐藏列，按账号记忆（`sms_landing_links`）；短码/操作固定。见 `sms_landing_shortlink_plan.md` SL-T-87。
- **短信推广 · 列表复制短链**：落地短链操作新增「复制」预填新建页（改商品/助教后创建）；原「复制」改名「复制链接」。见 `sms_landing_shortlink_plan.md` SL-T-86。
- **咨询交付 · 任意列显隐（按账号记忆）**：主表「列设置」可勾选任意动态列；偏好落库 `web_siwei_table_column_pref`（`user_id` + `table_key`）；默认仍隐藏原扩展列。见 `consult_delivery_plan.md` §3.5 · COL-01～05。
- **咨询交付 · 用户昵称筛选**：主表查询栏/窄屏筛选可按「用户昵称」模糊搜索；非空时同样返回已关闭订单。见 `consult_delivery_plan.md` §6.1 · NICK-01～03。
- **咨询交付桌面筛栏**：修复「更多筛选」整行拉满——移动端 `WbFilterSheet` 仅窄屏挂载，桌面高级筛恢复紧凑折行。见 `workbench_mobile_adapt_plan.md` §7.5。
- **工作台移动端筛栏密度**：咨询交付/预约/订单查找即时搜条改为订单号+手机号双列；分销账号等筛栏改为半宽折行，避免一框占满整行。见 `workbench_mobile_adapt_plan.md` Q9 · MOB-12。
- **短信推广 · 加人方案 A 已落地**：现网 `api_qiwei_push` 入口分流获客 `friend_request` → 写 `sms` 域「加人」；不改企微后台 URL；SL-T-84/85。见 `sms_landing_shortlink_plan.md` §11.1。
- **短信推广 · 加人方案 A 改定稿**：主路径复用现网企微回调 `…/qiwei/api_qiwei_push` + `WECOME_*`，在入口分流 `friend_request`（禁止改企微后台 URL）；97395 对账为辅。见 `sms_landing_shortlink_plan.md` §11.1。
- **短信推广 · 新建默认补发与落地文案**：未打开补发默认等 3 分钟、最多再发 2 次；顶提示「请务必添加助教激活课程」；主按钮「点击立即激活课程」（存量不回写）。见 `sms_landing_shortlink_plan.md`。
- **短信推广 · 短链列表搜索与排序**：落地短链列表可按匹配/分流/购后发送等筛选，综合搜索含品牌/备注/助教；表头点列服务端排序。见 `sms_landing_shortlink_plan.md` API-SL-01 / SL-T-64b。
- **短信推广 · 新建默认开自动发与未打开补发**：新建落地短链时「购后自动发推广短信」「未打开补发」默认开启（存量短链不回写）。见 `sms_landing_shortlink_plan.md` §2.8.1 / §2.8.2。

### 2026-08-31

- **短信推广 · 加人事后对账**：工作台「任务与结果」可「对账加人」；调企微获客客户列表（官方 97395）按 `customer_channel` 回补漏记加人；命令 `reconcile_sms_landing_wecom_adds`。见 `sms_landing_shortlink_plan.md`。
- **工作台 · 制作台可配版式（DASH-I-33）**：样式面板可改文本正文/横幅、去边框、KPI 列数与区头说明、按月双指标卡；用户可不靠 Agent 自配全IP类布局。见 `bi_dashboard_improvement.md`。
- **工作台 · 全IP大盘 Sheet01 版式对齐**：总览灰底横幅、KPI 双列实色块、近四月数量/金额小卡、月销顶齐、底全宽热力交叉表；种子草稿自动重排。见 `workbench_bi_plan.md` §2.2。
- **工作台 · 全IP数据大盘种子复刻**：按线上四屏升级 `dash_ip_board`——总览 KPI+月销双轴、多维交叉双/三维度 Tab、排行六卡（简称）、订单明细+拆解树薄替；旧草稿自动补丁。见 `workbench_bi_plan.md` §2.2。
- **工作台 · 经营分析磁贴自动避让**：拖移/缩放时重叠组件自动下推，松手垂直收紧；工具栏「整理布局」；新增/粘贴走空位探测。见 `bi_dashboard_authoring.md`。
- **工作台 · 经营分析右栏 Soft TOC（BI-TOC-06）**：字段/样式/分析三 Tab 改为胶囊分段；各 Tab 顶部 Soft 分区芯片可跳转；样式与分析共用 Soft 折叠。见 `bi_toc_ux.md`。
- **工作台 · 经营分析 T5/T6 字段与数据区**：字段芯片齿轮菜单（聚合/累计/数字格式/空值/日期格式）；批量改格式；空值与日期展示接到图表渲染；制作台左栏「预览样例数据」。见 `bi_dashboard_improvement.md`。
- **工作台 · 经营分析样式面板丰富（DASH-I-32）**：样式 Tab 改为折叠分区（标题卡片/配色色板/柱宽圆角/图例对齐/数据标签/坐标轴/提示/数字格式），写入 `style` 并由 `biApplyChartStyle` 落到 ECharts。见 `bi_dashboard_improvement.md`。
- **工作台 · 经营分析制作台 Soft UX**：图表绝对铺满磁贴（消滚动条空带）；字段架去掉说明书腔、分区卡片与底部「更新看数」条；布局条改为浮层。见 `bi_dashboard_authoring.md`。
- **工作台 · 经营分析仪表专项 P2 余项**：度量累计/按年累计；交叉表占比；图级过滤算子 + 预览行数；多选批量粘贴样式；页面设置（水印/下载/记住查询）与页主题/板备注/页尾。见 `bi_dashboard_improvement.md`。
- **工作台 · 经营分析仪表专项 P2 续**：查看数据「格式化/原始」；分析区 TopN（`encode.top_n`）；标题旁状态标（钻/跳/链/独/筛）；重做+自动保存开关已验收登记。见 `bi_dashboard_improvement.md`。
- **工作台 · 经营分析仪表专项（DASH-I P0～P3）**：换表对话框列出本页已用表并同名同型保留字段；数字百分比/前后缀、去重计数、排序；标题链接/备注尾注/卡片样式；预览「手机预览」框与视图锁定；P4 切流清单见 `bi_p4_cutover.md`。
- **工作台 · 咨询交付手机登记**：窄屏搜条 + FilterSheet、抽屉全宽 sticky 提交、主表缩列与行内「登记」；**不做**独立移动页（见 `workbench_mobile_adapt_plan`（`workbench_mobile_adapt_plan.md`） §7.5 / Q7）。
- **工作台 · 移动适配 P0–P2**：壳层 Drawer；订单查找移动筛选 Sheet + chips；账号/预约/L2 列表窄屏叠放；比对与短信编辑桌面优先提示。见 `workbench_mobile_adapt_plan.md`（P3 底 Tab/卡片化按决议不做；P4 待人工 UAT）。
- **工作台 · 移动壳 P0**：≤768px 侧栏改为汉堡 + `WbMobileNavDrawer`（菜单与桌面同构）；`viewport-fit=cover` + `workbench-mobile.css`；见 `workbench_mobile_adapt_plan.md`。
- **工作台 · 经营分析窄屏适配（BI-54）**：制作/探索/Admin 窄屏展示 `WbDesktopOnlyHint`；看板预览 768px 单列 + 骨架首载；`useWorkbenchShell` 断点 768。见 `bi_mobile.md`。
- **工作台 · 经营分析 ToC Soft UI**：子域 token 对齐 `--wb-*`；门户 Soft hero + 首载骨架 + 首访引导；制作台/探索/审计用 `WbPageHeader` + 骨架替代整页遮罩。见 `bi_toc_ux.md` · BI-53。
- **工作台 · 经营分析异步大导出（P3-2）**：明细/交叉表菜单与探索页可提交 `export_tasks`（kind=`bi_detail_export`）；明细分页拉取至 10 万行；完成后在个人中心「导出任务」下载。见 FR-P2-03 · BI-52 · `next_phases_p0_p3.md`。
- **工作台 · 经营分析授权页 Soft UI**：集中授权改为单栏壳层（蓝主色 hero、四级角色卡选中态、表单栅格、权限色标与空态）；修掉误用制作台双栏栅格导致的挤版。见 `/bi/admin/acl` · `bi_permissions.md`。
- **工作台 · 经营分析权限对齐 Quick BI 空间角色**：用户管理预设改为空间查看者 / 分析师 / 开发者 / 管理员四级；集中授权页展示角色导引并可一键填入角色码。见 `bi_permissions.md` · [官方角色权限](https://help.aliyun.com/zh/quick-bi/user-guide/role-permissions) · BI-51。
- **工作台 · 经营分析服务端图表库（P3-1）**：`wb_bi.chart` 可存入/列表/删除；编辑器「存入图表库」「图表库→插入本板」；插入为快照（改库不回写已落板）。见 FR-P2-04 · BI-50 · migration `0101`。
- **工作台 · 经营分析预览 Runtime 抽离（P1-2）**：查询调度/页级筛/级联 DISTINCT 迁入 `useBiDashboardRuntime` + `biDashboardRuntime`；预览页瘦身，编辑态共用纯函数。见 BI-49 · `next_phases_p0_p3.md`。
- **工作台 · 经营分析查询控件级联（薄）**：文本条件可指定父槽；预览子下拉 DISTINCT 按父已选值收窄，父变更清空子选项；树形/条件组仍未做。见 `bi_filter_bar.md` · FR-P2-16 · BI-48。
- **工作台 · 经营分析面板搜索深化**：右侧配置搜索升级为配置索引（字段/样式/高级多区块）；命中后跳 Tab 并滚动高亮对应配置区，支持 Enter 选首条。见 `biInspectorSearch.ts` · BI-47。
- **工作台 · 经营分析编辑器 P1-1 高频 Render 拆分**：KPI / 组合图 / 交叉表 / 明细表 / 查询控件摘要迁入独立 `BiRender*` 组件并由 registry 注册；其余图型仍走 `BiWidgetRender`。见 `bi_editor_architecture.md` · BI-46。
- **工作台 · 经营分析计算字段（受限）**：数据集管理可添加计算度量/维度；表达式仅引用物理列，支持四则与 NULLIF/COALESCE/ABS/ROUND 等；查询引擎编译进 SELECT；DISTINCT 下拉对计算字段拒绝。见 `wb_bi/calc_expr.py` · FR-P3-01 · BI-45。
- **工作台 · 经营分析字段架显示名**：架上优先显示数据表字段 label / encode.alias（不再裸 field_key）；双击芯片可改显示名。见 `biFieldAlias.ts`。
- **工作台 · 经营分析钻取层级**：分析面板可配最多 6 级维度顺序；预览点维值下钻换维并压路径筛选，支持面包屑上钻。见 `biDrill.ts` · [钻取说明](https://help.aliyun.com/zh/quick-bi/user-guide/drilling-filter-interaction-and-hyperlink-1)。
- **工作台 · 经营分析编辑态组件菜单对齐预览**：更新看数后的 Host 与磁贴菜单支持导出 Excel/CSV/PNG、查看 SQL（admin）、查询耗时；与预览页一致。
- **工作台 · 经营分析「新建查询控件」类目对齐 Quick BI**：拖字段快捷加条件、同表/全部/指定图关联、文本 DISTINCT 下拉（`field-values` API）、数值比较筛、记住查询条件。见 `bi_filter_bar.md` · §3.14 · [新建查询控件](https://help.aliyun.com/zh/quick-bi/user-guide/create-a-filter-bar)。
- **工作台 · 经营分析对照官方差异补齐**：切换图型（缺要素提示）、双击改标题、顶栏替换数据集、格式刷、Ctrl+V 粘贴、页级自动刷新；差异清单见 `bi_official_gap.md`。
- **工作台 · 经营分析编辑器三区布局对齐 Quick BI**：左数据集字段、中画布、右字段/样式/高级；顶栏工具栏「添加图表」抽屉 + 页面栅格（行高/间距）。见 `bi_dashboard_authoring.md` · §3.12.2 · [仪表板制作概述](https://help.aliyun.com/zh/quick-bi/user-guide/overview-of-dashboard-creation)。
- **工作台 · 经营分析编辑器结构止血**：落地 `registry.ts`（编辑/预览/探索统一解析组件）；右侧设置拆为 Fields/Style/Analysis 三面板。见 `bi_editor_architecture.md` · `next_phases_p0_p3.md`。
- **工作台 · 经营分析组件库图标升级**：采用 IBM Carbon 统一蓝 SVG（柱/线/饼/雷达等 31 枚）；上传 OSS `products/bi/chart-icons/` 公开引用，本地 `public/bi/chart-icons/` 兜底。脚本 `upload_bi_chart_icons.py`。
- **工作台 · 经营分析查询控件对齐 Quick BI**：预览顶栏支持日期 + 文本维筛（多选可手输）；编辑器可为查询控件添加文本槽；画布磁贴展示条件摘要；URL `qf_*` 可分享。见 `bi_filter_bar.md` · §3.14 · [查询控件概览](https://help.aliyun.com/zh/quick-bi/user-guide/overview-of-the-filter-bar-widget)。
- **工作台 · 经营分析组件库对齐 Quick BI 可视化图表**：按分析意图（趋势/比较/分布/关系/时序）筛选 + 搜索；悬停展示适用场景与维/度量要素；散点/漏斗等归入「散点/关系」。文档拆为 `bi/`（`README.md`） 分册 · §3.13 · [可视化图表概述](https://help.aliyun.com/zh/quick-bi/user-guide/overview-of-visualized-charts)。
- **工作台 · 经营分析仪表板制作对齐 Quick BI 官方**：新建可选数据表；本页替换数据集并清洗脏字段；交叉表行/列/值与明细列数据区；默认收起组件库；编辑态查询条 + 打开自动更新。见 `workbench_bi_plan.md` §3.12 · [仪表板制作概述](https://help.aliyun.com/zh/quick-bi/user-guide/overview-of-dashboard-creation)。
- **工作台 · 经营分析控制面迁入 schema `wb_bi`**：仪表板/ACL/策略/审计等表从 `public.web_siwei_wb_bi_*` 迁入独立 schema 短名；新增 `dataset` / `dataset_override`。见 `workbench_bi_plan.md` §3.11 / §5.2。
- **工作台 · 数据源/数据集对齐 Quick BI 官方**：白名单 schema 浏览挂表、字段维/度量可编辑、列表按关键字/schema 筛选；连接仍由平台配置（无一线口令）。见 §3.11 · [创建并管理数据集](https://help.aliyun.com/zh/quick-bi/user-guide/create-and-manage-datasets)。

### 2026-08-30

- **工作台 · 经营分析按 Quick BI 教程补强现有模块**：联动支持跨字段叠加与「上钻」；预览合并本图私有筛选；查询控件认日期字段；图标签千分位/万；刷新失败保上一帧；预览/编辑可收藏。见 `workbench_bi_plan.md` §3.10 · [交互式分析](https://help.aliyun.com/zh/quick-bi/user-guide/interactive-analysis-overview)。
- **工作台 · 经营分析对标 Quick BI 六件套**：制作台展示产品地图；新增薄版「探索分析」（选表拖字段即时出图/导出）；即席/电子表格/数据大屏仍规划中。见 `workbench_bi_plan.md` §3.9 · [官方概述](https://help.aliyun.com/zh/quick-bi/user-guide/overview-of-data-analysis)。
- **工作台 · 经营分析查看态/编辑态分离 + Tab 控件 + 全宽画布**：预览页标「查看态」、有权限才显示「编辑仪表板」；编辑器可加 Quick BI 式 Tab 控件（增删改标签、移入/移出图）；画布取消 1400px 限宽，新建图默认铺满行宽。见 `workbench_bi_plan.md` E12–E14。
- **工作台 · 经营分析参考图缺口 P0–P3**：图内标签/图例/饼变体/面积堆积；直方图、瀑布、玫瑰、子弹、气泡、旭日、翻牌、水波；KPI 迷你走势与交叉表色块模式。P4（Quick BI 切流/地理/桑基等）仍 Deferred。见 `workbench_bi_plan.md` §4.3.1。
- **工作台 · 数据表→制作全流程**：数据表页可抽样预览；一键「用此表新建看板」；新建接口可绑 `dataset_id`。见 `workbench_bi_plan.md` FR-P3-01 / G21。
- **工作台 · 经营分析时间轴**：编辑器可加「时间轴」（按月节点）；点节点可联动筛选。见 `workbench_bi_plan.md` §4.3 P3。
- **工作台 · 经营分析词云**：编辑器可加「词云」（分类字号按金额）；点词可联动筛选。见 `workbench_bi_plan.md` §4.3 P3。
- **工作台 · 经营分析散点图**：编辑器可加「散点图」（分类 + 双度量 XY）；点可联动筛选；可导出 PNG。见 `workbench_bi_plan.md` §4.3 P3。
- **工作台 · 经营分析雷达图**：编辑器可加「雷达图」（分类作轴）；下方轴标签可点选联动；可导出 PNG。见 `workbench_bi_plan.md` §4.3 P3。
- **工作台 · 经营分析漏斗图**：编辑器可加「漏斗图」（分类阶段×金额）；点阶段可联动筛选；可导出 PNG。见 `workbench_bi_plan.md` §4.3 P3。
- **工作台 · 经营分析色块热力**：编辑器可加「色块热力」（月×分类）；点色块可按行维联动；可导出 PNG。见 `workbench_bi_plan.md` §4.6.9。
- **工作台 · 经营分析仪表图组件**：编辑器可加「仪表图」；目标值为满刻度，可导出 PNG。见 `workbench_bi_plan.md` FR-P2-01。
- **工作台 · 经营分析进度条组件**：编辑器可加「进度条」；可配目标值，点分类可联动筛选。见 `workbench_bi_plan.md` §4.6 / FR-P2-01。
- **工作台 · 经营分析查询审计**：制作台可看查询耗时 P50/P95 与缓存命中；门户列表收藏优先置顶。见 `workbench_bi_plan.md` L-10 / FR-P3-04。
- **工作台 · 经营分析制作台软删/重命名/排序**：自建板可软删；可重命名；列表可按修改时间或标题排序。系统种子板不可删。见 `workbench_bi_plan.md` §7.5。
- **工作台 · 经营分析制作台复制仪表板**：可将已有看板复制为新草稿再改；编辑器可恢复已隐藏组件。见 `workbench_bi_plan.md` API-BI-06b。
- **工作台 · 经营分析门户仅收藏 + 单图 PNG**：门户可筛「仅收藏」；预览柱/线/饼等组件菜单可导出 PNG。见 `workbench_bi_plan.md` FR-P2-03 / 门户。
- **工作台 · 经营分析数据源探活**：制作台左栏「数据源」可看平台已接连接与延迟；不展示口令。制作台「仅我的」按所有者筛选。见 `workbench_bi_plan.md` §3.8 L-02。
- **工作台 · 经营分析导出 Excel**：组件菜单可导出 `.xlsx`（默认）或 CSV（UTF-8 BOM）；同步导出上限仍 5000 行。见 `workbench_bi_plan.md` FR-P2-03。
- **工作台 · 经营分析交叉表联动 + 组件剪贴板**：预览点交叉表行可按行维筛选；编辑器支持「复制到剪贴板 / 粘贴组件」跨板复用配置（非服务端 chart 实体）。见 `workbench_bi_plan.md` FR-P2-02/04。
- **工作台 · 经营分析同环比展示**：分析 Tab 开环比/同比后，KPI 卡显示差值色；折线/组合图增加虚线「上期」系列。见 `workbench_bi_plan.md` FR-P2-05。
- **工作台 · 经营分析查询调度（GAP-07/08）**：预览同屏查询并发上限 4、改筛取消排队中旧请求；编辑器连点「更新看数」会 Abort 上次查询。见 `workbench_bi_plan.md` §4.7。
- **工作台 · 经营分析百分比堆积柱**：堆积图可开「百分比堆积」（合计=100%）；全 IP「01b」金额卡默认占比；旧板自动升级。见 `workbench_bi_plan.md` §4.6.8。
- **工作台 · 经营分析跨仪表板跳转**：分析 Tab 可配「点击后跳转仪表板」；预览点维度会带着当前筛选与日期打开目标板（`jump_dashboard`）。见 `workbench_bi_plan.md` FR-P2-02。
- **工作台 · 经营分析平台构成 2×2（Sheet01b）**：全 IP 大盘新增树图 / 月销堆积（数量·金额）/ 平台趋势折线；平台固定色板。见 `workbench_bi_plan.md` §4.6.8。
- **工作台 · 经营分析自定义日期 + 复制链接**：预览可选绝对日期区间（URL `from`/`to`）；「复制本页链接」带走页签与筛选。见 `workbench_bi_plan.md` C-BI-16。
- **工作台 · 经营分析查询耗时提示（L-06）**：组件标题旁显示耗时/是否缓存；「…」菜单可看「查询耗时」。见 `workbench_bi_plan.md`。
- **工作台 · 经营分析排行六卡（Sheet03）**：全 IP 大盘「03 排行」补齐 IP/商品/同事 × 数量/金额 2×3；旧两卡自动升级；前三名高亮。见 `workbench_bi_plan.md` FR-P2-01。
- **工作台 · 经营分析目标参考线（GAP-13）**：柱/线/组合/条形图可配橙色目标虚线（`style.referenceLines`）；编辑器分析 Tab 填标签与数值。见 `workbench_bi_plan.md` FR-P2-05。
- **工作台 · 经营分析多选联动 + 页签跳转**：同字段可点多个维度做 IN 筛选（URL `f_字段=a|b`）；分析 Tab 可配「点击后跳转页签」；排行榜可点；水印优先显示登录名。见 `workbench_bi_plan.md` FR-P2-02。
- **工作台 · 经营分析图表联动（FR-P2-02）**：预览态 KPI/柱线饼等点击维度会筛同页其它图；URL 同步 `sheet`/`date`/`f_<字段>`；组件可关「接收联动」；刷新失败保留上次图（GAP-03）。见 `workbench_bi_plan.md`。
- **工作台 · 经营分析 UAT 勾选表 + 门户类型筛**：人工签字表 `bi_uat_checklist.md`（V1–V7 / S1–S7）；门户增加仪表板/外链类型筛选与筛选空态。
- **工作台 · 经营分析编辑器对齐主流 BI**：沉浸全屏编辑、快捷键（Ctrl+S/Z/Del）、页签重命名/删除、画布缩放与拖拽栅格、颜色槽拆系列、本图筛选架、时间维按日/周/月、拖入后自动更新。见 `workbench_bi_plan.md` §3.5.3。
- **工作台 · 经营分析 P0–P2 续落地**：可查数据表扩至全域订单 / 直播订单汇总 / 私域直播 / 部门绩效；编辑器新增折线·面积·条形·堆积柱；分析页同环比；制作台版本回滚；管理员可「查看 SQL」。见 `workbench_bi_plan.md` FR-P1-13 / FR-P2-01/05/06。
- **工作台 · 经营分析画布缩放对齐主流**：选中图表后四角+四边拖动手柄放大缩小、标题栏拖移、拖动时 HUD 提示；配置区面板搜索与筛选条「查询向导」；首编引导增加缩放一步。见 `workbench_bi_plan.md` §3.5.3b。
- **工作台 · 经营分析全链路对标（§3.8）**：文档对齐 Quick BI / Power BI / Tableau 等「仓表→数据源→数据集→查询→仪表板→门户」八层；明确本仓 ADS 宽表 + 薄语义 + 薄报告；缺口 L-01～L-11 与 FR-P1-13。见 `workbench_bi_plan.md`。
- **工作台 · 经营分析数据表可选 + 白话 UI**：`GET /bi/datasets/` 目录；编辑器按图切换「数据表」；维度/度量改为分类/数值；Studio→制作台、去 JSON/rev/ACL 黑话；门户/授权页文案普通人可读。见 `workbench_bi_plan.md` §3.7.2b。
- **工作台 · 经营分析建板引导 / 数字格式**：编辑器首访 3 步 tour（加图→配字段→保存发布）+ 顶栏步骤条；样式页数字格式（智能万/强制万/整数/原值）；助手知识库改为侧栏门户/制作台。见 `workbench_bi_plan.md` FR-P1-10。
- **工作台 · 经营分析 BI 自助深化**：样式标题/色、布局疏密、预览水印用户名、查询控件配置、制作台轻量文件夹、编辑态查看数据。见 `workbench_bi_plan.md` §3.7。
- **工作台 · 经营分析 BI 自助编辑（§3.7）**：新建模板/默认图、保存≠发布角标、下线、重新发布、多度量字段架、画布拖缩放、自动保存；目标=BI 人员 GUI 全流程、不依赖 Agent 改表。
- **工作台 · 经营分析对照参考图补交互**：预览按 layout 12 列组件网格；查询控件条 +「本页怎么用」；门户主 CTA「打开全IP数据大盘」；编辑「更新」画布出数；`BiWidgetHost`/`BiWidgetRender` 共用。

### 2026-08-28

- **短信发送 · 刷新回执**：修复阿里云明细常无 BizId 时误报「回执 BizId 与发送记录不匹配」、已送达仍显示「待回执」；QuerySendDetails 须带明文手机号。见 `sms_landing_shortlink_plan.md`。
- **短信推广 · 指定商品 ID 未命中文案**：全域订单查无时主标题不再回落成裸 ID，检索表不展示假「命中」行；预览标明「未在全域订单出现」。
- **集成 · 小红书商品 ID 改用 itemId**：`skuList[].itemId` → ODS/ADS `商品id`；`skuId` 单独成列；CPS `goodsId` 不再入 ADS。见 `integrations/小红书/README.md`（`README.md`）、`25_xhs_item_id_switch.sql`。
- **集成 · 小红书 ODS 全量原文**：订单列表/CPS/售后三表补 `list_raw`/`detail_raw`（对齐小鹅拉数标准）；详情见 `integrations/小红书/README.md`（`README.md`）。
- **商城运营台 · 外渠兑换权益**：`/store/admin/order-redeems` 可查个人中心兑换记录，联动小鹅通 API 做**确认 / 手动开通 / 取消**；见 `storefront_order_redeem_plan.md` §5.1b。

### 2026-08-27

- **商城 · 个人中心订单号开通课程**：外渠（抖音等）订单可在 `/user/profile` 用平台订单号兑换小鹅通开课（绑手机 → `create_task`）；兑换失败「联系客服」弹企微二维码；见 `storefront_order_redeem_plan.md`。
- **商城 · 验证码登录用户改密**：个人中心支持手机/邮箱验证码设置新密码（无需旧密码）；保留旧密码改密路径。

### 2026-08-26

- **短信推广 · 文档对齐（plan §2.8.1 / §2.9.6 / API-SL-10a）**：配置跳过不落任务表；指定商品 ID 回查/检索（花名册 IP→ADS）；验收 SL-T-03a～03c。见 `sms_landing_shortlink_plan.md`。
- **短信推广 · 商品 ID 搜索分词**：粘贴「简称 · 全称」卡片标题可拆词命中；已绑列表即生效，搜索区仅用于再添加。见 plan §2.9.6。
- **短信推广 · 配置跳过不记任务**：平台/商品 ID/无短链/无手机号等闸门跳过只计编排统计，**不写**发送任务表；任务与结果默认也不展示存量「跳过」行。见 plan §2.8.1。
- **短信推广 · 商品 ID 名称检索增强**：按名称/IP 检索时合并花名册与全域订单；已绑定且回查成功的商品参与本地匹配，并提示全域订单中的真实简称。见 plan §2.9.6。
- **短信推广 · 指定商品 ID 点选**：配置台可用订单号/商品名称从 `日报.全域订单` 检索并选中对应 `商品id`（仍可粘贴 ID）；不再从小鹅通商品库选。
- **短信推广 · 小鹅通商品 ID 回填修复**：`日报.全域订单状态更新` 近窗 cast 兼容 `支付时间='--'`；ADS 回填**仅** `xiaoe_tech_order.商品ID`。见 plan §2.9.4 · `integrations/小鹅通/README.md`（`README.md`）。
- **商城 · 常军课程助手开闸**：百炼独立 KB 已建并同步 6 课（`cases_16`）；注册表 `chang_jun`→`live`；黄金问集 + CT-69。工作台须建自动规则（简称「厌学抑郁16大案例」）。见 `course_tutor_agent_plan.md` D10。

### 2026-08-25

- **商城 · 常军课程助手 P2**：Raw 迁入「厌学抑郁16大案例」；注册表 `cases_16` + 人设；清洗 6 课双写 `knowledge/chang_jun/`；仍 `preparing`（待百炼独立 KB）。见 `course_tutor_agent_plan.md` D10。
- **小鹅通其余 Beat 拉数 · 全量入库**：商品 list/detail、用户、推广员、直播 list/overview 统一写入 `list_raw`/`detail_raw`/`overview_raw` + 关键投影（价格/微信 openId/等级/直播状态等）。DDL `sql/ddl/xiaoe/23_xiaoe_ods_api_full.sql`。见 `integrations/小鹅通/README.md`（`README.md`）。
- **小鹅通售后 ODS · 全量入库**：`after_sale.list` 发现 + `after_sale.detail` 写入 `xiaoe_tech_order_refund.detail_raw` 及用户/物流/备注等投影列。见 `integrations/小鹅通/README.md`（`README.md`） · `sql/ddl/xiaoe/22_xiaoe_aftersale_detail_full.sql`。
- **小鹅通订单 ODS · 全量入库**：`xiaoe_tech_order.detail_raw` 存 order.detail 整包；并投影推广员ID / resource_id·spu_id / 支付方式等；缺 `detail_raw` 会补拉。见 `integrations/小鹅通/README.md`（`README.md`） · `sql/ddl/xiaoe/21_xiaoe_order_detail_full.sql`。
- **短信推广 · 小鹅通商品 ID**：订单详情 API 的 `resource_id`/`spu_id` 写入 `xiaoe_tech_order.商品ID`；ADS 回填**仅**该表（不 join 商品库、不采用「小鹅通订单总表」）；配置台「指定商品ID」仅粘贴 + 回查 `日报.全域订单`。映射见 `integrations/小鹅通/README.md`（`README.md`）。
- **短信推广 · 指定商品ID ToC**：绑定区改为卡片（ADS 回查名称/平台/店铺）；W5 拆成「优先规则 / 其余订单走这里」兜底块，去掉晦涩 priority 数字心智。
- **短信推广 · 指定商品ID 绑链**：绑定商品新增 `match_mode=goods_id`（可多 ID）；发信 `resolve` 优先按 ADS `商品id` 命中；投流专用品挂本链号池即可，不在 W5 写商品 ID 规则。见 `sms_landing_shortlink_plan.md`。
- **短信推广 · W5 规则形态**：商品 ID 规则改为「专用品 → 助教池 A/B/C/D」（多选），工作台普通 when 行不再混排商品 ID；ADS 近窗回填微信/抖音/快手/小鹅通/小红书 ODS `商品id` 入 `日报.全域订单`。见 `sms_landing_shortlink_plan.md` §2.9。
- **商城 · 微信登录接口预置**：网站应用审核通过后落地 `/api-data/store/oauth/wechat/*`（与支付宝同表）；`SECRET`+回调域配齐后登录/个人中心去灰。见 `storefront_wechat_oauth_login_plan.md` · `integrations/微信开放平台`（`README.md`）。
- **短信推广 · 订单级动态路由（W5）**：发信冻结 `route_context`；短链可配规则（平台/流量来源/商品 ID/分销）再分助教；公开 assign 返回 `rule_id`；工作台可试跑。见 `sms_landing_shortlink_plan.md` §2.9。
- **抖音订单 ODS 断更修复**：仅将 `密文_买家手机号` 扩为 `TEXT`（encrypt 超 255 整批回滚）；小时 Celery 失败邮件改为去重摘要并对 DirectMail 拒信降级重试。见 `integrations/抖音/README.md`（`README.md`）。
- **工作台 · 短信推广号池按平台分流**：同一商品仍只建一条短链；号池每行可标「接单平台」（空=不限），买家点加助教时按短信归因订单平台过滤后再分流。见 `sms_landing_shortlink_plan.md` §2.6 / SL-T-67。
- **工作台 · 短信推广号库上百人**：助教号库与选入对话框分页；批量粘贴会对照号库（已有链接不重复建）；可按组挂入或复制其他短链号池。见 plan SL-T-68/69。

### 2026-08-24

- **工作台 · 短信推广流量来源闸门**：短链购后发送可「不限 / 仅允许 / 排除」流量来源（对齐 `日报.全域订单.流量来源`）；编排跳过 `skipped_traffic_source`（**2026-08-26 起配置类跳过不落发送任务表**）；任务与结果展示并筛选流量来源。见 `sms_landing_shortlink_plan.md` §2.8.1 / SL-T-66。
- **工作台 · 短信任务与结果性能**：首屏默认近 30 天；KPI 与列表并行加载；发送列表批量关联漏斗；应发未发短链内存索引，缓解超时与默认空表。
- **工作台 · 短信推广运营台**：主模板切 NOTICE；发送页升级为「任务与结果」含应发未发 Tab、首屏 KPI 与单条/批量补发；SL-T-60～63。
- **商城 · 站点图标**：破壳小鸡 LOGO 作 favicon（`/favicon.ico`、48px PNG）；供搜索摘要与浏览器标签展示。`/terms`、`/privacy` 同步修订（生效日 2026-08-24）；覆盖线上课程、第三方支付、课程助手、第三方共享与 Cookie 说明。
- **商城 · 首页首屏性能**：Element Plus 改 `@element-plus/nuxt` 按需加载（主包约 1.34MB → 428KB）；轮播上传自动 WebP 压缩（≤100KB）；首图 `preload` + OSS 展示 WebP；SSR 仅阻塞 banners/精选，渠道与老师 `ClientOnly`；首页 `swr: 60` 降 TTFB。
- **商城 · 退款关课状态补强**：`user_order` 新增 `refunded_at` / `revoke_status` / `revoke_at` / `revoke_detail`；关课走 `purchase.delete` 短延迟重试 + `permission.check` 确认，失败由 `store_course_revoke_retry` 补扫。见 benchmark §6.6 / TB-T-DLV-08…09（`storefront_toc_benchmark_plan.md`）。
- **商城 · 收银台微信支付上线**：`/order/pay/:id` 双通道（Native 出码轮询 / H5 跳转）；WP-03/05/06/09 单测 green；运营台原路退按 `store_payment.channel` 分流。见 `storefront_wechat_pay_plan.md`。

### 2026-08-21

- **商城 · 支付后开课 ToC**：支付结果页/订单详情用四步进度（付款→账号就绪→开通→可上课）+ 小鹅通登录指引 + 企微客服；叙事「您只需付款，注册与开课自动完成」。见 benchmark §7.4（`storefront_toc_benchmark_plan.md`）。
- **商城 · 收银双渠目录规整**：`pay/alipay/` 与 `pay/wechat/` 并列；根目录仅留 `views` / `repo` / 跨渠薄 `gateway`·`refund`，消除支付宝平铺与微信嵌套重叠。见 `pay/README.md`（`README.md`）。
- **商城 · 微信支付 P0 接口落地**：`channel=wechat` prepare（Native/H5/JSAPI 门控）+ `/store/pay/wechat/notify` 验签解密置 payed + 查单/关单接入惰性对账 + 售后按 channel 退款分流；方案与待补齐见 `storefront_wechat_pay_plan.md` §0/§14（当前关联 AppID 为小程序，网页 JSAPI 需服务号）。
- **商城 · 个人中心主流对齐（UX-15）**：订单图标条（待付款/待发货/已发货/售后）、身份卡脱敏、移动 chips、登录态改密、取消收藏/清空足迹；验收 TB-TOC-PROF-01…06。见 benchmark §4.11（`storefront_toc_benchmark_plan.md`）。
- **商城 · 登录/个人中心/收银台主流对齐**：登录+注册共用「其他登录方式」圆标行；个人中心第三方左标列表；收银台支付宝品牌选中卡 + 微信灰显「即将开通」。见 alipay oauth §6（`storefront_alipay_oauth_login_plan.md`） · benchmark UX-03（`storefront_toc_benchmark_plan.md`）。
- **商城 · 微信登录 / 微信支付 SDD**：与支付宝对齐的两份规划文档（同表 OAuth 扩展 · 收银双通道 Native/H5/JSAPI）；枢纽 `integrations/微信开放平台`（`README.md`）。见 `storefront_wechat_oauth_login_plan.md` · `storefront_wechat_pay_plan.md`。
- **集成 · 支付宝 From 蚂蚁全量订阅入库**：开放平台已订阅 19 类消息均落 `支付宝_push`（专用 `evt_*` + Celery）；映射见 `subscribed-messages.md`。
- **集成 · 支付宝推送 URL 对齐**：From 蚂蚁应用网关改为 `POST /api-data/push_from/alipay/api_alipay_push`；全渠推送链接汇总见 `integrations/push_urls.md`（`push_urls.md`）。
- **商城 · 支付宝登录 / 第三方绑定（P0–P1）**：登录页支付宝入口、授权回调关联向导、个人中心绑/解绑；表 `user_info.user_oauth_*`；开放平台 App「思维重塑」`2021006129602982` 已上线（与收款同 App）。见 `storefront_alipay_oauth_login_plan.md`（冷启动 login UAT 待再验）。
- **工作台 · 短信推广**：发送记录默认只看购后推广（排除验证码）；修复购后编排自 8/12 起因时区 aware/naive 比较崩溃导致水位停摆、快手应发漏发。见 `sms_landing_shortlink_plan.md`。
- **商城 · 李伟文课程助手**：人设禁追问、课内讲透与数字忠实；`/course-tutor` 对齐主流交互 P0–P2（复制/停止/换行/建议问/改标题/重试/流式揭示/重生/编辑末问/额度/搜索/反馈；**不做**导出分享）。见 `course_tutor_agent_plan.md`。

### 2026-08-20

- **工作台 · 公开能力页业务流程图**：`/workbench/public` **总览** iframe 为「多源汇入 → 主干加工 → 办事/看板/合作商分叉 + 补录回写」权威图；展台仅 CTA 跳转总览，避免双图重复。见 `UI_DESIGN.md` §5.3。
- **工作台 · 公开能力页 ToC 展台**：非管理员增加能力域环图、分组条形图与场景卡片（结构计数无假业绩）；入场动效尊重 `prefers-reduced-motion`。
- **商城 · 支付成功/开课/吊权链路**：Celery 开通结果不再误用 `_finish`（成功也 KeyError）；吊权与开通共用小鹅 resource 映射；退款 `revoked` 覆盖 pending；支付结果页等开通终态再显「去上课」。见 benchmark §7（`storefront_toc_benchmark_plan.md`）。
- **商城 · 支付/退款硬化**：notify 幂等补漏开课入队；部分退款不标整单 `refunded`；运营台退款金额认请求体；线上课下单 BE 校验已绑手机。见 benchmark §6.6（`storefront_toc_benchmark_plan.md`）。
- **商城 · 注册登录审计 P0–P2**：绑手机可认领「仅手机无消费」壳账号；找回发码统一文案；邮箱验证码 consume + TTL 单源；OTP 新用户 `is_new_user` 设密引导；邮箱重置清登录锁；FE 文案/错误透传/会话 fail-closed。见 benchmark §5.4（`storefront_toc_benchmark_plan.md`）。
- **商城 · 课程老师拟人回复**：去掉人设里的 `**` 示范；system 禁 Markdown；回复后处理剥加粗/标题；气泡仍为纯文本。见 `course_tutor_agent_plan.md`。
- **商城 · 手机 OTP 自动建号**：修复未注册登录 500（`email=''` 撞 `uk_user_email`）；建号改写 `NULL`；邮箱注册同理 `phone=NULL`。见 benchmark §5.4（`storefront_toc_benchmark_plan.md`）。
- **店铺运营 · 与商品管理解耦**：仅 `store_ops_*` 可进 `/store/admin`；工作台 Admin「店铺运营」模块卡 / 预设「店铺客服·履约·全量」授予；侧栏文案同步。见 `workbench_rbac.md` §4、ops §3.3（`storefront_ops_console_plan.md`）。
- **工作台 · 商城运营可直接授予**：Admin 用户/角色模块卡新增「店铺运营」（`store_ops`）；亦可选用预设。见 `workbench_rbac.md` §4。
- **商城运营台 · 本地登录跳转**：环回回落 `:3001`，避免打到商城 404。见 ops §3.3（`storefront_ops_console_plan.md`）。
- **商城运营台 · 首页图片**：主视觉轮播与老师介绍图可在 `/store/admin/home-media` 上传维护；有启用轮播时首页优先展示，否则仍回退精选商品封面。见 ops §11.10（`storefront_ops_console_plan.md`）。
- **商城 · 首页回访加速**：首页 keepalive + 客户端不阻塞导航；recommend/hot 90s 缓存、列表不回传详情 HTML；二次进首页接近瞬时。见 benchmark §8.3（`storefront_toc_benchmark_plan.md`）。
- **工作台 · 课程助手知识上传 P0.5/P1**：下载预填 YAML 模板、复制清洗提示词、分类失败文案、上传后试问引导、已入库文稿列表（API-W15/W16）。见 `course_tutor_agent_plan.md` §7.4.2。
- **商城运营台 · 商品筛选**：IP/简称下拉（商品列表匹配花名册）、关键词含 IP、热卖/精选/小鹅通关联筛选。见 ops §11.6（`storefront_ops_console_plan.md`）。
- **商城 · 联系我们**：帮助中心 `/help#contact` 上线企微客服官方二维码；页脚「企业微信客服 / 联系我们」直达。见 `UI_DESIGN.md`。
- **商城 · 自动开课**：手机号未在小鹅通时先注册再开课；购物/支付结果引导「去上课」到小鹅通并用同手机号登录。见 benchmark §7（`storefront_toc_benchmark_plan.md`）。
- **商城 · 首页老师介绍联动课程讲解**：开通讲解的老师（当前李伟文）主入口进 `/course-tutor?teacher=`，专场为次 CTA。见 `UI_DESIGN.md` §4.3.3。
- **商城 · 首页楼层销量口径**：本周精选按 `日报.全域订单` 小鹅通本周销量；大家在看按全平台累计销量（对齐上架商品名/简称/小鹅 id）。见 benchmark §8.3 F7（`storefront_toc_benchmark_plan.md`）。
- **商城 · 首页老师介绍（UX-14）**：桌面/移动双端定稿布局 I（大图横滑）；陈聪/李伟文/王培霖/常军；图上 OSS `products/teachers/home/*.webp`。见 `UI_DESIGN.md` §4.3.3。
- **商城买家 · 淘宝式购物车/订单/购买（§14 FE）**：购物车失效行与混选拦截、移动端隐藏 tabbar；订单列表实付卡+去支付倒计时/去上课/物流/售后/再买一单与待发货 Tab；结算可改数量与默认最优券；pay-return 认 `out_trade_no`；微信内收银台提示。见 benchmark §14（`storefront_toc_benchmark_plan.md`）。
- **商城运营台 · 售后 P1**：类型 `ticket_type`、`refund_amount`、进度条、超时/配送筛选、内部备注；淘宝式同意退款。见 ops §11.9（`storefront_ops_console_plan.md`）。
- **商城运营台 · 售后/订单一期对齐淘宝京东**：待付款状态码、待发货/已发货 Tab、售后列表订单号+买家、售后中禁发货、退款回库存+小鹅通吊权、批量发货禁止假运单。见 ops §11.8（`storefront_ops_console_plan.md`）。
- **商城 · 售后原路退款前后端打通**：工单详情认领→「原路退款并解决」调支付宝退款；订单/流水 uuid 兼容；运营台 Nuxt 已发 ECS。见 benchmark plan（`storefront_toc_benchmark_plan.md`） §6.6。
- **商城 · 暖底与主色**：页面底改为暖中性 `#faf6f4`，消除渠道置顶冷灰白条；登录/搜索等 primary 按钮强制破壳珊瑚，避免 Element Plus 默认蓝回潮。见 `UI_DESIGN.md`。
- **课程助手 · 术语通俗化**：人设与 system 强制「先白话、后术语」；专业词须紧跟「说白了就是…」类解释，减少金融黑话堆砌。见 `course_tutor_agent_plan.md`。

### 2026-08-19

- **课程讲解 · 历史标题**：新对话首轮用短模型总结侧栏标题（失败则截断问句）；续聊与手改标题不覆盖。见 `course_tutor_agent_plan.md` §0.7 / D8。
- **商城 · UX-13 首页观感落地**：精选轮播置顶、渠道下移 compact、楼层口语副标题、商品卡精选/热卖角标、导购 chips。见 `UI_DESIGN.md` §4.3.2。
- **课程讲解 · 历史会话稳定性**：LLM 失败不再留下空会话；连点历史不串泡；发送失败回滚气泡并还原输入；API-05 回带 `teacher_id` 防串老师；DELETE 204 空 body 不再误判。见 `course_tutor_agent_plan.md` §0.7 / API-05。
- **课程讲解 · 历史会话**：`/course-tutor` 桌面侧栏 / 移动抽屉；列表、还原续聊、新对话、删除；API DELETE/PATCH 会话。见 `course_tutor_agent_plan.md` §0.7。
- **课程助手 · 独立 schema**：业务 8 表迁入 `course_agent`（迁移 0095，对齐 `sms`）。见 plan §3.0。
- **商城支付宝 P0–P2**：交易 notify 验签剔除 `sign_type`；回跳不再误关在途单；关单前 query/close；免登录结果页轮询 30s。见 benchmark plan（`storefront_toc_benchmark_plan.md`） §6。
- **商城 · 店铺渠道**：首页「我们还有这些店铺渠道」；含抖店二维码（OSS）；运营台「引流店铺」可改链接/上传码；顶栏品牌 logo；OSS 按 `brand/logo` 与 `channels/qr/{平台}` 分类。见 `storefront_ops_console_plan.md` §11.7。
- **商城运营台 · 跨端互跳防 404**：未登录不再相对跳 `/workbench/login`（本地会打到商城 :3000）；改走 `NUXT_PUBLIC_WORKBENCH_ORIGIN`（dev `:3001`），环回 host 与地址栏对齐以免 Cookie 丢失。见 `storefront_ops_console_plan.md`。
- **商城运营台 · 商品编辑左编右预**：发布/编辑页对标工作台短信落地短链——白话 intro、四步锚点、右侧实时预览（图文步手机商详）+ 就绪勾选；小白可按 1→4 上架。见 `storefront_ops_console_plan.md` §11.6.6。
- **课程助手 · 李伟文对齐**：展示名统一 **李伟文**；人设进 system（不进课稿 KB）；对话 RAG 改百炼 OpenAPI Retrieve；授权用户多轮命中实调 PASS。见 `course_tutor_agent_plan.md`。
- **商城 · 课程讲解全屏**：顶栏 Tab「课程讲解」→ `/course-tutor`；全幅 IP 海报 + **铺满**半透明对话层；工作台「设置」可上传海报（OSS `products/course_agent/teachers/…`）。见 `PORTRAIT_SPEC.md`。
- **商城 · 手机号登录**：未注册号也会真实发短信验证码；验证通过后自动创建买家账号（随机口令，可后续设密）。见 `STOREFRONT_SCHEME.md` §5.2。
- **课程助手 · 李伟文文稿已清洗入百炼**：Raw 仅 `web/智能体原始稿/李纬文课程逐字稿/`；清洗稿同步百炼 KB。见 `course_tutor_agent_plan.md`。
- **工作台 · 智能体管理**：授权用户 / 订单开通 / 自动规则 / 限流 / 知识上传 / **IP 海报上传**；权限码 `course_agent_acl_read/write`。
- **课程助手 · 多老师隔离与编排修补**：拒答、退款作废、导入并集、对话超时与切老师丢弃进行中回复。

### 2026-08-18

- **工作台 · 短信推广编辑预览**：右侧实时预览铺满当前高度，按「绑定商品 / 号池 / 发送时间 / 落地页 / 成效」展示更完整的配置摘要（KPI、名单、就绪检查）。见 `sms_landing_shortlink_plan.md` §10.2。
- **工作台 · 同事分组同步全域订单**：分销账号「同事分组」保存后立即把 `日报.全域订单` 的分组/次级分组对齐 `抖音订单.同事_分组`（含历史行）；存量回填 `scripts/db/align_quanyu_colleague_group.py`。见 `colleague_group_ads_sync_plan.md`。
- **工程 · `.env` 只放密钥/账号**：JWT/导出 TTL、OSS 前缀、短信验证码 TTL/日限、落地 schema 与短链 host、退款宽限、引导智能体日限/RPM、通知合并窗口、财务定稿批上限、罗盘心跳等改为 `settings.py` 字面量。见 `env-secrets-only.mdc`。

### 2026-08-17

- **工作台 · 短信推广未打开补发**：短链可开「发送后未打开落地页则等待后再发」；可配等待时长与最多再发次数（默认关 / 24 小时 / 1 次）。见 `sms_landing_shortlink_plan.md` §2.8.2。
- **工作台 · 短信推广封面可选**：短链可开关「展示封面图」；仅开启时要求上传且公开落地页出图；换图/清空时自动删除旧 OSS `sms_landing/` 对象。见 `sms_landing_shortlink_plan.md` FR-05。
- **工作台 · 短信推广短链平台闸门**：落地短链可配置购后短信「不限 / 仅允许 / 排除」平台（对齐全域订单平台原文）；编排跳过记 `skipped_platform`。见 `sms_landing_shortlink_plan.md` §2.8.1。
- **工作台 · 短信推广分配规则默认轮询**：新建短链默认 `round_robin`；号池从「单号」扩到多号时自动切到轮询（不再默认权重随机）。
- **工作台 · 短信推广选品去掉排除**：绑定商品仅保留搜索 + IP/平台/店铺纳入筛选。
- **工作台 · 短信推广编辑页锚点滚动**：合并号池与分配规则；一页纵向配置 + sticky 锚点跳转，右侧预览跟随当前区块。
- **集成 · 快手小店订单推送入库**：新增 `POST /api-data/push_from/kuaishou/api_kuaishou_push`（`快手订单_push`）；已按官方消息文档对齐订单状态/新增/地址/费用变更与售后新增·更新（AES `messageSecret`）。见 `integrations/快手/push/index.md`（`index.md`）。
- **集成 · 小红书订单推送入库**：新增 `POST /api-data/push_from/xiaohongshu/api_xiaohongshu_push`（`小红书_push` 总表/`evt_*`/Celery）；对接开放平台应用消息推送验签与 `{"test":true}` 探测。见 `integrations/小红书/push/index.md`（`index.md`）、`push_data_spec.md` §2.6。

### 2026-08-14

- **工作台 · 分销账号申请文案澄清**：按钮改为「一键申请绑定到我」；明确仅登录本人、不能代他人换绑；页内三步条/弹窗/RAG/tour 同步。见 `account_oa_approval_plan.md`。
- **工作台 · 分销账号变更申请视觉引导**：页内「查询→确认→申请」三步条；无结果时一键按钮灰色；历史/成功页彩色状态标签；el-tour 升为 `account_v2`；RAG/capability 同步「先搜后申」。见 `account_oa_approval_plan.md`。
- **数仓 · 企微 schema 治理二期**：引导智能体企微消息落 `企业微信_push.evt_guide_agent_text`（可走统一 `push_from`）；员工/部门表 `wecome_*` rename 为 `wecom_employee` / `wecom_department`。见 `wecom_bank_schema_governance_plan.md` §7.2。
- **数仓 · schema 切流漏网补丁**：现网清零「企微与农行」函数引用（含支付宝 bank seed / 全域刷新旁路 / quick_bi）；对外收款 HTTP 补 AEAD 第二层；工作台姓名源与认领 JOIN 对齐 `企业微信`。见 `wecom_bank_schema_governance_plan.md`。
- **数仓 · 企微 / 银行 schema 拆分完成**：宽表与推送落 `企业微信` / `企业微信_push`；对公收款 schema rename 为 `其他银行收款`；ADS/认领相关 SQL 已切流；OA 推送以 push 总表为准（ORM 双写默认关）。见 `wecom_bank_schema_governance_plan.md`。
- **数仓 · 直播订单汇总补快手**：`refresh_直播订单汇总` / `sql/archive/stopped/直播数据.sql` 按抖音同口径纳入快手公域（`带货人视频号=账号` + 直播流量 + 时间窗）；`/me` 直播 tab 与结算快照随 ADS 带上。见 `me_live_orders_plan.md`。
- **工作台 · 分销账号一键审批增强**：一键按钮常显；新 Tab「历史申请记录」；企微历史 OA 最长 365 天回填入申请单；引导/tour 强化「先搜索再申请」。见 `account_oa_approval_plan.md`。
- **工作台 · 分销账号一键企微审批（P0 收尾）**：OA-03/21 全绿；RBAC §5.4 / 引导知识库 / capability map 改为「一键申请（截图降级）」；ECS 部署脚本 `deploy_account_oa_ecs.py`。见 `account_oa_approval_plan.md`。
- **工作台 · 分销账号一键企微审批（P0）**：查询有结果后可「一键申请绑定到我」；`oa_template` / `oa_apply` / `oa_detail`；对照真实模板控件；通过后**不**自动写维表。见 `account_oa_approval_plan.md`。
- **工作台 · 结算快照「有变更」误标修复**：生成期指纹改为落盘 round-trip 后再哈希；并对 `2026-07` V7 回填标签（全员误「有变更」→ 约半数「与上版一致」）。见 `order_settlement_snapshot_plan.md` T21a。

### 2026-08-12

- **工作台 · 系统公告体验**：弹窗加宽；正文图片可点击全屏预览；管理列表中文状态色标 +「生效中」+ 更新时间，便于区分新旧与当前是否在投。见 `announcement_enterprise_gap_plan.md` UX-IMG / UX-LIST。
- **工作台 · 功能引导助手 · 知识库自动同步**：`python manage.py sync_guide_agent_kb [--commit]` 经百炼 OpenAPI 上传 `knowledge/*.md`（无需改工作台 OSS）。见 `aliyun_bailian_llm.md` §3.2、GA-27。
- **工作台 · 功能引导助手 · 防冲突四件套**：能力表优先短答闸（改密/结算等跳过 LLM 瞎编）；黄金问集 ≥30 离线门禁；发版须导出知识+测全绿+覆盖上传百炼。见 `workbench_guide_agent_plan.md` GA-24～26。
- **工作台 · 个人中心文案**：TOC「经营数据」改为「个人订单」；「我的文件」三路来源；引导助手知识库 07–09（含纠正「不支持改密」）。见 `me_personal_files_plan.md`、`workbench_guide_agent_plan.md`。
- **工作台 · 功能引导助手 · 按钮去重 + 多轮评估**：同 scene 重复「去订单认领/页」合并为规范双入口；预发多轮可用性剧本见 plan GA-UAT-02。
- **工作台 · 功能引导助手 · 知识库补齐**：导出包新增认领/歧义说明与分场景 howto；对话按问句注入检索片段（缺单强制附操作说明），操作正文不再只靠 `constants`/`tools`。见 `workbench_guide_agent_plan.md` GA-15、`aliyun_bailian_llm.md` §3（需覆盖上传 05/06）。
- **工作台 · 功能引导助手（P0–P2）**：右下角浮球；三段式浮层；百炼对话 + **function calling**（打开页面/重放引导/列功能）+ 知识库 RAG + 记忆库；可选企微收消息。总闸 `SIWEICHONGSU_GUIDE_AGENT_ENABLED`。见 `workbench_guide_agent_plan.md`、`aliyun_bailian_llm.md`。
- **运维 · 短信发送审计（任务记录+消耗统计）**：工作台发送记录页拆「短信记录 / 消耗统计」；明细对齐控制台送达与报告时间、链接点击；日汇总条数/金额估算（`sms_send_log`×单价）。见 `sms_landing_shortlink_plan.md` SL-T-58。
- **运维 · 短信发送记录 ↔ 阿里云对齐**：工作台「送达结果」列（与控制台发送成功/失败一致）；Beat 每 5 分钟自动 `QuerySendDetails` 刷新 pending；试发 `run_aliyun_sms_send.py --promo --write-log`。见 `sms_landing_shortlink_plan.md` §5.6。
- **运维 · 短信落地 · 公开页 TOC 多端**：`s.siweichongsu.com/{code}` 三步激活条 + 双栏布局（桌面 sticky TOC / 移动横滑）；单 CTA 与 assign 埋点不变；工作台预览同步。见 `sms_landing_shortlink_plan.md` §10.1。
- **运维 · 短信落地 · 助教成效统计**：按助教/短链看 CTA 与加人（编辑页「号池成效」、号库跨链汇总）；事件与日表冗余 `assistant_id`；加人率口径统一为加人÷CTA。见 `sms_landing_shortlink_plan.md` SL-T-56/57。
- **运维 · 短信落地 · 助教号细粒度审计**：配置保存写短链级 + 每变更号级审计（权重/启停/增删）；审计页可按助教名过滤。见 `sms_landing_shortlink_plan.md` SL-T-55。
- **工作台 · 提醒文案 · 通知对象**：支持「仅销售 / 业务圈定 / 指定同事」；指定同事多选联动工作台账号；侧栏展示摘要。见 `workbench_notify_hub_plan.md` NH-12/13。
- 短信落地：`s.siweichongsu.com` nginx 切到 Django 公开页（修商城 404）；SendSms 参数 `${product_name}`+`${code}`；选品为花名册纳入筛选。见 `sms_landing_shortlink_plan.md`。
- **工作台 · 结算快照指纹比对列**：内容指纹仅比对订单状态、商品金额/数量、直播类列、特殊情况列；可用 `recompute_order_snapshot_fingerprints --settlement-month YYYY-MM --commit` 回填标签。见 `order_settlement_snapshot_plan.md` T21a。

### 2026-08-11

- **运维 · 短信落地 · W4 硬化**：overview 含加人成功/加人率；PATCH 改主键不丢次键；OTP 发送记录强制掩码；企微 `friend_request` 事件失败可重试；缺 match 行时 resolve 回退。见 `sms_landing_shortlink_plan.md` §15 SL-T-49～53。
- **运维 · 短信落地 · W4 多商品 + 加人成功**：一短链可绑多个匹配键（`sms.sms_landing_match`）；CTA assign 注入 `customer_channel`；企微获客 `friend_request` 回调归因写入 `add_success`；工作台漏斗展示加人。见 `sms_landing_shortlink_plan.md`。
- **工作台 · 短信发送记录 · 手机号全量展示**：列表/详情/CSV 展示完整手机号（`sms.sms_send_log.phone`）；OTP 验证码仍脱敏。见 `sms_landing_shortlink_plan.md` §5.6。
- **工作台 · 短信推广 · 整页编辑与花名册选品**：新建/编辑为独立页（顶栏模块 Tab + 左表单/右预览）；绑定商品目录同源花名册「商品名称与简称」（表格+IP/平台/店铺筛选，不手填）；新建默认延迟 5 分钟。见 `sms_landing_shortlink_plan.md` §10.2。
- **工作台 · 短信推广独立导航与权限**：侧栏新建「短信推广」（落地短链 / 审计 / 发送记录）；权限码 `sms_promo_read` / `sms_promo_write`，与「小鹅通权益开通」解耦；Admin 可单独授权。见 `sms_landing_shortlink_plan.md`、`workbench_rbac.md`。
- **运维 · 短信落地 · 购后推广编排（W2.7）**：水位 `sms_send_watermark` 初始化为上线时刻、不扫历史；Celery Beat `sms_promo_orchestrator_tick` 捞 `日报.全域订单` 新增有手机号订单，命中短链后发推广短信并写 `sms_send_log`；支持 `run_sms_promo_orchestrator` dry-run。见 `sms_landing_shortlink_plan.md` §2.8 / §5.6。
- **运维 · 短信 · OTP 入发送记录**：工作台绑手机/登录等验证码发送成败写入 `sms.sms_send_log`（`sms_type=otp`，快照掩码验证码）；与推广 TemplateCode 强制隔离（SL-T-12 / SL-T-30）。见 `sms_landing_shortlink_plan.md` §5.6、`aliyun_sms.md`。
- **运维 · 短信落地 · 发送记录（物料）**：短信推广「发送记录」；`sms.sms_send_log` 记发送/回执双状态、内容快照、计费条数；支持刷新回执（QuerySendDetails）、失败单条重试、CSV 导出与短链打开/CTA 漏斗。见 `sms_landing_shortlink_plan.md` §5.6 / §10.4。
- **运维 · 短信落地 · 独立 schema**：业务表在 PostgreSQL schema `sms`（`settings.SMS_SCHEMA`）；与 `public` / 咨询域隔离；后续发送表同 schema。见 `sms_landing_shortlink_plan.md` §5.0。
- **运维 · 短信落地 · 推广发送时间**：短链可配「尽快 / 每日时段 / 每日定点」与延迟；窗外延后，编排遵从该窗。见 `sms_landing_shortlink_plan.md` §2.8.1。
- **运维 · 短信落地 · 配置审计页**：短信推广「落地短链审计」；支持按动作/操作者/短码/商品键/日期筛选，详情含字段级前后对比与完整 JSON。见 `sms_landing_shortlink_plan.md` §10.3。
- **运维 · 短信落地短链 · 号池效率（P0/P1）**：批量粘贴 / 复制号池；助教号库与助教组多选挂入；页内「落地短链 / 助教号库 / 助教组」三 Tab。见 `sms_landing_shortlink_plan.md` §2.7。
- **运维 · 短信落地短链 · 多号分流**：同一商品短链可挂多个企微获客号，支持加权/轮询/粘性/优先级等 `route_mode`；公开页 CTA 先 `assign` 再跳转。见 `sms_landing_shortlink_plan.md`。
- **运维 · 短信落地短链（自建）**：公开域 `s.siweichongsu.com/{code}` 挤压页（点击跳转企微获客）；工作台按商品名/简称分配企微链；PV/CTA 事件与日汇总可统计。见 `sms_landing_shortlink_plan.md`。

### 2026-08-10

- **商城 · 买家账号对齐 ToC（P0–P2）**：手机 OTP 登录/注册/短信找回；改密吊销会话（token `pv`）；失败锁定；Cookie 双提交 CSRF（`sf_csrf`）。见 `storefront_toc_benchmark_plan.md` §5.4、`STOREFRONT_SCHEME.md` §5。
- **工作台 · 登录页适配手机号登录**：账号表单内「密码登录 / 手机号登录」同级分段 Tab；说明条 + 验证码行内获取；页脚链路收敛。见 `UI_DESIGN.md` §5.8。
- **商城 · 短信绑手机已落地**：`POST store/user/send_phone_code` / `bind_phone`（OTP purpose=`store_bind`，与工作台隔离）；个人中心去绑定、线上课结算拦截、订单 `need_phone` 可绑后重试开通。见 `storefront_toc_benchmark_plan.md` §7.2、`aliyun_sms_plan.md`。
- **工作台 · 短信登录生产开通**：ECS 补全签名「广州市思维重塑文化科技」+ 模板 `SMS_333355524`；清理手机号重复绑定并加唯一索引；企微空号写入跳过已被占用号码。试发/生产发码已对 `173****8673`、`189****6197` 通过。见 `aliyun_sms_plan.md`。
- **工程 · 公开更新日志仓**：新增 [`LaEirt/pk-changelog`](https://github.com/LaEirt/pk-changelog)，与根 `README`「更新动态」全文同步；脚本 `scripts/sync_pk_changelog.py`。

### 2026-08-08

- **工作台 · 通知中台**：提醒文案改为纯中文编辑（无 `{{…}}`）；月份/笔数系统拼接；另含保存 diff、歧义合并、免打扰、企微 textcard、发送记录与再次提醒冷却。见 `workbench_notify_hub_plan.md`。
- **工作台 · 企业式结算触达（§16）**：落盘后提醒查看（不推附件）；站内必达 + 企微尽力；按人/可降噪/可熔断；每人×通道审计（Q44）。见 `order_settlement_snapshot_plan.md` §16。
- **数仓 · 全域订单售后标签/退款闭环已上线**：`classify` + ODS/ADS；历史 **QR-01=0**；日批 DQ（Beat 07:30，非零邮件 `QUANYU_REFUND_DQ_TO`）。见 `quanyu_order_refund_status_plan.md`。
- **工作台 · 用户管理搜索姓名 + 表内排序**：`q` 覆盖 `first_name`（列表与角色页批量加人）；表头支持 ID/用户名/姓名/邮箱/状态/最后登录服务端排序。见 `workbench_admin_users_plan.md` §5.1。
- **数仓 · ORDER_CLAIM 迁出小鹅通 schema**：全量函数 `SEARCH_PATH=业务表`；辅助视图改为 `业务表.同事表` / `业务表.对内歧义订单`，并 `DROP` 旧 `小鹅通.*` 同名视图；企微歧义同意可写 `企业内账号id`。见 `业务表.ORDER_CLAIM.sql`、`wecom_unclaimed_decouple_plan.md` G3。
- **工作台 · 结算快照生成撤回**：已发布批可撤回（软删个人盘系统/总包 + 清批真源 → `withdrawn`）；与「备份已清理」同义、列表只显示「已撤回」；详情「更多 → 撤回本批」；UAT 清场见 plan §15。见 `order_settlement_snapshot_plan.md` Q43 / OS-24*。

### 2026-08-07

- **工作台 · 财务定稿抗量 P0–P2**：上传分批（≤50）+ 同草稿 append；确认改 Celery 异步（202 + 轮询）；部分成功可重试失败文件；单文件/批/草稿硬上限。见 `order_settlement_snapshot_plan.md` OS-23*。
- **工作台 · 导出审计列补齐**：系统管理「导出审计」展示创建者 **姓名 / 用户名 / 手机**（`scope=all`）；§5 登记另存为 API-08。见 `workbench_async_export_plan.md` EX-19。
- **工作台 · 结算企微通知改邮箱解析**：不再依赖企微 binding；用 `auth_user.email`（`@fakeer.ltd`）调 `get_userid_by_email` 再发应用消息。见 `order_settlement_snapshot_plan.md` T20。
- **工作台 · 结算快照 Q42 已落地**：重生仍全员落盘；片级 content_status；内容指纹用规范化 CSV（非 xlsx 字节）；默认仅通知变更/新增。见 `order_settlement_snapshot_plan.md` Q42 / T21。
- **工作台 · 结算财务 Group 名对齐**：默认认 `财务group`（不再误用/误建空组「财务」）；可用 `ORDER_SNAPSHOT_FINANCE_GROUP_NAME` 覆盖。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 订单认领银行收款必填**：平台=`银行收款` 时提交/导入须同时有有效「同事」与「商品名称」（列表提交与批量导入预览同步拦截）。见 `wecom_unclaimed_decouple_plan.md` T5 / WU-08·09。
- **工作台 · 结算生成记录防误导**：批真源清理后列表显示「成功 · 备份已清理」，详情不可再补发/定向投递。见 `order_settlement_snapshot_plan.md` OS-21。
- **工作台 · 结算与「我的订单」交互一致性**：个人中心 Tip 指向「我的文件 → 我的订单/月结算」；直播去掉「财务结算用」误导；定向投递禁止写入财务定稿；Admin 夹/标签显示为「总包」；批真源清理后清空 manifest，缺失真源返回 `ARTIFACT_MISSING`。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 结算快照 UAT 断连通知**：站内公告 + 企微默认关闭（`ORDER_SNAPSHOT_NOTIFY_ENABLED`）；可跑全链路分发演示；正式开通知设 env=`1`。见 `order_settlement_snapshot_plan.md` Q36。
- **工作台 · 我的文件 ToC 下一波**：文件夹树可折叠展开（记忆展开态）；列表多选批量下载 / 移入回收站 / 还原 / 彻底删除。见 `me_personal_files_plan.md` §7.2。
- **工作台 · 我的文件 ToC 体验**：拖拽上传、空态行动、类型图标/来源标签、可读体量与时间、紧凑工具栏与配额卡、搜索防抖。见 `me_personal_files_plan.md` §7.2。
- **工作台 · 我的文件回收站可见性**：软删「结算/订单」等夹内文件后，回收站根可直接看到；嵌套软删夹挂到回收站树根；还原文件夹连带还原子树文件。见 `me_personal_files_plan.md` PF-07b。
- **工作台 · 财务定稿备查去重**：确认分发时若接收人就是操作者，不再二次写入备查，避免「我的文件」同目录出现 `文件(2)`。见 `order_settlement_snapshot_plan.md` Q26 / OS-14d。
- **工作台 · 财务定稿 / 定向选人改前端拼音**：一次拉用户列表 + `usePinyinSelectFilter`；定稿未匹配行改为搜索指派。见 `order_settlement_snapshot_plan.md` API-02e。
- **工作台 · 财务定稿上传对齐对公/比对**：管理页改为 `el-upload` 拖拽多选 + 上传中遮罩；仍走 multipart API-08。见 `order_settlement_snapshot_plan.md` Q24。
- **工作台 · 发给指定同事支持其他用户**：详情页可切「本批同事 / 其他用户」；其他用户按姓名/拼音/邮箱/编号搜索，可发给任意活跃用户（不排除管理员）。见 `order_settlement_snapshot_plan.md` API-02e。
- **工作台 · 发给指定同事再简化**：姓名联想（本批唯一已注册同事）、行级「选并带出同事」、按勾选自动跟建议文件夹、文件筛选；≤3 文件确认降为一行。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 结算快照详情整页**：批详情由侧栏改为整页展开；「指定投递」改为三步「发给指定同事」；毛玻璃分层（`--wb-glass-*`）。见 `order_settlement_snapshot_plan.md` FR-17。
- **工作台 · 结算批可取消生成**：排队中/生成中可取消（API-02d）；Worker 协作中止；管理页列表与详情有入口。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 结算预览 ZIP 改仅本地**：`build_package` 不再上传 `order_snapshots/preview/`；落 `EXPORT_STORAGE_ROOT/order_snapshot_previews/`（24h）；管理页「预览并下载」自动拉流，刷新后可「重新下载」。见 `order_settlement_snapshot_plan.md` API-00a / FR-01b。
- **工作台 · 结算快照审计修补**：水位查询改用 `transaction.atomic` 隔离失败 SQL（修复 stale 警示失效）；定向 dry_run 全失败时前端不再误确认；财务/系统预览 ZIP 可读 blob 错误文案。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 结算快照定向投递 + 财务定稿预览**：管理页批详情可勾选真源文件投到指定用户（系统/Admin/财务定稿）；财务定稿 staging 可下载预览 ZIP（不落员工盘）。见 `order_settlement_snapshot_plan.md` Q40/Q41。
- **工作台 · 结算快照批级真源 + 分发**：生成先写 `order_snapshots/batches/{id}/v{n}/`（含未注册片），再按注册投递个人夹；管理页「补投递未注册」从真源分发（不重切 ADS）。见 `order_settlement_snapshot_plan.md` Q39/Q38。

### 2026-08-06

- **工作台 · 结算预览升级为完整 ZIP**：`build_package` 生成与正式批同目录结构的包，上传工作台 OSS（或本地回退），鉴权下载；**不写个人盘、不发通知**。见 `order_settlement_snapshot_plan.md` API-00a。
- **工作台 · 结算快照审计修补**：同月 PENDING/RUNNING 互斥；财务 staging 24h 过期与写盘失败回退；schema_drift 列差；水位扩到认领/填报；比对选盘捷径与 tip 单源。见 `order_settlement_snapshot_plan.md`。
- **工作台 · 结算快照验收收口**：OS 自动化用例全绿（重生/补写/超限/drift/stale/通知/另存）；数据比对选盘增加「我的订单 / 最近结算月 / Admin 总包」捷径。见 `order_settlement_snapshot_plan.md`、`data_compare_plan.md` §14。
- **工作台 · 数据比对「从我的文件选盘」**：A/B 槽位可切本机上传或我的文件（面包屑+文件卡片，禁裸下拉）；表头不一致时禁用比对并列出差列。见 `data_compare_plan.md` §14。
- **工作台 · 订单结算快照落地**：系统批（`日报.直播订单汇总` → 财务盘 `Admin/V*` + 员工 `系统/V*`）+ 财务定稿预校验确认分发；管理页 `/admin/order_snapshots`；下载任务可另存「我保存的下载文件」。见 `order_settlement_snapshot_plan.md`。
- **商城 · 支付宝收银台（W3）代码落地**：`prepare` / 异步 `notify` / `pay_status`；伪支付下线（410）；买家端 `/order/pay/[id]` 与 `/order/pay-return`；生产收款仍待支付宝产品签约审核。见 `storefront_toc_benchmark_plan.md` §6。
- **Celery · 微信订单 realtime 锁跳过降噪**：`wechat_order_realtime` 单飞 + 过期丢弃积压任务；FakerOrder merge 短重试；小时告警邮件不再把 `LOCK_SKIP:*` 当硬失败刷屏（仍入库可查）。

### 2026-08-05

- **工作台 · 个人中心「我的文件」落地**：多级文件夹、1GB/20MB 配额进度条、STS/multipart 上传、软删回收站 30 天、闲置 365 天延长；入口 `/me?tab=files`（导出任务与账户安全之间）。见 `me_personal_files_plan.md`。
- **商城运营台 · 课程选小鹅通商品名**：商品编辑「小鹅通 ID」改为可搜索下拉（名称→自动填 `resource_id`）；选项与选中态展示封面 / 类型 / 分组 / 价格 / 简介；`GET store/admin/products/xiaoe_options/` 读维表并关联小鹅通详情。见 `storefront_toc_benchmark_plan.md` §8.4 / API-G6。
- **商城 · 管理端↔买家对齐整理**：详情图集消费运营台 `images[]`；文档统一商详网格/≤5MB/API-G2=`goods_detail_text`；对照表见 ops §11.6.8。`tags` 暂缓。
- **商城 · 商详图进 OSS + 运营台网格编辑**：详情 HTML 内小鹅通 CDN 迁自有桶并改引用；编辑页对标抖店「商详图片」网格（拖拽/上传/从主图填入/高级 HTML + 手机预览）。见 ops §11.6.7、`aliyun_oss.md`。
- **商城运营台 · 编辑页对齐抖店图文**：顶部分区 Tab；主图多槽位；「从主图填入」详情；右侧手机预览；类型履约 tip。不做 AI/视频/多规格 SKU。见 ops §11.6.6。
- **商城运营台 · 商品管理二轮对齐**：空态 CTA、标题进编辑、复制 ID、类型筛、销量列、`?tab=`、分页规格、更多菜单；编辑页面包屑 / 未保存离开 / 缺封面确认。见 ops §11.6.5。
- **商城运营台 · 商品编辑整页对标**：去掉侧栏 Drawer；发布/编辑走 `/store/admin/products/new` 与 `/products/:id`（分区锚点 + 底栏保存）；列表仍含出售中 Tab / 批量上下架。见 `storefront_ops_console_plan.md` §11.6。
- **商城 OSS · 商品图公开读已开通**：关闭「阻止公共访问」+ 桶策略 `products/*` 匿名只读；上传无对象 ACL；试传 `--check-public` 匿名 GET 200。见 `aliyun_oss.md`。
- **商城运营台 · UI/UX 对标抖店/微信小店**：分组侧栏、待办角标、中文状态 Tag、筛选卡、可点 KPI、统一页头；见 `storefront_ops_console_plan.md` §11.5。
- **商城 · 工程余项落地**：开通 T6 去重；软库存 `product_id` 双写；运营台订单「重试开通」；商品图 CDN→OSS 迁移脚本；FE 验收 TB-T-FE-01/03。见 `storefront_toc_benchmark_plan.md`。
- **OSS 已开通**：双桶试传 put/delete 通过；`aliyun_oss.md` / INDEX 标已开通；商城 `storefront_public_url` 内网 Endpoint 自动回退外网域名。见 `aliyun_oss.md`。
- **侧栏/顶栏刷新丢栏位**：工作台权限集改为 permissions∪capabilities，hydrate 后清过期 capabilities；商城会话 `sessionValidated` + 分类加载失败可重试。见工作台 `workbenchNavAccess` / 商城 `stores/user`。
- **商城 · 非支付/短信能力落地**：运营台商品 CRUD + OSS 上传；支付成功入队小鹅通开通 + 订单「去上课」；搜索联想与 `/category/[name]`；支付宝/短信仍**审核中**。见 `storefront_toc_benchmark_plan.md`。
- **商城 · W1 商品本地化落地**：`user_info.storefront_product` DDL + 小鹅通第一批快照 seed（234 条）；列表/详情/热门/推荐改读本地；精选标记替代写死「视频课」；下单 `delivery_type` 服务端聚合。见同上 §8。
- **工作台 · 阿里云 OSS 接入**：工作台桶 `siweichongsu-workbench`（**杭州**，与 ECS 同地域可走内网）与商城桶（北京）分桶分地域；导出 + 公告图走工作台桶；导出保留 **14 日**。见 `aliyun_oss.md`。
- **商城 · ToC UX 落地（W2 部分）**：IP 老师宫格改末字圆形头像（禁歧义功能图标）；移动底部 tabbar、详情页购买 CTA 层级纠正、首页轮播可点、空态统一、清理「我的课程」虚假文案、页脚/帮助客服渠道可配置；支付宝支付与短信标为**审核中**（生产切流待通过）。见同上 benchmark plan。
- **工作台 · 阿里云短信接入**：复用思维重塑 RAM 经 Dysmsapi；登录态绑手机 + **游客手机号验证码登录**（须先绑定）；登录页 / 个人中心 UI。见 `aliyun_sms_plan.md`。
- **商城 · ToC 对标上线方案（规划中）**：主流电商差异点（功能/UI）、支付宝收银台（page.pay/wap.pay + notify）、支付成功自动开通小鹅通课程 + 「去上课」引导、商品从小鹅通 ODS 切本地 `storefront_product` + 运营台商家自录；秒杀/拼团/砍价明确不做。见同上 benchmark plan。
- **商城 · 文档与代码对齐**：全站 SSR 已落地（买家交易页 + `/store/admin`）；P1.5 独立能力与运营台 P0–P2 标「代码齐 · 待预发 UAT」；测试基线 Vitest 26 / Playwright 24；`web/vue-storefront/` 已从仓库移除，相关引用清理。见 `web/nuxt-siwei-storefront/IMPROVEMENTS.md` §10。
- **规范 · 拉数控制面 R5 落地**：抖店/微信/快手/企微深窗 DLQ；`common.retry`（含 5xx/超时）接入主 HTTP；plan 标已上线。见 `api_pull_control_plane_rollout_plan.md`。
- **规范 · 拉数控制面 R1–R4 已接入**：微信/抖店/小鹅/快手/小红书/螳螂/微伴/企微主 `run_*` 经 `jobs/common/pull_wrap.run_controlled` 写 `api_data.pull_*`；replay CLI 已扩登记。
- **规范 · 拉数控制面试点通过并推广**：支付宝为 `api_data.pull_*` + `jobs/common` **参考实现**；全 `JOBS_INGEST_PACKAGES` 波次见同上 plan。
- **文档 · `.cursor/project` 按域收紧**：`API_CONTRACT_BACKFILL` → `workbench/platform/`；支付宝 SDD → `integration/alipay/`；Flask 完结 plan → `integration/_archive/`；SQL 评估报告 → `sql/eval_reports/`；精简 `INDEX.md`，补 `storefront/README.md`。
- **集成 · 支付宝退款总表键与平台店铺**：`merge_refund_order_total` 售后单号改为 `refund_{商户退款请求号}`（空则流水号）；未入全域时平台/店铺兜底为「银行收款/支付宝」（经营码）或「支付宝/{数据来源}」。
- **集成 · Flask→Django 迁移标已完结**：推送/OAuth/Token 与内部运营 Web 均归档至 `web/归档/flask/`；根 `flask/` 仅 README；工作台无 Flask 依赖。见 `flask_push_to_django_migration_plan.md`。
- **数仓 · 赠课退款规则与开通同源**：`refresh_refund_candidate_gift` 改读 `dim_giftcourse_rule`；开通排除权威为 `dim_exclude_course`。见 `xiaoe_delivery_improvement_plan.md`。
- **集成 · 支付宝切换收尾对账**：农行历史单一次性回补 ADS（`sql/ddl/alipay/53_backfill_ads_orders_from_bank.sql`，数据来源=`银行回补`）；重刷 `日报.全域订单(2024-12-01, today)`；经营码支路与全域金额对齐（孤儿清零）；运维脚本 `scripts/local/run_alipay_cutover_remediation.py`。

### 2026-08-04

- **集成 · 支付宝对公上传停用 + 认领单写**：对公填报不再上传/同步 `企微与农行.支付宝`；ORDER_CLAIM / 实时 sync 只回写 `"支付宝"."支付宝订单"`；农行种子默认关闭。
- **集成 · 退款总表支付宝源切换**：`日报.merge_refund_order_total` 改为读 `"支付宝".alipay_data_bill_accountlog_query`（`交易退款`）；售后单号现为 `refund_{商户退款请求号}`（见 08-05）；清理旧键防双计。
- **集成 · 支付宝 ETL 收入防抹零**：窗内仅有退款流水时回挂全量 sell；UPSERT 不用 0 覆盖已有收入/退款。例：`2026071623001434161446222509` 已恢复 6980。
- **集成 · 支付宝交易状态「成功（有退款）」**：`update_user_id_status` / ETL 在 sell 成功且退款额>0 时写入新状态；全域订单映射为「已完成(部分退款)」并带出退款金额。见 `小鹅通.update_user_id_status.sql`。
- **集成 · 支付宝删除 trade.query 表与遗留列**：`DROP` `alipay_trade_query`（及旧名）；`支付宝订单` 去掉「平台交易状态/买家账号/资金渠道json」。见 `sql/ddl/alipay/46_drop_alipay_trade_query.sql`。
- **集成 · 支付宝 enrichment 回填**：从 `企微与农行.支付宝` 全量补空「同事/姓名/联系方式/产品」（脚本 `sql/ddl/alipay/52_backfill_enrichment_from_bank.sql`）。
- **集成 · 支付宝退役 trade.query**：同步代码与 Beat 已移除；表/列删除见上条。见 `integrations/支付宝/`（`README.md`）。
- **集成 · 支付宝订单模型收敛**：废弃 `"支付宝订单认领"`；同事/姓名/联系方式/产品/直播标题并入 `"支付宝订单"`；ETL 不覆盖 enrichment；全域订单 / ORDER_CLAIM / seed 已对齐。见 `integrations/支付宝/`（`README.md`）。
- **工作台 · 订单认领顶栏导出对齐**：认领 / 企微填报共用 `WorkbenchExportDropdown`（导出本页即时下载、导出全部异步任务）；企微新增 kind `unclaimed_order.wecom_product_fill`。见 `wecom_unclaimed_decouple_plan.md`。
- **工作台 · 订单认领首访引导同步企微解耦**：`el-tour` 升为 `unclaimed_v2`（已看过旧引导的用户会再看一次）；覆盖顶栏「订单认领 / 企微填报」、筛选、编辑提交与帮助重放。见 `workbench_toc_ux_evolution_plan.md`。

### 2026-08-03

- **工作台 · 企微与订单认领解耦**：企微不再写入 `订单认领汇总`；认领页 Topbar「企微填报」交互对齐认领台（仅同事不可改），直写 ODS。见 `wecom_unclaimed_decouple_plan.md`。
- **工作台 · 未验证登录引导**：密码正确但未邮箱验证时，提示改为可行动说明，并提供「去注册页完成邮箱验证」直达验证码步骤。
- **工作台 · 注册邮箱输入预检**：填写邮箱时 debounce/失焦调用 `POST /api-data/auth/register/check-email`，已占用当场行内提示；未激活可继续并提示将重发验证码。
- **工作台 · 同邮箱禁止无限注册**：同一 `@fakeer.ltd` 邮箱若已有激活账号则拒绝；未激活则复用该行重发验证码，不再新建第二号（WW-BE-12）。见 `wework_oauth_login_plan.md`。
- **工作台 · 登录 P2**：多账号选号会话写入 sessionStorage，硬刷新不丢选号；清理失效 `redirectToWebLogin` / SSO 展示函数等死代码。
- **工作台 · 登录排查修复**：真 handoff 才恢复企微等待态；改用邮箱/关绑定会清空残留；`/me` 绑定 intent 不泄漏；Chrome 加载企微 JSSDK 不再误判 Webview。
- **工作台 · 登录默认**：首屏改为邮箱密码；角标切「企业微信登录」进入页内面板（扫码续接/选账号仍回企微态）。
- **工作台 · 登录/注册 ToC 交互**：共享 `AuthShell`；字段顶对齐 label + 失焦行内错误；注册两步引导 + 确认密码/强度。见 `UI_DESIGN.md` §5.8 / §5.12。
- **工作台 · 注册页**：新增二次确认密码（不一致不可提交）。见 `Register.vue` / `validateRegisterPasswords`。
- **工作台 · 企微登录 P2**：`/me` 绑定对齐登录——页内面板 callback 优先、自适应绑定导语，「在桌面端打开」仅 handoff 兜底。见 `wework_oauth_login_plan.md` §11.6。- **工作台 · 企微登录 P1**：页内面板按桌面端登录态切换「一键确认 / 扫码」文案；登录主路径仅 `code` 直兑，不再预开 handoff；「在桌面端打开」教育仅兜底。见 `wework_oauth_login_plan.md` §11.6。
- **工作台 · 企微登录主路径更正**：整页 `wwlogin` 在装桌面端时会唤起企微内打开工作台、Chrome 不回跳；默认改回页内登录面板（可快速登录/扫码，`code` 留在浏览器）。见 `wework_oauth_login_plan.md` §11.3。
- **集成 · 支付宝调度**：三 ODS（accountlog / sell / trade_query）改为**每小时**错开刷新；`"支付宝".etl_alipay_order_from_ods` 挂入 `siwei_query_auto_run_slow`（整点）。见 `alipay_account_log_sync_plan.md`。
- **工作台 · 未激活邮箱注册死胡同修复**：未验证账号可在注册页用新密码重发验证码；找回密码对未激活明确报错并引导注册页（不再假成功）。见 `wework_oauth_login_plan.md` WW-BE-10/11。
- **工作台 · 企微扫码同步态可追踪**：BE `wework_auth milestone=` + FE Console `[wework_login]`，串联 state/exchange/handoff/poll 排查卡在「正在同步登录状态」。见 `wework_oauth_login_plan.md` §8.1。
- **集成 · 支付宝按拉数规范全面重设**：`jobs/common` + `api_data.pull_*`；ODS 按 API 命名；新建 ADS `"支付宝订单"` + enrichment `"支付宝订单认领"`。见 `integrations/支付宝/`（`README.md`）。
- **规范 · API 三件套企业级补强**：`api_pull_spec.md`（水位/DLQ/SLI/限流/PII）；`push_data_spec.md` §7；新建 `workbench_api_spec.md`（trace/幂等/版本）。
- **规范 · API 拉数统一约定**：沉淀拉数 `jobs/` 分层与 skip/fail（已被上一子弹吸收增强）。
- **集成 · 支付宝统一收单交易查询落库**：`alipay.trade.query` → `"支付宝"."交易查询"`。见 `integrations/支付宝/api/trade-query.md`（`trade-query.md`）。

### 2026-07-31

- **集成 · 支付宝 ODS/DWD 分层**：`账务明细` 退回纯 ODS；新建 ETL `支付宝订单`（交易号）/ `支付宝退款`（流水号）；拉数后自动 ETL。见 `integrations/支付宝/`（`README.md`）。
- **集成 · 支付宝账务明细扩列 + 归档回填**：（已被上一层分层取代；归档 enrichment 进订单表。）
- **工程 · 第三方集成目录归拢**：平台备忘 / 接口目录 / notebook 统一迁入 `integrations/`（`README.md`）（无根目录兼容层）；拉数仍 `jobs/`、推送仍 `push_data/`。
- **集成 · 支付宝 From 蚂蚁消息回调**：应用网关 `POST /api-data/push_from/alipay/api_alipay_push` → `支付宝_push`；URL 汇总 `integrations/push_urls.md`（`push_urls.md`）；接口目录见 `integrations/支付宝/api/index.md`（`index.md`）。
- **集成 · 支付宝账务明细 OpenAPI 拉数**：`alipay.data.bill.accountlog.query` → `"支付宝"."账务明细"`；目录同上 + `alipay_account_log_sync_plan.md`。
- **工作台 · 订单认领筛选全量自动搜索**：平台/店铺/同事/时间/订单号等条件变更后 debounce 自动刷新；仍可点「搜索」立即查询。见 `unclaimed_order` + UI_DESIGN §5.6.5。
- **工作台 · 默认权限页首访引导扩覆盖**：公域/私域直播填报、订单认领、歧义订单、分销账号均挂 `el-tour`（独立 pageKey，可跳过/帮助重放）；与 Hub 一并覆盖默认权限可达场景；**非默认包（绩效考核）不下挂**。见 `workbench_toc_ux_evolution_plan.md` UX-17。
- **工作台 ToC 体验演进 · P0 第一批**：核心列表页（绩效目标 / 咨询交付 / 订单查询 / 个人中心订单）首载改骨架屏、刷新走局部遮罩；原生 `alert()` 清零，统一 ElMessage/ElMessageBox 反馈；新增通用 `WbEmptyState` / `WbPageHeader` 组件与 `useFirstLoadSkeleton`。方案与验收见 `workbench_toc_ux_evolution_plan.md`（UX-01～04 green）；设计规范见 `UI_DESIGN.md`（§2.2 ToB×ToC 决策、§5.9–5.14 新模式板块）。
- **工作台 ToC 体验演进 · P0 第二批 + P1/P2 全量（plan 已完结）**：空态/页头全站铺开（`el-empty` 清零）；**Ctrl+K 命令面板**（能力地图单源 + 权限过滤 + 拼音检索 + 最近访问）+ 顶栏位置指示 + `?` 快捷键速查；首访 `el-tour` 引导（可跳过/可重放、公告互斥）+ Hub 时段问候/新手清单；KPI 数值滚动 + 字段级 `?` 帮助（8 落点）；**暗色模式**（顶栏 light/dark/system 三态切换、echarts 联动、正文对比度 ≥4.5:1 测试锁定）；轻量筛选即时化（下拉/开关 debounce 自动查询，重查询保留按钮）。UX-01～16 全部 green（FE vitest 684/687，3 例失败为咨询域存量另案）。

### 2026-07-30

- **对公转账退款 · 双档导出**：列表页「导出本页 / 导出全部」；全部走异步 `corporate_receipt.refund_transfer`（权限同对公收款查看）。见 `workbench_async_export_plan.md`。
- **绩效预测 EOM · 全链路优化**：剩余量按 `forecast_date > as_of` 计防双计；run-rate 地板 + 校准只作用剩余防 Outlook 贴 MTD；S1 改 WMAPE 且 collapse 只看冻结时质量位；Commit 窗口 D2–D3 + 新增 `backfill_commit.py` 播种历史展望；看板已结束月分列 S1（预测准度）与 S2（达成缺口）。见 `perf_forecast_eom_accuracy_plan.md`。
- **绩效预测 EOM · P1**：只读 API `outlook_versions` / `eom_accuracy`；看板展示 Commit/Rolling、策略缺口与贴 MTD 质量提示；FVA CLI。
- **绩效预测 EOM · P0**：Official=`Actual_MTD+Remaininĝ`；默认写 `predict.perf_forecast_snapshot`；CLI `diff_forecast_snapshots` / `score_eom_outlook`。

### 2026-07-29

- **工作台 · 咨询预约日对话框场次卡**：展示完整订单号，并补手机号 / 商品名 / 非 1「本场次数」；对话框宽 760。见 `consult_appointment_plan.md` §6.4.1d。
- **工作台 · 咨询导出对齐列表**：已预约导出补「本场次数」与状态中文；主表全量导出退款状态中文；操作记录「有效/无效」；合并历史「迁入流水条数」。见 `consult_delivery_plan.md` EXP-ALIGN。
- **工作台 · 咨询预约日对话框**：安排新咨询改为三步分区（找/选/安排）；2×2 搜单 + 短搜索钮；未选单不展示确认区。见 `consult_appointment_plan.md` §6.4.1d。
- **工作台 · 咨询交付合并审计导出**：操作记录 / 补录滞后 / 次数变更的次数列导出为 Excel numeric（float），半次交付（0.5）与列表 `delivery_records` 对齐。见 `consult_delivery_plan.md` LAG-07。

### 2026-07-28

- **工作台 · 咨询交付补录滞后合计**：`backfill_delta_sum` 不再 `::int` 四舍五入，半次交付（如 0.5）与展开明细对齐。见 `consult_delivery_plan.md` LAG-06。
- **集成 · Flask 推送入口归档**：星橙/小红书 OAuth/小鹅 Token 三入口迁至 `web/归档/flask/`（只读）；`flask/` 仅余 `siweichongsu_web`。平台回调/密钥签收仍待 Ops。见 `flask_push_to_django_migration_plan.md`。

### 2026-07-27

- **工作台 · 歧义历史下单时间清洗**：`业务表.歧义订单_历史.下单时间` 收敛为 `timestamp(0)`（ISO/`YYYYMMDD` 转换，脏值置空）；去掉 `try_timestamp0`；`ORDER_CLAIM` / 对内歧义订单直接读类型列。DDL：`sql/ddl/api_data/ambiguous_order_history_timestamp_fix_ddl.sql`。
- **工作台 · 订单认领导入放宽同事**：批量导入仅「订单号」必填；同事与其它明细列一样，有列且有值才更新（空不覆盖）。
- **工作台 · 订单认领列类型收敛**：`业务表.订单认领汇总` 的 `下单时间`/`最近一次更新时间`→`timestamp(0)`，`商品金额`→`numeric(18,2)`，`特殊情况`→`text`；认领 API 去掉 `::varchar`/`::timestamp` 过滤转换。DDL：`sql/ddl/api_data/unclaimed_order_column_types_ddl.sql`。
- **工作台 · 订单认领导入预览**：解析后以状态预览表替代「已忽略」提示（将导入 / 不在花名册）。
- **工作台 · 订单认领操作人**：`业务表.订单认领汇总` 新增 `操作人`；bulk/import/admin_clear 写入当前登录用户；列表与导出展示操作人与最近更新时间。DDL：`sql/ddl/api_data/unclaimed_order_operator_ddl.sql`。
- **工作台 · 订单认领导入可选列**：批量导入在「订单号」外支持同事/商品名称/用户昵称/买家手机号/直播标题/特殊情况；有列且有值才更新。
- **工作台 · 订单认领去重入口**：移除认领页「歧义订单」遗留页签及 `unclaimed_orders/ambiguous-search/`；歧义流程统一侧栏 `/ambiguous_order`。见 `ambiguous_order_plan.md`。
- **工作台 · 下线游客账号**：库内已无 guest 用户/组；移除写 API `wb_guest` 闸门与登录页/顶栏游客公告；登录/注册/Admin 建用户拒绝历史游客用户名。见 `workbench_rbac.md` §9。
- **工作台 · 个人订单平台/店铺多选**：经营数据「我的订单」筛选支持平台、店铺多选（拼音）；API 逗号分隔精确匹配。见 `me_personal_orders_plan.md` T16/T19。
- **工作台 · 账号安全 P1–P3**：已登录改密锁定/脱敏绑定邮箱；改密后 JWT `pwh` 使全部会话失效；近 5 次密码不可复用；密码强度提示；退出登录独立区块。见 `password_security.py` / `UserPasswordSecurity`。
- **工作台 · 登录/改密主流对齐**：登录「忘记密码」同卡整屏切换；个人中心/顶栏改密默认旧密码，「忘记旧密码？」切邮箱验证；共用密码规则。见 `passwordAuth.ts` / `LoginAccountForm` / `WorkbenchPasswordChangeForm`。
- **工作台 · 个人中心改密**：与登录页一致，支持邮箱验证码重置（仍可选旧密码）；顶栏「修改密码」共用同一表单。见 `WorkbenchPasswordChangeForm.vue`。
- **工作台 · 公告 ToC-A**：顶栏未读角标、全部已读、面板内 Drawer 读正文、相对时间与类型 Tab；`inbox_read_at` + `mark_read`/`mark_all_read`。见 `announcement_enterprise_gap_plan.md` §13.5。
- **工作台 · 公告 ToC 侧规格**：对照主流消息中心，补全差距矩阵 G-TOC-01～24 与 TOC-A/B/C 分层（同 plan §13.5～§13.7）。
- **工作台 · 顶栏公告面板**：右上角「公告」与「下载任务」同簇；点击弹出生效公告摘要（角标红底白字）；修复 inbox 误按 `max_impressions` 过滤导致「已弹过就看不到」。见同 plan §13.4。
- **工作台 · 咨询交付反写预约**：交付登记默认记入预约日历（无同日候选时 `deliver_reverse`）；撤销/以交付为准与预约台账同步；见 `consult_appointment_plan.md` §3.10 D5。
- **运维 · 5～7 月交付回写预约**：已将 2026-05～07 未关联活跃交付 **2023** 条反写为已完成预约（`scripts/db/backfill_appointments_from_delivery.py`）。

### 2026-07-24

- **工作台 · 直播订单快捷筛选**：明细默认「本月至今」，快捷按钮顺序为本月 / 上月 / 近 7 天 / 近 30 天；见 `me_live_orders_plan.md` T12。
- **工作台 · 表格 CSS 竞态修复**：数据填报（直播填报/认领/歧义）样式进主包并加页面根前缀；对公收款命名空间化易串页的 `.section-card`/表格类；直播填报人员多选共用拼音缓存。
- **工作台 · 直播填报人员多选**：公域/私域主播、助播等角色改为多选（拼音/首字母），落库仍 `/` 拼接；见 `stream_data_reporting_plan.md` §2.4。
- **工作台 · 直播订单管理员结算**：`wb_admin` 可切「全部明细」（`scope=all`）并「导出全部」异步下载；与「切换查看对象」并存。见 `me_live_orders_plan.md` T21/T22。
- **工作台 · 个人中心图表下钻引导**：经营数据与直播订单共用「可下钻」提示条与反馈文案，交互风格统一。见 `mePageCopy.analyticsDrill`。
- **工作台 · 直播订单刷新日历**：默认结算上月（+本月至今）；场次池随订单窗推导为 N-3～order_end，不再挂到今天。见 `me_live_orders_plan.md` T2/T14/T16。
- **工作台 · 直播订单回放窗**：私域「直播（回放）」仅挂订单月起往前 **N-3** 自然月内开播场次；更早不计回放出单。见 `me_live_orders_plan.md` T16。
- **工作台 · 下线演示页**：侧栏与路由不再挂「UI 风格选型」「项目进度演示」；源码归档至 `web/nuxt-siwei-workbench/archive/demo/`（不再注册 URL）。
- **工作台 · 直播订单缺失引导**：空态与明细区引导用户前往「直播填报」补录场次班底（`/stream_data`）。见 `me_live_orders_plan.md` T18。
- **工作台 · 直播订单回填起点**：自 `web.直播数据总表` 最早开播月（现网 2024-10）分段刷入 `日报.直播订单汇总`；场次池随订单窗前推 N-3 月。见 `me_live_orders_plan.md` T16/T17。
- **工作台 · 个人中心 TOC BI**：经营数据与直播订单支持图表下钻筛选、「同步时间到明细」、KPI 环比、本页导出；直播补状态/主播/场次维度与 analytics 缓存；概览窗/明细窗双标签。见 `me_live_orders_plan.md` / `me_personal_orders_plan.md`。
- **工作台 · 直播订单回填**：`日报.直播订单汇总` 已分段刷近 12 月（约 12.7 万行）；场次池录播抽样通过；`/me` 角色子 tab 查询硬化。见 `me_live_orders_plan.md`。
- **工作台 · 个人中心 · 直播订单 UI**：对齐 Soft UI / 表格 L1（`WbPagerBar`、`table-wrap`、KPI 与分销一致、角色 segment、空态）；TOC slider 仅 `transform` 动效。见 `me_live_orders_plan.md`。
- **工作台 · 个人中心 · 直播订单**：旁路表 `日报.直播订单汇总` + 每日 09:00 刷新；`/me` 新增「直播订单」tab（按角色粗略匹配），替代月汇总拆表与企微分发。见 `me_live_orders_plan.md`。
- **工作台 · 咨询交付 · MERG-DEL 正式启用**：UAT 通过后 `web_consult.consult_case_merge_history.migrated_delivery_ids` 已加列；合并自动迁子单交付流水、解绑按 id 写回。见 `consult_delivery_plan.md` §3.10.1a。
- **工作台 · 咨询交付 · MERG-OPS / MERG-DEL-07**：合并清空子单运营列并迁入主单（退款留子单）；`delivery_migrate_enabled` 对齐预览与确认文案。见同 plan §3.10 / §8.9.1。

### 2026-07-22

- **工作台 · 咨询交付**：禁止「咨询师咨询次数」写 `Name+0`/`+0`；有交付后名单不含未交付占位；提供清理脚本 `cleanup_consultant_count_plus_zero.py`。见 `consult_delivery_plan.md`。
- **工作台 · 咨询交付**：多咨询师分配列更名为「咨询师分配咨询总次数」，并新增「当前订单咨询师单价」（金额÷分配次数，保存/重算默认补全）。见 `consult_delivery_plan.md` §3.12。
- **工作台 · 咨询交付**：主表新增「咨询师保护期内」（ETL：下单日是否落在心驿站合作开始后 180 天）；支持筛选与排序。见 `consult_delivery_plan.md` §5.1。
- **工作台 · 交付咨询师设定**：心驿站 / 销售助理映射 / 花名册三表支持「导出本页 / 导出全部」（CSV、Excel）；按当前搜索与筛选拉数。见 `consult_delivery_plan.md` §3.6。

### 2026-07-22

- **工作台 · 公告图片粘贴**：管理端正文支持 Ctrl+V / 拖拽 / 选文件上传（`POST …/upload_image/`，同源 media 读取）。
- **工作台 · 公告触达 500 修复**：`USE_TZ=False` 下 `impressions` 调用 `timezone.localdate()` 抛错；改为 `service_local_date()`（兼容朴素/感知时间）。

### 2026-07-21

- **工作台 · 公告主流补齐**：正文 TipTap 富文本（色/图/链）+ bleach 受限 `color`；用户侧「公告中心」`/announcements` + 顶栏铃铛（`GET …/inbox/`）。见 `announcement_enterprise_gap_plan.md` 主流 ToB 补齐。
- **工作台 · 公告预览同构**：新建/编辑右侧预览与消费端共用 `workbench-announcement-shell.css`，五种 placement（含 CTA/倒计时/ack）与线上一致。
- **工作台 · 系统公告适配**：修复定向投放因 nav 解析回落 `home/home` 导致的失效；`announcementNav` / §10 与现网菜单对齐；Host 包 `ClientOnly`。见 `announcement_modal_plan.md` §9.2。
- **规则整理**：同类型薄 `.mdc` 并入域主文件（门面→`agents-doc-router`；文案→`nuxt-code-style`；FE 路径→`frontend-apps`；运维+Celery→`django-ops`）。
- **工作台 · 用户文案**：去掉面向 AI/工程的界面说明（如助理解析顺序、GENERATED/ADS 等）；禁令见 `nuxt-code-style.mdc` §用户可见文案。
- **工作台 · el-table 固定列串色**：行/列着色改为不透明底 + `--wb-table-fixed-cell-bg`；含固定列时外层不再 `overflow-x:auto`（交给表内滚动）。影响咨询设定/交付、预约、绩效、对公退款、花名册、导出任务等。
- **咨询设定 · 合作期**：心驿站咨询师 / 咨询师花名册新增「合作开始时间」「合作结束时间」「合作状态」（默认 `1999-01-01` / `2099-01-01` / `合作中`）；设定页可编辑；迁移 `0054`。
- **日报金额列 numeric**：`全域订单`/`月初留档`/`退款订单总表`/`撤销退款总表`/`王培林与张敬轩ip` 的退款/应付金额 → `numeric(18,2)`；依赖视图自动重建；个人中心订单列表直读 numeric。
- **咨询交付 · 用户类型**：新增「咨询评估」；原「引流品首次转化」更名为「咨询评估转化」（存量行需跑 DB 更名 SQL）。
- **工作台 · 个人中心经营数据（IA-B+CH-A）**：`/me` 合并为「经营数据」综合体（KPI + ECharts + 分销账号 + 订单）；图表可筛时间窗，并按「订单量/金额」切换分类度量。
- **工作台 · 个人订单可视化**：`/me`「我的订单」TOC 概览新增本月成单趋势、平台/状态分布、同事|IP 归属构成（Soft UI）。
- **工作台 · 咨询交付**：`{统计日起}前交付次数` 改为订单级合计纯数字（不再按咨询师 `A+N` 拆分）；区间交付列仍按咨询师拆分。
- **工作台 · 个人订单**：归属匹配改为 `同事 = 姓名 OR ip = 姓名`；管理员代查支持手输姓名、订单表展示 `ip`（老师做 IP 可查）。
- **商城体验补齐**：顶栏/页脚售后入口；订单列表「申请售后」；个人中心领券/收藏/足迹；售后选已付款订单；工作台侧栏「商城运营」；SF-T01/T04 规则单测。
- **商城运营后台 P0–P2**：`/store/admin/*`（售后状态机、订单发货、看板、库存/运费/券、导出与批量发货）+ `/api-data/store/admin/`；工作台 JWT + `store_ops_*` RBAC。
- **商城全站 SSR**：去掉交易页长期 `ssr: false`；买家端与运营台统一 Nuxt SSR（`IMPROVEMENTS` §10.6）。
- **商城动效系统**：`UI_DESIGN.md` §3.3.1 定稿主流 C 端转化向动效；全局 `motion.css` + duration/ease token；顶栏滚动阴影、角标脉冲、CTA 按压、交易页入场统一。
- **商城 P1.5 独立能力**：规格落地（多地址、软库存、运费、售后工单、访客车、满减券、订单邮件、收藏足迹）；真实支付/短信/微信登录/快递轨迹仍排除。见 `IMPROVEMENTS.md` §7.1 与 `.cursor/project/storefront/storefront_solo_capabilities_plan.md`。
- **商城商品主数据切源**：storefront 商品读写统一走破壳有范DB `小鹅通.xiaoe_product_*`（不再读 `破壳有范shop.product_info` 副本）；用户/购物车/订单仍在 `shop` 库。

### 2026-07-20

- **咨询交付 · 补录滞后筛选**：新增交付日期、咨询师筛选；咨询师/操作人统一为 `el-select`（选项 `delivery_audit_options`）；合并历史/操作记录/次数变更的操作人同步改为下拉。
- **咨询交付 · 补录滞后汇总**：交付合并 & 历史新增「补录滞后」Tab；按 `created_time − consult_deliver_date ≥ 60 天`（可调）从 `consult_delivery_counts` 按订单汇总（含 **案例ID**）；导出按各表当前筛选时间（四表时间口径不同，不再共用单一日期）。
- **咨询交付主表**：废弃并 DROP `consult_order.是否对接`；新增 `{统计日起}前交付次数` 列；已交付渐变改为 `(已交付+退款)/咨询次数`；筛选「累计已交付」更名为 **已交付次数**，并新增 **咨询次数 / 剩余交付次数** 数值比较筛选。

### 2026-07-16

- **全课程简称平台/店铺兜底修复**：`日报.全域订单状态更新` 按 `btrim(商品名称)` 回填空平台/店铺（不再因尾空格双行漏补）；已跑历史回填合并空格重复行。
- **公开架构页能力说明刷新**：`workbenchCapabilityMap.json` v2（咨询交付、数据接入、个人中心订单/导出/企微、合作商开放接口等）；`regen_architecture_from_map.py` 同步 public/full HTML。
- **P0–P1 Ops 闭合**：架构页匿名 `architecture/full` → **403**；异步导出 `EXPORT_STORAGE_ROOT`；Nuxt **G4**（dist 归档 + 关灰度 Cookie）；罗盘 agent zip + nginx WS；星橙 DDL；全域订单 P1 列裁剪（timing **−24.6%**，G-05 ✅）。
- **操作日志 payload jsonb**：`web.web_operation_log.request_payload` 由 TEXT 改为 JSONB（存量安全迁移）；管理端 API 仍返回截断 JSON 字符串。
- **冗余/错误清理**：修 `hasDefaultReportDataPackage` 未导入、歧义订单 `permSet` 未定义；删除百度同步「冲突文件」；去掉分页常量重复 re-export；相关 vitest 已绿。
- **CI ruff 门禁修复**：修 ECS 脚本 `try` 缩进 / `legacy_ssh_tuple` 导入与 `pwd` 笔误；整理 import 与未使用变量；本地 `python -m ruff check .` 已通过。

### 2026-07-15

- **仓库门面规则**：根 `README.md`「更新动态」须与业务同批 commit/push（现并入 `agents-doc-router.mdc` §B）。
- **工程规范落地**：工作台交付 / 预约 FE 拆分（`ConsultOrderDrawers`、预约 Filter·Pending·Scheduled·Dialog）；`ENGINEERING_GUIDE` 增补 §5 契约硬门禁；根目录 CI（`.github/workflows/ci.yml`）。
- **咨询预约契约**：`api/consult/types.ts` 补齐预约请求/响应命名类型，与 `consult_appointment_plan` §5 对齐。
- **个人中心订单**、**分销账号**、**异步导出**等近期能力见下方 commit 系列（`个人中心订单` / `分销账号更新` / `异步导出与任务中心` / `咨询1.0～1.02`）。
