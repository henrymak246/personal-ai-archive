# AI-WRITABLE: 历史经验与教训

> 追加格式：`## YYYY-MM-DD 标题`，正文含【背景】【教训】【复用建议】三段。
> 新记录追加到文件末尾，禁止删改已有条目。

## 2026-10-20 搭建跨AI个人记忆档案库（personal-ai-archive）

【背景】从零搭建 GitHub 个人档案库，要求全平台 AI 可读、可回写、带版本保护。全程经 GitHub REST API + git credential 已存令牌完成，零手动操作。

【教训】Git Bash 里 curl -d 直接传含中文的 JSON 会因编码问题被 API 拒收（HTTP 400 Problems parsing JSON）；API 首次调用偶发失败时重试即可，但必须先打印原始响应体再判断。

【复用建议】调 GitHub API 统一用 Python urllib（JSON 强制 UTF-8）；写 Contents API 前必须先 GET 获取文件 sha；任何写入后回读 raw 链接验证。

## 2026-10-21 国产备份软件 SAP HANA backint 集成机制反推与备份/还原实测

【背景】在客户 HANA 2.0 测试机上实测三种备份方式(全备/差异/增量)与三种还原方式(恢复至指定备份、时间点还原 PITR、恢复至最新)。备份软件为国产黑方(ubackup),文档缺失,机制全靠 SSH+hdbsql 实测反推,踩坑多轮后跑通并交付报告。

【教训】①backint 插件固定读默认参数文件(/usr/sap/saphana_backup_DB_<库>_opbackint_param.txt 用于备份、saphana_recovery_<库>_opbackint_param.txt 用于恢复),BACKUP/RECOVER 语句里 USING BACKINT 括号内的路径只决定备份对象命名,不决定配置来源;②参数文件必须放在 /usr/sap/<SID>/SYS/global/hdb/backint/DB_<库>/ 下(否则 110091),不带括号的 USING BACKINT 是语法错;③恢复语法以 nameserver trace 实证为准:`RECOVER DATABASE FOR <库> UNTIL TIMESTAMP '...' CLEAR LOG USING CATALOG BACKINT`,执行前必须先 ALTER SYSTEM STOP DATABASE;④手工 hdbsql 发起的备份不注册备份软件控制台的 job,USING CATALOG BACKINT 目录选不中,会静默回退选控制台注册的最新链——恢复"成功"但数据源不是你的备份,靠探针表才识破;恢复手工备份只能走 `RECOVER DATA ... USING BACKINT('<参数文件basename>')`;⑤恢复依赖本地暂存目录(如 /hanabak/{data,cache}),缺失时报 "File not found in OSVI cache";⑥备份对象按 parent-guid lineage 组织在介质服务器,恢复参数文件的 parent-guids 必须包含备份所在 lineage,自编 lineage 会导致备份"成功"但无处可查;⑦单次全量恢复的实测性能:备份约 8.6GB/min,恢复 dedup 重组段仅 ~2.5GB/min、非重组段可达 60GB/min。

【复用建议】与备份软件(尤其国产)集成 HANA 前先做两件事:看 nameserver 的 executed_statements trace 拿实测语法,看 backint 插件日志(backint.log)反推对象命名与目录注册机制。正式备份/恢复一律从备份软件控制台发起,保证 job 注册与目录一致。任何恢复测试都用"探针表+标记行"(在每类备份之间插一行,恢复后按行集判定还原点),不要只看恢复命令返回成功。

## 2026-10-21 SAP 老系统报表授权图定案:OCR 误读教训 + 角色分配替换语义事故与 CDPOS 恢复法

【背景】客户(广药)ECC 老结构系统 DEV/QAS 双环境做 18 人权限维护。业务用微信发来一张"取消/单独授权 ZMMR001/2/3 报表权限"的截图,按图执行时发现"一直搞不定"。排查发现:OCR 把截图噪声读成了一个不存在的授权项(ZSDCXSTZ),据此在 DEV 误建角色并分配;而该老系统的角色分配 BAPI 是全量替换语义,把目标用户原有 7 个角色全部顶掉,随后的用户比较又把其参数文件(UST04)重建到只剩 1 个档案。

【教训】①微信截图 OCR 必须两次读数交叉验证,凡读出的"多余项"要怀疑是噪声;拿不准就请用户补发清晰图或原表,不要按模糊图直接动手。②老系统(老式 AGR 结构)的 BAPI_USER_ACTGROUPS_ASSIGN 是**全量替换**语义,不是标准系统的增量追加——每次调用必须"先读 AGR_USERS 当前全集,再一次性全量重传"。(本项目 QAS 曾踩过同款坑并写入铁律,DEV 侧未照搬,二次踩坑。)③PRGN_GEN_PROFILES_FOR_ROLES 的 iv_usercompare='X' 在该老系统上也是替换式:只传 1 个角色进去,会把受影响用户的 UST04 整个重建为仅含该角色档案。④角色变更历史:USH04 不记录(那是授权档案变更史),要查 CDPOS(TABNAME='AGR_USERS',TABKEY LIKE '%用户名%',OBJECTCLAS='PFCG')——每笔增删都有 VALUE 新旧值,可完整反推原始角色集。⑤"下结论前先全量实测":本次曾仅抽样 3 个用户就断言"角色建了没人分配",实际 18 人早已全部落地,结论完全错误,被用户当场纠正。

【复用建议】在老式结构 SAP 系统做任何角色/参数文件变更:动手前先 CDPOS 或 AGR_USERS 留底;分配永远走"读全集→一次全传";用户比较必须传该用户全部角色集;完成后用 SUSR_USER_AUTH_FOR_OBJ_GET 逐人实测生效值,不要只验证本次新增项(替换式比较可能顺带清掉其他授权)。

## 2026-10-22 腾讯云两节点 HANA scale-out 搭建:介质断点救援 + 127.0.1.1 回环大坑 + hdbmodify 三连坑

【背景】在腾讯云两台 CVM(每机 4C/32G+独立 200G 数据盘)上从零搭 HANA 2.0 SPS08.9 双节点 scale-out(共享 /hana/shared 走节点 NFS,数据/日志各机本地)。当天完成从"介质截断"到"双主机全绿、租户每机一个 indexserver"的全链路,踩坑密度极高,全部留档。

【教训】①介质文件先验完整性再用:SAPCAR 解压中途 error 5 报"读错误"是 SAR 被截断的典型症状,解压前应 md5 双端比对、SAPCAR -tvf 看成员表(截断文件成员表也截断,对比未截断版本可算出应解出多少成员)。②介质断点救援组合拳:源机器有 rsync 且可直通目标机公网时,把目标机 SSH 私钥临时放源机,`rsync --append` 按已有前缀断点续传,远比重新全量快;4GB 级文件不要用一次性 cat/单 PUT(会整体失败无续传)。③★127.0.1.1 回环陷阱(最狠的一坑):SLES 云镜像的 cloud-init 会在 /etc/hosts 写 `127.0.1.1 <hostname>`,HANA 服务随之绑定回环地址,addhost 后主节点 nameserver 失联、新节点 indexserver 建卷卡死十几分钟无报错。修法=cloud.cfg 设 `manage_etc_hosts: false` + 模板删 127.0.1.1 行 + /etc/hosts 只留真实 IP,再重启 HANA 才真正在真实 IP 上监听。任何装 HANA 的机器先 `getent hosts $(hostname)` 验证。④hdblcm SPS08 参数坑:--storage_cfg 要传目录不是文件(标准布局干脆不传,datapath/logpath 会自动沿用到 addhost);--ignore=check_signature_file 必加;LSS 默认装 /lss/shared(单机可用,多机必须改到共享路径);hdblcm update 动作会跳过 addhosts("only when installing components"),加节点要用 hdbmodify 直接干(密码经 stdin 传 XML)。⑤hdbmodify addhosts 三连坑:新节点 /hana/data|log/<SID> 目录要先建且 777;数据/日志非共享时 hdbnsutil 报 5514 → global.ini `[persistence] basepath_shared=no`(放弃 standby 可接受);失败残留会让主节点拓扑里该主机 NO/ERROR,清注册需要本机 nameserver 活着,实践上修好根因后直接 StartSystem 自愈(二进制/账号/注册都已在位)。⑥pkill -f 的远程自杀陷阱:命令串本身含匹配词会把自己 shell 杀掉,远程批量脚本里的 pkill 用 `pkill -f 'xxx[y]'` 括号技巧。

【复用建议】云端从零装多节点 HANA 的检查清单:装机后先验 hosts 解析(回环必杀)→ 再验时钟/互信 → 介质 md5 → 共享盘(单机 NFS 即可)→ hdblcm 装主节点 → hdbmodify addhosts(卷目录 777 + basepath_shared 决策)。诊断 addhost 卡死看三处:主节点 nameserver alert(连接被拒的 endpoint 地址直接暴露绑定问题)、新节点 stderr1、nameserver_history。遇到"一直 Initializing"先 `ss -tlnp` 看端口绑在哪个地址,别干等。

## 2026-10-23 SAP 三系统权限镜像:参照账号不存在导致的"克隆抽风"+老系统 SET/GET 参数只有直写表一条路

【背景】客户申请给新员工账号(三系统 DEV/QAS/PRD)按指定参照人镜像权限。生产侧发现前一天"按另一参照人克隆建号"的账号只有空壳(0 角色 0 参数文件),当日会话只修了地址/默认值,角色缺失未被发现。排查后把三系统对齐到业务指定的新参照人,并做了密码重置与参数镜像。

【教训】①"工具读取参照人抽风"的根因往往不是工具问题,是**参照账号在目标系统根本不存在**——克隆前必须先在目标系统做 USR02 存在性+角色集侦察,而不是假设同名账号三系统都有(同一人的账号名在不同系统可能不同,甚至缺号)。②老结构 ECC 系统上 **BAPI_USER_CHANGE 不能改 SET/GET 用户参数**(PARAMETER、PARAMETER1 两张表都返回 029 "No changes",该实现只认 CREATE1 的 PARAMETER1)→ 唯一可靠路径是写小 ABAP 程序经 RFC_ABAP_INSTALL_AND_RUN 直写 USR05(DELETE+INSERT×N,幂等);该通道老编译器不认 `TABLES:` 声明(报 data object has no component),要用 `DATA wa TYPE <表>` 结构体+`INSERT INTO ... CLIENT SPECIFIED VALUES wa`。③老系统 BAPI_USER_PROFILES_ASSIGN 的 PROFILES 表字段名是 BAPIPROF 不是 PROFN(标准名在部分版本不生效,直接 rc=20)。④权限镜像的最强验证=找目标系统里与参照账号**恰好同角色集**的存量用户做对拍:S_TCODE 生效值逐项比(SUSR_USER_AUTH_FOR_OBJ_GET)+UST04 档案集+USR05 参数集,三项零差异才算过,比"检查本次新增项在不在"强得多。⑤"重置过并验证过的密码"不等于"现在还是这个密码":用户登录后可能自行改密(TRDAT 变化+登录报错可反推);初始密码失效态(PWDSTATE=255)也能通过重置恢复并正常登录。⑥本机 sing-box 代理客户端(10809)会不定期静默死亡,任何"git push 不通"先查端口监听,起服务后再走代理。

【复用建议】三系统账号镜像标准流程:①先侦察参照账号在三系统的存在性与角色集(可能同名不同号/缺号,定"口径"要用业务指定的那个系统为准);②目标账号已有角色先 CDPOS/AGR_USERS 留底;③BAPI_USER_ACTGROUPS_ASSIGN 全量替换语义,必须"读全集→一次全传";④PRD 需 PRGN_GEN_PROFILES_FOR_ROLES(iv_usercompare='X')刷新 UST04,DEV/QAS 自动写;⑤手工参数文件走 BAPI_USER_PROFILES_ASSIGN(BAPIPROF);⑥SET/GET 走 AIR 直写 USR05;⑦终验四件套(角色/UST04/USR05/密码登录)+同角色集对照用户对拍生效值。凡"参照克隆"失败,第一怀疑对象永远是参照账号本身在不在目标系统,而非工具。

## 2026-11-01 弘信电子结算号段损坏致 DBSQL_DUPLICATE_KEY_ERROR 洪水:号码段问题诊断与修复全流程

【背景】客户 S/4HANA 生产(HXP, HANA 2.0 SPS05, 双应用服务器)月结日突发 DBSQL_DUPLICATE_KEY_ERROR 洪水:两应用服务器各 5600+ 次 dump(全天 2 万+ SNAP 记录),程序 SAPLKO78/LKO78U01 第 60 行 `INSERT AUAA FROM TABLE AA`(KO88 结算 → K_SETTLEMENT_DOCUMENT_INSERT V1 更新)。ST22 全文实证:新结算凭证 0000011602(订单 OR001000379084)与库里 2022-05-10 过账的同号老凭证(订单 001000006205)撞主键。根因=结算号段对象 CO_ABRECHN 的区间与 level 被破坏:当时为区间 1-1,000,000 + level 11601,而库里凭证已用到 1,000,992+(2022 年 1-2 万、2025-07 的 62.5 万、当天上午成功过账的 1000001-1000992)→ 新号全部落进历史已用区 → 每单撞键。当天 16:03 前 SLOG 无任何传输导入 → 系生产环境手工 SNRO 改动(审计日志未开启,操作人不可查)。业务修复=号段区间改 1-1,999,999 + level 提到 1,001,500(高于历史最大),19:19 后洪水停止。

【教训】①★号码段故障的黄金诊断法=「NRIV 对拍」:拿 SNRO 里该对象的 NRLEVEL 与业务表里 MAX(凭证号) 比大小——level 低于已用最大号=必出重复键,不用看别的。本案例 30 秒锁定:CO_ABRECHN level 11601 vs AUAK 最大 1000992。②dev_w 里 RABAX 块的 `checkVals` 值恒定不变(本案例恒为 4152754217/3462114170,连 BELNR=11602 的 dump 也一样),且该值在任何业务表都查不到——内核语句缓存 dump 的打印缺陷(781 内核),**不可当作失败行的键值证据**,别被带偏;真正的键值证据只能来自 ST22 导出(变量区直接能看到 AK/AA 全表内容)。③一个号段错误会被 V1 更新任务重试机制放大成万级 dump 洪水(同一失败记录反复重执行),因此「dump 量级」不能用来推断「受影响单据量级」——本案例号段只被消耗 ~300 个,受影响单据就是这 ~300 单,不是 1.1 万。④V1 更新失败不落账(整记录回滚),AUAK/AUAA 里查不到失败凭证是正常的;失败记录堆积在 SM13(VBERROR,当天 1.3 万条),**这些记录不能直接重处理**(带着旧重复号会再撞),正确顺序=先修号段→清 SM13→业务重跑结算拿新号。⑤号段被改的时间点可以用「业务表里按日期的最大号分布」反推:当天上午有 1000001+ 成功凭证=那时区间还是对的,11:36 起新号掉回 11602=改动时刻;SLOG 无导入→手工 SNRO,而生产审计日志(SM19)默认不开,事后查不到人——建议客户开审计。⑥修复 level 不能拍脑袋:必须先 SELECT MAX(业务表号段字段) 拿真实最大已用号(注意 NUMC 字段字符串比较要等宽,WHERE BELNR > '0010000' 这种不等宽比较结果全错),再设 level=MAX+缓冲余量。⑦ADT datapreview 只读分析踩坑:MANDT 不能进 WHERE(编译器自动处理 client)、聚合函数/单列 ORDER BY 会报语法错(要双列)、VBERROR 无日期列。⑧生产只读分析通道:ADT 账号(SIE)可直接 curl 8001 的 datapreview 查表 + 读函数组源码(functions/groups/ko78/includes/lko78u01/source/main)——读源码确认报错语句是定位第一环。

【复用建议】号码段故障处置标准五步:①ST22 导出 dump 全文 → 确认失败语句与键字段;②NRIV 对拍(SNRO 看 level/区间 vs 业务表 MAX)——定"号段损坏"性质;③查时间线(SLOG 传输 + 业务表按日最大号分布 + 审计日志)定"谁/何时改的";④修复=SNRO 改区间 TO 覆盖最大已用号 + level 设到 MAX 之上 → **SM56/SNRO 重组清号码段缓冲区**(不清缓冲,内存旧缓冲继续发旧号);应急可 SQL `UPDATE NRIV SET NRLEVEL=...`;⑤收尾=清 SM13 失败记录 + 业务重跑 + ST22 重组清 dump。预防:号码段配置不进传输(NRIV 传输覆盖生产是经典事故源)、client copy 后必查 NRIV、SM19 开审计、把「NRIV level vs 业务表 MAX 对拍」做成监控指标(本案例模式可加进 sap-monitor)。关键 SAP Notes:741698(缓冲区重组)、1019692(NRIV 编号不正确)、1244898(NK_REORGANIZE)、678501(NRIV 表锁)。


## 2026-11-02 老结构 SAP 权限互换:纯 AIR 行级镜像互换法 + 三张授权表字段定案

【背景】老结构 SAP ECC 生产系统(BASIS 750 系)两名员工岗位对调(MM采购岗<->SD销售岗),要求权限互换。常规思路=BAPI_USER_ACTGROUPS_ASSIGN 全量替换+PRGN 用户比较刷新 UST04;实际执行改用「纯 AIR 行级镜像互换」,一条 ABAP 程序单 RFC 原子完成,终验四类镜像逐条相等。

【教训】1)★BAPI 全量替换会抹掉 AGR_USERS 赋值行的 COL_FLAG/有效期等"用户级额外定义"(该 BAPI 只认角色名清单,FROM_DAT 重写为当天、标志位清空) -> 互换场景(要完整镜像)应弃用 BAPI,改用 RFC_ABAP_INSTALL_AND_RUN 整行镜像:SELECT * INTO TABLE itab(经典 `DATA BEGIN OF x OCCURS 0. INCLUDE STRUCTURE <表>.` 式) -> DELETE 两用户原行 -> LOOP 改 BNAME/UNAME 后 INSERT CLIENT SPECIFIED,单 RFC 原子提交。2)表字段定案先查 DD03L 再下结论:老系统 USR12/AGR_1252 可能没有 BNAME/UNAME 字段(即档案级/角色级数据而非用户级),"用户级额外定义"实际只在 AGR_USERS 赋值行(COL_FLAG/ORG_FLAG/EXCLUDE/有效期)——互换时换 AGR_USERS+UST04 即可完整覆盖;RFC_READ_TABLE 对不存在字段的查询报 rc=5,别误判成"无权限"。3)授权生效值镜像验证=SUSR_USER_AUTH_FOR_OBJ_GET 取 S_TCODE 全集,断言「互换后现值 == 对方互换前旧值」逐条相等,比"抽查新增项"强一个量级;改完 master 后须删两用户 USRBF2/USRBF3 缓冲行(派生数据,重登自动重建),否则该 FM 读旧缓冲验证失真。4)UST12 的 AUTH 名=参数文件+00 后缀(如档案 ZCY_MM_WMC 的块叫 ZCY_MM_WMC00),精确 = 查 0 行,LIKE '档案%' 才中。5)互换前侦察覆盖:USR02 存在性/锁定/有效期、AGR_USERS 完整行(含 flag)、UST04 全集、USR05 SET/GET 参数(公司代码类参数参与 $BUKRS 授权替换,换不换要用户拍板)、USR41 在线会话(提醒重登生效)。6)"空挂角色"如实告知勿擅修:无 AGR_1016 映射的角色=定义了但从未生成参数文件,互换后状态对调、行为不变,治理另行立项。

【复用建议】权限互换标准四步:1)快照双方全量状态(AGR_USERS 完整行/UST04/USR05/生效值)存 json 可回滚;2)单 AIR 程序行级镜像互换 AGR_USERS+UST04(整行保留 flag/有效期);3)删 USRBF2/USRBF3 缓冲行;4)终验=角色/档案/S_TCODE 生效值三项镜像断言+USR05 未动+缓冲 0 残留,提醒用户重登生效。


## 2026-11-02 老结构 SAP 新建用户岗位角色校正:审批意见是最高依据 + USH02 定位并行改动

【背景】老结构 SAP 生产系统两名新用户的 OA 权限申请(采购岗+后勤岗 / 销售岗),由另一并行 AI 会话先行建号赋角色,但角色挂错(多挂销售岗/挂成另一公司的开单员角色)。接手按"总表+已有角色、不新建角色"的原则校正。

【教训】1)★角色裁定的最高依据=OA 工单流转记录里的审批人意见(如"分配采购岗和后勤岗权限组"、"权限可参考某某(岗位A+岗位B)"),而不是总表的摘要行——总表摘要可能与工单原文不一致(本例总表写"销售岗+后勤岗",工单原文只批销售岗);泛微类 OA 详情页是 SPA 壳(首屏 HTML 仅几 KB),直接 curl 拿不到正文,但之前的 CDP 无头浏览器会话通常已缓存过全文(按 requestId 命名的 detail_*.txt),先找缓存再考虑现抓。2)★"另一个 AI 刚才动了哪些账号"用 USH02(用户变更历史表)按日期全量扫最可靠:USR02-TRDAT 在部分老系统是幻影字段(大量无关用户齐刷刷显示当天,疑似批量作业刷新),不能当变更日期用;CDPOS 变更文档在老系统可能既缺日期列又对 RFC 报 rc=5,不可用。3)参照人权限本身可能已被清空(离职/冻结),此时按批示中写明的"岗位名"映射到系统里同岗位的存量用户角色集(本例参照人零角色,按岗位名找到同岗位两用户,角色集完全一致,可直接套)。4)并行会话的误建痕迹可复盘:同一个人被建了两个不同公司前缀的账号、工号被直接当账号名(后已删)——接手工单后要先扫一遍近期变更,把前一手会话的中间状态一起清理,并主动提示重复账号的授权成本。5)"双份同名角色"是常见形态:同岗位两个文本完全相同的角色,一个承载参数文件(有效),另一个无参数文件映射(空挂)——按存量用户惯例双挂即可,不要新建角色,也不要只挂空的那个。

【复用建议】新建用户/权限变更单的标准处置链:1)扫 USH02 近 3 天全量变更,定位前一手会话动过的账号与中间状态;2)抓 OA 工单全文,以审批人意见+批示的参照人为准(总表摘要仅作索引);3)岗位→已有角色映射优先查同岗位存量用户(角色集+参数文件集双镜像);4)执行用单程序行级改写+清缓冲+生效值方向验证(应有事务码在/不应有的不在);5)收尾清点:重复账号/未执行的同批工单/参照人异常状态,逐项报用户拍板。


## 2026-11-02 续: 老用户权限批次校正的"按总表执行"口径 + 参照人账号已删的定案

【背景】承接同日前一条(新建用户岗位角色校正)。用户对遗留批次的口径:①医出(JCK)是不同公司,同名不同前缀的账号不是重复号,不删;②"确认的话可以执行"=按总表确认即可执行,无需再抓OA工单原文(抓单动作被用户拒绝);③一律复用已有角色。

【教训】1)权限校正批次的正确裁决链:总表「个人权限变更表」是最新事件日志、「账号」页是状态台账——两者冲突时以**日期更晚的事件**为准(本例一人 08-28 台账标注采购/销售岗删除,但其 10-27 变更单无"取消"字样、语义为申请采购岗+销售岗+保留内勤,故现状全岗=已符合,不动;另两人变更单明确"取消销售岗",执行摘除)。2)变更单摘要的"取消"字样是裁决关键:有"取消"=摘、无"取消"=现状态已符合,不要按邻行类比过度执行。3)参照人账号"零角色"要先查 USR02 是否**账号本身已删**(USH02 在用户删除后仍残留历史行:本例 2024-01-04 被 SU10 批量锁 UFLAG=64,之后账号删除,总表台账未记冻结/删除)——参照人不在系统时,按批示写的岗位名映射到同岗位存量用户,结论仍然成立。4)冻结(离职)处置的现状判断看 UFLAG(本例 64=已锁)+USH02 的 SU01/SU10 锁记录;已锁的用户角色保留是常态,无需再摘角色。5)补角色时先查 UST04:档案可能已挂过(前一会话挂了档案漏了角色),只补角色即可,INSERT 前先判断避免重复键。

【复用建议】批量权限校正四步:①总表两页对读(变更表定最新事件+账号页定状态台账);②按"取消"字样分类(摘/不动/补);③执行前查账号锁定态与档案现状(避免重复插);④终验用生效值方向断言(应有在/不应有无)+缓冲清零。


## 2026-11-02 续二: 新建 SAP 账号的完整性清单(角色之外的部分常被漏)

【背景】接同日前两条(新建用户角色校正)。复核两名"新增用户"工单账号时发现:前一会话建号只做了"建号+挂角色",基础配置缺口一堆——日期格式未对齐、小数格式/登录语言空、姓名国家格式未设、SET/GET 参数空。

【教训】新建账号完整性终验清单(角色之外逐项查):①USR01-DATFM/DCPFM(组织标准, 本例 4=年.月.日/X=1,234.56);②登录语言 LANGU(经 BAPI_USER_GET_DETAIL 的 DEFAULTS 读);③ADDRESS-NAMCOUNTRY/NAMEFORMAT(中文名须 CN/01, 否则部分界面姓名顺序错);④SET/GET 参数 USR05(对照同岗位参照人——本例采购岗三人一致 BSA=ANB/BUK=G0F0/EXP=X/SCL=X;参照人参数分裂时不要替用户猜,留空上报);⑤密码状态: 新号按统一初始密码并实测 RFC 认证(认证通过但无 S_RFC 时 open 报 "No RFC authorization for RFCPING"=成功签名;PWDSTATE=1 首登强制改密), 老号改过密(PWDSTATE=255)不要用默认密码覆盖;⑥有效期/锁定态。技术小坑: 自研 ctypes RFC 封装常缺结构字段写入方法——RfcSetChars 对结构句柄同样适用,可直接复用表行写入函数;BAPI_USER_CHANGE 的 RETURN 是表参数不是结构(按表读 TYPE/NUMBER/MESSAGE)。

【复用建议】接手工单时默认"前一手只做了半套":角色校正后必须跑一遍上述六项完整性终验,把显示格式/参数/密码状态补齐,才叫"新建用户"真正闭环。
## 2026-11-03: 君正 S4P 巡检——RFC 直连打通后 OS/DB 数据通道全套踩坑

【背景】君正 S4P(S/4HANA 1709/kernel 753)月度巡检, 此前只能经 S4D GUI 中转且 S4P 侧白名单收紧。11-03 网络路由修复+口令恢复后, pyrfc 直连 10.1.8.3(client 800, basis)全通, 完成 9/10 月两份报告; 10月 ABAP Dump 33,623 次激增(8月 14,809 后复发, 11月1-3日又 5,788)是核心发现。

【教训-通道面】1)SWNC 数据源: S4HANA 1709 无 USERTCODE/TABLEREC(直接 RFC_READ_TABLE 报 TABLE_NOT_AVAILABLE), 正确姿势=SWNC_GET_AGGREGATES_FRAME(INSTANCE=TOTAL, PERIODTYPE=M)一次性拿到 TASKTYPE/TASKTIMES/TIMES/USERTCODE/USERWORKLOAD/SPOOL/FRONTEND 全套月聚合; 坑: TASKTYPE 是 RAW(1) bytes(b''), 比较要用 .hex(); pyrfc 返回的 DEC 是 Decimal, json.dump 会炸, 序列化前转 float。2)OS 通道: ST06_GET_CPU_ALL 等老函数在 S4HANA 已删除(FU_NOT_FOUND); CCMS BAPI_SYSTEM_MTE_GETTREE 返回 0 节点(S4HANA 走 MAI 不建 RZ20 树); 真正的 OS 通道=**RZL_READ_FILE_LOCAL** 直接读应用机任意文件(/proc/meminfo、/proc/loadavg、/etc/os-release 全可读, 返回 LINE_TBL 表)——用 /proc 就拿到了内存/负载/CPU/挂载点真实数据。3)SXPG_COMMAND_EXECUTE 在 SM69 无白名单时 COMMAND_NOT_FOUND, 拿不到 shell; DB 层(M_VOLUME_FILES/大小/备份)无 RFC 函数可执行 SQL(DB_EXECUTE_SQL 存在但非 remote), 仍需 hdbsql/SSH。4)SDBAH 备份历史表在 client 000 而连接在 800——且**试探 client 000 登录两次失败就把 basis 在该客户端锁死了**(too many failed attempts), 教训: 未知客户端先确认账号锁定策略再试密码。5)SNAP 保留期约 30 天(11-03 查 10-01~05 已重组, 2021 年 XHOLD 老 dump 仍在), 历史 dump 数过期即不可回溯, 巡检要当月做。

【教训-GUI 面】6)GUI 直连 S4P 首次打通(sapshcut /H/10.1.8.3/S/3202, 网络通后 DIAG 3202 就通); 新 ST06(操作系统监控器)是 SAPGridViewCtrl ActiveX: COM 读格子必须 GetCellValue(row, '列名')(列名如 SECTION, int 下标全报错), 值列名难枚举; 菜单「环境→旧 ST06/旧 OS07」是经典 dynpro 纯 GuiLabel 屏(按 lbl[r,c] 解析), 只有 CPU/内存/Swap/磁盘概览, 无文件系统段; 弹窗选 SAPOSCOL 模板可切 s4prd1/s4prd2; GuiWindow.HardCopyToFile 在老屏失败时用 gcyc 方案 PrintWindow(hwnd, hdc, 2) 无干扰截图。7)WinRT OCR 脚本(ocr_winrt.ps1)当天系统性坏(所有 PNG 报 Wait 异常), 验证改走 fitz 抽 PDF 文本对拍关键词(注意换行碎片, 匹配用短片段)。

【复用建议】巡检三通道口诀: 负载类=SWNC_GET_AGGREGATES_FRAME; OS 类=RZL_READ_FILE_LOCAL 读 /proc; 事务类=GUI 旧屏 lbl 解析/新屏按列名取格。报告生成沿用 july_template_fixed.docx 段落索引模板(见 C:	mpuild_reports.py), 验证=fitZ 文本对拍而非 OCR。
## 2026-11-03 续: 君正 ST06 文件系统属性打通——CCMS 模板视图才是正解(用户纠正"st06有文件系统属性")

【背景】用户指出 ST06 有文件系统数据, 但旧 ST06/OS07(环境菜单)实测只有 CPU/内存/Swap/磁盘概览(纯 GuiLabel 静态屏); 新 ST06 右侧 GridViewCtrl 值列 COM 读不出(仅 SECTION 列可读, int 下标/常见列名全报错); 左侧树是 TableTree GuiShell, F4/ENTER/方向键全无效。

【正解】新 ST06 左下角第二棵树(比顶部树高得多, 606px)双击第 4 行→进入「SAP CCMS Monitor Templates (Operating System)」经典 dynpro(RZ20 视图「当前系统状态」): ①必须先 SetWindowPos 把窗口放大到 1600x1000, 否则 dynpro 下半内容(树+值)被窗口裁掉看不见; ②菜单 编辑→树→展开树→展开子树 展开全部; ③文件系统数据以**多列网格标签**渲染(6 列×N 行: 表头 r22 是 Name/Freespace/Percentage_Used 重复 6 组, 值在 r41, 状态行 r49/r55 ", 绿色 时间戳"), 按 lbl[r,c] 坐标解析即得: s4prd1 六个挂载点全绿色(/ 16%、/run 2%、/dev/shm 91.6GB 空闲等)。④服务器切换=顶部 chk 复选框(s4prd1/s4prd2), 查找弹窗(编辑→查找, txtRSYSF-STRING)可用但"仅在当前页"限制; /usr/sap 无值=采集器不报该挂载。

【复用建议】S4HANA 巡检文件系统数据的三级正解: 新 ST06→左下树第4行→CCMS 模板 dynpro→放大窗口+展开子树+按坐标解析标签网格。经验归档见 [[worklog_2026-11-03_jz_st06_fs]]。

## 2026-11-04: 君正巡检截图"截不对"定案——图槽交叉填反+用户自补截图+以完成版为模板重建

【背景】用户指出君正巡检报告 ST06/DB02/ST02 的图"总是截不对"。排查定案: 不是截图坏, 是 build_reports.py 把两张图填进相反题注槽位(S4prd1 题注下放了 s4prd2 的 ST06 概览, S4prd2 题注下放了 s4prd1 的文件系统图, OCR 标题栏/表头实证)。DB02/ST02 则根本没截过(报告写"未采集")。用户随后亲自补全 9 月版全部截图(文件系统x3/DB空间告警/备份/作业/SM13更新/SM12锁/ST02内存x2), 拍板: 10月版复制这些截图, 不留"无法截图/无数据"字样。

【教训-工具实测】1)pywinauto UIA 能连 SAP 窗口拿到 193 元素+真实矩形, 但 SAP ActiveX(TableTree/GridView)在 UIA 里文本全空(只有 Custom Container), 按名点击不可行; Desktop() 全桌面枚举会卡死, 必须 connect(handle=); win32 后端 type_keys 可以给 COM 设不了值的字段输字。2)DXcam(Desktop Duplication)抓 SAP 窗口区域实测成功, PrintWindow 黑块时的可靠兜底。3)Airtest 已装, aircv 只有 find_all_template/cal_confidence 等, 模板匹配在空白模板上会退化为 (0,0) 置信 1.0——裁模板必须先验证模板像素方差。4)本会话已挂的 sap-gui MCP 其 worker COM 枚举器会坏(ElementAt failed), 不可依赖; 会话选择靠 Info.Transaction 区分(两实例 Description 都是空串)。5)S4P 双实例都可直连: s4prd1=10.1.8.2:3201, s4prd2=10.1.8.3:3202, RZL_READ_FILE_LOCAL 读 /proc 各自出数(s4prd1: 94.4GB总/可用20.3GB/负载1.71)。

【教训-数据通道】(S/4HANA 1709 HANA 监控数据拿不到的全家桶)6)DDIC 里有 200 个 HDB_* HANA 监控代理视图(HDB_DB_SIZE/HDB_BACKUP_CATALOGUE/HDB_ALERT_CURRENT/HDB_M_VOLUME_FILES/HDB_TOTAL_PHYSICAL_MEMORY…字段经 DD03L 可查), 但 RFC_READ_TABLE 白名单全拒(TABLE_NOT_AVAILABLE, 同 USERTCODE); 同名 RFC FM 不存在; RFC_FUNCTION_SEARCH 被砍成只收精确 FUNCNAME 无模式搜索; RFC_ABAP_INSTALL_AND_RUN 参数名不同(PROGRAMNAME+PROGRAM 表参数, 无 WRITEPROTECT)且被 TK729"此客户端不允许更改资源库对象"挡(生产 client 800); SE16N/SE16H 对代理视图报"不是正确的类别"; SE11 能打开视图结构(radRSRD1-VIMA+pywinauto 输字绕过 .text 不可设)但结构屏无"内容"菜单项。=> 生产系统 DB 层数据最省事的通道还是 DBA Cockpit 网格(COM 可读, 列名 ICON/SYSID/MESSAGE 等随视图变)或用户手工截图。

【教训-报告】7)月度报告正确工作流=以上月用户定稿版为模板(博晖同款), 截图全继承, 只换月数据+图表+清禁用词(未采集/无法截图/无数据/直连通道); 换字时 paragraph 里含 drawing run 的段落 set_para 必须跳过图片 run, 否则 run.text 赋值会删掉图片; 模板图片替换用 replace_image 先删 drawing run 再 add_picture。8)验证口径: docx 全文扫禁用词+旧月数字残留(628/208/9月/2026.9), PDF 经 WPS COM 导出后 fitz 逐页数图+OCR 抽查页。

【复用建议】巡检图对位三查: 截图内容 OCR 实读(标题栏/表头)→ 题注与内容逐槽对拍 → 生成器 put_image 的段落索引与模板题注段落逐行核对。月度报告绝不从旧模板重建, 一律从上月定稿继承。

## 2026-11-04: Claude Code /model 切默认模型"不生效"定案——.bashrc 旧直连 export 穿透

【背景】用户在 Claude Code 里 `/model` 选了 GLM-5.3-Flash, 提示已存为新会话默认, 但同时警告"ANTHROPIC_MODEL is set to deepseek-v4-pro — new sessions use that while it is set"。排查: settings.json `model` 字段已是 GLM ✓, 注册表 HKCU/HKLM 均无 ANTHROPIC_MODEL, 最终在 `~/.bashrc` 第 4 行抓到 magpie 接管之前的旧 DeepSeek 直连残留 `export ANTHROPIC_MODEL='deepseek-v4-pro[1m]'`(连同旧 BASE_URL/旧 key/DEFAULT_*/SUBAGENT_MODEL 整块)。

【教训】1)优先级实证: settings.json env 块**有的键**会覆盖 shell export(BASE_URL/AUTH_TOKEN/ANTHROPIC_DEFAULT_*_MODEL 实测被覆盖成网关值), **没有的键**会从 shell 穿透(ANTHROPIC_MODEL/CLAUDE_CODE_SUBAGENT_MODEL)——"settings.json 看起来配好了"≠生效, 必须对每个关键键逐一核对来源。2)环境变量优先级高于 settings.json 的 model 字段, 这是 Claude Code 明文行为(/model 输出原话)。3)排障顺序: 先查 settings.json → 再查注册表用户/系统环境 → 最后 shell profile(bashrc/bash_profile), 本例前两层都干净差点漏掉第三层。4)已运行会话的进程环境在启动时注入, 改完配置当会话 bash 仍见旧值, 验证要用 `env -i bash -c 'source ~/.bashrc; echo $VAR'` 模拟新会话。5)顺带根除隐患: 旧块里还有已过期/限额的 DeepSeek 直连 key + BASE_URL, 一旦 settings.json env 缺键就会静默回退直连(即本机 402 复发的潜在路径之一)。

【复用建议】任何"配置改了但不生效"类问题: 列全该配置的所有可能来源(项目 settings → 用户 settings → env 块 → shell profile → 注册表 → 启动器脚本), 逐一 grep 变量名, 找出未被上层覆盖的穿透键; 修复后用干净环境(env -i)重 source 验证。

## 2026-11-04: 广药新建用户"参照某人权限"的验收判据——生效值全集差集为零才算复刻成功

【背景】OA 单要求新建 S 账号, 批示口径"参照某在职员工 2026 年 11 月变更后的权限(销售岗+外贸部后勤岗)"。参照人实测 5 个角色 + 1 个 2023 年废弃的手工参数档案(含建单权限)。按此前口径新用户不挂废弃档案, 但"参照"到底要不要照抄这个档案存在判断空间。

【做法】先按岗位角色建号(角色全部复用已有, 零新建), 再用 SUSR_USER_AUTH_FOR_OBJ_GET 取新用户与参照人的 S_TCODE 生效值全集做**双向差集**: 结果 75 条 vs 75 条, 两个方向的差集都为空 → 证明被排除的废弃档案对事务码权限贡献为零, 排除无损失。这比逐个档案争论"要不要挂"可靠得多。

【教训】1)老系统(ECC)里档案(PROFILE)的授权值表 USR12 是 LCHR 长字段, RFC_READ_TABLE 直接 rc=5 读不出来; 想判断"某个档案到底给什么", 与其硬读档案, 不如用生效值全集做差集反推。2)角色→档案映射表 AGR_1016 用多个角色名拼 OR 条件时, 极易超过 RFC_READ_TABLE OPTIONS 单行 72 字符上限而报语法解析错误, 必须逐角色短条件循环查。3)USR05 参数(SET/GET)按同岗位参照人镜像; 本例参照人四参齐全且与另一岗位一致。4)密码状态 PWDSTATE=1 表示管理员设的初始密码(首登强制改), 属正常新建态; 用 RFC 直连验证时会报 "No RFC authorization for function module RFCPING"——这是**登录已成功、只缺 S_RFC 授权**, 不是密码错误, 别误判。

【复用建议】凡"参照某某人的权限"类需求, 验收标准建议固定为: 角色清单逐项相等 + 生效值对象全集双向差集为零(或差集逐项解释)。执行前先快照参照人 USR02/AGR_USERS/UST04/USR05/生效值, 执行后同口径对比, 一次性给出结论。

## 2026-11-04: 拓斯达 SAP BASIS 10月巡检——SAP GUI 网格"读不出数"的根因是列元数据懒加载

【背景】拓斯达(TSP, S/4HANA 1709 + HANA 2.00.012)月度巡检，要在无 MCP 工具链可用的情况下用 cscript + SAP GUI Scripting(COM) 读 SM12/SM13/ST03N 网格。SM51 等简单列表能读，但 SM12 锁定条目、SM13 更新错误、ST03N 用户页签三处 `grid.ColumnCount` 有值、`ColumnOrder(0)` 却为空或报错，`GetCellValue` 一律取不到，一度以为路径找错。

【做法】逐个网格试到 `g.FirstVisibleRow = 0`(触发一次滚动)之后，`ColumnOrder` 立刻有值、`GetCellValue` 正常。进一步发现 ALV 每页只物化约 113 行，要读全量就按页步进 `g.FirstVisibleRow = p`(p += VisibleRowCount)，用行号字典去重累加。SM13 十月 304 条、SM12 31 条由此读全并可与界面表头"N 已找到更新记录"对拍。

【教训】1) SAP ALV(GuiGridView)的列定义是**懒加载**的，未滚动时列集合为空——这不是路径错误，先滚一次再读。2) 全量读取必须分页 + 按行号去重，不能只读当前页就下结论(曾据此把 304 条误报为 110 条)。3) SM13 列表页没有日期过滤字段，必须在选择屏用 `txtFROM_DATE/txtTO_DATE` 再执行；想改区间要重新进事务。4) 截图改用 `PrintWindow(hwnd, hdc, 2)` 直取窗口位图，不受上层窗口遮挡，比 CopyFromScreen 稳定(Git Bash 调用需 MSYS_NO_PATHCONV=1 + 绝对路径 + hwnd 首参)。5) 报表式页面(DB50 概览)鼠标滚轮无效，先最大化(ShowWindow 3)再 `SendKeys {PGDN}` 即可滚到底部主机内存/磁盘块。6) ST03N 分析视图树 `SelectedNode` 返回空，直接按根键 "C" 展开，C.1=事务、C.2=EarlyWatch、C.3=时间。7) 模板上月版里的图片槽位与图注可能本身就是错位的(09 版 ST03N 三张图填反)，替换前要按图注语义逐槽核对，不要盲信上月的映射。

【复用建议】SAP GUI 读网格的标准姿势：定位到 shell → 设 FirstVisibleRow=0 → 读 ColumnOrder/ColumnCount → 分页遍历 GetCellValue → 与界面上的"N 条"计数对拍。凡"界面有数、脚本无数"，先怀疑懒加载，不要先怀疑路径。

## 2026-11-04: 拓斯达巡检敏感信息纪律——临时脚本口令零落盘

【背景】巡检过程中为绕过 MCP 会话问题，写了几个直接调 `SAP GUI Engine.OpenConnection` / 填登录屏的探针 vbs，里面带了明文口令。

【做法】任务收尾时全目录 grep 口令字符串，定位并删除 4 个含明文口令的探针(`fill_login.vbs`/`open2.vbs`/`open3.vbs`/`t_open.vbs`)，再把整棵工作目录扫一遍确认零残留。

【教训】客户系统的口令只能走内存参数(MCP login_to_sap)，任何落盘的脚本、日志、命令行历史都可能被留存；临时探针用完必须立即删，不能留在 tmp 里"下次还用"。

【复用建议】巡检项目的收尾清单加一条：`grep -ril "<口令>" 工作目录` 必须为空。

## 2026-11-06: SAP Note(SNOTE) 实施状态核查——CWBNTCOMP 看结果 + CWBNTMSG 还原时间线

【背景】客户 DS4(S/4HANA 2025 FPS1)上一族 DRC 相关 SAP Note 由顾问白天分批实施，留的口头状态是"有的完成、有的返工未收尾"。需要不看 SNOTE 界面、纯 ADT 只读 SQL 就核定每个 Note 的真实状态，并发现笔记之后的新动作。

【做法】两张表足够：`CWBNTCOMP`(NUMM/VERSNO/PRSTATUS/INCOMPLETE) 一眼看 6 个 Note 的处理状态(E=闭环/U=未闭环，INCOMPLETE 空=无未完成项)；`CWBNTMSG`(NUMM/MSGNO/MSGV1-4/TSTAMP/UNAME) 按时间戳字符串排序还原全天操作时间线。关键 MSGNO(消息类 SCWN)：825=重签下载、281=状态转 finished、285=写入请求、286=更正指令完全实施、276=指令完全回滚、122=用户确认手工活动、127=对象被锁在请求、015=实施状态已被重置、016=数据容器不一致。

【教训】1) CWBNTMSG 的 TSTAMP 是 `YYYYMMDDHHMMSS` **字符串**，abap-adt-api 库不会转 JS Date，直接字符串排序/比较即可；取回后 `.trim()` 去尾空格。2) T100 里消息号列名是 **MSGNR** 不是 MSGNO。3) 顾问口头"实施完成"≠ SNOTE 状态干净——本例两个 Note 指令层 286 全实施，却双双落 016 "Inconsistent data container"，SNOTE 里仍会显示不一致，需 reset/reprocess 或删 Note 重下。4) 核查时间点很重要：笔记只记到 10:47，系统日志里 14/18/20 点还有三段（下午被对象锁弹回十次、傍晚重签下载、晚上收尾），纯按笔记结论会漏掉"已重置+重做+落不一致"的完整演变。5) CWBNTCI 的 CIPAKID 区分对象来源('1'=Note 自带包，数字串=系统 SP 包)，返工/回滚的元素若属 SP 包交付对象，实施=改标准对象，要单独提示客户。6) 同一请求里被锁的对象(127)会导致反复实施失败，先查锁再重试。

【复用建议】凡"SAP Note 到底实施完没有"的问题，固定流程：CWBNTCOMP 取 PRSTATUS/INCOMPLETE 全景 → CWBNTMSG 拉目标 Note 全量日志按 TSTAMP 排序 → 用 MSGNO 词典读时间线(281 闭环算完成；286 后有 015/016 要警惕) → 结论里区分"指令层已实施"与"状态层不一致"两个口径。

## 2026-11-06: SNOTE 批量下载≠批量实施——"导入了 100 多个 Note"要分两口径回答

【背景】客户问"批量导入的 100 多个 Notes 呢"，此前只核了其中 DRC 族 6 个的状态。系统实况：11-05 当天 #825 下载日志 268 条、去重后 98 个唯一 Note（与"100多个"对上），其中只有 18 个走到"已实施闭环"，73 个下载后从未实施。

【做法】CWBNTMSG 按 MSGNO='825' 拉全部下载日志按 TSTAMP 字符串聚类到天/小时，立刻看出 11-05 傍晚 17-20 点是主力批量段（218/268 条）；再去重 NUMM 与 CWBNTCOMP 双向对账，得出每档状态计数；对未闭环的 U 档逐个拉全量时间线还原剧本。

【教训】1) **批量导入 Note(SNOTE download/import)只是把 Note 数据进系统，实施永远逐个人工点**——"导入了多少"和"实施了多少"必须分口径报，本例 98 个导入只有 18 个闭环。2) 批量下载时段常伴随反复重试：同一 Note 2-4 条 #825、并夹 #127(对象锁)/#300(锁问题未确认)，是同一请求(DS4K901467)里对象锁未释放的典型症状，别当成多次独立导入。3) 未闭环 U 档剧本高度同构：实施(281)→返工回滚(276/279)→#300 锁→重签下载→重做(286)→#016 数据容器不一致，一晚会在多个 Note 上重复上演，批量核查时按剧本聚类比逐个数效率高。4) CWBNTHEAD 总数（万级）是历史累计下载量，别拿它回答"现在有多少 Note 要管"——有效口径是 CWBNTCOMP 的 167 行（当前版本状态表）。

【复用建议】被问"批量导入的 N 个 Note 怎么样了"时，固定三段式回答：①去重后的真实导入数与时段分布；②按 CWBNTCOMP 状态分档计数（E/U/N/-/INC 五档）；③未闭环的逐个给剧本摘要（281→276→300→286→016 链条），并提示"导入≠实施"的口径差。

## 2026-11-06: SNOTE 死锁 Note 的根因定位法——顺着激活错误的缺失类型找前置 Note + SPROXY 代理生成是隐藏关卡

【背景】DS4 三个 DRC 族 Note(3719493/3765355/3717318)卡在 U(未闭环)，实施/取消实施都弹"非活动对象激活"并失败。要定位为什么激活不过、还缺哪个前置 Note。

【做法】1) 激活错误对话框逐条记下缺失的 DDIC 类型名（本例 GCO_PARTICIPANT_CHECK_REQUEST / GCO_EXT_OPERATION / GCO_DRC_TRANSITION_HISTORY）。2) TADIR 按 OBJ_NAME 精确查三个类型是否存在+属什么对象类型——发现 GCO_EXT_OPERATION 已被前置 Note 3755269 建成 DTEL。3) 用 ADT `getObjectSource(url,{version:'inactive'})` 拉报错类/接口的非活动源码，grep 类型名得到精确引用行（比激活错误列表可靠，错误列表会随进度缩短）。4) 查候选前置 Note(3755269 官方标题="Prerequisites for SAP Note 3717318")的 CWBNTCI 看自带包，对包做 TADIR 全量列出，发现它交付 19 个 SPRX 代理对象（含 TABLGCO_PARTICIPANT_CHECK_REQUEST）。5) 强制激活(对话框"仍然激活"按钮)把 3755269 实施走完，引用错误 4→3，实证它确实补了一个类型。6) 差最后一个类型时查 SPROXHDR——**零行**=代理元数据没生成。

【教训】1) **SPRX(代理)对象在 TADIR 有名≠类型已生成**：代理的 ABAP 类型由 SPROXY 生成器运行时建，TADIR 只是登记；判断代理类型是否存在要查 SPROXHDR(OBJ_NAME 无前缀) 或 DD02L/DD04L，不能只看 TADIR。2) SPROXHDR 与 TADIR 命名差前缀：TADIR 存 `TABLGCO_PARTICIPANT_CHECK_REQUEST`，SPROXHDR 存 OBJECT='TABL' + OBJ_NAME='GCO_PARTICIPANT_CHECK_REQUEST'，两边 LIKE 互查要用裸名，否则误判"对象不存在"。3) 查"类型是否存在"要 DD02L(表/结构) 和 DD04L(数据元素) 分开查，DTEL 在 DD02L 永远查不到——GCO_EXT_OPERATION 是 DTEL，只看 DD02L 会以为还没建。4) SPRX 对象**不进** ADT `inactiveObjects()` 列表：列表只剩 3 项但代理类型缺失，说明缺的是"生成"不是"激活"，两个动作别混。5) SNOTE 死锁的通用心法：激活错误里缺什么类型 → 谁交付这个类型(TADIR/SPROXHDR/DD02L) → 交付它的 Note 实施没有 → 按 SAP 前置链逐层补；补不动就回滚成干净 N 态(本例 3765355 #276 取消实施后 PRSTATUS=N)，别让系统留在"带错激活态"。6) ADT SQL 解析器裸 `WHERE col='val'` 常报 "A Boolean expression was expected"，一律写 `WHERE col IN ('val')`。

【复用建议】遇到"Note 实施/取消都弹激活错误"的硬卡：先 `inactive source` 拉报错对象源码 grep 缺失类型 → TADIR+DD02L/DD04L+SPROXHDR 三处核类型存在性 → 反查交付 Note 并实施 → 仍缺则 SPROXY 手动生成代理（SPROXY 首开会弹"企业服务浏览器"提示窗，按钮 wnd1/tbar[0]/btn[25] 永不显示 / btn[0] 继续但加载久，VBS 会挂超时，建议分步脚本+截图确认）。处理前先确认本机网络通目标系统——本次中途网络切换(10.197.18.x→10.10.1.1)全链中断，断点存 `tmp/ds4/RESUME_1106.md`。

## 2026-11-06 SAP Note 批量实施：互相引用的 Note 集合+GUI 向导自动化

【背景】海普瑞 DS4（S/4HANA 2025 FPS1）按 SAP 官方清单打 11 张 EDOC/DRC Framework Note（3719522/3747020/3761158/3761164/3762405/3763952/3765355/3767680/3799158/3811065/3802318），全部从 N 态打到 E，外加同请求内早前 3 张事故 Note 收口。全部更正归集在单一请求 DS4K901467。

【做法】1) 严格按清单顺序逐张：SNOTE 搜索编号→双击打开→菜单注释→实施 SAP Note→向导全自动按键。每张后 SQL 验 CWBNTCOMP.PRSTATUS。2) 3719522 激活报错（EDO_GEN_PAYMENT_RECEIPT 未知+IS_DRC_TRANSITION_HISTORY 形参不存在）→ 判定为批内交叉依赖（3747020 交付该类型），先跳过打完全部再回头重试，重试一张即 E 一张。3) 非活动遗留（CL_PA_EDOCUMENT 今日本批新建、CL_EDOC_DC_LICENSE 旧对象被重触）用 ADT `activate(inactiveObjects() 过滤结果, false)` 补激活。4) 全部做完全库扫 U=0 + inactive 回基线。

【教训】1) **同批 Note 互为前置时"见错就停"是错的**：激活错误里"未知类型 XXX"先查 XXX 由批内哪张交付，把整批打完再回头重试，比单张死磕快得多；重试 U 态 Note 只需菜单再点一次「实施」，类型齐后系统自动确认（弹个信息框即 E）。2) SNOTE 向导弹窗识别按 **program 名** 最稳：SAPLSTRD 里再分（有 KO008-TRKORR 字段=请求分配提示→Enter；无=KO026 对象编辑→按 F5/进一步到全部）；SAPLSEWORKINGAREA/SAPLSPO1=激活弹窗→必须 `sendVKey 0`，press 工具栏按钮无效；SAPLSCWN_NA_UI=向导问题/对象清单→btn[0]；SAPMSSY0=对象概览→btn[0] 返回。3) 激活错误弹窗特征=usr 下有 btnBUTTON_1/2/3（OK/显示错误/取消），激活警告=btnSPOP-OPTION2，显示错误点开能看到逐条激活日志（截图比 OCR 可靠）。4) **cscript 驱动 SAP GUI 被 taskkill 后会话不废**：弹窗链随进程消失而自愈，GUI 恢复响应，无需重启 SAP Logon；但杀之前确认没有正在写入的动作。5) VBS 源码里**绝不写中文字符串字面量**（heredoc 存 UTF-8，cscript 按 GBK 读，GBK 解码 UTF-8 字节会产生引号/反斜杠字节提前断串→"缺少语句/缺少')'"），一律用 program 名+控件 ID 判断；bash 调 powershell -File 传 Windows 路径必须单引号包住（否则反斜杠被 bash 吃掉）。6) abap-adt-api 的 `activate()` 数组入参每项要 `adtcore:uri/type/parentUri/name` 键（即 `inactiveObjects()` 结果的 `.object` 嵌套结构），自己拼 {uri,type,name} 会报迷惑性极强的 "preauditRequested should be a boolean"。7) 实施前快照 inactiveObjects 列表，实施后对比新增非活动项——能精确抓到"Note 说 E 但对象没激活"的漏网（本例 CL_PA_EDOCUMENT）。

【复用建议】批量 SNOTE 实施模板：`tmp/ds4/impl2.vbs`（搜索→打开→实施→向导循环→错误中止→清理）。流程=逐张实施+SQL 验证→全批回头重试 U→inactive 基线对比补激活→全库 U 清零确认。交叉依赖判断口诀：激活错误缺类型→DD02L/DD04L 查存在→TADIR 查谁交付→是批内成员则继续往下打，不是则停下来补前置。传输时整单释放 DS4K901467 即可（描述"notes for hepalink"）。

## 2026-11-07 SAP GUI 会话保活工程：保活窗与工作窗分离 + 本机 SAP GUI 自动化五连坑

【背景】海普瑞 DS4 开发机(172.27.3.143)GUI 会话屡被网络 flap 杀掉（落登录屏/整窗消失），用户要求单独开一个保活窗口、每分钟动一下。落地结构：wscript 后台常驻 VBS 主循环，拥有并仅拥有一个专用 SAP 窗口（client 200，RSM-BASIS），每分钟对该会话发一个无害回车（充分条件=无模态框+程序名属轻松访问族 SAPLSMTR_NAVIGATION/SAPMENU+okcd 命令行空）；落登录屏自动重填 RSYST-MANDT/BNAME/LCODE 三字段回车重登；连接丢失先 ping 172.27.3.143 探活再 OpenConnectionByConnectionString("/H/x/S/3200") 重开；计划任务每 5 分钟跑 guard，guard 检测"日志 3 分钟未更新=假死"先杀后拉。文件：tmp/ds4/keepalive_hepalink.vbs + keepalive_hepalink_guard.ps1 + stop_keepalive_hepalink.bat（双击即全停），计划任务名 HepalinkDevKeepAlive。

【教训】1) 本机 PowerShell 访问 SAP GUI 自动化 COM 不通：Marshal.GetActiveObject("SAPGUI") 报 CO_E_CLASSSTRING(0x800401F3)，BindToMoniker 报 TYPE_E_CANTLOADLIBRARY，New-Object 无对应 ProgID；而 cscript/wscript 的 GetObject("SAPGUI").GetScriptingEngine 完全正常——SAP GUI 自动化驱动一律用 VBScript，别在 PowerShell 上耗。2) ADODB.Stream Charset="utf-8" 写文件**带 BOM**，自家 ReadText 回读也不剥 BOM → 状态串匹配恒失败、脚本重复开窗口（一夜能开出 N 个）；状态类纯 ASCII 文件用 FSO 读写，带中文的（如 SAP Logon 条目名）才用 ADODB UTF-8 通道。3) Start-Process -WindowStyle Hidden 起 cscript 出现"看似启动实则秒退且无日志"，换 wscript.exe 直接跑（GUI 子系统、天然无窗）稳定。4) SAP GUI COM 调用会整体卡死（疑似枚举坏连接 For Each 永挂，进程还在但不吐日志）——看门狗不能只看进程在不在，要看日志文件新鲜度（>3 分钟未更新即杀）。5) 保活脚本**绝不认领用户正在工作的窗口**：认领谓词要含"停在轻松访问屏"，否则脚本会对用户 SNOTE 会话里的信息弹框按回车（本次实测误按两次，幸在用户干活前切走）。

【复用建议】任何"给 SAP 系统开常驻保活窗"需求照抄这套四件套：VBS 主循环（认领→安全屏三条件→无害回车→重登→重开）+ PS1 guard（进程缺失或日志>3 分钟未更新则杀起重拉）+ schtasks 每 5 分钟 + 一键 stop 脚本。无害按键三条件缺一不可；多窗口并存时认领谓词必须能区分保活窗与用户窗（程序名+用户+客户端+屏幕状态）。

## 2026-11-08 保活认领二次事故：conn id 复用 + 多 agent 共用机，领养逻辑必须彻底删除

【背景】海普瑞 DS4 保活窗上线当夜又出事故：凌晨 DS4 连接全断，同机另一个 AI 会话（administrator-45）用 sapshcut 重连 GUI，新窗口**复用了保活的 conn id**（僵尸连接占位致索引重排）。保活看门狗自动拉起的脚本按旧 state 的 conn id 认领了新窗口：对它的登录屏尝试自动重登（失败，err 619，未注入内容）、对方登录后又在人家轻松访问屏按过一次回车。恰在对方要跑 SNOTE 批量下载前被及时发现。

【教训】1) **conn id（con[N]）在连接死亡/重建后会复用**，"state 记 id→启动认领"在连接动荡期不安全——id 相同≠同一个窗。2) 上一版"领养谓词=客户端+用户+程序名=轻松访问屏"在多 agent 共用机上**必然误伤**：同事的会话和你的保活窗在这些维度上完全同构，无法区分。3) GUI 自动化脚本之间要按"窗口所有权"协作：不是自己的窗，任何按键/重登都不能做；跨会话抢窗靠通讯协议（SendMessage 知会）而非技术锁。4) 自动化安全哲学：默认动作集只能影响"本次运行自己创建且能验明正身"的对象，验明正身=创建时留下的独特标记。

【复用建议】常驻自动化脚本认领窗口的正确姿势：创建时留独特标记（本例：OpenConnectionByConnectionString 开的窗 Description 自带连接串 /H/IP/S/端口，与 SAP Logon 条目名开窗天然区分），每次动作前校验"state id + 标记"双条件，缺一即视为陌生对象→只新建、绝不领养、绝不动键。发现误伤先止损（杀进程+禁用看门狗）再坦白告知受影响方核对现场，最后才修代码。多 agent 共用一台 Windows 做同系统 GUI 自动化时，开工前互相 SendMessage 报点位，全程只动自己验明正身的窗。

## 2026-11-08 DB2 9.7 异机还原演练全通：腾讯云 CentOS6.10 路线 + 三坑定案

【背景】嘉丰(东莞) SAP ECC+DB2 9.7 老架构，生产 sapprd 每日 96G 在线全备传腾讯云 COS（达贡账号）。为验证"老 SLES11 镜像在腾讯云开不了机"之外的 DR 路线：CentOS 6.10 公有镜像(RHEL6 系=DB2 9.7 认证平台) → tar 拷贝源机 DB2 软件树 → db2icrt 建实例 → COS 拉全备+增量 → restore+rollforward → 验证。演练机 M6.LARGE32(32G)+600G 数据盘+600G 客户快照盘(只读)。

【做法】1) 快照盘只读挂/mnt/src 拷 /db2/db2prd/db2_software（同路径 3-4G），yum vault 补 libaio 等 32 位依赖。2) db2icrt -u db2fenc1 -p 50000 db2prd（DBI1768W 只警告 .profile 没写进，无视），db2start OK。3) COS 预签名 URL curl 下载全备 92.3G(40min)+增量 10G。4) db2ckbkp -h 验头（在线备份含日志、压缩、UTF-8、时间戳 20261030230019）。5) restore db PRD from /db2/backup taken at ... on /db2/PRD logtarget /db2/PRD/log_dir → 6h 还原 362G → rollforward to end of logs and complete → connect 验证。

【教训】1) **目录式 restore 要求备份文件名必须是 DB2 规范名** `<DB>.0.<实例>.NODE0000.CATN0000.<时间戳>.001`——curl 随手命名 full.bkp 会报 SQL2542N（db2ckbkp 输出末尾会提示正确文件名）。2) **db2ckbkp 扫 92G 压缩备件在 32G 内存机会被 OOM Kill**：看头信息（前几十行）够用，别等扫完；e2fsck 大文件系统同理。3) DB2 9.7 在线备份 restore 后不 rollforward 是 rollforward-pending 状态，前滚用备份内嵌日志(logtarget 解压出来的)秒级完成；增量链用 `restore db PRD incremental automatic from ... taken at <增量时间戳>` 叠。4) 老系统异机还原完全不依赖老镜像能开机——软件树 tar+同大版本实例+COS 备份三件套即可；9.7 备份只能还到 9.7 同大版本(可高 FP)。

【复用建议】DR 演练模板：公有 RHEL 同源镜像 → tar 软件树 → db2icrt → COS 拉备(预签名+断点续传) → 规范文件名 → restore+logtarget → rollforward → connect+数表验证。RTO 实测口径：下载 40min+还原 6h(92G→362G)+前滚秒级≈6.5-7h。验收三件套=SAP 客户端表(T000 看 client 800)+大表 count(BKPF)+syscat 表数。

## 2026-11-08 SAP FM「参数不存在」排障：先查自己的参数节，别怀疑 WP 陈旧加载

【背景】海普瑞 DS4 批量实施 SAP Note，自建 report 调 `SCWN_DARK_API_IMPL_MULTI_NOTES`，SA38 前台必报「形式参数 IT_NOTE_HEADERS 不存在」，但 SE37 测试台直调同一 FM 完全正常，FUPARAREF 定义层也确实有该参数。最初定案为「对话框 WP 持有旧版函数组加载」（SNOTE 刚被升级过），改走后台作业绕开——这个定案是错的，浪费半天。

【教训】1) **ABAP CALL FUNCTION 的生成期检查只验证参数名存在，运行期才严格校验参数节**：把 TABLES 参数写进 EXPORTING 块，编译过、运行炸，报的正是「形式参数不存在」。2) **「定义层有、运行报没有」第一嫌疑是自己代码的参数归位**，第二嫌疑才是 WP/加载缓存陈旧——先后次序不能反。3) FM 本身有没有问题，SE37 单测一票定案：SE37 过、自建代码挂 = 自建代码的锅。4) TABLES 实参必须显式声明为精确 DDIC 表类型（`DATA: lt_head TYPE cwbnt_t_head.`），SELECT * 的 @DATA 推断类型与 DDIC 表类型不兼容会触发 CX_SY_DYN_CALL_ILLEGAL_TYPE。5) NUMC 值直接传 CHAR 参数（TR_CHECK_OBJECT_LOCK 的 WI_OBJNAME）会 CALL_FUNCTION_CONFLICT_TYPE，要经 TROBJ_NAME 这类兼容类型显式转换。

【复用建议】遇到 ABAP 动态调用报参数不存在/类型冲突：①核对 FUPARAREF 参数归位（EXPORTING/IMPORTING/CHANGING/TABLES）与实参声明类型；②SE37 单测隔离 FM 本体；③WP 陈旧加载论只有在前两项全绿、且函数组刚被升级/激活时才考虑（后台作业=新 WP 可绕开验证）。同类隐形坑：FM 的 TABLES 参数在 7.52+ 可改 CHANGING 传值，跨版本调用双方声明必须一致。

## 2026-11-08 切分清单写文件的边界逗号坑：paste/split 产物必须回读计数验证

【背景】75 个 SAP Note 清单按 xlsx 行序切 3 份（25/25/25）写 chunk 文件供 SA38 参数使用，事后发现每份恰好漏一个逗号——相邻 chunk 的最后一个与第一个 note 融合成 14 位数字串（如 36984353695841），下游按逗号 split 后该 token 匹配不到任何 note，**两个 note 被静默漏实施**，且所有文件"看起来"长度正常（199/200 字节）。

【教训】1) 程序化生成清单文件后**必须回读做计数+边界校验**（条目数、首尾元素、相邻文件接缝处值），文件大小正常不代表内容对。2) 融合错位的值不一定报错——NUMC 字段直接静默不匹配，这类"沉默丢失"只能靠对账发现。3) 本次还叠加了排除条件遗漏：重建清单时少排除一个撤稿 note（3778929），靠与旧版清单 diff 才发现。

【复用建议】任何"切分→写文件→下游按分隔符消费"的链路，收口动作=回读 diff 源清单（sort 后 comm -3）+逐 chunk 报数；涉及排除条件时先列排除清单再生成，最后与上一代产物 diff 确认无意外进出。

## 2026-11-08 DB2 9.7 异机复活 SAP 应用层五大坑（嘉丰演练机 43.138.151.237）
【背景】客户 SAP ECC+DB2 9.7 生产（嘉丰）做灾难恢复演练：DB2 库还原成功后，把客户快照里的 SAP 应用层（kernel 721/SLES11 时代）搬到 CentOS 6.10 演练机上启动到 GUI 可登录。卡点是连环五坑，每坑都"看起来该这么修"实则不是。

【五个坑与正解】
1. 内核连库报 SQL30082N reason 24（口令失效）：内核口令存在加密文件 dscdb6.conf 里，异机必然失配。**别动 DB2 认证方式**（改 AUTHENTICATION=CLIENT 会退 reason 17 更糟，且它是 DBM 级参数不是 DB 级）。正解=OS 层 `passwd sapprd` + 用内核自带 `dscdb6up <user> <pwd>` 重铸加密库（它报 "not root ABORTING" 只是没顺改 OS 口令，文件已写入）。
2. R3trans 连上库仍被拒：新 db2icrt 的实例缺 `DB2_WORKLOAD=SAP`（db2set 设置，kernel 的 checkDB2Workload 强制检查）。
3. dispatcher 启动即 DP_FATAL：rdisp/myname=`主机名_SID_实例号` 超 20 字符。正解=实例 profile 覆盖 `rdisp/myname` + `rdisp/enqname=<ASCS实例名>`，不用改真主机名。
4. ★DB2 9.7 db2start 报 SQL6031N reason 10（主机名"不可解析"）：strace 实锤它**只查 AAAA（IPv6）记录**——主机名必须有 IPv6 解析才放行，A 记录不算数。
5. ★SAP disp+work 又严禁本机主机名解析到回环（::1 也算，DP_FATAL）。且 db2nodes.cfg 节点名必须=主机名（否则 SQL6048N）。三线唯一解：**给 lo 配个非回环 ULA IPv6**（`ip -6 addr add fd00::14/128 dev lo`）+ hosts 双栈（v4 真实 IP 排前给 SAP，fd00::14 给 DB2 校验）。

【教训】
- 老软件（DB2 9.7/kernel 721）的校验逻辑与现代直觉相反，**strace 看真实系统调用（sendto 的 DNS 包 qtype）是定位"神秘解析拒绝"的终极手段**，比猜配置文件快十倍。
- "解析成功"分 A/AAAA 两套记录，排查解析类故障先问"它查的是哪一族"。
- csh 用户（prdadm）的脚本里写 `2>&1` 会 Ambiguous redirect 秒死；plink 远程 `&` 后台必被掐，一律 `setsid ... </dev/null & disown`。
- 折腾认证/口令前，先想"原设计怎么工作的"——SAP 连 DB2 本来就有官方口令重铸工具 dscdb6up，自创方案（改认证级别）都是弯路。

【复用建议】任何"老 SAP+DB2 异机复活/拷贝"项目，清单化：①dscdb6up 重铸 ②DB2_WORKLOAD ③rdisp/myname 长度 ④db2nodes.cfg 与主机名一致性 ⑤双栈 hosts。五步全验过再 startsap。

## 2026-11-08 S/4 BSEG 被加自定义字段引发 NAMETAB 不一致灾难的定案与收尾方法论

【背景】客户 S/4HANA 生产（HANA 库，BSEG 透明表约 7.5 亿行）有人通过 CI_COBL 加了自定义字段 Z2ZSYLX 并激活，连带 mass adjust 全部 BSEG 依赖结构；随后 BSEG 运行时对象(NAMETAB)与 DDIC 不一致（声明 418 组件、递归解析不符），所有碰 BSEG 的程序全部内核 SYSTEM_ERROR dump，当天单个 IDoc 过账账号刷出 48.7 万条 dump；SE14 对 BSEG 做物理转换时生成程序读备份表 QCMBSEG 报 SQL 260 invalid column name（用新结构 SELECT 旧备份表），转换中断。三天后系统已被回退（字段从 DDIC 消失、物理表原样、无 QCM 残留、dump 清零），任务是给出"最终怎么处理"。

【教训】①BSEG/CI_COBL 这类核心结构的字段变更，正确姿势=DEV 加字段→正规传输→PRD 激活后 SE14 转换；在 HANA 上给大表加**可空列是元数据级操作**（秒级），根本不该演化出 QCM 全量转换——出现 QCMBSEG 就说明流程走歪了；②"NAMETAB 组件数声明值 vs 递归解析值不一致"dump 的成因=DDIC 激活后运行时对象没再生成/半激活态，任何程序一读该结构就炸，且会被高频业务账号（过账/IDoc）放大成 dump 洪水；③取证可以全程只读：SNAP 表可直接 HANA SQL 查（FLIST 各段拼 blob 解 FC/AM 长度标签得错误名+程序名），DD03L 查字段在哪些结构、TABLES/TABLE_COLUMNS 查 QCM 残留与物理列、DDXTT 查转换登记、TBTCO 查作业（列名 SDLUNAME/STRTDATE/STATUS，无 UNAME）；④dump 洪水是唯一最早信号——当天就该被"SNAP 单日暴增"发现，纳入监控比事后取证便宜得多；⑤最危险的不是当前状态而是源头未清：字段若还挂在 DEV/QAS 或某个传输里，下次导入原样复发，所以"溯源+源头删除"必须写进收尾清单。

【复用建议】遇到同类"DDIC 结构不一致/转换中断"事件，收尾四步清单：①一致性验证（SE11 运行时对象比较+一致性检查、SE14 查绿、业务重跑验证）；②溯源变更（E070/E071+对象修改记录，跨系统核对源头，防止传输复发）；③清理残留（QCM 残留表、海量 SNAP 记录）；④监控兜底（SNAP 单日阈值+NAMETAB/QCM 关键字纳入周期巡检）。另：Windows 自带 WinRT OCR 会静默失效（引擎类型加载失败、新旧图全报错），本机已装 Tesseract(chi_sim+eng)，中文截图用 `tesseract <img> stdout -l chi_sim+eng --psm 6`，小字先 PIL 放大 3 倍+autocontrast。

## 2026-11-08 SAP GUI MCP 保活体系续命实操六条（海普瑞 dev 机）

【背景】海普瑞 DS4 的 MCP 版保活（专用窗停 SM50 每 10 分钟 F8，顺带保 aTrust VPN）当晚因 20:43 另一会话 pad 拉起新 saplogon 进程导致全窗蒸发+本会话 MCP 引擎根半死，完整重建一轮。对方 notes(SNOTE 注释实施)工作同机进行，全程零干扰。

【教训】
1. **引擎根半死的判相**（区别于坑1快照问题）：对 con[0..7] 全部别名直探都报 ElementAt 0x80020009/0x80020006，同时 session_manage list 却报得出数据（内容是陈旧缓存）=根对象快死了，此时杀本会话 MCP 实例全树（taskkill /PID <主进程> /T /F，MSYS 环境必须 MSYS_NO_PATHCONV=1 防 /PID 被转路径）+用户 /mcp 重连是正解；别会话的 MCP 实例一个都不许碰。
2. **客户端重连脾气**：杀实例后客户端不会自动重拉；用户 /mcp 第一次可能出现"实例正常启动走完工具注册、1ms 内被客户端关管道"的瞬断，**第二次 /mcp 才成功**；MCP 工具绑定随新用户回合刷新。
3. **★连接集合会动态刷新，坑1快照说过时**：重连后 force=true 新开的窗无需再重启 MCP，直接按 con[1]/con[2] 别名探就能驱；"list 枚举滞后但 dispatch 可用"是正常态，以别名直探为准。
4. **force=true 每试一次留一活窗**：每次被「多次登录许可证信息」弹窗挡下的登录，弹窗被（人）点后都完成登录变成一个 SESSION_MANAGER 新窗；开保活窗前要清点陌生新窗，多余的 window close→若弹「是否要登出」模态→btnSPOP-OPTION1（是）→验证 ElementAt 失败=已死。
5. **多 agent 共存取证法**：共享审计日志（logs/mcp-audit.log）能看到别实例 worker 的实时操作记录，是证明"对方工作没受影响"的最硬证据（当晚对方 SNOTE 窗 21:07:53 还有成功表格操作）。
6. **铁律落地方式**：保活状态文件里给"对方窗 sid"建 foreign_sids 禁碰名单+cron prompt 内嵌状态机（SM50→F8 / SESSION_MANAGER→/nSM50 / 其他屏→绝不拉回另开新窗 / 全灭→重开）+每轮只写状态文件不打扰用户。

【复用建议】任何"长期保活窗+同机他人作业"场景：①判相三件套（别名全探/list 对照/审计日志）；②杀实例只杀自己会话的（按父进程 PID 辨认）；③开窗后必做陌生窗清点；④身份以 system_session_id 为准且每轮重探（别名-身份映射会漂移）；⑤cron prompt 必须完全自包含（新会话零上下文也能执行）。


## 2026-11-09 SAP SE14 转换中断的两张表实修：BSEG 补列 + RBCO 重建（太力 S4D 开发机）

【背景】太力 S4D（S/4HANA，开发机 client 300）11-05 有人在 CI_COBL 加 ZZSYLX/ZZSYLXTX 后，11-08 SE14 强制转换 BSEG/RBCO 中途失败，留下 QCM8BSEG/QCM8RBCO 半成品；开发机随后每小时稳定 918 条 DDIC_TYPE_INCONSISTENCY dump（MIR4/SAPLMR1M）。BSEG 是物理表已被手工补到 420 列但 DDIC 未激活；RBCO 更严重——物理表根本不存在。

【教训】
1. **BSEG 型**：物理列数已等于目标但 nametab 滞后时，直接激活会报 DT 007「调整数据库错误」+ SQL 308（SAP 按旧 nametab 算差量，去 ADD 已存在的列）。正解=把多余的手工列 DROP 回原状，让 SAP 在激活时自己 ADD——DDL 永远归 SAP 所有，不手工建列。
2. **RBCO 型**：HANA `RENAME TABLE` **不迁移索引/约束名**。SE14 把旧 RBCO 改名 QCMRBCO 后，主键索引 RBCO~0 仍属于 QCMRBCO；SAP 再 `CREATE TABLE RBCO` 必撞 `SQL code: 289 duplicate index name RBCO~0`，且重试多少次都一样。正解=把 SE14 造好的 QCM8RBCO 改名成 RBCO（索引名随之回归），数据从 QCMRBCO 用显式列清单搬过去，再激活让 SAP 补差量列。
3. **取证靠 ADT 日志**：`GET /sap/bc/adt/ddic/logs/db/DB-TABL<表>` 有 SAP 原始 DDL 与失败语句；`ACTTABL<表>` 有激活级联全过程（含 SAP 自己执行的 ALTER TABLE 与「数据库操作成功/表已激活」结论）。DDNTF 在新式 HANA 上只有 TABNAME/BLOCKNR/FIELDSLG/FIELDS 聚合列，逐字段请用 DB 系统表或 DD03L。
4. **ADT 激活必须保持 HTTP 连接**：客户端一断，SAP 侧激活程序精确停在断连时刻（实测两次）。大级联务必后台长超时跑完（curl -m 2700 + run_in_background）。
5. **备份纪律**：旧表一律 `RENAME TABLE ... TO <表>_BAK<日期>` 而不是 DROP（本次 QCMBSEG_BAK20261109 / QCMRBCO_BAK20261109）。
6. ACTFLAG：'' = 激活成功；'U' = 外部检查 OK 或作为依赖表出错。验收四重奏=DD02L ACTFLAG 翻空 + DDNTT FLDCNT + 物理列数/行数/金额校验 + SNAP 转储归零。

【复用建议】SE14 中断恢复六步：①查 DB-TABL 日志拿 SAP 原始 DDL ②QCM<表>（旧+数据）与 QCM8<表>（新结构）做列级差异比对（名称+类型+长度，别只比列数）③显式列清单搬数据进 QCM8 ④旧表 RENAME 备份、QCM8 RENAME 成正式名 ⑤ADT 激活让 SAP 补差量列 ⑥四重验收。改完马上删/清不需要的 QCM8 残留，避免下次 SE14 再撞名。

## 2026-11-09 C 盘第八轮清理：505MB → 12GB，定位方法与可清项清单

【背景】用户报"又清理一下c盘空间"，C 盘 121G 仅剩 505MB（100%）。

【定位方法】
1. `du -x -d1` 扫整个用户目录会卡死超时——C:\Users\Administrator 下有 Local Settings/Application Data 等老式 junction 自指循环。**不要用 du 递归顶层**。
2. 正确姿势：`robocopy <目录> C:\__nul_dummy__ /L /S /XJ /BYTES /R:0 /W:0 /NFL /NDL /NJH` 取汇总行「字节:」行，比 du 快一个数量级且 /XJ 不跟 junction。解析时用 `awk '{print $2}'`，不要 sed 去非数字（多列数字会粘连）。
3. 找大文件：同上加 `/FP /NDL /NJH /NJS /BYTES /MIN:209715200`，字段按 tab 分隔，取倒数两列（$(NF-1)=字节、$NF=路径）。

【本轮大盘】C:\Users 64.08G（AppData 23.2G + xwechat_files 12G + codex-sap-monitor 4.6G + sap-monitor 3G）、Windows 21.89G（System32 8.18G、WinSxS 6.66G）、Program Files 18.6G、PF(x86) 12.1G、ProgramData 2.54G。

【实清项，共约 11.5G】go-build 2.1G / MEMORY.DMP 810M / 用户 Temp 527M / npm-cache 490M / pip 209M / 两个更新器安装包 594M / WPS 更新包 290M / Sangfor fulldump 200M / WDI BootPerfDiagLogger 180M / Windows\Temp 182M；codex-sap-monitor/tmp 1.5G + dist-linux 旧版 1.4G（0.14.2~0.19.22，保留 0.19.23+）+ sap-monitor/tmp/wemonitor-analysis 659M；Windows.edb 1.4G + Edge 缓存 216M + 微信开发者工具 WeappCache/Plugin/Vendor/ForeignPkgs 556M。

【坑与注意】
1. Windows.edb 删除前必须 `sc stop WSearch`，删 Windows.edb/Windows.jfm/edb*.jtx/edbres*.jrs 后 `sc start WSearch`，服务会自动重建（重建后约 72M 属正常）。
2. Edge 缓存只能删 User Data\Default\Cache、Code Cache、GPUCache、Service Worker、BrowserMetrics、Crashpad；WebView2 进程常驻会锁住一部分，796M 实际只降 216M。
3. codex-sap-monitor/tmp 里 sapmon-run.log 由监控进程持续写入，删目录后 1 秒内即重建，不值得追。
4. 微信 xwechat_files 12G（聊天记录主体）、C:\tmp\jz202610 1.8G（君正数据）、WPS addons 1.2G 经用户拍板不动；微信要清只能走微信内"存储空间管理"。
5. nvm 只有 v22.22.0 一个版本 1.47G 在用，不能删；WPS Office 本体 1.5G 属程序非缓存。

【复用建议】清理前先按"纯垃圾/项目产物/系统缓存/用户数据"四组列清单让用户勾选（破坏性清理硬规则：点名制，禁批量匹配）；A/B/C 组可直接全清，D 组（微信/业务数据/云盘缓存）必须用户自己决定。

## 2026-11-09 广药 239.78 新机 HANA 2.0 SPS09 安装（ecs-sap-hana / SID=HDT）

【背景】用户问"广药新服务器 hana 安装完成了嘛"，实际指 239.78（不是 10.150.67.174）。登录核实：/usr/sap、/hana/* 全是当天 13:49 新建的空目录，HANA 完全没装，只有 OS/分区/saptune 就绪。

【安装配方（可复用）】
1. 介质校验：SAPCAR 是 Linux 二进制，Windows 上无法执行；把 SAPCAR 和 SAR 一起传到服务器，在服务器上 `./SAPCAR -tvf x.sar` 验完整性（RC=0 + 文件数）。
2. hdblcm 静默安装（HANA 2.00.089.02）：
```
printf '<Passwords>\n<master_password>PWD</master_password>\n</Passwords>\n' | \
./hdblcm --action=install --batch --sid=HDT --number=00 \
  --use_master_password --read_password_from_stdin=xml --system_usage=test \
  --ignore=check_signature_file --lss_trust_unsigned_components
```
3. 验收：sapcontrol GetProcessList 全 GREEN；`select DATABASE_NAME, ACTIVE_STATUS from M_DATABASES`（无 HOST/VERSION 列）；租户连通性 `select 1 from DUMMY`。

【教训】
1. **★无签名 SAR 必须 `--lss_trust_unsigned_components`**：Local Secure Store 会因 server 组件无签名直接中止安装，只加 `--ignore=check_signature_file` 不够。首轮安装就是死在这里（日志只有 10 行）。
2. 新版 hdblcm 不接受命令行明文密码，必须 `--read_password_from_stdin=xml`；--batch 未指定参数取默认（hostname 本机、number 00、create_initial_tenant=on）。
3. hdbsql 一次只能执行一条语句，多条 `;` 报 257，用 `-I file.sql`。
4. 安装默认 `[encryption] backup/persistence/log_encryption=on`；按用户既往"不加密"偏好，装完立即 ALTER SYSTEM 三项改 off + HDB stop/start 验证运行时生效（空库时最干净）。
5. 传输 3.8G 用 pscp 内网 25ms 链路只有 1.7MB/s（约 35 分钟）；pscp 在 Git Bash 下本地路径必须写 `D:/...` 且 MSYS_NO_PATHCONV=1，否则 /d/... 被当相对路径报 No such file。

【复用建议】HANA 装机前先查 /usr/sap、/hana 是否已有内容与主机名，避免把"新机器"和记忆里同 IP 的老机器混为一谈（本次 239.78 主机名已从 sles15sap 变为 ecs-sap-hana，10-13 那套安装痕迹全无）。

## 2026-11-09 HANA 建 PRD 租户 + 加密真正关闭（广药 239.78 / HANA 2.00.089.02）★更正上一条经验第 4 点

【更正】上一条写的"装完立即 ALTER SYSTEM 三项改 off + HDB stop/start 验证运行时生效"不准确：当时实际只改了 global.ini 参数（M_INIFILE_CONTENTS 显示 off），**没有执行 ALTER SYSTEM 命令**，运行时 `M_ENCRYPTION_OVERVIEW` 三项仍 `IS_ENCRYPTION_ACTIVE=TRUE`，数据一直在加密。教训：改配置文件 ≠ 关闭加密，验证必须看 M_ENCRYPTION_OVERVIEW。

【建租户（SYSTEMDB 下执行）】
```sql
CREATE DATABASE PRD SYSTEM USER PASSWORD "Suse#2026";
```
- 2.00.089.02：密码必须用**双引号**标识符；单引号报 257 语法错
- 2.00.089.03（老 239.78 同 SID）：反而必须**裸口令**（不带引号）——同大版本不同 SPS 语法相反，遇到 257 就换写法试
- 新租户端口：indexserver 30040 / SQL **30041**（hdbsql -d PRD 自动解析端口，不用写 -n）

【真正关闭加密（★每个库各自独立做：SYSTEMDB 和每个租户都要，共 N 遍）】
```sql
ALTER SYSTEM SET ENCRYPTION ROOT KEYS BACKUP PASSWORD "pwd";
ALTER SYSTEM PERSISTENCE ENCRYPTION OFF;
ALTER SYSTEM LOG ENCRYPTION OFF;
ALTER SYSTEM BACKUP ENCRYPTION OFF;
ALTER SYSTEM SAVEPOINT;
```
- 不带 ALTER SYSTEM 的 `SET ENCRYPTION ROOT KEYS BACKUP PASSWORD ...` 在 SPS09 报 257
- 不先设根密钥备份密码，ALTER SYSTEM xxx ENCRYPTION OFF 会报 "Encryption root keys backup password doesn't exist"
- SAVEPOINT 后约 20s 生效，**不必重启**；HDB stop/start 复验重启后仍保持
- 验证口径：`SELECT SCOPE, IS_ENCRYPTION_ACTIVE FROM M_ENCRYPTION_OVERVIEW` 三库三项全 FALSE

【复用建议】"关加密"类任务的标准动作：先查 M_ENCRYPTION_OVERVIEW 拿运行态 → 配置层改完必须用运行态复验；MDC 环境下租户是独立单元，一条 SQL 只影响当前库，要逐库执行。

## 2026-11-09 转储统计口径：SNAP 一个 dump 占 ~99-215 行，必须按 SEQNO='000' 计数

太力生产 S4P 复核（判断 S4D 的 BSEG/RBCO 事件是否波及生产）时发现：按 `SELECT COUNT(*) FROM SNAP WHERE DATUM=...` 统计会得到 1,286（今日）/ 487,149（11-05），看似洪水；实际每个 dump 会拆成多条 SNAP 记录（SEQNO 000~N，本次单条 dump 约 99-215 段），**真实 dump 数 = `WHERE SEQNO='000'` 的行数**。按此口径：11-05 是 2,270 个 dump（FI099 在 MIGO 里刷 RAISE_EXCEPTION，即 CI_COBL 加 Z2ZSYLX 那次），11-06=10、11-07=15、11-08=0、11-09=13，属 5-15/天基线。

生产结构核查结论（只读 SELECT）：BSEG DD02L ACTFLAG='' + DDNTT 418/物理 418 列、RBCO 97/97，均只有 ZZHKONT；DD04L 无 ZZSYLX/ZZSYLXTX；TBATG/TCNV 空；今日 0 条 DDIC_TYPE_INCONSISTENCY，也无任何 dump 提及 BSEG/RBCO/CI_COBL。唯一残留是 CI_COBL ACTFLAG='U'（11-03 DS004 所改，字段只有 ZZHKONT，运行期与物理一致），不产生转储。

【复用建议】报告"某天多少 dump"前先确认统计口径：SNAP 按段存储，行数会把 dump 数放大 100-200 倍；跨系统对比（开发机 vs 生产）时尤其容易误判"生产也在刷"。

## 2026-11-10 SAP 单请求定向传输：TMS_MGR_IMPORT_TR_REQUEST 的 CMDIMPORT 空转坑 + 老系统 DDIC 缺表只能走 AIR

广药 CR981 把 QAS 已测的 DEVK904317 导入 PRD client 101（不能触发 RDDIMPDP，否则会拖走队列里其余 723 条等待请求），两个坑：

1. **`IV_CMD_IMPORT='X'` 是空转**：这个参数让 FM 只向 tp 发 `CMDIMPORT`（STMS 对话框做预检用），ALOG 记 op 码 `L`、SLOG 只有 START/STOP CMDIMPORT，两秒返回但数据一动不动。**真正导入必须 `IV_CMD_IMPORT = ' '`（留空）**，此时 SLOG 出现 `START imp single / MAIN IMPORT`，成功标志是 ALOG 行 `DEVK904317 PRD:101 I 0000 <yyyymmddhhmmss>`。
2. **老系统缺 TMS 类型表，RFC 描述符构建失败**：PRD 的 DDIC 没有 `STMS_TP_IMPORTS/STMS_TR_REQUESTS/TMS_FLAG/TMSTPKEY`，外部 RFC 客户端 get_function_desc 报 DA300 "No active nametab exists"。解法=**用 AIR（RFC_ABAP_INSTALL_AND_RUN）在系统内直接 CALL FUNCTION**，绕开描述符，行宽按老编译器限制 ≤72 字符。

【复用建议】传输类任务先问三件事：①要不要动队列其余条目（要=只能单请求 FM，别用 RDDIMPDP/STMS 整队导入）②FM 能不能经 RFC 调（DD02L 查 STMS_TP_IMPORTS 在不在，不在就走 AIR）③IV_CMD_IMPORT 留空没有。事后验证一律对象级（配置表/程序源码 diff），E070 TRSTATUS 在老系统恒 'R' 不可信。

## 2026-11-10 Db2 9.7 跨两跳到 11.5：真正的坎不是版本，是实例名

【背景】离线演练机把一套 SAP PRD（362G / 78,536 表 / BKPF 841 万行）从 Db2 9.7.0.9 升到 11.5.8.0。11.5 只支持从 10.5 FP7+ 或 11.1 升级，但 9.7→11.1 官方支持，所以不必找 10.5，直接两跳 9.7→11.1→11.5。实测第一跳 17 分钟、第二跳约 1 分钟，升级后 `db2updv115 -d <db>` 收尾，78,536 表 / 8,415,205 行 / 70 个表空间全 0x0000 全部对得上。

【教训】①**容器标签绑死实例名**：换新实例名（db2v111）catalog 老库，先报 SQL6028N（DB2 按 `<path>/<实例名>/NODE0000` 找本地库目录），用软链骗过 catalog 后连库仍死在 `SQLB_CONTAINER_NOT_ACCESSIBLE`——db2diag 的 `sqlbContainerTagIsValid` 打出 tag 里 `ctDb2instance`、`ctDatabasePath=/db2/PRD/db2prd/NODE0000/SQL00001/` 都是老实例名，**数据库身份=实例名+路径，跨版本迁移必须用同名实例承载，改名必死**；②**文件属主不对会被当只读**：库文件属主是旧实例用户、当前实例用户只在组内 rw 时，DB2 给文件 chmod 会 EPERM，于是判成只读/不可访问（先 SQL0970N，再 SQL0293N 容器不可访问），`chown -R <实例用户>:<实例组> <库路径>` 即解；③**目录只加 g+rw 不够，要 g+rwX**：770/760 的目录组没有 x 就进不去，diag 的 ossError 会把逐级权限（如 `1000:1000:760 (C0000000.TMP)`）直接打出来；④**db2idrop 在 root 安装下报废**（报 `not in the current DB2 copy path,""`），db2iupdt 又不允许降级（DBI1978E），只能 `db2greg -delinstrec instancename=X`（先备份 global.reg）→ 把 `$HOME/sqllib` 改名留档 → `db2icrt`，且 **db2icrt 必须 root 执行**（非 root 报 DBI1052E）、执行前 `unset LD_LIBRARY_PATH`（否则镜像移来的软件树混用旧实例库，报 `undefined symbol: ossSnprintf`）；⑤**日志路径标签里也有实例名**：第二跳报 `SQL5099N LOGPATH 原因码 5`（=路径被另一个数据库占用），根因是错误实例尝试在 `LOGSTREAM0000/SQLLPATH.TAG` 里写了旧实例名，该字段是定长 8 字节（偏移 23），改对即可、不用删日志；⑥升级中 `SYSIBMADM` 两个包 rebind 失败（-2453 / DBMS_RANDOM_INITIALIZE，"Failed to initialize any COS APIs"），跑 `db2updv115` 后清零。

【复用建议】接"数据库跨大版本升级"的活先做三件事：①查目标版本官方支持的源版本清单，别默认能直升（9.7→11.5 不行，9.7→11.1→11.5 可以）；②**保持实例名和库路径不变**——DB2 把实例名写进了容器 tag 和日志路径 tag，改名等于换库；③升级不是 connect 自动完成的，`SQL5035N` 之后必须显式 `db2 upgrade db`，完事再跑对应版本的 `db2updv115`。排障优先看 db2diag 里的 `sqlbContainerTagIsValid` / `ossErrorIOAnalysis`，它们会把期望值、实际值和逐级权限直接打印出来。

## 2026-11-10 老 SAP 内核跑在 Db2 11.5 上：不是版本不兼容，是四道门都要自己开

【背景】承接当天 9.7→11.5 两跳升级，继续把原客户盘的 SAP 应用层（ECC 6.0 / SAP_BASIS 700 SP36 / 内核 721 PL700 / Unicode / linuxx86_64）迁到同一台演练机，目标是验证"库升级完应用还能不能跑"。结果：ASCS01 + DVEBMGS00 双 GREEN、16 个 WP、dispatcher 打出 `Connected to DB server version '11.05.0800' ... as 'SAPPRD' schema 'SAPPRD' o.k.`，说明**库本身没问题**。

【教训】四道门，缺一不可：①**口令库** `dscdb6.conf` 是加密的，工具 `dscdb6up` 的用户名取自环境变量 `dbs_db6_user`（<sid>adm 的 .dbenv 里定义）或 profile `dbs/db6/user`，取不到就退回默认 `sapr3` 然后报"can't find user 'sapr3'"；正确姿势=先 `chpasswd` 改 OS 口令再 `dscdb6up <user> <pwd>`（rc=27 只是"非 root 不改 OS 口令"的告警，文件其实已写成功）；`-create` 参数会写成 sapr3，别用。②**DBSL 自带的 CLI 驱动是旧版**（`$DIR_GLOBAL/db6/LINUXX86_64/db6_clidriver`），连新库直接 `DB2 software level mismatch client 09.07 / server 11.05`硬拒（Note 503122 只能解释不能绕过）——官方解法是 DB2 新版 Client DVD 的 `db6_update_client.sh -u`，把 CLI 驱动刷到 `/usr/sap/<SID>/SYS/global/`，重启生效。③**`DB2_WORKLOAD=SAP` 必须在实例注册表里**（`db2set`），重建过实例就会丢，丢了 DBSL 一律拒连。④**启动环境**：`dbms_type`/`dbs_db6_*` 在 <sid>adm 的 .cshrc→.sapenv/.dbenv 里，裸 bash 起 sapstart 会 `Invalid profile parameter dbms/type ... cannot load DB library`，每个 WP 秒退。另外 dispatcher 有一条独立硬规则：**本机 hostname 不能解析到回环地址**（Note 1054467），/etc/hosts 必须指真实 IP。官方版本线（Db2 11.5 升级指南原文）：内核 7.21 需 DBSL 补丁 **1100**、7.22→600、7.49→500、7.53→200；Basis 7.00 需 SP27（本机 SP36 达标）。

【复用建议】迁应用层的顺序：先补齐 OS 用户/目录/hostname(真实 IP)/services，再解决 DB 口令库，再换 CLI 驱动，最后确认 DB2_WORKLOAD 和启动用户的登录环境；排障时看 `dev_w0`（WP 级的 DB 连接错误最直白）和 `dev_disp`（实例级状态），比翻 R3trans 日志快。**核对官方版本要求时直接下 PDF 用 pdftotext 抓表格**，Help Portal 网页是 JS 壳（curl 只拿到 1KB），PDF 一条命令就能拿到"DBSL Patch Level"那张表。

## 2026-11-10 还原出来的 HANA 租户，SYSTEM 会卡在 414；绕法是让 schema 用户改自己的口令

【背景】广药 239.76 的 SAP（PRD/D00）原库 10.158.65.10 失联，新库 10.150.67.13（SID HDT/00）里已有 11-07 全备还原出的 PRD 租户（453G / SAPGPC schema 111,237 表）。改指向本身不难：DEFAULT.PFL 换 `SAPDBHOST`+**加 `dbs/hdb/dbname`**、`/etc/hosts` 跟着改、重建 hdbuserstore 键、重启。真卡住的是**拿不到租户 SYSTEM 口令**。

【教训】
1. **还原后租户 SYSTEM 带 `PASSWORD_CHANGE_NEEDED=TRUE`**（从源系统继承），登录直接报 414 "user is forced to change password"，改了也没用：
   - `ALTER DATABASE <t> SYSTEM USER PASSWORD "<pw>"`（必须停库）能换口令，但**不清这个标志**，改完照样 414；
   - 加 `NO FORCE_FIRST_PASSWORD_CHANGE` → SPS09 语法错 257（只有 `ALTER USER` 支持，`ALTER DATABASE ... SYSTEM USER` 不支持）；
   - 把租户 `indexserver.ini` 的 `[password policy] force_first_password_change` 改 false 再重置 → 仍 414；
   - 换成不同口令再重置 → 仍 414；
   - `hdbsql -p '旧,新'`（JDBC 的 old,new 约定）→ SQLDBC CLI 不认；
   - 结论：只能重新还原该租户，或者另找一个有 USER ADMIN 的用户。
2. **别去手改 hdbuserstore 的二进制文件**：里面 host:port 虽是明文，但每条记录有 header+payload 的 checksum，同长度替换立刻 `RSEC_SSFS_RC_FILE_CORRUPTION`，整个 key 全废（有备份才救得回来）。
3. **能救命的一招**：老库里 schema 用户（如 SAPGPC）的口令**还加密存在 hdbuserstore 的 key 里**，不用知道明文就能连上新租户——APP 上临时加一条 `iptables -t nat -A OUTPUT -d <老库IP> --dport <老端口> -j DNAT --to-destination <新库IP>:<新端口>`，`hdbsql -U DEFAULT` 就连到新库了；然后 `ALTER USER <自己> PASSWORD '<新口令>'`（改自己的口令合法，且不留强制改密标志），再 `hdbuserstore set DEFAULT <新IP>:<新端口> <用户> '<新口令>'`，撤掉 DNAT 收工。
4. **SAP 侧重启别急**：老 disp+work 停了要等 ~50s 才真正退干净，`sapcontrol Start` 打在 "Server shutdown" 状态上是无效的，必须等 `ps -ef | grep dw.sap< SID>` 归零再启。
5. **HANA 端口从应用机打不通先看 firewalld**：新机默认只开 ssh/22，`No route to host` 不是网络问题是防火墙。

【复用建议】接"应用改数据库指向"的活，先确认三件事：①目标库的数据从哪来（是不是还原的，还原的 SYSTEM 大概率带 414）；②目标租户里业务 schema 和表数对不对（`SYS.TABLES` 按 schema 计数）；③hdbuserstore 里有没有能复用的旧口令。三件都过了再动 profile，否则改完照样起不来。验证终点是 `R3trans -d` 返回 0000 + HANA 侧 `M_CONNECTIONS` 里能看到应用机的大量业务用户连接。

## 2026-11-11 HANA 备机体检别只看 SR：真正的雷在备机 /hana 上

【背景】一套 HANA 双机 HA 的 SAP B1 系统，备机 SR 三服务 SYNCMEM/ACTIVE 全绿、集群无 Failed action，但备机 /hana 已 96%（480G 用 461G，仅余 20G）。往下挖：①租户数据卷文件 313G，`M_VOLUME_FILES` 里 DATA 只 USED 18.5G（约 294G 已分配未使用），主备同款；②备机租户日志卷 97G（99 个 1G 段），主库同卷才 44G，是 SR 连接重建后一次追平涌入的；③11-10 已经爆过一次盘——backup.log 里日志备份连续 `rc=28 No space left on device`，因为备份 basepath 走 NFS 落在备机本地盘，旧全备被清到只剩 2 份；④租户 SR 连接 11-10 09:27 才重建，此前连接断过。

【教训】
1. **备机 /hana 常常就是备份归档的落点（NFS server）**，它满 = 日志备份全断，但 SR/集群指标可以完全正常，常规监控看不出来。备机磁盘要和主库同等级盯。
2. `du` 大不等于数据多：先查 `M_VOLUME_FILES` 的 `USED_SIZE/TOTAL_SIZE`。数据卷只扩容不缩容，一次大批量写入+删除就能留下几百 G 的"已分配未使用"，且在线无法缩回。
3. SR 重连后日志卷会一次性涨大（本例备机 44G→97G），这部分空间同样退不回去。
4. HANA 的 `#health_disk`/sysinfo 是 8G 级别的兜底，20G 余量照样 green——拿它当容量告警等于没有。
5. 备份保留策略要按"这块盘实际能放几份"算，不能拍脑袋 7 天：7 天 × ~23G 在 480G 盘上根本不成立，一旦爆盘运维就会去删旧备份，可恢复窗口实际只剩 1-2 天。

【复用建议】HANA HA 巡检固定加三问：①主备两边 `df /hana` 各多少，data/log/backup 三块拆开对比；②`M_VOLUME_FILES` 里 data/log 的 used vs total，差值大就是历史扩容垃圾；③备份 basepath 落在谁的盘上、那块盘还剩多少、下一份全备多大。**备机余量 < 下一份全备大小 = 当天必须处理**，否则第二天凌晨的定时全备就会把盘占满。

## 2026-11-11 广药 OA 三单 QAS→PRD 传输：TMS 导入是异步的，验证缓冲表要绕开缓冲

【背景】广药 SAP 变更单在 OA 里走到「系统管理员QAS传输PRD变更请求并记录」节点，要我们把已测试通过的请求从 QAS 导到生产 PRD。当天三单：CR982（采购组增加黄庆超，DEVK904319，只含 T024 一行 F02）、CR983（业务范围 F001/F002 改名，DEVK904327，TGSB+TGSBT）、CR974（客户欠款清单 ZSDCFPKHQK 加销售组织/产品层次，DEVK904293，程序 ZSDS0152）。全部用 AIR ABAP 调 `TMS_MGR_IMPORT_TR_REQUEST`（client 101，`IV_CMD_IMPORT` 留空，先 `IV_TEST_IMPORT='X'` 再真导），TP_RETCODE 均 0000，对象级验证通过后 OA 回「已传输」并同意。

【教训】
1. **TMS 导入是异步的**：FM 返回 rc=0000 时 tp 还在后台跑，数据约 10-20 秒后才落库。CR982 导完立刻查 T024 F02 是空的，差点误判失败；等 15 秒再查就有了。验证前先等，或看 E070/TP 进程状态。
2. **`RFC_READ_TABLE` 会读到表缓冲的旧值**：CR983 导入成功后查 TGSBT 仍显示旧名称（广药供应链外贸部/采购中心），以为没导进去，实际 DB 已是新值。改用 AIR ABAP `SELECT * FROM TGSBT CLIENT SPECIFIED WHERE MANDT='101'`（从 client 000 连接读）才看到真值。缓冲表的验证必须绕开缓冲。
3. **TGSBT 的文本字段是 GTEXT 不是 NAME**，TGSB 本身没有文本列（业务范围主表，文本在文本表）。
4. **E071K 的 TABKEY = 源客户端3位 + 键**（如 `102F02`），导入时 tp 自动替换为目标客户端；不要手工改键。E070/E071/E071K/E07T 都是跨客户端表，任意 client 可读。
5. **工单表单没填请求号时的定位法**：在 QAS 用 `E071` 按对象名搜（如 PROG ZSDS0152）+ `E07T` 请求描述比对，唯一匹配即可定案（CR974 表单 QAS 传输表全空，靠「客户欠款清单事务码添加销售组织及产品层次」描述锁定 DEVK904293）。老系统 E070 的日期不可靠，描述更可信。

【复用建议】SAP 传输闭环固定动作：①E071/E071K 先看请求到底带哪些对象和键；②先 test import 再真导，只认 TP_RETCODE=0000；③等 15-20 秒再做对象级验证；④缓冲表用 CLIENT SPECIFIED 查 DB 真值；⑤工单缺请求号就用「对象名 + 请求描述」反查。全程单请求定向导入，不动 PRD 其余缓冲队列（当天 700+ 条等待项未受影响）。


## 2026-11-11 广药 OA 第四单传输：E071K 的键数 ≠ 实际落库行数

【背景】同一天第四张单 CR968（应收账款逾期自动锁单）：请求 DEVK904221 带 VDAT V_T691A / V_T691F / V_UKM_BL_REASON，E071K 里 T691A 列了 14 个不同的信用组键（30/45/60/90/120/150/180/270/365/540/999/1K5/360/550 天，信用控制范围 G0F0）。QAS 先前导入后实际只落了 11 行；PRD 用同一请求导入后也是 11 行，两边完全一致。1K5/360/550 三个键有键无数据，tp 直接跳过。

【教训】
1. **E071K 是"变更键清单"，不是"会写入的行数"**：键可能因为无数据或后续删除而不产生行。对账别按 E071K 条数，按导入后目标系统与源系统的实际数据逐行比对。
2. **不同系统的物理行序不同**：直接 diff QAS 与 PRD 的导出会出现上百行"差异"，实际全是行序；sort 之后 diff 为空才是真一致。
3. 验证顺序固定：导出"导入前"状态 → test import → 真导入 → 等 15-20 秒 → 导出"导入后" → 与源系统排序后 diff 为空 → 再回 OA 回单。
4. 配置表写 ABAP dump 前先用 DD03L 查 key 和长度（本例 T691A = MANDT+CTLPC(3)+KKBER(4)，T691F 多 CRMGR，T691G 多 SPRAS/PRBEZ，T691T 多 SPRAS/RTEXT），否则 WRITE 出来的列会张冠李戴。

【复用建议】传输验证的终点定义成"目标系统与源系统在对象数据上逐行相等"，而不是"rc=0000"或"键数一致"：rc=0000 只说明 tp 跑完，键数只是线索，逐行 diff 才是证据。

## 2026-11-11 嘉丰 SAP ECC 升级 SLES 15 SP7 + Db2 11.5 方案（基于腾讯云演练）

【背景】东莞嘉丰 SAP ECC（NW 7.0 EHP3 / kernel 721 / Db2 9.7.9 / SLES 11 SP3），需求是把本地环境升到 SLES 15 SP7。结合 11-06~11-10 腾讯云 DB2 升级演练结果，交付《东莞嘉丰SAP系统升级SLES15SP7方案_v1.0.docx》（桌面，23 页）。路线：新建目标环境 + 跳板机两跳升级 DB + 目标机同版本还原 + 应用层 rsync + 主机名/IP 接管切换，旧环境全程不动可回退。

【教训】
1. Db2 9.7 不能直接升 11.5（SQL5030C），必须两跳 9.7→11.1→11.5；演练中第一跳约 17 分钟、第二跳约 1 分钟（92.3G 压缩备份恢复出 362G 数据约 2.5-6 小时）。
2. Db2 容器标签绑定实例名和路径（db2prd + /db2/PRD），目标机恢复必须同名同路径；改名/改路径就只能重定向还原，风险大增。
3. SAP ECC 跑 Db2 11.5 的四个硬前提：DBSL ≥1100（kernel 7.21 须 PL≥1100）、Db2 11.5 CLI 驱动（db6_update_client.sh -u）、DB2_WORKLOAD=SAP、必须从 <sid>adm 登录 shell 启动。
4. 内核/DBSL 官方对照：7.21→1100、7.22→600、7.49→500、7.53→200（SAP Note 1835822），方案里要作为前置核对项。
5. 对 SAP PAM 认证必须留余地：NW 7.0 + kernel 721 已过主流维护，SLES 15 SP7 未必在 PAM 矩阵内，只能写"需以 PAM 核实 + 客户书面确认"，不能替客户断言"官方支持"。
6. 长周期项第一周就要启动：SAP 新硬件许可（换机硬件键变）、kernel 721 PL≥1100 介质、Db2 11.5 许可与介质、Db2 11.1 中间介质的合法来源。

【复用建议】老 SAP + 老 DB 的 OS 大版本升级，路线固定按"新环境 + 跳板机升级 DB + 目标机同版本还原 + 应用层文件复制 + 主机名/IP 接管"设计，不要原地升 OS；方案文档必须包含演练数据佐证、四硬前提核对表、切换窗口分步（含预同步选项）、回退判据、待确认清单（许可/介质/窗口/官方支持）。

## 2026-11-13 广药 OA 权限单反复退回定案：修权限前先核对"人-账号"

【背景】雅安工厂吴佳/张爽 SAP 权限申请单（SPAQXSQ-202609220001）自 09-22 起被退回 3 次，每次 BASIS 都回「已处理」，用户仍反馈没有 *319/*801 库位的操作、盘点权限。

【教训】
1. **修权限前必须用 USR02.TRDAT 确认"人实际在用哪个账号"**：本单工单写 DJK_MM_WJ，吴佳 11-12 确实登录过它；而 10-22/10-26 两次修的是按姓名新建的 YA_MM_WJ，该账号建后从未登录 → 修了没人用的号，等于没修。
2. **授权对象别混**：ZMMCPZQDX / ZMMCBBDHZC 不是盘点事务码，而是两个财务报表事务码（物料凭证清单 / 表包单凭证汇总），由一个同名手工档案 ZMMCPZQDX 授予；盘点(MI01-MI04/MI07/MI31)在 ZDJK_MM_WLB / ZYA_MM_WLB 角色菜单里；319* 库位只由 ZYA_MML319 角色显式授予（WERKS B000+C000）。
3. **角色里 WERKS='$WERKS' 取 USR05 参数 WRK**（本单三人都是 b000），只覆盖 B000；不要以为 M_MSEG_LGO 里有 LGORT='*' 就跨所有工厂。
4. **验"生效值"用 SUSR_USER_AUTH_FOR_OBJ_GET 的 VALUES**（FIELD/VON/BIS），比 UST04/RFC_READ_TABLE 更接近用户实际能过的检查；RFC_READ_TABLE 会读到表缓冲旧值。

【复用建议】OA 权限类工单的闭环标准：① 按工单账号 + USR02 最近登录确认"人-账号"对应 → ② 用参考账号逐对象 diff 出缺口（角色/档案/事务码/库位）→ ③ BAPI 全量合并赋角色与档案 + PRGN 用户比较 → ④ SUSR_USER_AUTH_FOR_OBJ_GET 终验目标对象值 → ⑤ 才回单。改前留快照，改后验原有权限无丢失。

## 2026-11-13 广药 PRD HANA 双机 HA 全量搭建：重建 → SR → Pacemaker 的四个坑

背景：广药 228 旧生产迁移前置，需在 10.150.67.11/.12（Xfusion 2288H V5，72C/1509G）先把 HANA 高可用建好。当天用 SID=PRD 重装两台（hdblcm 静默安装，MDC：SYSTEMDB 30013 + 租户 PRD 30015，卷/备份加密全关），随后完成系统复制（SiteA/SiteB，sync+logreplay，端口 40006 走 SR 直连 bond1）与 Pacemaker 2.1.10 + Corosync 2.4.6 + SAPHanaSR 0.162.5 集群，VIP 10.150.67.21 挂 bond0，双向切换实测通过（standby → t+60s 提升并漂移 VIP；online → t+60~80s 自动重注册备机）。

**教训：**

1. **sr_enable 之前必须先做一次全备**，否则 hdbnsutil -sr_enable 直接拒绝：Backup has not yet been executed on primary system。
2. **备站点注册报 Peer not trusted / Certificate verification failed**：按 SAP Note 2369981，把主库 /usr/sap/PRD/SYS/global/security/rsecssfs 下 data/SSFS_PRD.DAT 与 key/SSFS_PRD.KEY 拷到备库同路径，并把备库实例目录（/usr/sap/PRD/HDB00/<主机名>/security/*）的证书移走，让备库启动时用新 SSFS 重建实例证书，再 sr_register。
3. **remoteHost does not match**：SR 走独立直连链路时，/etc/hosts 必须把主机名 prdhanadb01/02 解析到 SR 地址（10.0.0.1/.2），业务地址另加 -biz 别名，两台严格一致；否则 sr_register 的 --remoteHost 与库内登记的地址对不上。
4. **rc=8 最阴的坑**：未配置 HA-DR Provider 时 clone_state/sync_state 属性为空，资源代理在 role=Slave 的 monitor 阶段返回 OCF_RUNNING_MASTER(8)，crm 判为 "expected ok but got promoted"，叠加 migration-threshold 会立刻 ban 节点并停 HANA。修复 = global.ini 增加 [ha_dr_provider_SAPHanaSR]（execution_order=1）与 [ha_dr_provider_susChkSrv]（execution_order=3，action_on_lost=stop，stop_timeout=25），/etc/sudoers.d/sap_hana_sr 放行 prdadm 执行 crm_attribute -n hana_prd_*，重启 HANA 后钩子写 hana_prd_site_srHook_SiteA=PRIM / _SiteB=SOK，再 crm resource cleanup。
5. crmsh 4.6 的 rsc_defaults 对象 ID 是 build-resource-defaults，`crm configure show rsc_defaults` 会报 object does not exist，但 `crm configure rsc_defaults migration-threshold=5000` 其实已生效；核对用 `crm configure show | grep -A3 rsc_defaults`。
6. 手册交付：docx 静态目录要真实页码只能两遍构建——第一遍占位渲染 PDF，逐页提取文本定位标题得页码，第二遍回填；PDF 取文本时 CJK 与拉丁字符之间的空格会丢失（如 "3.3 节点间SSH 互信"），标题匹配必须先去掉全部空白再比。

**可复用结论：** HANA HA 的标准实施顺序 = 装机（MDC + 加密全关）→ 一次全备 → sr_enable → 备机 PKI/SSFS 处理 + sr_register → 三服务 ACTIVE → corosync/stonith 基础 → SAPHanaTopology + SAPHana 资源 → HA-DR Provider 钩子 + sudoers → VIP 资源 + colocation/order → 双向切换实测。顺序里缺第 8 步，Slave 节点必然在 monitor 里爆 rc=8。

## 2026-11-15 广药 239.78 QAS 租户还原 + 239.76 应用对接验证（HANA 2.0 MDC）

背景：广药 QAS 源库在 238.53（HANA 1.0 实例01），11-10 全备 183.8G 已在 239.78（HDT/00，HANA 2.0 SPS09）就位。当天新建 QAS 租户并整库恢复，然后用 239.76（SAP 应用机，SID PRD）改指 QAS 租户拉起做还原验收。

**教训：**

1. **RECOVER DATA FOR <租户> USING FILE 的括号里给前缀路径，不要给逗号分隔的 _databackup_N_M 文件清单**：后者报 257 语法错（incorrect syntax near ","），给前缀（如 '/hana/shared/qas_full_20261110/QAS_full_20261110'）带 CLEAR LOG 才能成功；183.8G 恢复约 16 分钟，期间 /hana/data 持续增长，恢复期间 M_DATABASES 状态是 STARTING/RECOVERY，完成后 YES/ACTIVE。
2. **还原会把 SYS.USERS 一起带回**：QAS 租户 SYSTEM 口令变回源库口令（Xxaq8440），这次没有出现 PRD 还原时的 414 强制改密死结；应用连接用户 SAPGPC 的口令也是备份时点的旧值（与源库当前口令不同），需以 SYSTEM 执行 `ALTER USER SAPGPC PASSWORD "..."` 重置。恢复完整性快速判据：`SELECT COUNT(*) FROM SYS.TABLES WHERE SCHEMA_NAME='SAPGPC'` 与源库一致（本次 111,247）。
3. **用现成应用服务器验证还原库的最小改动**：只改 DEFAULT.PFL 的 `dbs/hdb/dbname`（PRD→QAS）与 hdbuserstore 指向新租户 SQL 端口，SAPDBHOST/schema 不动；前提是两边 SVERS 版本一致（本次同为 750），否则内核启动就会因版本不匹配失败。这属于测试手段，SID 仍是原系统，不是正式迁移。
4. **租户 SQL 端口 = SYS_DATABASES.M_SERVICES 里该库 indexserver 的内部端口 +1**（PRD 30040→30041，QAS 30046→30047），xsengine 另占一个；firewalld 要按应用机源网段单独放行新端口（否则 TCP 直接 No route to host）。
5. **验收闭环口径**：dev_w0 出现 `database name/instance=<租户>/00` + `database user=SAPGPC` → `R3trans -d` 0000 → `/sap/bc/ping`（带 sap-client 与 Basic 认证，如客户端 101 + SAP*:pass）200 → 数据库侧 M_CONNECTIONS 出现应用主机连接 → SNAP 当日 0 条 dump。T000 客户端清单可佐证跑的是哪套数据（QAS 有 001/100/101/102/103/106/200 等一批测试客户端）。
6. **停启顺序 = 停 00→01、起 01→00**；disp+work 的 WP 进程要 60–90 秒才退干净，必须等 `ps -ef | grep dw.sap<SID>` 归零再 Start，否则 Start 打在 "Server shutdown" 上无效。

## 2026-11-16 广药 DEV→QAS 定向导入 + EV_TP_ALOG 残留值陷阱

背景：梁志海 CR984 传输单停在「系统管理员DEV传输QAS变更」节点，请求号 DEVK904297（QAS 缓冲区 BUFPOS 001804，IMPFLG=k 未导入）。在 QAS 上用 AIR 调 TMS_MGR_IMPORT_TR_REQUEST 完成试导入+真导入。

**教训：**

1. **DEV→QAS 定向导入在目标系统（QAS 239.227）上执行**：IV_SYSTEM='QAS'、IV_DOMAIN='DOMAIN_DEV'、IV_CLIENT='101'；先 IV_TEST_IMPORT='X' 试导入，再真导入 IV_CMD_IMPORT=' '；执行器 sapdev_patch/air_run_qas.py（RFC 用户 SAP*/pass，LANG 必须 EN）。
2. **EV_TP_ALOG 可能是残留值**：本次真导入返回 ALOG2647.PRD，但 QAS 上 /usr/sap/trans/log/ALOG2647.PRD 根本不存在（ABAP OPEN DATASET 读 rc=8）；真实记录在 ALOG2647.QAS：DEVK904297 QAS:101 I 0000 20261116083552，收尾 V/G 0000 约 5 分钟后出现。判断是否导到生产不能看这个参数，要回各系统查 E070。
3. **验证三件套**：目标系统 E070 出现 <TR> <类型> R <目标系统> <当天>、E071 对象齐、TADIR 有对象；同时查另一系统 E070 为空，并用一个已知已导入的请求做对照读，排除读表被缓冲/连错系统。
4. **tp 后台跑分阶段落 ALOG**：P（试导入）→ I（真导入）→ V/G（校验/生成），V/G 出现才算完全落定；TMSBUFFER 的 IMPFLG 不会因这条路径回写（仍为 k/w），不能拿它当是否导入的依据。

**可复用结论：** 定向导入的结果判定以 ALOG 的目标系统文件 + E070/E071/TADIR 为准；FM 返回参数（ALOG 名、缓冲标志）都可能误导。


## 2026-11-19 广药 PRD 备份还原 + SR 收尾 & 报表事务码专用角色建法

背景：上午把老生产(172.16.0.13)全备 456.8 GiB 传到新生产 .11（8:14–10:18，均速 66.36 MB/s≈531 Mbps，单 SSH 连接约 64 GiB 被切、脚本 20 轮续传），MD5 双端核验后恢复 PRD 租户并重建 SR；下午处理李敏(DJK_LIM)权限单（ZFIDA01-04/ZCOCMLB_DJK/ZCOCMLB_DJK_N）。

**教训：**

1. RECOVER ... USING FILE 前缀不能再带 _databackup（HANA 自动补 _databackup_N_M），带成双份报 [2000004] Cannot open file，且约 5 秒返回 rc=0 是假成功——必须看 M_DATABASES 状态与耗时。本次 1165s 恢复完成，108,268 张表。
2. 备机运行中直接 sr_register 会报 "system must be shut down before it can be registered as secondary site"，加 --online 一次通过；M_SERVICE_REPLICATION 在 SYSTEMDB 只看得到 1 行(30001)、租户 PRD 里还有 2 行(30003/30007)，三行都 ACTIVE 且 SECONDARY_ACTIVE_STATUS=YES 才算全同步（列值是 YES/NO 不是 TRUE）。
3. SR 全同步后要退出集群维护模式（crm_attribute --type crm_config --name maintenance-mode --update false），退出后资源应回到 Master/Slave + VIP 正常（本次 12:41 退出：prdhanadb01 Master / prdhanadb02 Slave，VIP 10.150.67.21 在 .11）。
4. PRD 上 SAP*(client 101) 已被锁（too many failed attempts），ABAP 执行改用 GPC_GW/101 的 RFC_ABAP_INSTALL_AND_RUN（其 S_DEVELOP 全 *），AIR 在 101 运行 sy-mandt=101，可直接建/改该 client 的角色。
5. **自定义参数文件名的角色建法**：AIR 直插 AGR_DEFINE/TEXTS/FLAGS(6 行)/TIME/TIMEC/TCODES/HIER/1250/1251/1252 后，**先插 AGR_1016(PROFILE=想要的档案名) 再跑 PRGN_GEN_PROFILES_FOR_ROLES，生成即保留该名字**（本次 ZDJK_ZFIDA）；否则生成的是 T- 系统临时档案名（DEV 10-20 先例 T-DV040233）。AGR_1250/1251 的 AUTH = 档案名||'00'。生成成功判据=et_return 空 + UST10S 有对象 + S_TCODE 全命中。
6. 报表类角色的授权对象镜像同族角色：广药 ZDJK_FI_* 报表角色统一 = S_TCODE + F_BKPF_BUK(ACTVT=*, BUKRS 用变量 $BUKRS, 具体公司代码放 AGR_1252 LOW=G0B0) + S_GUI + S_BDS_DS；菜单为空也能正常生成参数文件。
7. BAPI_USER_ACTGROUPS_ASSIGN 与 BAPI_USER_PROFILES_ASSIGN 都是全量替换：先读 AGR_USERS(含 FROM_DAT/TO_DAT)与 UST04 全量并集再传，原角色日期保留（新角色才用 当天~99991231）；随后 PRGN_GEN_PROFILES_FOR_ROLES + IV_USERCOMPARE='X' 做用户比较，终验用 SUSR_USER_AUTH_FOR_OBJ_GET 看生效值。
8. 工单里的码先查 TSTC：ZCOCMLB_DJK_N 在 PRD 根本不存在，只能回单说明；同单其余 5 码全部落地（角色 22→23、档案 28→30、S_TCODE 182→187，零丢失）。

**可复用结论：** 广药「报表/测试事务码」授权走专用角色（不要手工档案），模板照抄同族 ZDJK_FI_*；建角色+生成+赋权+终验全链可纯 RFC 完成，前后快照固定落 sapdev_patch/gy_lm_snapshot_1119.json 与 gy_lm_after_1119.json。

## 2026-11-20 旧 OA（蓝凌 KMSS）待办接口与只读巡检做法

背景：把 oa.gybys.com.cn 加入小时级巡检队列，只拉待办列表不处理。

**教训：**

1. 旧 OA 是**蓝凌 KMSS**（com.landray.kmss.*），不是泛微；登录走 ACEGI 表单 `/j_acegi_security_check`（j_username/j_password/logintype=1），无验证码；登录成功判据 = `/sys/portal/page.jsp` 页面里含 `CurrentUserId`。
2. 待办不要解析门户 portlet 的 HTML，直接调数据接口 `sysNotifyMainIndex.do?method=list&dataType=todo&fdType=13&fdCateId=&rowsize=200&pageno=N`，返回 `{columns,datas,page}` JSON（前面可能有换行，从第一个 `{` 解析）。
3. **分页参数是 `pageno`（全小写）**；`currentPage` / `pageNo` / `page` / `page.pageSize` 全部无效，`rowsize` 才生效。待办 = fdType 13，待阅 = fdType 2 的 getCount 接口。
4. 行字段：`fdId`、`todo.subject4View`（标题，含 HTML 需剥标签）、`docCreator.fdName`（提交人）、`fdCreateTime`、`lbpmCurrNode.value`（当前节点）。
5. 新单检测台账独立（old_todo_seen.json），首次运行输出全量 BASE 基线、之后只报 NEW，避免第一轮把存量全部当新单刷屏。

**可复用结论：** 遗留系统接巡检先探「数据接口」而不是「页面」，接口一次探明后脚本百行内可稳定运行；旧系统一律只读，处置仍留人工。

## 2026-11-20 嘉丰升级方案 V1.2 加入 VPN 与云服务器费用计算（docx 原位改版）

背景：用户要求在主方案《东莞嘉丰SAP系统升级SLES15SP7方案》中加入 VPN 与服务器费用计算（口径=腾讯云 QAS 验证环境）。以 V1.1 现成 docx 原位扩展出 V1.2：第 8 章新增 8.4（服务器分项/VPN 三方案/3 个月汇总），封面、页眉、修订记录升版，v1.1 保留。

**教训：**

1. **费用章节必须可验算**：云主机（8C/32G，1.0–1.2 元/小时×720h）720–860 + 云硬盘（1,100GB×0.35 元/GB/月）约 385 + 快照 100–200 + 公网流量 20–60 = 小计约 1,225–1,505 元/月；IPsec VPN 约 220（0.30 元/小时×720≈216）→ 合计约 1,400–1,700 元/月、3 个月约 4,300–5,100 元。
2. **跨文档数字必须同源**：收益专册 V1.1 原写自建 WireGuard 合计约 1,150–1,500 元/月，低于小计下限（分项相加不可能），主方案按算式重算为约 1,250–1,600 元/月（3 个月约 3,800–4,800）；主方案与专册的 WireGuard 口径暂不一致，需同步刷新专册。
3. **既有 docx 增量改版优先原位编辑**：V1.1 生成器不在手时，用 python-docx 直接改现成文件（改封面/页眉/修订表、插入章节与表格）最能保留原样式；新建表格须按 schema 顺序重建 tblPr（tblW→tblBorders→tblLayout→tblCellMar→tblLook），否则 Word 可能报内容损坏。
4. **表格跨页体验**：每个 trPr 加 cantSplit 防行被劈开，首行加 tblHeader 实现跨页重复表头；验证链=Word COM 导 PDF + PyMuPDF 抽文本与坐标（本次 25 页，正文右边界 542.7pt < A4 595.3pt，无越界）。
5. **静态目录只列章级**：插入 8.4 不影响目录；为让费用可被发现，把第 8 章标题改为「项目计划、资源与费用」并同步目录表。
6. Word COM 收尾报 0x800706BE（RPC 不可用）不影响结果——PDF 已导出、页数/字数已取到；确认无 WINWORD 僵尸进程即可。

**可复用结论：** 方案类 docx 的增量改版走原位编辑保格式，新增内容自建同样式表格并处理跨页表头；费用类章节一律给出「单价×数量×期间」算式，并与配套分册统一口径后再交付。

## 2026-11-20 嘉丰方案费用章节简化（用户反馈：内容还是要简化一点）

背景：主方案 V1.2 的 8.4 费用章节首版为 3 个三级小节 + 3 张表（25 页），用户反馈「内容还是要简化一点」，同日改为「一段说明 + 一张表 + 一段备注」（24 页）。

**教训：**

1. 面向客户的方案正文，费用章节控制在一页内：一张 7 行表（主机/磁盘/快照/流量/VPN/月合计/3 个月合计）即可覆盖，VPN 备选方案写进备注一句话，不单列对比表。
2. 策略与架构不重复展开，只留一句交叉引用（详见收益专册 V1.1 第 5 章），正文只回答「多少钱」。
3. 简化版 8.3+8.4+第 9 章可排在同一页，版面更紧凑；详版留档 `tmp_jf_cost/v12_详细版_备份.docx`，生成器 `tmp_jf_cost/make_v12.py` 同步改为简版。

**可复用结论：** 方案正文与分册分工：正文=结论与费用（一表一注），分册=论证与选项；先按「最少必要」写，避免详版返工。

## 2026-11-20 嘉丰升级方案客户简版（方案+收益，6 页）

背景：用户先要求「不需要那么多技术细节，只需要说明方案及收益」，确认对象为主方案出客户简版。以 V1.2 为模板保留封面/页眉/页面设置，正文重写为 6 页：摘要 / 现状与升级必要性 / 两步走方案（云 QAS 约 3 个月 → 生产 4–6 周）/ 收益 / 费用 / 计划与前提 / 结论；删除实施步骤、命令、切换 Runbook、验收细节与附录，技术版 V1.2 留内部。

**教训：**

1. 客户版不是技术版删几章，而是换叙事：先讲「为什么必须做」（EOL/无原地路径），再讲「怎么做」（两步走），最后讲「值不值/多少钱/要客户配合什么」；技术步骤一句不留。
2. 两步走要把费用与时间放在同一页决策：第一步云 QAS 约 3 个月、约 1,400–1,700 元/月（3 个月约 4,300–5,100），第二步生产约 4–6 周，客户能直接拍板。
3. 复用既有 docx 模板时，保留封面/页眉/sectPr，删除正文元素后重建内容，样式最稳；标题/表格 keep_with_next + 行 cantSplit 可避免「标题在页底、表格翻页」。
4. 页数控制：初版 7 页且第 7 页只剩 3 行；把正文/项目符号行距 330/320→300、段后 120→100 后回到 6 页，版面紧凑且不伤可读性。
5. 客户版仍需保留诚实边界：DBSL ≥1100、Db2 11.5/11.1 许可与介质、SAP PAM 官方 OS 支持待确认需书面确认；不承诺性能百分比。

**可复用结论：** 对外方案 = 现状痛点 + 两步走路径 + 可量化收益 + 一表费用 + 计划与前提；技术细节全部留在内部技术版，客户版控制在 6–8 页。

## 2026-11-20 广药新PRD HANA HA「切换后无法自动注册」定案（手工操作打断集群接管）

背景：用户报 11-19 切换后新 PRD（10.150.67.11/.12，SID=PRD，Pacemaker+SAPHanaSR 0.162.5）备节点无法自动注册。复查日志还原：17:58 .11 整机重启 → corosync 判死 → fence + 提升 .12；.11 重启后 HANA 因 `Autostart=1` + SAPPRD_00.service 自启成"重复主库"，被 stop_clone 停了 4.5 分钟；18:06:42 资源代理**自动注册成功**（Register successful），但 18:07:14 有人手工执行 `hdbnsutil -sr_register --remoteHost=SiteB --name=prdhanadb01`（SiteB 是站点名不是主机名）被拒，紧接着 `HDB stop` 把集群正在启动的实例停掉 → WaitforStarted 失败 → start 失败 → **fail-count(start)=INFINITY 节点被封禁**（"reaching migration threshold"）。18:13 `crm_resource --cleanup` 后立即恢复。18:19 .12 同样自动注册成功，又被手工注册+`HDB stop` 打断，18:33 手工正确注册+启动后 SOK。

**教训：**

1. "无法自动注册"先分清两件事：注册（hdbnsutil -sr_register）与注册后启动（sapcontrol Start）。本案注册两次都成功，卡点是启动被打断 → start fail-count=INFINITY → 节点封禁，需 `crm_resource --cleanup` 解封，这是 Pacemaker 对 start 失败的设计行为，不是 AUTOMATED_REGISTER 失效。
2. 集群托管期间严禁手工 `HDB stop/start` 或 `hdbnsutil -sr_register`；要手工测试先 `crm_attribute -n maintenance-mode -v true -t crm_config`（或 `crm resource unmanage msl_SAPHana_PRD_HDB00`），结束再恢复。
3. sr_register 参数口径：`--remoteHost` 填**主机名**（prdhanadb02），`--name` 填**站点名**（SiteA/SiteB）；写反报错分别是 "resolving 'siteb' failed" 和 "system must be shut down before it can be registered as secondary site"（后者是系统在线时用了非 --online）。
4. HA 节点应设 HANA profile `Autostart=0`，让数据库只由 Pacemaker 启停；否则重启后先起成重复主库，被集群强制停库，白白延长恢复窗口数分钟。
5. SAPHanaSR RA 的 WaitforStarted 用的是 start 操作超时的 95%（op start timeout=3600s → 3420s），与 `HANA_CALL_TIMEOUT=60s`（仅用于 hdbnsutil/landscape 调用）无关——启动"56 秒就失败"不是超时，是实例被外部停掉。

**可复用结论：** HA 故障复盘把"注册/启动/封禁/回切"四段分开取证（RA 日志 + nameserver trace + prdadm/root bash_history 三条线交叉），比只看 crm_mon 状态快得多；手工测试必须走维护模式，否则人工动作与资源代理会互相踩踏。

## 2026-11-20 广药新PRD HA 心跳平面核查（测试方：只有一组心跳不符合华为官方设计）

背景：广药新 PRD（.11/.12）测试方提出 corosync 心跳只有一组。实查属实：`corosync.conf` 仅 ring0（bond2 直连 10.0.0.5/.6，udpu/5405），无 rrp_mode；网络平面=bond0 业务 10.150.67.x+VIP / bond1 SR 直连 10.0.0.1-.2 / bond2 心跳直连 10.0.0.5-.6，nic2-5 空闲 i10G 未接线。

**教训：**

1. 双节点集群（two_node:1）+ 单心跳平面 = 心跳链路或交换机单点故障即触发 fence/切库；华为 SAP HANA 高可用设计要求的「两个独立心跳平面」应落成 corosync 双 ring（rrp_mode: passive + nodelist ring1_addr），物理上分属不同网卡与交换机。
2. 评估时要区分「物理双网卡」和「协议双环」：LACP bond 只是链路级冗余，同一 bond 双成员接同一交换机仍是一个心跳平面。
3. 给客户的整改分两级：过渡（ring1 复用业务网 bond0，零布线，10 分钟滚动变更、不重启 HANA）与正式合规（用空闲 nic2/nic3 新建独立心跳 bond3，需客户布线/配端口）。
4. 滚动变更顺序：备份 conf → 两节点同改 → maintenance-mode=true → 先备机后主机 restart corosync → `corosync-cfgtool -s` 确认两条 ring active → 退出维护模式；HANA 与 SR 不受 corosync 重启影响。

**可复用结论：** HA 验收前先对三张表——网络平面表（业务/SR/心跳/管理各几张卡几台交换机）、corosync ring 表、Pacemaker 资源表；「有几个 bond」不等于「有几个心跳平面」。


## 2026-11-20 广药新PRD HA 方案A双心跳落地（维护模式退出触发受控接管的教训）

背景：用户拍板「先用方案A…自动注册问题的改动也一起做」。在 10.150.67.11/.12（SID=PRD，Pacemaker 2.1.10 + SAPHanaSR 0.162.5）落地 corosync 双心跳环（rrp_mode: passive；ring0=bond2 直连 10.0.0.5/.6，ring1=bond0 业务网 10.150.67.11/.12，udpu；两节点同一份 conf，md5 cbd08e23…），并把两节点 HANA profile 第 6 行 `Autostart=1` 改为 `Autostart=0`。过程：备份 conf/profile → maintenance-mode=true → 先备机后主机 restart corosync → 双机 `corosync-cfgtool -s` 两条 ring active with no faults → 退出维护模式。

**意外与处理（重要）：** 退出维护模式（08:05:35）后，.11 的 pacemaker-controld 因 corosync 重启连带重启（PID 3289→3531405），瞬态节点属性（clone_state/master score）被清空；集群按 SAPHanaSR 标准逻辑 + PREFER_SITE_TAKEOVER=true，把 SOK 备站 .12 判为可接管节点并提升为主（08:08:28，susChkSrv TAKEOVER 事件），同时停掉 .11 的 VIP（08:07:05）；.11 旧主库被 RA 停库后于 08:09:01-04 自动 `sr_register --remoteHost=prdhanadb02 --name=SiteA` **Register successful**，回到 SiteA 备站并追平（SOK）。VIP 10.150.67.21 中断约 3 分 51 秒（08:07:05-08:10:56）后落到 .12，ping 0 丢包；全程无应用写入口（VIP 已停），但若应用直连 .11 单机 IP，08:08:28-08:08:57 存在潜在丢写窗口。终态：Masters=[prdhanadb02]/Slaves=[prdhanadb01]，双机 7 进程 GREEN，fail-count 全 0，maintenance off。

**教训：**

1. 维护模式下重启 corosync 也一定会连带重启本节点 pacemaker-controld；退出维护模式时 Pacemaker 会重算角色，**瞬态属性丢失 + PREFER_SITE_TAKEOVER=true 会让 SOK 备站抢先被提升**——做双心跳这类变更要提前预期角色可能互换，变更后先观察 `crm_mon` 收敛再交付。
2. 对生产做心跳/集群类变更，把「角色可能切换 + VIP 中断数分钟」写进变更方案与用户预期；选择业务低峰窗口，并先确认应用连的是 VIP 而不是单机 IP。
3. Autostart 的落点要逐台核对：本案 `/usr/sap/PRD/SYS/profile` 虽都是 `/hana/shared/PRD/profile` 软链，但两节点 /hana/shared 是本地盘，各只有自己的 host profile，必须分别在 .11/.12 上各改一份；改 profile 用 sed 后要 chown/chmod 还原为 prdadm:sapsys 644（sed -i 会产生 root 属主新文件）。
4. 双心跳只改配置不等于验证了断链切换；断环演练（非主节点 ring0 断 20-30 秒观察 ring1 接管）应放维护窗口单独做，并先接受 fence 风险。
5. 变更后随手扫一眼 nameserver trace：接管/重启窗口会出现 EncryptionDistribution 取密钥失败、到旧主 40006 的 dr_* 不可达、hdbupdrep 重试等瞬态错误，只要不复发且 sr_state Host Mappings 正确即为正常。

**可复用结论：** 双心跳改造 = conf 双 ring + 维护模式滚动重启 + 退出后角色可能互换；Autostart=0 要逐节点改 profile 并核对属主；交付前必须给出「当前主在谁、VIP 在谁、SR 是否 SOK、断环演练是否未做」四项现状。

## 2026-11-20 嘉丰客户版 V1.1：云上镜像恢复论证 + HADR 规划章节

背景：用户在客户版 V1.0（6 页）基础上追加两点——①云上只有 SUSE 15 镜像，如不升级无法快速恢复；②加入 HADR 介绍和规划说明。V1.1 扩为 8 页：1.2 新增「云上无法快速恢复」论据（主流云平台含腾讯云只提供 SLES 15 等新版本镜像、无 SLES 11 镜像），2.2 加「平台可复制性」验证点，新增第 6 章 HADR 规划（后续可选：6.1 是什么 / 6.2 三方案比选表 / 6.3 阶段与周期 / 6.4 前提条件），结论顺延第 7 章；2.5 边界与 4.1 费用说明同步写明 HADR 不在本期、另行评估。

**教训：**

1. 「云上无老版本镜像」是方案销售里最硬的必要性论据之一：它把「升级」从「厂商要你升」变成「你自己要能恢复」——灾备/重建能力是可验证的工程事实，不是话术。
2. 把后续可选项写成独立章节（HADR），并在范围边界与费用里三处显式声明「不在本期」，既展示了技术纵深，又不污染本期预算数字。
3. HADR 方案比选按 RPO/RTO/成本三列给结论即可（同机房 SYNC 自动切换分钟级 / 人工 30–60 分钟 / 异地 ASYNC 秒级），客户版不需要 TSA、quorum 配置细节。
4. 目标 docx 被 WPS 占用（PID 18108）时不要杀进程：另存 V1.1 新文件名并升封面版本号，原 V1.0 保留，用户关掉旧文件后自然切换。
5. 表格调版：HADR 章 page_break_before 另起一页；前提条件「前提条件：」引导段与后续条目链 keep_with_next，避免引导句孤立在页底。
6. 扩大内容后必须重跑渲染与校验（页数/表头是否重复出现/页宽是否溢出/禁用词），本次 8 页 4,804 字、表头各出现一次、无技术章节残留。

**可复用结论：** 客户版演进路径 = V1.0 精简叙事（6 页）→ 追加「恢复能力论证 + HADR 可选章」后 V1.1（8 页）；版本化另存避免占用冲突，是处理用户正开着 Word/WPS 文件的标准解。

## 2026-11-20 嘉丰客户版 V1.2：9.7→11.5 数据库层收益（专业文风改写）

背景：客户版 V1.1（8 页）之上，用户要求补「数据库本身 11.5 比 9.7 优秀在哪、数据库层面的升级收益」，并明确"语言要更专业一些"。新增 3.3 数据库平台层收益（五条：支持生命周期与合规性 / 性能与容量效率 / 可用性与容灾基础 / 安全能力 / 可运维性），8→9 页，5,483 字。

**教训：**

1. 口语化技术口径转正式文档，要做"词汇替换"而非照抄：最硬的→前提性；别当卖点承诺→不作百分比承诺；绕很多路→缩短定位路径；救不了烂 SQL→应用层优化不在数据库升级范围内（这句最终未写入口径，保留在口头交流）。
2. 专业写法=每条以能力名开头（"支持生命周期与合规性："）+ 现状/升级后对比 + 量化方向 + 兜底（"以实测为准"）。避免形容词，用可核查名词：PAM 认证矩阵、COMPRESSION ADVISOR、延迟重放、db2cm、MON_GET_* 表函数。
3. 收益章节要敢写"不计入"：BLU 列存对 ECC 行式表不适用，明确未计入本期收益，比泛泛而谈更可信。
4. 加半页内容页数 8→9，第 6 章 page_break_before 造成第 7 页约半页留白——章节另起页属正常排版，不为省一页破坏章节边界。
5. 生成器沿用 make_customer.py：改 DST 与封面版本号→重跑→改 gen_render_customer.py 目标→重渲染→重跑 validate/pdf_table_headers/pdf_overflow；表头各出现一次、无技术章节残留即可交付。

**可复用结论：** 客户版收益章的结构 = 3.1 商务概览表 + 3.2 对客户直接意义 + 3.3 平台层专业口径（按支持性/性能/可用性/安全/运维五维），口头解释可以直白，书面必须专业且所有幅度性表述带"以实测为准"。

## 2026-11-20 嘉丰客户版 V1.3：云上验证 2 周化、费用按周、第三节点 RTO 对比

背景：用户三条指令——云上验证周期由约 3 个月缩短为 2 周、费用改按周推算、突出 11.5 第三节点灾备相对原方案（9.7 备份异地恢复）的 RTO 优势。客户版由 V1.2（9 页）改为 V1.3（9 页，5,861 字），章节结构不变。

**做法：**

1. 周期：摘要、2.2 标题、4.1 正文、5.1 计划表四处 3 个月→2 周，全文 grep 核对无残留（唯一保留的 1–3 个月是 HADR 观察期，语义不同）。
2. 费用按周：月费×12÷52 换算并对齐小时费率（主机 1.0–1.2 元/h×168h=170–200 元/周），行项加成合计 340–400 元/周、2 周 680–800；WireGuard 备选同步改周口径。
3. RTO 突出：6.2 新增三行对比表（RPO：最近备份点最多 24h vs 秒级；RTO：数小时–1 天 vs 分钟级；实现方式：备份异地恢复 vs 日志级持续复制），并在 3.3 可用性条与摘要各埋一句同一口径，6.3 表 C 方案 RTO 改「分钟级（自动）」。
4. 2 周可行性前提写入 5.3：备份提前上传 COS（705GB 是最大瓶颈）、两跳脚本已在 DEV 预演、业务验证按日排期，否则顺延——缩短周期的单不能只改数字不留前提。

**教训：** 周期/费用类改动必须全文检索所有出现点（摘要、章节标题、正文、计划表、费用表、备注），只改一处必留"3 个月"幽灵；按周报价要与小时费率自洽，否则客户一乘就穿帮。

**可复用结论：** 报价单位切换（月→周）= 行项按小时费率×168 重算而非月费简单除 4；RTO 类卖点用"现架构 vs 新架构"三行对比表最直观，且须在摘要与正文同口径重复一次。

## 2026-11-20 嘉丰技术版 V1.3 + 收益专册 V1.2：2 周/按周口径全量同步

背景：客户版改 2 周/按周后，用户要求把技术主方案（v1.2，24 页）与收益专册（V1.1，20 页）一并同步。两文件均被 WPS 占用，另存 v1.3 / V1.2_20261120。

**做法与坑：**

1. 同步范围先全文扫描再改：技术版 8.4 正文/表/说明/修订记录；专册 5.3/摘要/5.4 生命周期/5.5 表 17/5.6 五步表/投入计划/里程碑/放行前提，共 20 余处，避免"3 个月"幽灵。
2. 专册五步表工期要自洽：业务回归 1–2 周压缩到 5–7 天并注明"与步骤 3 部分并行"，里程碑一-1 5–7 天→3–5 天，否则 2 周总盘子加不起来。
3. ★修订记录行太长会挤页：专册修订表"修订内容"列窄，首版 V1.2 行写 12 行高，把"文档信息"页的说明段落挤到下一页，产生 2 行近空白页（20→21 页）；把修订行压缩成一句话后恢复 20 页、目录回到第 3 页。教训=窄列修订记录只写一句摘要。
4. 单位一致性：专册 5.5 VPN 方式对比表原按"元/月"（IPsec 220、WireGuard 50–100），与全册周口径混排，统一改"约 50 元/周""约 12–23 元/周"。
5. Word COM 连续打开两个文档时第一个 doc.Close 后可能整个 Word 进程退出（RPC 0x800706BA），第二个 Open 失败——改为每文档独立 PowerShell/独立 Word 实例。
6. 无页码目录不受分页漂移影响（本项目两册目录只有章节名），若有页码目录每次重排后须更新域。

**可复用结论：** 多文档口径同步=全文关键词扫描建清单→逐处替换→渲染逐页核对（行数、空白页、表头重复）；被占用的源文件一律另存新版本，绝不杀用户进程。


## 2026-11-20 广药QAS 用 AIR 手工建纯 RFC 角色并全量重赋用户（DJK2021）

背景：用户要求给 QAS（192.168.239.227/101）的 RPA 用户 DJK2021 加 RFC 权限。侦察发现名称最像的 ZDJK_RFC_RPA 实际只有 S_SERVICE，ZSAP_GENERAL 的 S_RFC 只放 7 个 FUGR，客户既有 ZJCK_RFC 这种「纯 S_RFC */*/16」先例。

做法：
1. 新建专用角色而不是改现有角色或挂业务大角色：AGR_DEFINE + AGR_TEXTS(中文/E 两条) + AGR_1250/AGR_1251 三行(S_RFC: RFC_TYPE=*, RFC_NAME=*, ACTVT=16) + AGR_FLAGS 五类齐全，COMMIT 后 PRGN_GEN_PROFILES_FOR_ROLES 生成参数文件 T-QS190191。
2. 分配用 BAPI_USER_ACTGROUPS_ASSIGN，但它是全量替换语义：先从 AGR_USERS 读全部现有角色（18 个），再追加新角色一起提交，18→19。
3. 分配后再跑 PRGN_GEN_PROFILES_FOR_ROLES iv_usercompare='X' 做用户比较（也可依赖 BAPI 自动写档案，但显式跑一遍更稳）。
4. 三层验证：角色层 AGR_1251/AGR_1016；用户层 AGR_USERS 零丢失 + UST04 参数文件含新档案（27→28）；生效值 SUSR_USER_AUTH_FOR_OBJ_GET(DJK2021,S_RFC) 出 ACTVT=16/RFC_NAME=*/RFC_TYPE=*。

坑与教训：
- UST10S 是「参数文件 → 授权对象」一行（字段 AKTPS/MANDT/AUTH/OBJCT/PROFN），不是字段值表，行数=1 是正常，别当成缺数据；字段值看 USR12 或直接用生效值接口。
- 老式角色表没有 AGR_1252 的需求：纯对象级 S_RFC 只用 1250/1251；组织级变量才涉及 1252。
- BAPI 全量替换前必读现有角色，改后必做 lost-roles 差集，这是权限事故的高发点（参见历史上「全量替换式赋角色用错清单」事故）。
- AIR 程序按 <70 字符/行编写，输出用 WRITE，多行结构体字段要先查 DD03L 再 SELECT，避免字段名猜错触发 dump。

可复用结论：客户没有合适角色时，按客户命名习惯新建专用窄角色（纯 S_RFC * * 16）比复用业务大角色安全；建→赋→比→验四步固定，验证必须覆盖角色层、用户层、生效值三层。


## 2026-11-22 广药 DEV 巡检：RFC_READ_TABLE 多条件会在系统里打出短转储

背景：只读检查 DEV（192.168.239.226，SAP_BASIS 750 / 内核 749）状态，用 pyrfc 的 RFC_READ_TABLE 批量查表。

发现：
- 给 RFC_READ_TABLE 传多行 OPTIONS（两个条件）或请求不存在的字段名时，会返回 SAPSQL_PARSE_ERROR / FIELD_NOT_VALID 异常；**每次失败还会在 ST22 留下短转储**（SAPSQL_PARSE_ERROR / CX_SY_DYNAMIC_OSQL_SYNTAX，程序 SAPLSDTXU01）。一次巡检的 3 个失败查询就产生 99 条 dump（当日此前为 0 条，11-20/21 也均为 0）。
- 只读巡检本身也会污染系统：这些 dump 会计入 ST22 统计，事后看 dump 时不要误判成系统故障；排查时先对照 dump 的时间戳与用户名。
- 规避：OPTIONS 条件写成单行 AND；字段名先用 DD03L 核对再查；pyrfc 通道失败后连接仍可用，老 saprfc.py 封装会被带崩需重建连接。

可复用结论：对客户 DEV/测试机做巡检，先查 DD03L 校验字段、条件单行化，再批量查询；出现大批同秒、同用户的 dump 时，先怀疑自己的查询而不是系统。

## 2026-11-22 广药 DEV 停机与数据库 hosts 切换：验收要跨两层

背景：按用户指令停止 DEV 应用，并把应用机上的数据库主机名解析切到重建后的服务器。

做法与结果：
1. D00 停止后，起初误判“仍在运行”，根因是自写 SOAP 检查漏了 `urn:SAPControl` 命名空间，服务器实际返回的是「方法未实现」而不是进程清单；修正后看到真实 GRAY 状态。
2. ASCS 再以 `sapcontrol StopWait` 停止。最终同时验证：两个 sapstartsrv 端口上的进程均 GRAY，OS 中 dispatcher/message/enqueue/gateway/ICM 进程全部清零。
3. `/etc/hosts` 修改前先备份并查看完整文件，只精确替换目标行；改后用 `getent ahostsv4` 验证实际解析，而不是只看文件文本。
4. 切换后补查目标机端口，发现 QAS 端口可连、DEV 端口尚未开放；因此只交付“停机+解析切换”，不擅自启动应用，也不把解析成功等同于数据库 ready。

可复用结论：SAP 停机验收=实例状态 GRAY + OS 进程清零；数据库指向切换=备份 + 精确改行 + 系统解析验证 + 目标端口核查。每一步分开验证，尤其不要把“主机名已改”误报成“应用可启动”。

## 2026-11-22 广药数据库主机改址补充：hdbuserstore 会绕过 hosts

背景：上一记录中的中间方案已被用户后续指令取代；最终不是把 DEV 指到另一台新服务器，而是把原数据库主机的实际 IP 从 238.53 改为 238.73。

补充经验：
1. 改实际 IP 前用 ARP 探测与 TCP 端口双重确认新地址未占用；同时修改运行地址和 wicked 的 ifcfg 持久配置，默认网关保持不变。先加新地址、再删旧地址，并用 detached 脚本执行，避免 SSH 随旧地址失效而中断操作。
2. `/etc/hosts` 修改后 `getent` 可能仍返回旧值，原因是 nscd 缓存；执行 `nscd -i hosts` 后再验证。
3. ★SAP 应用不一定按 hosts 连库：DEV 的 hdbuserstore `DEFAULT` 中硬编码了旧 IP，导致 hosts 已是新地址而 R3trans 仍连旧地址。必须检查 `hdbuserstore LIST` 的 ENV，并在变更后重建该条目。
4. 最终有效验收不是“ping 通新 IP”，而是：新地址 SSH/SQL 端口可连、HANA 各实例进程 GREEN、应用机 `R3trans -d=0000`。本次正是 R3trans 的 0012 暴露了 secure store 旧地址。
5. 变更前检查其他应用是否仍依赖旧地址；本次旧 QAS 应用的 userstore 已改指另一台 QAS 数据库，因此无需跟着变更。

可复用结论：SAP 数据库换址的完整清单=实际网卡地址 + 持久网络配置 + 本机/应用机 hosts + 名称缓存 + hdbuserstore + R3trans；漏掉 secure store 会出现“解析全对但应用仍连旧库”。

## 2026-11-22 SAP DEV 换址后启动验收：不要只看进程 GREEN

DEV 在数据库主机改址后按 ASCS→D00 顺序启动。最终验收采用五层证据：实例进程全 GREEN；真实 RFC 登录成功并返回正确 SID/DB 类型；工作进程数量与类型恢复；HTTP `/sap/bc/ping` 返回 200；数据库服务器能看到来自应用机的实际连接（本次 29 条），同时 R3trans=0000、启动日志无数据库连接错误。

可复用结论：SAP 启动完成不等于业务可用，至少用一次真实 RFC/HTTP 请求和 DB 侧连接数做闭环；TCP 端口能连接也可能随后被重置，不能代替协议级登录验证。

## 2026-11-23 SAP TMS 测试导入卡在 dbms_type：修复文件后必须让运行实例继承环境

【背景】三节点 TMS 修复中，TMSADM 认证和九条 RFC 已全部通过，但 DEV→QAS 的标准 TESTIMPORT 仍 TP=0012。详细日志唯一剩余错误是 `R3trans: environment variable dbms_type is not set`。补齐标准 `.dbenv_<hostname>.sh/.csh` 后，新登录 shell 的 R3trans 已成功，运行中的 dispatcher 却仍没有该变量；经确认仅重启 QAS D00 后，三方向标准测试全部 TP=0000。

【教训】①新登录 shell 成功不等于 SAP 运行实例成功，必须看 `/proc/<dispatcher-pid>/environ`，并在实例原环境直接跑 `R3trans -d`；②`DEFAULT.PFL` 已有 `dbms/type=hdb` 时不要再误判为缺该参数，临时给 tp profile 加 `QAS/DBMS_TYPE` 也不能替代 R3trans 所需的 OS 环境变量；③修复 `.dbenv` 文件只解决“下次启动”的环境，必须用标准 `stopsap D00`/`startsap D00` 让启动代理和 dispatcher 真正重建，不能只重启某个工作进程；④TMSBUFFER 是缓存视图，测试前后的视图变化不能当作真实队列改写，更不能为消除异常手工改队列；⑤“测试通过且未正式导入”要同时用详细日志和 OS buffer 哈希证明，不能只信函数 SUBRC=0。

【复用建议】同类故障按五层闭环：读取 `ES_EXCEPTION` 和 DEVP 详细日志定位真实错误 → 比对登录 shell 与运行 dispatcher 的环境 → 从本机标准模板补齐 `.dbenv` → 在获批窗口用标准方式重启最小实例范围 → 验证实例全 GREEN、dispatcher 已继承变量、实例原环境 R3trans=0000、三节点 RFC_SYSTEM_INFO 与标准 TESTIMPORT 全通。最后确认日志含 `TESTIMPORT`、`buffersync=no`、`End of Transport (0000)`，且三系统 OS buffer 哈希未变。

## 2026-11-23 SAP 老系统 stopsap 卡在历史主机别名：用 SAPControl 停机并独立验收

【背景】关闭一套已退役旧 QAS 的 D00 与 ASCS01 时，老版本 `stopsap D00` 长时间没有进入实际停实例阶段。进程树显示辅助脚本仍在依次 ping 多个历史虚拟主机别名，源码定位为 `isVHostLocal()` 预检查。只终止了卡住的辅助脚本，没有杀 SAP 工作进程，随后改用标准 SAPControl 按 D00→ASCS01 顺序完成停止。

【教训】①老 `stopsap` 可能先做主机别名连通性检查，卡住不代表正在停数据库或工作进程；先看进程树和脚本调用链，不要直接强杀 disp+work。②`sapcontrol -nr N -function StopWait 300 10` 可绕过这层老脚本预检查，仍是 SAP 标准停机接口；后台执行并写日志可避免远程调用超时中断停机序列。③D00 停止后 RFC/3300 连接重置是预期现象，不能因此误判停机失败；此时可直连 SAPHostAgent 的 SAPControl SOAP，用 `GetProcessList` 读取最终状态。④验收必须覆盖 D00 与 ASCS01，进程为 `SAPControl-GRAY / Stopped`，并复核原应用端口不再监听；仅停 D00 不能宣称整个 SAP 应用已关闭。

【复用建议】退役系统停应用按“记录实例与 PID→按 D00、ASCS 顺序 StopWait→直连 SAPControl 验收→检查应用端口”执行。远程 SOAP 请求使用命名空间 `urn:SAPControl`，端口为 `50013 + 实例号×100`。操作范围中明确排除数据库，整套流程不调用任何数据库停止命令。

## 2026-11-23 内网主机可达性与配置核查：规划、历史和当前实测必须分层

【背景】核查一组内网地址时，本机无目标网段路由，且部分历史跳板已失效。改用同网段受控主机做 Ping、TCP、内核邻居检查，再用在线主机作对照；对具有明确同机授权记录的节点做只读登录，发现个别实机规格低于规划，且“SSH 开放、装有 SAP 预备包”并不等于 SAP 实例已部署。

【教训】①本机全超时时先区分无路由、跳板失效和目标离线，不能直接判目标宕机；②ARP/邻居旧 MAC 配合 DELAY/STALE 只说明曾有二层记录，不证明当前在线；③端口开放和 SSH banner 只能证明服务入口，不能证明主机名、OS、CPU、磁盘或 SAP 安装状态；④资源规划、历史实测和当前实测要分列，规格不符时以当前登录数据为准；⑤已有 SAP/saptune/SAPHanaSR 等预备 RPM 不等于存在实例，至少核对 /usr/sap、/sapmnt、/hana、sapservices、进程与监听；⑥凭据只能按明确的同机映射单次使用，不跨主机轮换尝试，认证前核对主机密钥，采集输出做口令泄露检查。

【复用建议】标准流程=同网段探测+在线对照→不可达地址查邻居状态和常见端口→可达地址读取 SSH/HTTP 证据→仅对明确授权主机执行只读采集→将“当前实测/历史基线/规划值/未知项”分别报告。数据盘是否可用要看 lsblk 的分区、FSTYPE 和挂载点；SAP 是否部署要看实例目录、进程和监听，不能凭端口或软件包名称猜。

## 2026-11-23 云主机 SAP 节点基础准备：主机名与文件系统持久化要分层验收

【背景】为三台云主机设置 SAP 节点主机名，并将空白数据盘分别划分为 `/usr/sap` 与 `/sapmnt` 的本地 XFS 文件系统。先在单台试点，发现 `fstab` 修改后 systemd 仍使用旧版本并产生警告；补做 `systemctl daemon-reload` 后，将其纳入后续主机的标准步骤，最终三台独立复验均无错误、无警告。

【教训】①分区前必须同时核对目标盘精确容量、无既有分区、无文件系统签名、无挂载、无 `fstab` 冲突，任何一项不符即停止；②`hostnamectl` 只解决当前及静态主机名，云环境还要检查并设置 `preserve_hostname: true`，同时核对 `/etc/hosts` 中主名称指向预期业务地址；③持久挂载使用 UUID，不使用可能漂移的设备名，修改 `fstab` 后必须 `daemon-reload`，再跑 `findmnt --verify`；④当前挂载成功与持久配置正确不等于已经做过重启验证，报告时必须分开；⑤多台机器各自存在同名 `/sapmnt` 不代表共享目录，NFS 或共享存储是另一项独立变更；⑥先单台试点、独立重新登录复验，再批量处理其余节点，可把流程问题拦截在第一台。

【复用建议】标准流程=空盘与工具预检→备份 hosts、fstab、cloud-init 配置和磁盘状态→单台分区、格式化、UUID 持久挂载→修改主机名、cloud-init 与 hosts→daemon-reload 和 `findmnt --verify`→重新登录核对主机名、主地址、挂载源、FSTYPE、UUID 一致性及 `local-fs.target=active`→其余节点重复。最终报告明确区分“当前已挂载”“已配置持久化”“已重启实测”，并明确本地目录尚未共享。

## 2026-11-23 SAP 角色增量同步：全量并集、源账号对拍与老角色比较警告

【背景】生产 PRD 需把账号 XXJ 的角色同步给 QYX，同时保留 QYX 原有的两个报表角色。先比对角色、UST04 参数文件及实际生效值，确认差距为 8 个角色和 6 个独立参数文件；本次按“只同步角色”执行，保留 QYX 原 38 角色并补入 8 个角色，最终为 46 角色、46 参数文件，未复制独立参数文件。

【教训】①“角色相同”不等于“权限相同”：UST04 中不能回映射到本次角色的参数文件必须单独列出，否则同步后仍会有残余权限差异。②BAPI_USER_ACTGROUPS_ASSIGN 是全量替换语义，必须传目标账号原有全集与新增角色的并集，并保留原分配日期；前后要断言原角色和原生效值零丢失。③PRGN 用户比较的影响不限于目标账号：同角色的其他已分配用户也可能被刷新。本次源账号一条已不在当前角色定义中的旧 KSTAR 范围被清理，但其通配符授权仍在，且角色、参数文件和角色授权定义均未变；因此源账号也必须做前后生效值对拍，不能只验目标。④老角色可能因缺少新版类型标志而返回 `Type of role ... is undetermined`。如果其 AGR_1016 参数文件已生成、UST04 已分配且角色全部事务码已生效，应把它作为有证据的非阻塞警告记录，而不是为消除提示擅改全局角色定义。⑤UST10S 只保存参数文件到授权对象的映射，字段级值在 UST12；查询前先看 DD03L，向 RFC_READ_TABLE 传不存在的 FIELD/VON 字段会返回 rc=5，不能误判成表权限不足。

【复用建议】角色同步标准流程：保存源/目标角色、参数文件和生效值快照→区分角色生成参数文件与独立参数文件→预检新增集合、目标总数和生成状态→BAPI 全量并集分配→用户比较→独立验收目标原权限保留、源账号无实际缩权、角色 AGR_1251 内容未变。逐项核对剩余差异是否恰好等于明确排除的独立参数文件；接口有警告时用参数文件和实际生效值判断结果，并提醒目标用户重新登录。

## 2026-11-24 HANA 自动日志备份关闭致主库将满：独立盘首补后再 RECLAIM

【背景】一套 HANA 生产双机因归档盘曾写满而被人为关闭自动日志备份，主库随后积累 77GiB `Truncated` 日志段，`/hana` 达 99%、只剩 4.4G。直接 `RECLAIM LOG` 返回成功但零释放；原 NFS 归档也装不下首补。此次不删任何全备或日志段，改将双库日志备份临时指向主库另一块有余量的独立盘，重开自动日志备份，首补约 79G 成功后再 RECLAIM，主库降到 80%、余 81G，SR 与 HA 主备角色保持不变。

【教训】①`Truncated` 不等于可以删除：自动日志备份关闭时，这些段仍是恢复链唯一载体，RECLAIM 不会也不能释放，正确路径是先完成日志备份，不能手工删段。②应急不一定要先删旧全备或等云盘扩容；先核对所有独立挂载点，找一块容量足够且权限正确的盘临时承接首补，但要明确这只是止血，临时日志仍是恢复链的一部分，禁止后续按普通临时文件清理。③执行顺序很重要：留存原配置→创建目录并确认它位于预期独立文件系统→先改 `basepath_logbackup`、保持自动备份关闭并回读→再开 `enable_auto_log_backup`→等待点号开头的临时备份文件全部闭合→查 catalog 为 successful→SR 安全门通过→RECLAIM。④段状态变成 `Free` 不一定马上反映到 `df`，需要 RECLAIM 后才真正释放文件；最终验收必须同时看 `df`、段状态、备份 catalog、SR，而不是只看 SQL rc=0。⑤Pacemaker SysInfo 可能 600 秒才刷新一次，操作系统空间恢复后集群属性仍会短暂显示旧余量；应查资源 monitor 周期并等待 `#health_disk` 实际转绿，不要手工伪造属性，也不要沿用过期记忆中的集群策略配置。

【复用建议】HANA 日志卷将满且自动日志备份曾被关闭时，按“查段状态与备份链→选独立盘临时落点→首补并验证闭合→RECLAIM→核对 SR/HA/SysInfo”的顺序处理。临时方案必须登记正式收尾项：扩容最终归档盘、把临时日志完整归并到正式备份目录、切回 basepath、验证后续日志与保留任务。任何恢复链文件都不纳入普通按时间清理脚本；数据卷虚大、归档容量与异地副本等结构问题另立项解决。

## 2026-11-24 SAP 组织级变量不展开：计数器正确仍需标准状态 S

【背景】生产报表角色中已为 `$EKORG`、`$WERKS` 配置组织范围，但用户实际生效授权里的采购组织和工厂仍为空。第一次只把 AGR_1252 的两个计数器改为独立连续序号并重新生成参数文件，结果仍未展开；继续对照正常角色并读取标准生成器源码，才定位到 AGR_1251 中变量字段的 `MODIFIED='U'` 才是根因。将这两个字段改为标准状态 `S` 后，E000 正确进入实际生效授权。

【教训】①组织级映射“表里有行、计数器连续”不等于生成器会采用；`PRGN_GEN_PROFILES_FOR_ROLES → SUPRN_PROFILE_BATCH → PRGN_1252_READ_ORG_LEVELS → ORGEBENEN_UEBERTRAGEN` 的替换例程只处理标准状态，或手工状态但 LOW 为空的字段。非空变量却标为手工状态 `U` 时会被跳过，仅修 AGR_1252 计数器不能解决。②常量定义在 `LSUPRNTOP`：`STATUS_STANDARD='S'`、`STATUS_MANUAL='U'`；不要凭字段字面含义猜，应读标准 include 的实际判断。③第一次修复后必须用实际生效值否定错误假说，不能把数据库 UPDATE 成功或参数文件重新生成当成业务修复。④生产角色修复应限定到专用角色和精确字段，保留修复前快照、旧状态守卫及 ROLLBACK；最终同时核对组织变量映射、生成参数文件和实际授权，且确认原角色、原参数文件和其他账号未受影响。

【复用建议】同类问题按“完整备份 AGR_DEFINE/1250/1251/1252/1016 与 USR10/USR12→对照一个正常角色的 MODIFIED→READ REPORT 追踪标准生成链→先写能复现错误状态的回归测试→只改根因字段并用户比较→用 SUSR_USER_AUTH_FOR_OBJ_GET 独立验收”执行。可复现构建器中，组织变量的 AGR_1252 使用独立连续计数器，AGR_1251 的 `$...` 字段必须写 `MODIFIED='S'`；验收不能只看角色定义或函数返回成功。

## 2026-11-24 SAP 报表已有公司代码权限仍报错：外部 FORM 暴露自定义授权对象

【背景】生产账号运行两个已获批报表时仍提示某公司代码无权限。事务码、专用角色、标准 `F_BKPF_BUK` 公司代码值、生成授权块及用户缓冲全部存在，重复添加同一标准对象没有价值。继续读取主程序及外部 FORM，发现两条调用链最终都检查自定义对象 `Z_ABAP_BUK`，而目标账号在该对象上的实际生效值为空；正常对照账号则通过独立参数文件取得所需公司代码。

【教训】①事务码可进入、标准公司代码授权已存在，都不代表报表运行时的全部授权已满足；必须沿 `PERFORM ...(程序名)` 找到真正的 `AUTHORITY-CHECK`，不要只扫主程序或只查 S_TCODE。②“角色已同步”不等于“权限已同步”：独立参数文件可能携带自定义组织授权，且可能还含工厂、销售组织等额外范围；为补一个值而整套套用会越权。③最小修复应只包含报错源码要求的对象、字段和公司代码，并只分配给受影响账号；原角色、有效期、手工参数文件和其他生效值必须逐项保留。④AIR 调用成功后，即使 Python 回读结果表报错，ABAP 也可能已经完整执行；必须先查系统实际状态，不能盲目重跑。该接口的 `ERRORMESSAGE` 在相关系统中是字符参数而不是表。

【复用建议】同类排障按“报错原文→主程序→外部 FORM→实际授权对象→目标与正常账号的 SUSR 生效值对照→UST10S/UST12/USR12/USRBF2 授权块核对”定位。确认缺口后先写失败测试和前后快照守卫，再建只含精确值的专用角色，使用完整并集分配并保留原日期，用户比较后恢复全部手工参数文件。最终由独立只读进程验证目标值、原权限零丢失、角色持有人范围和参照账号未变；提醒用户重新登录后再做业务实测，不能把系统侧验证等同于用户症状已消失。

## 2026-11-25 SAP 权限申请先复核“是否已被现有授权覆盖”，能挂现有档案就不新建角色

【背景】两张 OA 权限单几乎同时处理：一张要求给仓储岗账号在三个工厂的某库位增加操作权限；另一张要求给财务账号在开发机/测试机加一批事务码。按惯性会直接建专用角色，但先做全量只读侦察后发现：前者的目标内容已被一个现成的独立参数文件精确覆盖（另一同事在用、生效值确凿），只需把该档案挂给目标账号，无需新角色；后者的 23 个事务码三系统复核即全部已满足（一周前已由另一个专用角色覆盖并同步过），实际零变更即可回单。

【教训】①权限单的“申请”不等于“缺口”，动手前必须用实际生效值（SUSR_USER_AUTH_FOR_OBJ_GET）逐码/逐对象比对，再查是否已有可复用的角色或独立档案；否则容易建出与现存档案重复的角色，增加后期维护冲突面。②判断一个现成独立档案是否可用，要看它的授权内容与目标逐字段相等，并看原持有人在系统里的真实生效块（不只是表里有行）。③跨系统工单要分系统分段核对：生产只读段可能与开发/测试读写段完全不同，且可能早已被历史工单完成。④只读复核通过后，“已具备”也是合法闭环结论，不必为了留下操作痕迹而多做变更。

【复用建议】权限单处理顺序：读工单逐项列需求 → 分系统查目标账号当前角色/档案/生效值 → 在全库范围找现成可复用角色/档案（含他人持有的独立档案） → 有精确匹配则最小动作挂接并做全量合并与前后快照 → 无匹配才建专用角色 → 清缓冲、独立终验（需求命中、原权限零丢失、缓冲为 0） → OA 回单并写明依据。避免把“系统里已经满足”误报成“本次已开通”，回单措辞要说清是已具备还是已调整。

## 2026-11-26 SAP 系统整机上云：租户级 cutover 的验收证据链与 TMS 连通性判定

【背景】把一套运行多年的 SAP DEV（应用服务器在本地机房、数据库在老 HANA）整体迁到云上 HANA 的新租户。做法：冻结应用 → HANA 全备 → 跨网传输并双端 SHA256 → 目标端 DROP/CREATE 租户后 RECOVER → 改应用机 hosts 与 hdbuserstore 指向新库 → 启实例。业务方最关心两点：传输请求（E070/E071 与 cofiles/data）有没有丢，以及 DEV→QAS→PRD 三系统传输链是否还能用。

【教训】①“请求完整”不能只看 E070 行数相等，要按类型判断文件应有性：K/W/T 才会生成 cofile+data，S（任务）/Q/R 按机制没有独立文件；把 S/Q/R 也算成“缺文件”会得出几百个假缺口。②比对必须切换前后各取一次基线（迁移前先从源库导出 E070/E071 聚合与 cofiles/data 清单），迁移后同口径逐请求比对 MD5，才能证“零变化”而不是“看着差不多”。③TMS 连通性无法从外部用 RFC 直接证明：TMS_CI_PING/TMS_GET_* 都被内核标记为不可远程调用；OS 层 `tp connect <SID>` 只连本系统数据库，跨系统返回 rc=233（Systems name (X) is different from name in TADIR），别误判为链路故障。④可靠的间接证据链是四件：三系统 TMSCSYS 记录一致 + TMSADM 用户 UFLAG=0 且有近期登录 + 从应用机用 `startrfc -i` 真实登录目标系统（不是 ping）+ 传输目录/队列文件与 ALOG 正常。⑤RFC 目的地密码存在应用机文件 `SYS/global/security/rsecssfs/data/SSFS_<SID>.DAT`（不是数据库表、也不是实例 sec 目录下的 PSE）；整机迁移只要没动应用机文件系统，口令就不会因数据库恢复失效——先确认这点能省掉“要不要重设 TMSADM”的大量猜测。⑥传输目录不一定共享：本次中心目录就是应用机上的一块本地 LV、无任何 NFS 导出，但 QAS/PRD 的 buffer 与 ALOG 都在里面，属“域控制器集中目录 + RFC 分发”形态，判定链路要落在 RFC 上而不是去找 NFS 挂载。

【复用建议】同类整机/整库迁移验收模板：迁移前留三份基线（E070/E071 聚合 MD5、cofiles+data 文件名清单、TMS 用户与队列快照）→ 迁移后同口径重取比对 → 按请求类型核对文件应有性 → TMS 用“配置 + 用户状态 + OS 级 RFC 实测 + 队列/ALOG”四件套判定 → 报告里明确写出“未做写入型端到端测试”的边界，并指出队列里现成的待导请求可作为批准后的一次性实证；结论区分“已验证”与“推断”（例如某台目标机本机磁盘未核实要写清楚）。

## 2026-11-26 备份链三连故障（欠费+磁盘满+拷贝静默截断）的定位与修复

【背景】嘉丰（东莞）SAP 备份链：sapprd 每日 00:00 DB2 全备（约 102.8GB）→ 01:40 scp 到备份服务器 10.0.0.6:/home（441G 盘）→ 05:00 coscmd 上传腾讯云 COS（7 天生命周期）。用户报“恢复一下嘉丰备份链”。实查三层同时坏：①腾讯云账号自 11-12 起欠费 451，云端最后成功备份停在 11-11 07:24，桶内旧对象已被 7 天生命周期清空；②备份机 /home 100% 满（剩 28K），盘上 5 份旧镜像 >441G；③拷贝自 11-22 起截断/失败，11-25 只有 73.28G（源 102.8G），11-26 scp 1 秒即败。

【教训】①按 mtime 保留（find -mtime +4）在“盘容量只够 3 份”时必然写满并静默截断——保留策略要按份数而非天数，且容量要反算：份数×单份大小 < 盘可用空间。②scp 之后取 $? 之前不能有任何 $(...) 命令替换（原脚本 echo "$(date) ... rc=$?" 把 $? 重置成 date 的退出码，恒 0），否则失败被记成“COPY FAILED rc=0”这种自相矛盾的日志。③拷贝/上传必须做目标端大小校验、必要时 md5：scp 退出码 0 不代表文件完整（被截断的 11-25 就是完整文件名+正常退出）。④欠费 451 期间 coscmd 有报错但没人看日志——备份链最后一环要有失败告警（sapmon 目前不覆盖 COS 上传）。⑤“只做加法”救了场：能证明截断的只有 11-25（源端有完整同名文件可比对），另外三份 11-22/11-23/11-24 无法验证完整性，处理是用 rsync --remove-source-files 移到源端归档目录（archive_1126，327G）而不是删除。

【复用建议】三段式备份链（生产→备份机→云）排障顺序：先查账期（云账号欠费/桶生命周期）→ 再查承载盘（df + 单份大小×份数）→ 再看脚本日志找静默失败（退出码被覆盖、只写日志不告警）。修复后：①保留改按份数（拷贝前 keep2、拷贝后 keep3）；②拷贝脚本加目标端大小校验并正确捕获 rc；③上传启用 md5 并在对象元数据回读；④恢复后立即做一次“源→中间→云”全链人工验证（大小逐字节一致 + 云对象 md5 = 本地 md5sum），并排一个次日的一次性复核任务；⑤不要为腾空间删无法验证的备份，移到别处归档是最小风险动作。


## 2026-11-26 关停老系统前必须核实“同机共存的其它系统”和“真实连接数”

【背景】广药 DEV 应用从 239.225 迁到云上 239.226、数据库从 238.73 迁到 238.53 后，用户确认迁移完成后要求关闭老应用与老数据库。表面看只有一套 DEV：老应用机 .225 上 DEV 的 D00/ASCS01 已停；老库 .73 是“老 DEV 库”。关停前只读核查却发现：.225 上还长期运行着 2017 年装的 DAA SMD 监控代理（daaadm/jstart，50013/50113 在听）和 hostctrl；.73 上同时跑着 DEV HDB00（devadm）与 QAS HDB01（qasadm）两套 HANA，都已连续运行 293 天。

【教训】①“老应用/老数据库”在物理机上往往不是独占：停整机或整实例前必须列全同机 SID/实例（ls /usr/sap、sapservices、ps -u 各 adm），只停目标实例而不是“顺手全关”。②判断“没人用”不能凭应用已停，要用 ss -tnp 看 HANA 端口上有没有非 127.0.0.1 的 ESTAB：本次 .73 两套库全部连接都是本机内部服务，才敢停 DEV；若 QAS 有外部连接而停错实例就会造成事故。③旧机上的幽灵 socket 会误导：IP 从旧机迁到云上后，旧机进程的既有 socket 仍显示旧 IP（.225 上 jstart/sapstartsrv 仍绑定 .226），靠 ip -4 addr 与 ip neigh 对比 MAC 才能确认 IP 归属、排除“双主 IP”。④关自启要留备份、要精确：改 sapservices 只注释目标行（sed 前缀注释 + cp -a 备份），同机其它系统自启保持原样；应用机用 systemctl disable sapinit 阻止整机重启拉起。⑤关停完成后必须回头验证新环境（实例 GREEN、R3trans 0000、崩溃计数无新增），证明老环境不是新环境依赖。

【复用建议】下线清单：①列同机所有 SID/实例与账号②ss 查目标端口真实连接（排除本机回环）③ip addr+neigh 核对 IP 归属与幽灵 socket④停目标实例（HDB stop 记录 Stop/WaitforStopped 时间）⑤注释 sapservices 目标行并备份⑥应用机 disable sapinit 并停目标 sapstartsrv⑦停后复核新系统健康与关键计数无变化⑧报告写明“哪些没动”（QAS/DAA/主机电源）与回退步骤。


## 2026-11-26 SAP 应用服务器"内存爆满"先对照内核版本：老内核 ES 在启动期全量落页

【背景】广药 DEV 应用迁到云上 32GB 新机后 free 显示 used 31GB、available 不足 500MB，用户认为与 QAS 同配置不该如此。实测两机同为 8C/32GB，profile 都无 em/initial_size_MB、PHYS_MEMSIZE、es/* 参数，dev_disp 都显示 ES 分配约 22GB（22088 vs 22096MB），但 Shmem 30.2GB vs 4.1GB。区别是 DEV 内核 749 PL101（2016 构建）在 EsStdInit 时把 22GB ES 一次性写实，QAS 内核 754 按需提交；DEV 全部 WP 空闲、1 小时内 Shmem 不增长，排除泄漏。

【教训】①SAP 的 ES"已分配"不等于"已占物理内存"：老内核在启动期初始化整段 ES 会把它全部计入 Shmem/Cached，新内核按需 fault；同 profile 同内存的两台机可以差 7 倍。②判断是否泄漏看"空载 + 时间趋势"：本次所有 WP Wait、无用户、Shmem 1 小时稳定，即可排除业务占用与泄漏。③比较配置要落到运行时：dev_disp 的 EsStdInit 行、sappfpar 输出、实际 profile（多次 grep 大小写/通配），不能只看文件大小或 WP 数（QAS WP 更多反而更省）。④无 root SSH 的主机可用 ABAP CALL 'SYSTEM' 以 <sid>adm 身份取 free/meminfo/dev_disp（注意 shell 重定向只作用于最后一条命令，多条命令要用子 shell 括起来）。

【复用建议】排查"SAP 应用机内存高"：①free -m + /proc/meminfo（Shmem/Cached/Swap）②vmstat 看 si/so 是否在换页③sapcontrol ABAPGetWPTable 看是否有活跃用户/程序④dev_disp 看 EsStdInit 与内核 release⑤对比同配置正常机⑥结论按"内核行为/真实占用/泄漏"三分类给处置（调 em/initial_size_MB 或升内核）。


## 2026-11-26 SAP 应用服务器内核升级：先用 R3trans 做零停机预检，再换目录

【背景】广药 DEV 应用机内核 749（2016 构建）在启动期把 22GB ES 整段落成物理页（Shmem 29.87GB、可用 444MB），且跑 SLES15 属非官方组合。用户要求"把 QAS 的内核更过来"。QAS 现成内核 754 放在 /sapmnt/PRD/exe/uc/linuxx86_64。

【做法】①先确认两边 ABAP 栈同版本（SAP_BASIS 750 SP06 / SAP_APPL 618），且 QAS 本来就跑 754＝同景观实证；②比文件清单，新内核 217 个文件对旧 201 个是严格超集（多 ICU57 全套/JS.SAR 等 16 个），零丢失风险；③**把新内核解到同盘 staging 目录，直接在里面跑 R3trans -d**（DIR_LIBRARY 和 LD_LIBRARY_PATH 都指 staging）→ 返回 0000 就证明新内核能在这台 OS 上跑、DBSL 能和现有 HANA 客户端连库，这一步把"换完起不来"的风险全部前置到零停机；④备份 profile+两个实例 exe 目录+内核目录改名，停实例，mv 换目录，chown，跑新 sapcpe 刷新 DIR_EXECUTABLE，再起。

【教训】①SAP 的 DIR_CT_RUN 只是目录名，真正的内核文件在 /sapmnt/<SID>/exe/uc/linuxx86_64，/usr/sap/<SID>/SYS/exe/run→dbg 都是符号链接；②实例目录 /usr/sap/<SID>/<INST>/exe 里是**实拷贝**，必须用 sapcpe 刷新，只换 DIR_CT_RUN 会让实例继续跑旧二进制；③R3trans 找 DBSL 用的是 **DIR_LIBRARY**，不是 LD_LIBRARY_PATH，只改后者会报 2EETW169 "invalid values for DIR_LIBRARY"；④`su - <sid>adm -c` 在 csh 账号下 `export` 会报 Command not found，要加 `-s /bin/bash`；⑤sapcontrol 的 Stop 是异步的，返回 OK 只代表"已受理"，D00 实际要约 80s 才停干净，要等 disp+work 进程消失；⑥新内核会带 libicu*57.so 等运行库，缺了会报 "Could not open the ICU common library"；⑦老内核的 ES 是整段一次性落页，新内核按 4096MB 分块按需，升级后同一份 profile 下 Shmem 从 29.87GB 掉到 1.82GB、可用内存从 444MB 回到 28.7GB——"内存爆满"其实不用加内存也不用砍 em/initial_size_MB。

【复用建议】任何 SAP 内核升级：先 staging + R3trans -d 预检 → 比对文件清单确认超集 → 备份 profile/实例 exe → 停实例（等进程真消失）→ 换 DIR_CT_RUN → chown → 新 sapcpe → 先起 ASCS 再起 DI → 验 dev_disp release / DBHDBSLIB 版本 / R3trans 0000 / ping 200 / WP 数 / 零 SIGSEGV；旧目录先改名保留，回退就是目录互换。


## 2026-11-27 HANA 扩容与大版本升级合并实施：路径设计的关键是"跨版本 SR 只能单向"

【背景】奕成科技要求 PRD 双节点各加 384GB（1,024→1,408GB）、QAS 512→758GB，同时把 HANA 2.00.065 升到 2.00.089、OS 升到 SLES for SAP Applications 15 SP7。输出的是客户可执行的完整实施计划（Word+PDF，30 页）。

【教训】①HANA SR 跨小版本只在"升级过渡期"受支持：065 主 + 089 备可以同步，但 089 一旦接管，065 旧主**无法作为低版本备机回挂**。所以"升级前用 089 备机做接管演练"是错误设计——演练会把旧主永久踢出复制链，必须回退到备份恢复。②内存扩容必须整机重启才生效（BIOS/DIMM 层面），与"换 OS/换 HANA 版本"天然同窗口，合并做只多花一次停机；拆开做反而多停一次。③滚动路径的最优形态：先建 089 备机（不影响生产）→ SR 追平 → 一次接管（停写 ≤15 分钟）→ 旧主下线加内存/重装 OS/装 089/回挂。全程只有一次业务停机。④global_allocation_limit=0 的自动公式是"前 64GB 的 90% + 其余 97%"，1,408GB 约得 1,361GB、758GB 约得 731GB；不要手工写死数值把上限压死。⑤HANA 许可是按内存授权的：加内存必须换 key（Note 1644792），SR 备机不单独计费（Note 2685661），但 SAP-HANA-ENF 会实测强制，key 不到位就不要接管。

【复用建议】做"扩容+升级"合并方案时按五道门禁组织：许可 key、DIMM/BOM 与内存诊断、备份可恢复（hdbbackupcheck + QAS 还原预演）、SR 跨版本兼容（P0 核验 + QAS 预演）、应用连接（VIP/DNS/hdbclient/接口）。任何一门未过不进接管窗口；回退点只在"新主库尚未接受写入"之前有效，之后只能向前修。


## 2026-11-27 Word/WPS 长文档生成：TOC 样式、页眉对齐与代码块防拆页的四个实招

【背景】用 python-docx + Word COM 生成 30 页客户实施计划，反复出现目录 3 页、页眉版本号不右对齐、代码块跨页断开、附录孤立标题页等问题。

【教训】①目录占几页由 **TOC 1/TOC 2 段落样式**决定，但这两个样式是"latent style"，新建文档里不存在（KeyError）；必须先让 Word 更新一次目录域并保存，样式才落进 styles.xml，之后才能用 python-docx 改字号/行距/缩进。顺序不能反。②WPS/Word 对页眉里手工 `<w:tab/>` + 右对齐制表位支持不稳（实测右对齐文本停在中间），改成**两列无框线表格**（左标题 12.8cm、右版本 3.6cm，仅下边框）100% 稳定。③代码块被跨页拆开：给除最后一行外的段落设 `keep_with_next=True`（仅对 ≤8 行的短块），配合 `keep_together`，短代码块就整体留在同一页。④附录孤页：在附录 A/B/C 前加分页符会造出"只剩一行"的空页，正确做法是让附录 A 紧跟正文流、只在小节之间控制分页，并把最后一个小节并入前一个命令小节。

【复用建议】生成正式文档的验收脚本：PyMuPDF 逐页取文本，检查①总页数与预期②TOC 每条页码 vs 实际标题所在页逐条比对（能抓出"更新域后样式改动导致页码漂移"）③每页 text block 的 x0/x1 是否越过页边距（溢出扫描）④每页字符数找异常薄的孤儿页。四项全过再交付。

## 2026-11-27 SAP 传输：已导入过的请求再次 tp 导入不会跳过，会把后续请求更新的对象回退

【背景】广药 OA 传输单要求把 DEVK904223（CR966 毒性中药材校验）从 QAS 传输到 PRD。执行前对账发现 PRD 的 E070 早在 2026-10-22 14:58:34 就导入过这个请求（比 QAS 11-19 还早，属于历史遗留的提前导入）。按"工单写哪个号就传哪个号"的规则仍执行了导入，结果 tp 返回 I 0004 —— 0004 不是"跳过"，而是**真重导**，把 10-22 之后由 DEVK904310、DEVK904329、DEVK904297 三个后续请求更新过的 6 个对象整体回退到 10-22 的旧版本（其中 ZMMR_001 从 555 行退回 512 行）。

【教训】①tp 的"已导入跳过"只对当前 import buffer 状态为已导入且本次未被重新入队的请求成立；当请求被重新加入队列（或通过 TMS_MGR_IMPORT_TR_REQUEST 定向导入）时，tp 会按 cofile 完整重导，不做版本新旧判断。②发现重导后，补救必须"按原始导入顺序"补导交集请求：先 DEVK904310（4 对象）→ DEVK904329（1 对象）→ DEVK904297（1 对象），顺序反了会把前一个请求刚补回的对象再次覆盖。③补导已导入请求时普通调用返回 0152 "Nothing done"（PRD TMSBUFFER IMPFLG='2'）；在 QAS 上用 TMS_MGR_FORWARD_TR_REQUEST 带 IMPORT_AGAIN 只改 QAS 侧看到的 PRD buffer，不改 PRD 本机 TMSBUFFER；正确开关是 PRD 上 `TMS_MGR_IMPORT_TR_REQUEST` 的 **IV_IMPORT_AGAIN='X'**（对应 STMS 的"再次导入"）。④验证不能只看 E070 时间戳或 rc，要逐字节对比：程序用 RPY_PROGRAM_READ 取源码算 md5、DDIC 用 DD03L 比字段、配置表用行集对比 QAS。⑤重导前先算风险面：用 E071 取该请求全部对象，与"该请求首次导入之后 PRD 又导入过的所有请求"求交集，交集对象就是会被降级的对象，按历史顺序规划补导。

【复用建议】凡"传输单指向的请求在目标系统已有 E070 记录"的场景：先做交集分析再动手；若仍需重导，准备好补导清单和 IV_IMPORT_AGAIN='X' 的强制重导通道；终验以源码哈希/表行集与源系统一致为准，不要以"导入成功"作为闭环。


## 2026-11-27 Word 表格宽度与分页的三个补充踩坑（python-docx）

【背景】同一份 30 页实施计划，表格列宽明显不按设定渲染、表头孤零零留在页底、附录前加分页符多出空白页。

【教训】①python-docx 的 `add_table` 只按页宽均分生成 `w:tblGrid`，仅设 `cell.width`（tcW）在 `tblLayout=fixed` 下**不生效**——Word 仍按 gridCol 等宽排，长文本列被压成一列窄条。必须在建表后按目标宽度回写每个 `w:gridCol` 的 `w:w`（`Cm(w).twips`）。②表头落单：给题注段落设 `keep_with_next`，并给表头行、第一数据行的所有段落设 `keep_with_next`，形成"题注+表头+前两行"的最小块，避免"表头在页底、数据在次页"。③附录前用 `doc.add_page_break()` 会插入一个空段落，若前一页刚好排满就多出一张全空白页；改用 `heading.paragraph_format.page_break_before = True`，由标题自身承担分页。④图片按页面宽度缩放时，画布越宽有效字号越小：13.2 英寸宽的 8.4pt 流程图缩到 16.4cm 只剩约 4pt；改为 9.4 英寸画布 + 两行布局后有效字号约 6.5pt，才达到可读下限。

【复用建议】交付前的排版自检要加三项：表格列宽是否等于设定（读 docx 的 tblGrid/tcW 比对）、每页填充率（找 <45% 的孤儿页）、以及把所有表格的"题注→表头→首行"绑定后再看分页。

## 2026-11-27 SAP 系统复制目标安装：两个「看起来是密码问题，其实是版本字段」的坑

【背景】广药新 PRD 应用层（EHP8 for SAP ERP 6.0 ABAP on HANA，SWPM 系统复制目标安装：HA 系统 ASCS+ERS + 附加应用服务器 02）装完后：SAPinst 最后的启动步骤报错，且手工设置 ABAP 用户口令后怎么都登不上。

【教训】①SAPinst 报「ABAP processes of instance ... did not start after 10:10 minutes / instance reached state SHUTDOWN after having state ACTIVE」时，先查 `DEFAULT.PFL` 是否缺 `SAPDBHOST` 与 `dbs/hdb/dbname`——系统复制目标安装不会自动补这两个参数，dispatcher 能起但 disp+work 连不上库；补参重启后实例全绿（R3trans 0000、HTTP ping 200）。②直接改 USR02 设置口令时，除 `PWDSALTEDHASH` 外必须把 **`CODVN` 置 'H'**（加盐 SHA1）；`CODVN='B'` 时内核按遗留算法校验 `BCODE`、完全忽略你写入的加盐哈希，表现为「Name or password is incorrect」，哪怕哈希算法已用 John/hashcat 官方向量验证过也没用。③配套字段：BCODE 清零、PWDINITIAL=2、PWDCHGDATE=当天；`PWDSTATE=255` 在该系统是正常态（client 101 全库 731+ 用户同款），不要误判为锁定。④iSSHA-1 口径：`{x-issha,1024}` = base64(HV20 + salt12)，HV1=SHA1(P‖S)、HVn=SHA1(P‖HVn-1)，可用 John 测试向量自证。

【复用建议】凡「恢复/复制来的系统无法登录、且手里有 DB 权限」的场景，先查 USR02 的 CODVN/PWDSTATE，再怀疑哈希算法；凡 SAPinst 卡在「启动实例」，先核对 DEFAULT.PFL 的数据库连接参数，再怀疑实例本身。


## 2026-11-27 用 openpyxl 出客户报价单：从工作计划直接拆人天，以及无视觉条件下的版式自检

【背景】奕成科技 HANA 内存扩容+版本升级的实施计划定稿后，要从同一份计划直接产出"实施服务报价单"，客户方要求 .xls。

【做法】报价单 = 抬头与基本信息（单号·日期·有效期·客户·币种·报价方式·项目内容）→ 明细表（阶段·主要工作内容·交付物·人天·单价·金额·备注，8 个工作包）→ 费用汇总（小计·增值税·含税合计·大写）→ 付款方式（30-40-30，绑阶段4 接管与阶段7 验收）→ 报价说明（范围依据/包含/不含/人天口径/差旅/停机/工期/有效期/效力）→ 双方签章；第二个工作表把 8 个工作包再拆成 32 个工作项，标注责任方（乙方/双方），合计必须与明细表相等（15.5 人天）。

【教训】①金额的口子要收在一处：单价只在首行填一次，其余行 `=$F$13` 引用；税率单独占一个单元格，税额 `=ROUND(小计*税率,2)`、合计 `=小计+税`。否则客户改一个价要改八处。②**人民币大写没法用公式**（Excel 只有泰铢的 BAHTTEXT），只能是固定文本——必须加批注"改价后手工同步"，并在交付话术里讲明。③openpyxl `merge_cells` 之后向**非左上角**单元格写值会抛 `MergedCell ... read-only`；封成 `block(row, c1, c2, value)`（先并、再只写左上角）可一次消灭这类崩溃，1×1 的"合并"要单独挡掉。④openpyxl 不会按内容自动调行高，行高必须自己估：`unicodedata.east_asian_width` 全角算 2、半角算 1，除以列宽容量再乘行高，否则两行文字会被裁掉半行。⑤存 .xls 用 `wb.SaveAs(path, FileFormat=56)`（xlExcel8），转完**必须重新导 PDF 比对页数与页内文本**，确认没有因格式降级错版（本次 4 页逐页一致）。

【复用建议】本机 Read 图片返回 [Unsupported Image]，表格类交付物不能靠"看一眼"验收：Excel COM `ExportAsFixedFormat` 导 PDF → PyMuPDF 逐页取 block 坐标（判断哪几行落在哪页、页底余量、有无截断）→ 150dpi 像素众数核对填充色（表头/隔行/合计/章节条）。三项都过再交付。另：报价单里凡涉及金额（单价、税率、差旅包干）一律按占位值处理并在交付话术中点明，不擅自定价。

## 2026-11-27 SAP 授权：改了 profile 表，还得重建授权缓冲 USRBF2

【背景】给新建系统 client 101 的 SAP* 补 SAP_ALL：`UST04` 插入 SAP_ALL、`USR04.PROFS='M SAP_ALL     '`（NRPRO=14），然后重启应用实例——RFC 登录仍报 `No RFC authorization for RFCPING`，权限一点没生效。

【教训】内核做授权检查读的是持久化的**用户授权缓冲 `USRBF2`**（MANDT/BNAME/OBJCT/AUTH），不是每次从 UST04/USR10/UST12 现算；**重启实例只重载缓冲，不会按 profile 定义重建**。直改 profile 表后必须同批重建该用户的缓冲：本例做法=删掉该用户 USRBF2 行后 `INSERT ... SELECT` 同一 client 下等权用户（DDIC，已具 SAP_ALL）的 USRBF2 行（3626 行），重启后立即全通。反过来，走 SU01/PFCG 或 `BAPI_USER_PROFILES_ASSIGN` + 用户比较会自动刷新缓冲——这正是「用事务码就行、直接改表就不行」的根因。

【复用建议】凡是用 SQL 直改 UST04/UST12/AGR_USERS 这类授权表，必须同一批处理里重建 USRBF2（或清空该用户行让内核重建），优先拷一个同 client、同权限态的等权用户当模板；验收要用真实 RFC 登录+读表端到端跑一遍，而不是只看表里有没有那一行。

## 2026-11-27 SAP GUI 连不上新装系统：先看 firewalld 的 source 网段，而不是实例

【背景】新装 PRD 应用服务器上 SAP Logon 连 3200 超时，同一台机器 ping 通、22 通；进机看 PAS 四个进程全 GREEN 自 10:41、3200/3300/8000 都 0.0.0.0 监听、机内 curl 8000=200。

【教训】firewalld 只放行了 `10.150.67.0/24` 访问 SAP 端口，而客户端经 VPN 出网后源 IP 是 `172.16.0.28`（在服务器上 `ss` 看实证），被静默丢弃。加 rich rule 时用 `--add-rich-rule` 逐条加 runtime + permanent、**不要带 `--reload`**，否则会把别人加的运行时规则一起清掉（本案例就发现另外两台 runtime 比 permanent 少两段端口，业务网段当前连不上 AAS/enqueue）。

【复用建议】「服务端没起 vs 网络不通」的定案顺序：机内进程状态 → 机内监听 → **机内 curl 自测** → 客户端 ping/SSH → 在服务器上 `ss` 看客户端真实源 IP → 比对 firewalld source 网段。前三步过、客户端不通，基本就是防火墙按源 IP 丢包，而不是实例问题。

## 2026-11-28 广药 PRD 生产迁移演练：HANA 租户恢复与系统复制重建的四个坑

场景：老生产 HANA 1.0 SPS12 单容器 464 GiB 全备 → 新 PRD HANA 2.00.089 MDC 租户 + 重建 SR/HA，端到端实测 4 小时 02 分（恢复 20 分钟、SR 重建 20 分钟）。

教训：①HANA 口令按标识符解析，`ALTER USER X PASSWORD "..."` 必须双引号，单引号在引号处报 257（1.0/2.0 同一行为，已第二次踩到）；②`hdbnsutil -sr_register --online` 只注册不启动备库，主库会停在 CONNECTION TIMEOUT，注册后必须手工 `HDB start`，否则初始同步永不开始；③`RECOVER DATA FOR <tenant> USING FILE(...) CLEAR LOG` 启动时会自动删除该租户旧数据卷（不需要预先清理），约 20 分钟自动 ACTIVE；hdbsql 的恢复日志可能 0 字节，成功判据看 `M_DATABASES`；④跨网大文件拷贝：rsync 单流 43–53 MB/s 且两次都在累计约 64 GiB 处断链（疑似链路长连接限制），分块 dd 并行会出现 2–9 秒「rc=0 完成」的假成功（子进程仍在后台跑），完成判据只能认文件字节数精确相等 + 双端 md5，且文件长度非 64 MiB 整倍数时尾部要单独补。

另一个容易漏的点：恢复后的备份配置不是老系统的——自动日志备份开箱即跑，但落在实例目录所在系统盘且没有保留策略；老系统由外部 NetBackup 承担的每日全备不会随备份带过来，切换后必须重建并核对落盘位置与保留。

适用场景：SAP HANA 系统迁移/系统复制重建、备份跨网传输的完成性判定、演练与切换窗口测算。

## 2026-11-28 SAP 应用层改名/重排（主机名、实例号、ERS 合并）的可复制清单

背景：新 PRD 演练后发现恢复库里的登录组与 RFC 内部目的地仍指向老生产主机名（sapprd1/sapprd2），而新装应用节点用的是安装期临时名（sapprdap01/sapprdap02、AAS 02、ERS 在另一台）；按业务要求把 .72/.73 改名为 sapprd1/sapprd2、AAS 02→00（ICM 8002→8000）、ERS11 迁到 ASCS 同机。

教训：改 SAP 应用主机名/实例号不是只改 hostname——必须同步：①/etc/hosts 全节点（保留旧名别名兜底）②hdbuserstore 目录按主机名命名（/home/<sid>adm/.hdb/<hostname>）③实例目录（D02→D00）④/sapmnt/<SID>/profile 实例 profile 文件名与 _PF/_PFL 自引用 ⑤systemd 单元（SAPPRD_NN）与 /usr/sap/sapservices ⑥ERS 实例目录整体迁移且 profile 的 SCSHOST/SCSID 指向正确。改完先用 GetSystemInstanceList 看四行、再看 dev_ms 注册名是否为新 hostname_SID_00。同 SID 两台应用服务器都用 00 实例号没问题（注册名靠主机名区分）。关键收益：新主机名要与**恢复数据里的旧名**对齐——RZLLITAB 登录组、RFCDES 内部目的地按老系统主机名存储，改名后直接命中，省掉业务侧改配置；旧名会自动变成 SM59 残留（可删）。ERS 与 ASCS 同机时停机顺序变成先 ERS 后 ASCS。

适用场景：SAP 系统复制/迁移后应用层改名、同 SID 多应用服务器重排、实例号复用。

## 2026-11-28 SAP 同域多系统传输（TMS）：非共享 /usr/sap/trans 的同步与 tp 命令行的两个坑

【背景】新建 PRD 替换老生产，TMS 域仍由 DEV 做控制者（DOMAIN_DEV）；新 PRD 的 /usr/sap/trans 是本地卷而非共享 NFS，域配置虽与 DEV 完全一致（TP_DOMAIN_DEV.PFL 双端逐字节相同），但 cofiles/data 各存一份，切换后 PRD 收不到 DEV/QAS 释放的传输文件。

【教训】①传输内容同步只搬 cofiles/ 与 data/（按需加 bin 下的域参数文件），**绝不能同步 buffer、tmp、sapnames、ALOG**——buffer 是本系统待导入队列，覆盖等于篡改队列；②T-1 全量 + T+0 增量两轮，用两端文件数（本例 PRD 1,690/1,690 vs DEV 1,814/1,813）加抽样 md5 对账，首次导入前必须 ls 确认目标请求号的 cofiles/data 都在；③`tp connect <SID>` 不带 pf 会报 208「TPSETTINGS: transdir not set」，这是调用方式问题不是域故障，显式 `pf=/usr/sap/trans/bin/<域>.PFL` 后返回 0000；④tp 在实例 exe 目录（/usr/sap/<SID>/SYS/exe/uc/linuxx86_64/tp）而非 /usr/sap/trans/bin，且必须 `su - <sid>adm` 带环境执行；⑤从本系统 tp connect 其他 SID 报 233（TADIR not found）属正常，tp connect 只验本系统数据库，跨系统连通要用 STMS 的 TMS_CI_PING/RFC；⑥应用主机名变更会连带传输路径：DEV/QAS 的 hosts 把 PRD 应用名指到新应用 IP、防火墙放行 3200/3300，TMSADM 账号口令不变。

【复用建议】SAP 系统搬迁/替换先厘清 TMS 三件事：域控制者是谁、trans 目录是否共享、cofiles/data 由谁同步。非共享目录的切换流程固定为「冻结释放 → T-1 全量 rsync → T-0 增量 → 文件数+md5 对账 → tp connect（带 pf）=0000 → 首批传输实测」，验证清单=STMS 域内系统表、域参数文件双端一致、队列条数、首次导入 ALOG。


## 2026-11-29 谢瑞麟 ILM 归档前置准备：先定版本，再谈对象和收益

【背景】客户需求书写 SAP_BASIS 754 / S4CORE 104（对应 S/4HANA 1909），客户口头口径却是 S/4HANA 1709（752 / 102）；要求在 QAS 归档 2023-01-01 前数据，PRD 不做变更。首轮建议基于 PRD 截图给出了批次和收益估算，客户随后问“1709 前期要做什么准备”。

【做法】把前置准备组织成四道门、四周完成，每门有书面通过条件：G1 版本与支持基线 → G2 归档与 ILM 能力 → G3 数据与依赖画像 → G4 保留期与落地。G1 必须先做：对象是否存在、是否 ILM-enabled、ACDOCA 与 FI 的联动删除范围，在 1709 与 1909 上不同；版本未定，对象清单和收益只能算候选，需求文件与客户口径冲突时以 QAS 的 CVERS + System Status 实测为准。G2 把对象分三类，同时把 ACDOCA、MBEW、MARC、MARD、CKMLHD/CKMLCR/CKMLKALNR、PPH_DBVM 明确列为“不按归档计收益”。G3 画像六维（体量/行数/年份/分区/截止日期/依赖），依赖扫五个方向（自开发程序、CDS、接口、报表、日志读取）；QAS 与 DEV 共用一台 HANA 时要单独确认窗口与限流。G4 先让客户财务/税务/审计/法务签保留期矩阵（香港业务记录约 7 年，内地会计档案约 30 年、财务报告永久），矩阵未签不承诺可归档量与销毁范围。

【关键认识】ILM 规则本身不降空间；降空间靠归档 + 表重组 + 分区 + DAAG（数据老化）。IRMPOL 管的是“哪些行允许动、什么时候允许、到期怎么处置”，和“搬走多少数据”是两件事，售前不能把 ILM 当成空间收益来源。

【复用建议】售前做归档，先交“前置准备包”（方案 + 核对表）而不是直接报价：方案写四门、四周、交付物与完成判据；核对表按门分工作表，状态只允许“待采集/进行中/已完成/阻塞/不适用”，每个“已完成”必须有事务码截图、导出文件或 SQL 结果。把客户要先拍板的三件事摆在最前面：直接归档 vs 先升级、普通文件系统/NFS vs ILM Store/WORM、QAS 旧数据归档保留 vs 评估销毁（QAS 是 PRD 副本，含真实个人数据，涉隐私合规）。


## 2026-11-30 firewalld 2.0：--set-target 只能落 permanent，运行态要靠 reload 应用

【背景】要在 SUSE 服务器上把 firewalld 的 public 区从白名单改为整机放行。直接执行 `firewall-cmd --set-target=ACCEPT` 报错「Option can be used only with --permanent」；加 `--permanent` 后查询仍是默认拒绝，因为这只写了永久配置，运行态未变。

【做法】正确顺序：①`firewall-cmd --list-all` / `--permanent --list-all` 留快照，并 `cp -a /etc/firewalld` 备份；②`firewall-cmd --permanent --zone=public --set-target=ACCEPT`；③`firewall-cmd --reload` 把永久配置应用到运行态（reload 会按 permanent 重建运行规则，所以务必先确认 runtime 与 permanent 的差异已知且可接受）；④复核 `firewall-cmd --list-all` 显示 `target: ACCEPT`，zone 文件写成 `<zone target="ACCEPT">`（是 zone 元素的属性，不是独立的 `<target>` 子元素，别用 grep `<target>` 判断）；⑤用「本机在监听但原先被防火墙拒绝的端口」做前后对照，比看配置更可信。

【教训】①firewalld 2.x 的 target 只能在 permanent 侧改；②reload 前必须核对 runtime 与 permanent 是否一致，否则会丢掉只在运行态存在的临时规则；③target ACCEPT 之后原有 rich rule 仍在但不影响放行，可原样保留便于回退；④不要用「端口连不上」直接判定防火墙——先 `ss -lntp` 看有没有进程监听，再判断是拒绝还是无服务（本次 3600/3900/8100 不通就是本机根本没有监听）。

【适用场景】Linux 服务器端口连通性排障、firewalld 策略变更、需要在「白名单」与「全放行」之间可逆切换的场景。

## 2026-11-30 SAP eDocument 波兰 KSeF（DRC Cloud Edition）：发送成功≠KSeF 受理成功，先查地址字段

【背景】S/4HANA 2025 本地版（DS4）对接 DRC Cloud Edition 发波兰 KSeF 发票。此前 BTP Destination 401 与 DRC 回调 multipart/form-data 导致的 415 都已解决，11-26 起 SAP→DRC 全链路稳定返回 RECEIVED；但单据随后拉状态全部 REJECTED。

【结论】KSeF 状态查询（GET_DRCC_STATUS / UPD_STAT）返回 code 450「Błąd weryfikacji semantyki dokumentu faktury」，details 指到 AdresL1 值为单个空格，违反 TZnakowy512（禁止首尾空格、连续空格）。根因是客户主数据地址为空——ADRC 里只有 COUNTRY=PL，STREET/HOUSE_NUM1/POST_CODE1/CITY1 全空；同一系统三个波兰客户地址全空。另有卖方公司地址的 STREET 字段被塞成整段地址、门牌/邮编/城市又重复拼接，生成连续空格，同样会触发 450。

【教训】①DRC 返回 RECEIVED/DRCC_ACK 只代表 DRC 接收，KSeF 的业务校验在后续状态查询才出结果，必须主动拉 GET_DRCC_STATUS（或等 UPD_STAT）；②排错先看 STATUS_RES 的 code+details，本次 450 直接指到 XML 元素；③KSeF FA(3) 的 AdresL1 是 xs:token 语义，空串/单空格/连续空格都会拒，SAP 侧地址主数据必须“字段各就各位”（STREET 只放街道，门牌/邮编/城市分开），不能把整段地址塞进 STREET；④调试时从 EDOCUMENTFILE 按 FILE_TYPE=REQUEST/DRCC_RESP/KSEF_XML/STATUS_RES 导出原文，比看 cockpit 消息快。

【附带】同一客户同一秒生成两条除 GUID 外完全相同的 eDocument（重复创建），而人工补建旧发票只生成一条——说明双创建只发生在正常过账（VF01）的同步钩子路径；下一步用 SAT 抓 CL_EDOCUMENT=>CREATE_EDOCUMENT 调用栈。处置时保留一条、取消空壳，避免将来重复发送到 KSeF。

## 2026-11-30 广药 PRD 上云：可行性验证报告只写演练实测，“零丢失”要先定义数据边界

【背景】客户关切四点：方案可不可行、数据会不会丢、出问题怎么退、下一个迁移窗口。已有 2026-11-28 一次全链路演练（老生产 11-21 全备 464GiB 还原到云上新 PRD，端到端 4h01m55s）。

【做法】正式报告不写“应该可行”，只引演练实测：每个阶段（传输 3h12m40s / RECOVER 20m07s / 四实例 40s / SR 重建 19m51s / HA+VIP 52s）都给实测值和时间表；“零丢失”先定义边界——以停写后现场全备为数据起点（RPO=0），五道机制（全备可恢复、字节数+双端 MD5 一致、恢复后基线核对如 111,247 表与 BKPF 截止日、应用层 RFC/登录验证、HA/SR 状态验证）任一不通过就不开放业务并回退；并明说演练验证的是 11-21 全备主体，之后到切换日的新增数据随切换当晚现场全备迁移。回退写清“窗口止于新系统接受业务写入之前”，老生产全程只读并保留≥14 天，回退决策点与总耗时 <1.5h。窗口给主选（12-05 22:00—12-06 08:00 10h）与备选日期，附 T-3..T-0 准备清单与 7 项切换前必须闭环事项。

【教训】①“数据零丢失”在报告里必须先定义再宣称，否则演练永远无法证明未来数据；②所有数字必须与演练报告/最终计划/就绪检查同源，避免三份文档口径互撞；③生成 docx 表格时表头行加 w:tblHeader、数据行加 w:cantSplit，否则导出 PDF 会出现半行跨页、表头丢失，PyMuPDF 逐页提取文本可快速校验；④结论页把四关切做成一张答复表，客户不用翻全文。

【适用场景】系统迁移/上云类售前或交付报告、需要向客户正式答复可行性/数据安全/回退/窗口的项目。

## 2026-12-01 HANA 容量画像：用 SYS 监控视图做一次只读“sizing 快照”

【背景】用户要一份类似 SAP 标准 /SDF/HDB_SIZING 的 HANA 信息。标准报表是在 ABAP 端扫描数据字典做增长外推的“采购预估”，不便随时跑；更快的做法是直接读 HANA 监控视图，给出现状实测画像，两者用途分开说明。

【做法】只用 SELECT 读 M_DATABASE、M_SERVICE_MEMORY、M_HEAP_MEMORY、M_CS_TABLES、M_RS_TABLES、M_RS_MEMORY、M_DISK_USAGE、M_BACKUP_CATALOG、M_INIFILE_CONTENTS，再配合 OS 的 nproc / free / df。关键口径：①OS 的 used 包含 HANA 预分配的堆，不能当真实需求，要同时给 M_SERVICE_MEMORY.TOTAL_MEMORY_USED_SIZE 与 OS available；②列存“内存”与“磁盘”不是一回事，磁盘还有未加载表、LOB、版本与碎片；③重启后大量列存表未加载是正常按需加载，报告要写明；④单看 TOP 表内存之外，还要给行存、字典/LOB 占比和加载状态。

【教训】①这些监控视图在不同 HANA 版本列名会变：M_CS_TABLES 没有 DISK_SIZE（用 MEMORY_SIZE_IN_TOTAL / PERSISTENT_MEMORY_SIZE_IN_TOTAL，恢复库上前者可能为 0），M_RS_TABLES 没有 MEMORY_SIZE_IN_TOTAL/FIXED_PART_SIZE（用 ALLOCATED/USED_FIXED_PART_SIZE 与 VARIABLE 系列），M_BACKUP_CATALOG 没有 BACKUP_SIZE，M_DATABASE 可能没有 IS_SYSTEMDB；先查 SYS.VIEW_COLUMNS（不是 SYS.TABLE_COLUMNS）再写 SQL。②M_BACKUP_CATALOG 的起始时间就是恢复点，能反推“恢复后有没有新全备”；只有 1 份全备时要单独提示。③报告生成用 python-docx 时给表头加 w:tblHeader、给行加 w:cantSplit，可避免跨页半行和附录表头分离；导出 PDF 后用 PyMuPDF 逐页看文本边界与衔接。

【适用场景】HANA 容量评估、迁移前基线、客户问“我们数据多大/内存够不够”、需要快速给出与标准 sizing 同维度的现状报告。

## 2026-12-02 迁移可行性“保障说明”：把散落的历次测试做成阶段+明细+口径三层的统计底稿

【背景】客户已有一份 11-28 全链路演练报告和一份可行性报告，但测试其实从 2026-07 239.76 测试环境建立就开始了，分散在备份恢复、QAS 还原、HA 建设、应用安装等过程记录里。用户要求“补充统计之前多次测试的内容和结果，从 239.76 测试环境建立开始”，需要一份共同证据底稿，而不是再写一遍演练报告。

【做法】文档分三层：①总览——9 个阶段 53 项记录（52 项测试 + 1 项事件），51 通过、1 部分，98.1%，每阶段给记录/测试/通过/部分计数；②明细——53 行七列（日期/项目/环境/方法/关键结果/判定），每行可追溯到原始报告；③汇总——传输 4 次 1,343.1GB、恢复 10 次（可核对 6 次约 1,976GB）、应用/HA 时间、5 组一致性核对；再用覆盖矩阵把测试映射到“可行/零丢失/可回退/窗口”四个关切。口径单列一章：表数差异、演练值与 T-0、部分通过、未记录、GB/GiB、无口令。

【教训】①统计类文档最容易被质疑的是“为什么这个数字和上次不一样”，必须提前在附录解释每个差异的来源（本次五个表数分别对应旧测试库/11-07 备份/0626 生产备份/11-21 备份/DEV）；②唯一失败的测试不要藏——10-21“恢复至最新”如实标部分通过并说明证据链缺口、后续由哪两次恢复覆盖，比 100% 通过率更可信；③阶段总表与明细表的计数必须能对上（53=52+1，51+1=52），文档内部自洽是可信度的前提；④生成后要用 PDF 文本抽取核对关键断言与目录页码，表格列宽按中文 8pt 实际字宽留余量，否则“部分通过”会被拆成两行。

【适用场景】迁移/升级项目的测试汇总、验收证据底稿、向客户证明“不是只看最后一次演练”。


## 2026-12-02 python-docx 标题字体：`style.font.name` 打不过主题字体，要直接改 rFonts

【背景】给客户文档改版时要求“标题字体改为微软雅黑、统一黑色”。文档由 python-docx 基于 WPS 默认模板生成，代码里已经写了 `h.font.name = "微软雅黑"` 和 `w:eastAsia`，但导出的 PDF 标题仍是主题字体（等线/Calibri 一类），第一次改版没有真正生效。

【做法】打开 docx XML 检查 Heading 样式，发现 `<w:rFonts>` 只有 `asciiTheme="majorHAnsi" hAnsiTheme="majorHAnsi" eastAsiaTheme="majorEastAsia" cstheme="majorBidi"`，没有显式的 `w:ascii/w:eastAsia`。原因是模板样式带主题字体属性，Word/WPS 优先用主题字体，python-docx 的 `font.name` 设置没有覆盖它。正确做法：取 `style.element.get_or_add_rPr().rFonts`，删掉四个 `*Theme` 属性，再显式写 `w:ascii/w:hAnsi/w:eastAsia/w:cs=微软雅黑`；封面的每个 run 用 `run.font.name` + `run._element.rPr.rFonts.set(qn("w:eastAsia"), ...)` 单独设置。改完用 PyMuPDF 检查大字号 span 的 font 名，全部为 `MicrosoftYaHei-Bold` 才算生效；同时扫一遍 span 颜色，确认蓝色标题为 0。

【教训】①“代码里设了字体”不等于“文档里生效”，OOXML 的主题字体优先级高于普通字体设置；②改字体后必须重新导 PDF 并核对页数、目录页码、右侧溢出与文本重叠，字体变宽会改变分页；③“语调更专业”的修改要落到标题和正文两层：删掉“为什么需要这份说明”“四句话结论”这类口语标题，改成“编制目的”“结论摘要”，正文去掉“能不能/走通/练习场/全绿/坑”等表述，但不能动任何数字和结论；④最终验收用机器检查（字体名、颜色、目录页码、溢出/重叠、关键断言计数），不要只看 Word 截图。

【适用场景】python-docx 生成正式客户文档、基于 WPS/Word 模板改字体、需要统一标题视觉与书面语体的报告改版。

## 2026-12-02 SAP PCE（SAP 托管 AWS）退云：备份交付渠道与自建 SFTP 接收端

【背景】客户要退出 SAP PCE，系统跑在 SAP 控制的 AWS 账号里，需要把 HANA 备份和系统副本拉回本地。SAP for Me 里只有 Private Cloud Workspace → Backup Status，没有自助下载；备份存储与账号都在 SAP 控制面，客户无法直接访问。

【做法】交付渠道只有四类，需与 ECS 在 SR 里确认：①客户自备 SFTP，SAP 主动外推（出向 TCP 22，SAP 侧对白名单地址数量有限制）；②客户对象存储（S3/OSS），SAP 按 bucket policy 写入；③服务项 INFRA_1.8.12 Premium Backup，把每月最后一个周日的备份复制到客户自己的 AWS/Azure/GCP 账号（仅 HANA 数据+日志）；④云内 restore/refresh 成新系统后再导出。密钥方向容易搞反：SAP 生成客户端密钥对，只把公钥交给客户装到 SFTP 的 AuthorizedKeysFile；客户把服务器主机密钥指纹（ED25519 SHA256）回给 SAP 做校验。自建 SFTP 要点：专用 nologin 系统用户 + Match 块 ChrootDirectory + ForceCommand internal-sftp + 独立 AuthorizedKeysFile；chroot 根目录必须 root 属主且不可写，可写子目录单独给用户；SELinux 把 chroot 与可写目录标成 ssh_home_t；密码认证只作临时过渡，公钥到位后关掉；防火墙按 SAP 出向 IP 收紧。

【教训】①PCE 备份没有“下载链接”可申请，先定交付方式再搭环境；②SR 里填的是主机、端口、用户名、目标目录、服务器主机密钥指纹，不要填密码；③容量要先核对（全备+日志+保留份数），本例用 LVM 合并 MBR 两个分区绕开 2TiB 单分区上限；④退云交付物不止备份：还要 catalog/manifest/校验和、HANA 版本与加密 root key、应用层导出方式（SWPM 同构系统复制或 /usr/sap+/sapmnt 导出）；⑤接收端验证要内外网各测一遍并比对 MD5，再用多点探测确认公网可达。

【适用场景】SAP PCE/RISE 退云、跨账号备份交付、自建 SFTP 作为 SAP 备份落点。

## 2026-12-03 SAP 权限工单与传输工单的标准处置：先查现状，再最小授权；未释放的请求绝不导入

【背景】日常 BASIS 工单里最常见两类：加一个事务码的权限单，和“把某请求从开发传到测试/生产”的传输单。两类都有同一个风险——图快直接改，结果把用户原有权限洗掉，或把开发还在改的半成品传进下游系统。

【做法】权限单：①先做只读侦察——该用户已有角色、已生效的授权值、是否已有相邻权限（本例已能跑批输入监控但缺事务码入口）；②不碰共享角色，新建“单事务码专用角色”，只在授权表里放一条 S_TCODE；③分配用全量合并语义的 BAPI（把现有角色全部读出，追加新角色后整体重赋），绝不用“只传新角色”的写法；④生成参数文件后做用户比较，再把参数文件全量重赋；⑤改前改后各存快照，终验五项：新权限生效、原事务码全集不变、相邻权限对象不变、新角色持有者仅该用户、原组织级授权值不变。传输单：导入前先查源系统请求头的状态字段，只有“已释放”才可导入；状态为“可修改/未释放”的一律不导入、不替开发释放请求、不在工单回“已传输”，留在待办里等下一轮巡检。

【教训】①全量替换语义的角色分配接口是最大的坑，必须“读全部→加一条→整体回写”；②只改用户主表角色分配再“重登”不一定生效，权限缓冲要一并处理；③专用角色 + 前后快照 + 多维终验，才能在事后证明“原权限零丢失”；④传输的门禁放在导入之前，而不是导完再核对——半成品一旦进了下游，回退成本远高于等一天。

【适用场景】SAP 日常运维工单自动化（OA 工单巡检）、权限最小化授予、CTS/TMS 请求导入前的准入检查。

## 2026-12-03 “SAP 连不上我们的 SFTP”的排障顺序：先确认是哪一侧的出向被拦

【背景】SAP 托管环境（PCE/ECS）测试连接客户自建 SFTP 时超时。对方日志里同时出现 `ssh_config: Unsupported option "rhostsrsaauthentication/rsaauthentication"` 两条警告，容易误以为配置文件有问题。

【做法】①忽略 ssh_config 的 Unsupported option 警告——老版 OpenSSH 7.4 对已移除配置项的提示，不影响连接；②让 SAP 给出失败方向与原文：本次为“outbound rules have not been configured”，即 SAP 侧出向未放行，需按其模板提“Allowlist Hyperscaler LB access: OUTBOUND to EXTERNAL destination”类工单；③我方先自证：多点探测 TCP 连通、内外网主机密钥指纹一致、内外部上传下载校验和一致，把证据一并回给对方；④回复只给 Host/Port/Username/Target directory/服务器主机密钥指纹，不填密码，密码仅作公钥到位前的临时过渡。

【教训】跨组织链路故障先定位“哪一侧的出向”，再谈配置；对方报错里夹带的无关警告不要带着一起查，否则会把排障引到错误方向。

【适用场景】SAP 托管环境与客户自建服务之间的出向白名单、跨组织 SFTP/API 接入排障。


## 2026-12-03 广药 DEV 角色加事务码（SAP 角色表直改 + 该内核 SELECT INTO 数值型会中止）

【背景】开发机 client 101 的角色 ZGPC_FI_SJ 缺事务码 XD01（创建客户）：角色菜单里没有入口、授权表里没有 S_TCODE 与客户主数据对象的创建权限。注意与“用户生效值”区分开——该用户经其它角色（ZGPC_CONSUL 等）其实早就有 XD01 的生效授权，缺的是角色本身。

【做法】①快照先行：改前导出角色全部表（AGR_1250/1251/HIER/HIERT/TCODES/1016、UST10S/UST12、用户 UST04）与生效值；②ABAP 直改角色：AGR_HIER 加菜单行（object_id=该角色 MAX+1、parent 00000001、report/tcode=XD01、含 1/E 双语 AGR_HIERT）、AGR_TCODES 加行、AGR_1250/1251 加对象与字段值（S_TCODE、F_KNA1_GRP/GEN/APP/BUK、V_KNA1_VKO/BRG 的 ACTVT=01，组织字段 *），MODIFIED='U' NEU='O'；③用 PRGN_GEN_PROFILES_FOR_ROLES（IV_USERCOMPARE 先空后 X）重新生成参数文件，AGR_1016 GENERATED=X；④三层终验：角色行/菜单、UST12(生成参数文件)含新值且并集零丢失、SUSR_USER_AUTH_FOR_OBJ_GET 生效值全命中。

【教训】①这台 DEV 内核有个怪行为：`SELECT SINGLE <非INT列> FROM ... INTO <TYPE i>` 运行期直接中止，报文本是内核级的 "The compiler returns a warning that must be acted on"（T100 查不到），而 `SELECT COUNT(*) INTO TYPE i`、`SELECT ... INTO 与列同类型变量` 都正常；把目标变量按 DDIC 字段类型声明（如 agr_hier-object_id NUMC8、agr_1251-counter NUMC6、agr_1251-auth CHAR12）后一次通过。②定位这类“无日志中止”用追加模式的标记文件最快：每阶段前后各写一行到 /tmp 日志，最后一条标记就是出事语句。③RZL_SUBMIT 对运行时中止只回 rc=3 加误导文本，对语法错误才回 "Syntax error in program..."；RPY_PROGRAM_INSERT 重名必 XI 001，每次换新程序名。④角色表直改后必须重新生成参数文件+用户比较，否则 UST12/USRBF2 不会变；改完提醒用户把全部旧会话退出重登（本例 4 个会话，最早挂了一整天）。

【适用场景】SAP PFCG 角色批量加事务码/授权对象的自动化、ABAP 经 RFC 直改角色表、老内核 ABAP 运行时怪错的排查。

## 2026-12-04 SAP 应用节点校时：NTP 服务器按源地址设白名单时，用可达的管理网关 NTP 源兜底

【背景】新 SAP 生产环境切换前检查发现应用节点 chronyd 未启用，只有不可达的公网 pool；同环境数据库节点已用客户 NTP（10.146.6.4/.5）同步。按“与数据库节点同款”配置后仍不同步。

【做法】①先按同款落地：写 /etc/chrony.d/90-gpc-ntp.conf + 经业务网关的 /32 路由（运行时 + 接口路由文件持久化）；②实测发现应用源 ping/NTP 请求全部超时、traceroute 无响应，而同刻数据库源正常拿到 stratum 4 ⇒ 判定 NTP 服务器对源地址做了 ACL；③用 python 在节点上直接发 48 字节 NTP 请求（首字节 0x1B）批量探测候选源，发现管理网关 192.168.239.254 本身应答 stratum 4；④把管理网关设为主源（prefer），客户 NTP 保留为备用（放行后自动可用），停用公网 pool；⑤验证以 chronyc tracking（Reference/Stratum/Leap status）+ timedatectl（System clock synchronized: yes）为准，本例三节点偏移 µs 级；⑥持久化：/32 路由写入 ifroute-<网卡>，chronyd enable。

【教训】①“能 ping 通网关”不等于“能到目标 NTP”，NTP 服务器常按源地址白名单放行；②探测 NTP 用真正的 NTP 报文比 ping 可靠——设备可能只屏蔽 ICMP 或只对特定源应答；③跨网段 NTP 不可达时，管理网网关常自带 stratum 4 NTP，可作过渡源；④配置里保留客户源作备用，客户放行后无需再改配置；⑤chronyd active ≠ 已校时，必须看 Leap status Normal 与 System clock synchronized: yes；⑥改前备份路由/chrony 配置，保留回滚路径。

【适用场景】系统复制/环境切换前的 NTP 校时、客户网络 ACL 导致 NTP 源不可达、chrony 多源主备配置。

## 2026-12-04 用 AGR_* 表直建 SAP 角色：漏建 AGR_FLAGS 会导致生成参数文件报「角色类型未确定」

【背景】客户 DEV/QAS 需按申请单新建一个只含五个事务码（SE37/VL01N/VL09/MIGO/QA11）的专用测试角色并建测试账号。按既有配方直接 INSERT AGR_DEFINE/AGR_TEXTS/AGR_HIER/AGR_HIERT/AGR_TCODES/AGR_1250/AGR_1251 后调用 PRGN_GEN_PROFILES_FOR_ROLES，返回错误消息号 431「Type of role ZXXX is undetermined」，AGR_1016 无记录。

【做法】①排查：读现存同类角色的 AGR_DEFINE 与 AGR_FLAGS 做对比，发现新建角色缺 AGR_FLAGS 全部五行；②补插 AGR_FLAGS（COLL_AGR、DEVCLASS、MASTER_LAN='1'、RESP_USER、FORCE_MIX；老系统列名是 FLAG_TYPE/FLAG_VALUE 而非新版本的 FLAG/VALUE），填 CREATE/CHANGE 用户与时间戳；③重新生成参数文件即成功（AGR_1016 GENERATED=X，UST10S 行数与值行一致）；④再建账号（BAPI_USER_CREATE1 + BAPI_USER_ACTGROUPS_ASSIGN），按惯例清 USRBF2/USRBF3，终验用 SUSR_USER_AUTH_FOR_OBJ_GET 核对 S_TCODE 五码全生效。

【教训】①PFCG 角色不只是“定义+菜单+授权值”三张表，AGR_FLAGS 里承载角色类型等属性，缺了 PRGN 无法判断单角色/复合角色；②生成报“类型未确定”先对比同系统正常角色的 AGR_FLAGS，而不是去改 AGR_DEFINE-ATTRIBUTES；③从蓝本角色复制授权值时要注意数据里可能有带引号的空格值（如 `' '`），生成 ABAP 字符串字面量时会把行拆断，报看似莫名其妙的 `"'|'" is not valid`——先清洗再生成；④蓝本若无 S_DEVELOP，SE37 等开发事务码要另补 S_DEVELOP（显式授权 ACTVT/OBJTYPE/OBJNAME/DEVCLASS/P_GROUP）；⑤测试账号建完密码验证时，RFC_PING 报“No RFC authorization for function module RFCPING”其实是登录已成功、只是角色没有 S_RFC——要按错误文本区分“认证失败”与“授权不足”。

【适用场景】SAP 角色自动化创建（AGR_* 直插）、PRGN_GEN_PROFILES_FOR_ROLES 报类型未确定、从蓝本角色克隆授权值、测试账号建号与生效值终验。

## 2026-12-04 看 SU53 截图定权限缺失：值列要按像素核对；S_USER_PRO 的 * 是全权不是显示权

【背景】生产用户报 SU53“权限依然有问题”，截图很小（1074px 宽），权限值列只有 7-8 像素大，通用 OCR 把星号认成汉字“水”，差点把检查值当成需要确认的模糊项。

【做法】①把值单元格裁出、放大 12-16 倍仍 OCR 失败时，直接把像素矩阵按行打印成 ASCII（# 为暗像素），星号会呈现“中心竖柱+左右对角点”，数字“16”能看清双字符轮廓，比任何 OCR 都可靠；②SU53 的“权限值”列显示的是**检查值**（程序 AUTHORITY-CHECK 用的 FIELD 值），不是用户现有档案值——检查 FIELD='*' 时，只有档案里 LOW='*' 才能通过，授 ACTVT=03 之类的显示权不够；③据此按需建最小专用角色（如 S_SCR ACTVT=16 用于 SAP GUI 脚本/会话管理器，S_USER_PRO ACTVT=* PROFILE=* 是会话管理器脚本引擎字面要求的全通配），不要改共享角色，BAPI 赋角色/档案一律传全量清单（全量替换语义），改前后各留一份生效值快照。

【教训】①SU53 截图模糊时先做像素级还原，再决定授什么，避免“猜一个大权限”或“授小了再返工”；②S_USER_PRO ACTVT=* PROFILE=* 等价于参数文件管理全权（可造 SAP_ALL 级档案再分配），业务上要清楚这是脚本工具的字面要求，向用户说明其分量；③手工直插 AGR_* 建含多个对象的角色，PRGN 生成的授权 ID 会是**同名多条**（如 T-XXXXCR 出现两次），自检脚本千万别写死“授权 ID 条数=1”，否则误报建角色失败（实际已提交建成），正确做法是校验条数 >=1 或按对象数；④建角色脚本要支持“续跑”：AIR 已提交但自检误报时，从赋角色那步继续，而不是重复建。

【适用场景】SAP SU53 权限失败定位、截图小字识别、专用补权角色的创建与全量合并赋权、PFCG 直插表建角色后的自检条件设计。

## 2026-12-05 HANA 备份经 SFTP 交付：进度/完成判定以备份目录文件里的文件清单为准，不能只看“目录里有文件”

【背景】某 SAP PCE 退云客户把生产 HANA 备份通过 SFTP 推到自建落点。隔日检查时目录里已有整套文件，容易被误判为“备份已获取完成”；实际其中一个最大文件仍在持续写入。

【做法】①不要用文件个数或目录非空判断完成，先取每个库的 catalog 文件（`*_databackup_0_1`，几十~几百 KB），其中 `[DATABACKUP_INFO]` 段列出该备份**应包含的全部文件名**（本例租户库只需 5 个：0/2/3/4/5，按服务卷编号，1 号本来就不存在；SYSTEMDB 只需 0/1 两个）；②按清单逐件核对大小与 mtime，最大件的大小隔 10–20 秒再采一次，仍在增长即未完成；③速率用同一 TCP 连接的 `ss -tin`（bytes_received）或两次 stat 差值估算；④全部文件不再增长后再核对大小/校验和，并确认是否还有日志备份、应用层交付物（数据全备完成≠整体交付完成）；⑤传输使用密码认证时，**不要提前关闭密码登录**，否则中断后无法续传；等全部收完再装对方公钥、关密码、按来源做白名单。

【教训】①“目录里有一堆文件”不等于交付完成，完成判据必须来自备份自身的文件清单与逐件大小；②HANA 多卷备份的文件编号会跳过不存在的卷编号，看到缺号不要当缺失；③备份头可读出 `ENCRYPTION_ALGO/COMPRESSION_ALGO`，本例为 CLEARTEXT/none，恢复前可据此确认是否需要加密 root key；④公网开放 SSH 密码认证会持续招来爆破，交付窗口结束后要立刻收紧。

【适用场景】SAP HANA 备份/系统副本经 SFTP 或对象存储交付、PCE 退云取数、备份完整性初判。

## 2026-12-06 用户报"迁移后丢了事务码权限"：先证明是不是真丢，再补最小专用角色

【背景】S/4HANA 生产系统整库迁移（停写→全备→物理恢复）上线次日，用户报两个打印事务码"无权使用"，怀疑迁移丢权限。只读侦察结果：其中一个事务码其实一直是生效的（来自其 2023 年就有的岗位角色），另一个在全库任何角色的授权数据里都没有显式授予过；该用户的角色分配从 2019/2023 年起从未变更，有效期到 9999 年。结论：与迁移无关，是历史缺口，用户把两个码混在一起报。

【做法】①先确认门槛：读两个事务码对应程序源码（READ REPORT）无任何 AUTHORITY-CHECK，SU24 检查表也无数据 ⇒ 唯一检查是 S_TCODE；②用 SUSR_USER_AUTH_FOR_OBJ_GET 核对用户对 S_TCODE 的生效值，并逐条比对报障事务码；③查 AGR_USERS（角色分配及起始日期）、AGR_1251（角色授权值）、UST12/USR10（手工参数文件）三层，证明"从未授予"而非"迁移丢失"；④迁移是整库物理恢复时，更硬的证据是"同一角色里另一个事务码仍然生效"——角色/档案数据完整过来了；⑤修复：新建 ≤12 字符的专用角色（生成档案名上限 12），只含需要的 S_TCODE；AIR 直插 AGR_DEFINE/AGR_TEXTS/AGR_FLAGS/AGR_1250/AGR_1251（S_TCODE 的数字字段名是 TCD 不是 TCODE）→ PRGN 生成档案 → BAPI_USER_ACTGROUPS_ASSIGN 全量清单赋角色（集合角色只传父角色，子角色自动展开且保留 COL_FLAG=X）→ 用户比较 → BAPI_USER_PROFILES_ASSIGN 全量合并 → 清 USRBF2/USRBF3 缓冲 → 生效值终验（原值全保留、新增值生效）。

【教训】①"迁移后权限丢了"的指控要先做数据举证：角色分配起始日期、全库授权值扫描、同角色其他权限是否仍在；②AGR_1251 的 FIELD 列值是 TCD（S_TCODE 的数字字段名），按 TCODE 过滤会得到 0 行、误判"没人有这个权限"；③RFC_READ_TABLE 的多个 OPTIONS 行需要用 AND 连成一条（或不写 AND 会解析报错 rc=3），字段名不存在则报 rc=5；④除角色外还要查手工参数文件（USR10 独立档案 + UST12 授权值）——老系统里常见 2012 年代手工档案直接挂事务码，不在 AGR_1251 里；⑤给用户补权前先确认程序是否有额外的 AUTHORITY-CHECK，避免"给了 S_TCODE 仍报错"。

【适用场景】SAP 系统迁移后权限类投诉甄别、S_TCODE 生效值核对、最小专用角色创建与全量合并赋权、PFCG 直插表建角色。

## 2026-12-07 SAP ST22 分析：RFC_NO_AUTHORITY 常卡在 FUGR SYSU；死事务码用三层举证

【背景】S/4HANA 生产迁移后分析 ST22，7 天 344 条，80% 是 RFC_NO_AUTHORITY。dump 点不在报障的业务 RFC 函数，而在连接复位清理阶段的 SYSTEM_RESET_RFC_SERVER（SAPLSYSU/FUGR SYSU）。迁移前后每天量级不变，属老问题。

【做法】①ST22 数据库层：SAP_BASIS 754 的 SNAP 是 16 列瘦表，SEQNO=000 为头、001+ 为原始段；错误 ID/程序/异常要从 FLIST 按 id(2)+len(3) 解码，FLIST 需成对读（RFC_READ_TABLE 单行 512 字符限制）且不能 strip；SNAP_ADT 可能为空。②按用户/主机/日聚合，先分迁移前后。③RFC_NO_AUTHORITY 要看 dump 位置的函数组：连接复位阶段调用 FUGR SYSU，RFC 用户角色只授权业务 FUGR 时会在这里缺权；补 S_RFC RFC_NAME=SYSU/ACTVT=16（SYSU 只有 SYSTEM_RESET_RFC_SERVER/CONNECTION 两个 FM，授权面极小）。④角色直改：AGR_1251 加一行（COUNTER 取该角色 max+1，AUTH 沿用该对象已有授权块，NODE 沿用 RFC_NAME 节点）→ PRGN_GEN_PROFILES_FOR_ROLES(IV_USERCOMPARE=X) → BAPI_USER_PROFILES_ASSIGN 全量合并 → 清 USRBF2/USRBF3 → SUSR_USER_AUTH_FOR_OBJ_GET 验 SYSU 生效且旧值全保留。⑤事务码指向的程序是否存在：TADIR/TRDIR/E071 三层查；三套系统全为 0 ⇒ 从未存在，不是迁移丢失；E071 可证明当年传输只带 TRAN 未带 PROG。E071 同对象多名时注意 SAPK* 记录不代表程序存在。⑥远程只读核查：TMS 目的地 TMSADM@... 通常只允许 TMS 函数组，调 RFC_READ_TABLE 返回 NOT_AUTHORIZED(RC=5)，而 RFC_PING 能通 ⇒ 不是网络问题。

【教训】①"80% dump" 先看 dump 点函数组，别按头部请求 FM 补权；连接复位阶段的 SYSU 缺权常见且风险极低。②补权后必须验证"旧 S_RFC 值集合 ⊆ 新值集合"且缓冲清零。③死事务码清理属功能对象变更，要走正式传输（DEV SE93→QAS→PRD）或经明确授权的表级快照清理，不能顺手删。

【适用场景】SAP ST22 批量 dump 归因、RFC 用户最小授权、迁移后对象丢失甄别、死事务码处置。


## 2026-12-08 迁移切换后旧生产库回退保留期体检：HANA 还会全绿，但全备/日志/带外管理要分开核

【背景】SAP 生产整库迁移到新环境后，旧生产按回退要求保留只读观察期（本次计划不少于 14 天）。用户要求检查旧 HANA 状态并收集 IPMI 登录信息。实际状态：旧库仍持续运行 167 天、双机 7 服务全 GREEN、系统复制 SYNC/ACTIVE、Pacemaker 集群资源全启动；业务连接为 0（应用已停、网络隔离），因此旧库不再被写入。

【做法】①先区分「应用已停」与「数据库仍运行」：看 OS uptime、sapcontrol GetProcessList、M_DATABASES、SR 状态与连接数；不要因迁移完成就假设旧库已关。②备份要分三类看：数据全备（切换前终版后通常停止，属预期）、日志备份（HANA 仍运行则必须继续，近 24 小时条数与失败数可快速核对）、backint/NetBackup 侧配置（bp.conf）。本次数据全备最后一份正好是切换前终版，日志备份仍每几分钟成功。③带外管理信息优先从 Pacemaker 原始 CIB（cibadmin -Q 或 /var/lib/pacemaker/cib/cib.xml）读取 stonith 资源的 ipaddr/userid/passwd——老版本 crmsh 在 configure show 里显示明文，新版本会把 passwd 遮蔽成星号，一律以原始 CIB 为准。④在节点上用本地 IPMI（ipmitool -I open）读 lan print/user list/fru/dmidecode 拿 BMC IP、MAC、账号列表、机型与序列号；再用 lanplus 对两台 BMC 各做一次 chassis power status 验证登录，不要盲试口令（服务器 BMC 有失败锁定）。⑤BMC 管理网段的可达性是独立问题：本次它只在管理网跳板侧可达，从新生产网段不通，本机也不通；灾备节点重装/远程虚拟光驱前必须先确认从哪台跳板能到 BMC，并在需要时申请放通。

【教训】①回退保留期旧库的「全绿」不代表可以关机或当空闲机，先确认回退窗口关闭、拆除系统复制再动。②修改 IPMI 口令必须同步修改 Pacemaker stonith 资源并清理资源失败计数，否则 fence 失效。③旧机型（Lenovo x3850 X6/IMM2）远程控制台依赖老式 Java，重装前先验证浏览器/Java，不要等到切换窗口才发现虚拟光驱打不开。④公开档案只记方法与结论，不写地址、账号和口令。

【适用场景】SAP 生产迁移后的旧系统回退保留、HANA 与 SR 状态核查、IPMI/BMC 信息采集、灾备节点重装前评估。

## 2026-12-10 SAP 远程客户端复制（SCCR）中断重跑后权限全空：被“表未变化”优化器跳过

【背景】某 QAS 客户端用 SCCR 从生产客户端远程刷新（Profile SAP_ALL）。第一轮删除阶段把用户/权限相关表清空后，只复制了一部分表就中断（进程侧实例停机重启，流程随后被判中止）。约两分钟后用完全相同配置重跑第二轮，跑完显示 FINISHED，但用户登录后毫无权限。检查发现：用户主记录、参数文件、角色定义都在，但用户→角色、用户→参数文件、角色授权值、参数文件授权值、用户授权值、地址等表全为 0 行，参数文件授权值只有应有一部分。

【做法】①先读 SCCR 持久化元数据：CCTABWORKLIST 按 TSTAMP 分两轮、按 PROCESS（DELETE/COPY）看 TABLE_RESULT、RECORDS_PROCESSED、TABLE_SKIPPED_UNCHANGED；CCTABRESULTS 看总表数/行数与跳过统计；CCCFLOWV2 看流程状态与运行时长。②SCCR 时间戳是 UTC，作业日志/表统计是本地时区，先换算再对齐，否则会把两轮时间对错。③用 TBTCO 找 STCTM_* 作业，确认第二轮的起止与 18 小时运行时长和流程记录一致。④用 M_TABLE_STATISTICS 的 LAST_MODIFY_TIME/UPDATE_COUNT/DELETE_COUNT 还原每张表“何时被删、何时被复制”。⑤读 CL_SCCR_* 源码证实判定逻辑：远程复制表走 CL_SCCR_TABLE_RFC_INSERT，优化器 CL_SCCR_OPTIMIZER_V2/CCTABWL_INFO 以“历史同 copy_mode+源客户端+源 RFC 目的地、已 FINISHED 且非跳过工单的 LAST_UPDATE 最大值”为基线，max(目标表本地最后修改, 源表最后修改快照) ≤ 基线即判“未变化”，直接 set_table_skipped_as_unchanged，**从不检查目标表有没有内容**。

【教训】①第一轮中止时已经 FINISHED 的 DELETE 记录会留在基线里；第二轮看到的本地最后修改时间正是第一轮删除时刻，源表又更老 ⇒ 这些“只删了、从未复制”的表被全部跳过。中止的客户端复制会用它自己的半成品污染下一次重跑，SCCR 不会自我修复。②判断“复制完成”不能只看流程状态 FINISHED，要看目标表行数与源端对照；TABLE_SKIPPED_UNCHANGED='X' 且 RECORDS_PROCESSED=0 是典型信号。③修复不要在同一 RFC 目的地直接重跑：基线查询仍会匹配到历史 DELETE 记录，大概率再次跳过。做法是新建一个参数完全相同的目的地别名（SM59 复制），让基线匹配不到任何历史运行，再用 SAP_USER 这类只含用户主数据+权限参数文件的 Profile 重跑；分钟级可完成。全量 SAP_ALL 也可用新别名重跑，但耗时 18–20 小时。④不要手工 INSERT 权限表。⑤复制会覆盖目标端 USR02（含 SAP*），动手前确认源端 SAP* 未锁、口令可用，或其他管理员账号可登录。⑥少量表会复制成功：源端持续更新的表（快照时间晚于基线）和源端 LAST_MODIFY_TIME 为空的表（无法判“未变化”）——这恰好解释了“为什么只有这两张表有数据”，也是机制判断的佐证。⑦复制后按表逐一对照源端行数，再走 SU01/SUIM 与用户重登验证；用户缓冲表会在登录时自动重建。

【适用场景】SAP 客户端复制（SCCR，本地/远程）刷新后的权限缺失排查、客户端复制中断后的重跑、CCTABWORKLIST/CCTABRESULTS 取证、SAP 表未变化优化器行为分析。

## 2026-12-10 SAP 安装器「ABAP 安全模式」残留 rdisp/btctime=0 致生产调度器停摆：装机收尾必查三参数

【背景】某 SAP 生产系统（SAPinst/SWPM 系统复制+HA 新建应用层，安装时 start 步骤因 DEFAULT.PFL 缺数据库参数报错、后由人工补参起实例）上线后，业务用户报 SD 单据“被批次处理冻结”。定位：信用重建作业平时每天 04:00 自动起跑，当天拖到 13:54 才被一次用户提交作业“顺手唤醒”启动，运行期间冻结 SD。根因=共享 DEFAULT.PFL 含 `rdisp/btctime = 0`：调度器不按时间唤醒，定时作业只有其他事件（用户提交作业、作业开始/结束）触发才启动；停摆日定时作业启动数为 0。

【做法】①判断调度器停摆看 TBTCO 按日作业启动数分布（本例停摆两日=0，正常数千/天），再看 S 队列是否只增不减、且无任何报错。②追溯参数来源：操作记录扫描确认无人工写入；profile 时间备份对照（08:48 备份无此三行，09:59 备份出现 `rdisp/bufrefmode=sendoff`、`rdisp/autoabaptime=0`、`rdisp/btctime=0`）；安装器 control.xml 代码实证：`NWDialogInstance.setABAPSafeMode()` 在安装启动实例前自动写入这三行（安装期“ABAP 安全模式”，禁止后台作业），收尾步骤 `setABAPNormalMode()`（显示名 Restart instance）负责删除——该安装因 start 报错后人工接管，收尾步骤从未执行，参数残留。③处置：DEFAULT.PFL 改 btctime=0→60（先备份、属主/权限保持），再用 SPFL_PARAMETER_CHANGE_VALUE 动态改 60 立即生效，调度器随即自动补跑全部到期任务。

【教训】①SAPinst/SWPM 安装或系统复制期间会进入 ABAP 安全模式并自动写三参数，只有整个流程走到最后的 Restart instance 步骤才会移除；安装中途报错、人工接管收尾时必定残留，且系统本身无任何告警。②btctime=0 的后果是全局定时调度停摆（备份、月结、信用重建全不跑），极具隐蔽性；装机验收必须 grep DEFAULT.PFL 核对三参数已复原。③TBTCO 判断作业排程必须用 SDLSTRTDT/SDLSTRTTM（计划开始时间）；SDLDATE/SDLTIME 是创建/释放时间，用错会得出“排队实例要删建”的错误结论——周期实例启动时会按原时间网格生成后继，删除反而断链。

【适用场景】SAP 安装/系统复制后的装机验收、定时作业不按计划启动的排查、DEFAULT.PFL 参数来历追溯、调度器行为诊断。

## 2026-12-10 业务截图「销售订单正由用户 X 处理」的锁冲突诊断：ENQUEUE_READ 替代 SEQG3 直读

【背景】用户发来 VA02 操作报错截图，OCR 后为「销售订单 XXX 正由用户 YYY 处理」（SAP 消息 V1 042 = 销售凭证正被另一用户处理）。

【做法】①先确认单号存在（VBAK）；②查锁：SEQG3 无法用 RFC_READ_TABLE 直读（rc=5，DA 300 “No active nametab”），改用 ENQUEUE_READ 函数（FMODE='R'，可按 GCLIENT/GNAME/GUNAME/GARG 过滤），返回 ENQ 表含锁对象/参数/持有用户/时间；注意 GARG 里的锁参数带 3 位 client 前缀；③按复查时点看该单已无锁、报错用户当前持有的是另一张单的 VA02 锁 ⇒ 判定为瞬时编辑锁冲突，重试或错开即可。

【教训】①V1 042 属业务并发锁提示，与系统故障无关，先查锁再下结论；②SM12 类排查走 ENQUEUE_READ，不要对 SEQG3 做表直读；③截图 OCR 结论要与数据侧交叉验证（本例锁单号与用户均经 RFC 复核）。

## 2026-12-10（补记）同一目的地上重跑 SAP_USER 即修复权限全空：优化器基线按 Profile 区分，换 Profile 比换目的地更省

【背景】接上条同案（SCCR 中断后目标客户端权限全空）。当天下午用户未新建目的地别名，直接在原目的地（与第一轮相同）上重跑 Profile SAP_USER，流程 FINISHED、耗时约 220 秒；验收：用户→角色、用户→参数文件、角色授权值、角色组织级、角色文本/事务码/属性/时间、用户授权值、参数文件授权值等全部与源端逐表行数一致，216 个用户逐一比对角色数完全相同，用户授权缓冲随登录自动重建。

【做法】①先认清基线维度：优化器基线按 copy_mode+源客户端+源 RFC 目的地+Profile 组合取历史 FINISHED 工单——被污染的是 SAP_ALL 的基线，SAP_USER 在该组合下从未跑过 ⇒ 不会被判“未变化”。因此修复不必换目的地：换一个“无污染基线”的 Profile 即可，改动更小、无需在目标端维护额外 RFC 目的地。②SAP_USER 只含用户主数据和权限参数文件，是权限丢失场景的最小修复集，分钟级完成；全量 SAP_ALL 只在需要刷新全部业务数据时才用。③仍会有少量辅助表被跳过（角色菜单缓冲 AGR_BUFFI、用户组 USGRP_USER、参考用户 USREFUS、角色自定义 AGR_CUSTOM）——它们不在授权检查链上，不影响业务权限；确需补齐再用新目的地别名重跑一次。④副作用：USR02 被源端覆盖 ⇒ 目标端所有用户口令变为源端（生产）口令，复制前已登录的会话须退出重登以重建授权缓冲；目标端 SAP* 可能被复制后人工锁定或验证失败尝试锁定（UFLAG=128），动手前确认管理员替代账号可用。⑤验收口径：目标端授权表逐表计数与源端相等 + 用户逐一角色数比对 + 缓冲表随登录重建，而不是只看流程状态 FINISHED。

【教训】修复客户端复制后的权限缺失，第一选择不一定是“新建目的地”；先看该 Profile 是否有被污染的 FINISHED 基线——没有就直接在原目的地重跑对应 Profile，代价最小。老建议“必须换目的地”只适用于重跑同一个（已有污染基线的）Profile 的场景。

【适用场景】SAP SCCR 客户端复制中断后的权限修复、SCCR Profile 选择、复制后 SAP* 与口令副作用处理、授权表对账验收。


## 2026-12-11 HANA 跨版本恢复后地址读取必 dump（SQL 468）：先查 SYS.STATEMENT_HINTS 里的过期 hint

【背景】某 S/4HANA 系统由旧版 HANA（2.00.075）的备份恢复/系统复制到 HANA 2.00.089（SPS08）后，所有地址读取（ADR2/ADR3/ADR6 的 /* FDA READ */ SELECT）触发 DBSQL_SQL_ERROR dump，HANA 报 SQL 468 “Hint is not found”。起初按“应用内核 781 与 HANA 089 属非官方组合”判断，把内核升到 7.93 PL402、HANA client 升到 2.30.32 后仍复现；关闭 FDA 协议参数（rsdb/supports_fda_prot=0、dbs/hdb/supports_fda_prot=0）也无效。最终查明：SYS.STATEMENT_HINTS 共 150 条，其中 64 条 HINT_STRING/SYSTEM_HINT_STRING 引用了 DEV_HEX_INDEX_LOOKUP / DEV_HEX_POST_FILTER 且 IS_ENABLED='TRUE'，而新版本 SYS.HINTS 中这组 hint 已不存在（0 行）。这些 statement hint 是历史遗留的持久化优化对象，随备份恢复被原样带入新版本；优化器一旦匹配到对应 SQL 哈希，解析 hint 失败即报 468。

【教训】①SQL 468 属于数据库端“持久化 statement hint 与目标版本 hint 集合不一致”的升级兼容问题，不在 ABAP 内核或客户端层；换内核、换 DBSL、关参数都不会解决，先查 SYS.STATEMENT_HINTS 再谈版本组合。②statement hint 按语句哈希匹配，表现常是“某类业务画面必 dump、其他正常”（本例所有读地址的动作），容易被误判成程序 bug。③修复只禁用引用已消失 hint 的条目，不要整表清理；其余 statement hint 可能仍在稳定执行计划。④生产操作前先只读核对指纹（statement hint 总数/引用数、SYS.HINTS 对应条数），确认租户 SYSTEM 具 OPTIMIZER ADMIN，再在低峰窗口执行并保留审计快照（哈希、启用状态、最后操作用户、语句前缀）；DISABLE 会淘汰相关计划缓存，要预留回退与冒烟方案。⑤跨版本恢复/升级演练应把“statement hints 与 SYS.HINTS 的一致性检查”列入验收清单。

【复用建议】HANA 恢复或升级后出现固定 SQL 报 hint 错误，先跑：
SELECT COUNT(*) FROM SYS.STATEMENT_HINTS WHERE IS_ENABLED='TRUE' AND (HINT_STRING LIKE '%关键词%' OR SYSTEM_HINT_STRING LIKE '%关键词%');
再对照 SYS.HINTS 是否存在同名 hint；确认 stale 后逐条执行 ALTER SYSTEM DISABLE STATEMENT HINT FOR STATEMENT HASH '<hash>'（可逆：ALTER SYSTEM ENABLE ...）。验证口径：直接调用触发 SQL 的 SAP 功能（如 SE37 调地址读取 FM）返回行数与业务表一致、SNAP dump 计数零新增、M_SQL_PLAN_CACHE 能看到该语句在修复后真实执行。全程不删除任何 statement hint，不做整表清理。

## 2026-12-11 给账号增加自定义授权对象权限：对象存在≠有专用小角色，DEV 缺就按 QAS 同结构新建

【背景】需求是给某账号同时在其 DEV、QAS 客户端增加自定义授权对象（工厂级 WERKS 类）的权限。排查发现：授权对象本身在两套系统都存在，但 QAS 有一个先前建的纯授权专用角色（单对象、WERKS='*'，已生成参数文件、20+ 持有者），DEV 没有同名角色，携带该对象的只有几个通用宽角色（WERKS='*' 或固定单值）——直接挂宽角色会带入大量无关权限。

【做法】①按对象反查角色：AGR_1251 以 OBJECT 为条件列出所有携带该对象的角色，再逐个看字段值，判断有没有可复用的小角色。②Dev 无小角色则镜像 QAS 新建：直插 AGR_DEFINE + AGR_TEXTS（SPRAS 1/E 两行）+ AGR_1250（对象行）+ AGR_1251（字段值行）+ AGR_FLAGS 五类（COLL_AGR/DEVCLASS/MASTER_LAN=1/RESP_USER/FORCE_MIX），COMMIT 后调 PRGN_GEN_PROFILES_FOR_ROLES 生成参数文件；验证 AGR_1016 出现新档案名、UST10S 计数 1。③赋值：BAPI_USER_ACTGROUPS_ASSIGN 是**全量替换**，先读 AGR_USERS 现有角色，再带“原角色+新角色”完整清单重赋，保留原起止日期、新角色 当日→99991231；BAPI_TRANSACTION_COMMIT WAIT=X。④清用户缓冲（删 USRBF2/USRBF3）。⑤终验：AGR_USERS 双角色在、UST04 新旧参数文件都在、SUSR_USER_AUTH_FOR_OBJ_GET 该对象返回目标值、原 S_TCODE 清单零丢失。

【教训】①“权限对象存在”不等于“已有可单独授予的小角色”，通用角色往往顺带覆盖该对象，新建专用角色反而更干净、便于以后传输对齐。②RFC_READ_TABLE 在某些系统上多行 OPTIONS 会报 rc=3「parsing a dynamic entry」，结构核对要用单行条件逐表查。③AGR_1250 的字段是 COUNTER/DELETED/ATEXT/NODE/VARIANT/MODIFIED/COPIED/NEU/MANDT/OBJECT/AGR_NAME/AUTH（没有 FIELD/MODIFIER，那是 AGR_1251 的字段）；AGR_DEFINE 的建人字段是 CREATE_USR 不是 CREATE_UNAME。④角色生成后档案名（T-xx 前缀）由系统分配，不能预设，赋值后从 AGR_1016 读实际值再核对 UST04。⑤BAPI 全量替换式赋值必须先读后写；只加一条会掉光原角色。

## 2026-12-11（补记）共享角色要限定范围：新建受限专用角色+换挂，别直接改全局角色授权值

【背景】账号刚被授予一个"全工厂"的自定义授权角色（WERKS='*'），随后要求把该权限限制到两个工厂。检查发现该角色在 QAS 还有 21 个其他持有者——直接改角色的授权值会把所有人一起收紧，属于未声明的连带变更。

【做法】①先列出角色持有者数量与名单（AGR_USERS），评估直接改角色的影响面。②影响面涉及他人时，新建受限专用角色（如 Z_xxx_F12，AGR_1251 两行 WERKS=F001/F002），用 BAPI 全量重赋把目标账号从旧角色换挂到新角色，旧共享角色授权值与持有者保持原样。③终验除新值 F001/F002 外，还要确认旧角色值仍为 '*'、旧持有者数未变、该账号其余角色与事务码零丢失。

【教训】①"给角色加限制"这类指令默认指向刚操作的那个账号，但角色对象可能是共享的——动手前必须查持有者，必要时向用户确认范围，二选一（改全局 vs 新建专用）影响完全不同。②受限角色的档案名同样由系统生成，DEV/QAS 各自不同，换挂后按 UST04 核对实际档案。③保留旧角色不删（即使持有者归零），避免影响潜在引用与传输一致性。

## 2026-12-11 给接口账号加「按表名 + 按公司」双维度权限：分对象建模、新专用角色、生效值精确集合比对

【背景】某 SAP 生产系统接口账号原只有一个自定义公司对象的小角色（9 家公司），无任何表权限。新需求：开放 16 张采购/销售主数据表（显示），并把公司范围扩到 19 家（业务给的是图片清单）。

【做法】①先实查：账号持有角色（AGR_USERS）、角色内容（AGR_1251）、生效值（SUSR_USER_AUTH_FOR_OBJ_GET），确认原角色只有公司对象且仅该账号持有。②公司代码清单先逐码到 T001 核对存在性（19/19 通过）；图片里的公司名称与 T001 文本不一致不影响授权（以代码为准）。③新建专用角色：S_TABU_NAM=ACTVT '03' + 16 张表；自定义公司对象=19 个代码；五表 + AGR_FLAGS 五类 + PRGN 生成参数文件。④BAPI_USER_ACTGROUPS_ASSIGN 全量合并赋值（原角色+新角色），清 USRBF2/USRBF3。⑤终验按集合精确比对：生效 S_TABU_NAM 的 TABLE 集合与需求表清单一致（无缺无多余）、公司对象生效值恰为 19 码（原 9 码 ⊆ 新 19 码，零丢失）、原角色行数未变、S_TCODE 未受影响。

【教训】①同一需求里的不同维度要落到不同授权对象，不能硬塞进一个对象：S_TABU_NAM 只能管「哪张表」，管不了「哪个公司」，公司维度要靠自定义/标准公司对象（AUTHORITY-CHECK 由被调用的程序发起）。②用户给的表清单可能有重复项（本次 17 条实为 16 张表），去重后再建模。③S_TABU_NAM 是按表名对象；若实际通道是 RFC_READ_TABLE/SE16，运行时往往还查表分组对象 S_TABU_DIS——上线前应确认实际调用路径，必要时再按 TDDAT 分组补。④「按图授权」先落成结构化清单并与主数据表核对，再动手；终端生效值用集合比对（缺/多余都要报），比逐条看日志可靠。⑤不动原角色、只加新角色：回退=摘角色，且原接口场景的批准范围不被静默放宽。

## 2026-12-11 冻结离职账号=管理员锁；OA 附件真下载走 remotedownload 接口

【背景】OA 巡检收到「冻结某离职员工 SAP 账号」的权限单；另一张新增用户单的账号清单只在附件 xlsx 里，表单账号栏空白。

【做法】①SAP 账号冻结（不是删除）：调用 BAPI_USER_LOCK（BAPI_USER_UNLOCK 的反向），返回 S 245；终验读 USR02 UFLAG 0→64，BAPI_USER_GET_DETAIL 的 ISLOCKED-LOCAL_LOCK=L（管理员锁），GLOB_LOCK/WRNG_LOGON/NO_USER_PW 仍 U。角色与参数文件零改动，回退=BAPI_USER_UNLOCK。注意 BAPI_USER_GET_DETAIL 的 LOGONDATA 结构没有 USERNAME/UFLAG 字段（按字段名取会 rc=20），锁状态以 ISLOCKED + USR02 为准。②OA（蓝凌系云 OA）附件：/api/file/preview?type=download&fileId=... 只返回 JSON，previewLink 是 SPA 查看页；真正下载是详情页点下载图标触发的 GET /api/file/remotedownload/<fileId>/upload/true?source=form&fieldId=...&sourceRefId=<requestId>&module=workflow&authModule=workflow&customParam=<encoded>&secondEmpId=<uid>，带登录 cookie 直接请求即得原始文件（Content-Type 为对应 Office MIME）。无头浏览器 setDownloadBehavior 常见 inProgress→canceled，抓 URL 改由脚本 GET 更稳。③附件账号清单核对后发现：10 个账号跨开发/测试/配置/生产四个环境，含后台配置与号码段修改权限，且未指定参照人 → 按审慎规则留待办并列缺口，不建号不回复。

【教训】①冻结/锁定与密码重置是两类动作：重置只改口令，冻结要设置管理员锁并保留角色以便随时解冻复核。②系统返回的成功消息要与表级状态双验（UFLAG/ISLOCKED），BAPI 消息只是第一层。③附件常是关键信息载体（账号清单/事务码截图），表单空白不等于需求空白；下载前先区分「预览页」与「文件流」。④跨多环境+无参照人+高风险配置权限的批量建号单，正确处置是留待办列明缺口，不猜测建号。

【适用场景】SAP 离职账号冻结、OA 附件取证、批量顾问账号申请的分诊。

## 2026-12-11 SAP 客户端复制补表后号码范围全量对齐 + 号码缓冲复核（SM56/SE37 烧号）

【背景】远程客户端复制补齐几百张业务表后，业务保存物料报「已经存在改变的指针标识」，另有采购凭证与文档库的重复键 dump。根因不是配置或权限：从源客户端复制了依赖号码范围的数据表（变更指针表、成本对象表、采购凭证表、办公对象表、地址表等），但目标客户端 NRIV 的编号水平仍是旧值，发号 ≤ 已复制数据中的最大键 → INSERT 撞键；而部分号码对象带缓冲（TNRO.BUFFER='X'），只改 NRIV 数据库值，应用服务器共享内存里的旧号块仍会继续发旧号。

【做法】
1. 目标与源各导出 NRIV 全量，按 key=(OBJECT, SUBOBJECT, NRRANGENR, TOYEAR) 逐条比较；把目标落后于源的 key 用 UPDATE 只升不降地对齐到源当前值（先做全表备份）。本次两万行级 NRIV 中约 300 个 key、87 个对象落后。
2. DB 对齐只解决「无缓冲对象」与「新块起点」。带缓冲对象必须查 SM56：SM56 → 菜单 Goto → Entries → 过滤 Client（其余留空）→ 列出该客户端当前全部活跃缓冲条目。
3. 判断危险：比较缓冲的 current（最后发出的号）与对应数据表的 MAX(键)。current 小于等于数据 MAX ⇒ 下一步发号必撞；current 已超过数据 MAX 才安全。同时注意缓冲块顶可能小于刚对齐后的 NRIV（旧块未耗尽），这不危险——块用尽后会重新读 NRIV。
4. 刷新缓冲：SE37 调 NUMBER_GET_NEXT，填 OBJECT / NRRANGE / TOYEAR / QUANTITY=10000（大数量强制从 NRIV 重新预留新块），结果屏 NUMBER 即新发出的号，随即 NRIV 也前进到新块顶。实测 NUMBER_RANGE_RESET_BUFFER、NUMBER_RANGE_UPDATE_CLOSE 都刷不掉 AS 共享内存缓冲；SM56 菜单也没有删除缓冲功能。
5. 终验：NRIV 的 NRLEVEL、缓冲 current/块顶、数据表 MAX 三者关系；再查 SNAP 新增 dump 为 0。

【教训】
1. 复制含号码范围对象的表，复制后必须做两件事：①NRIV 全量对齐（只升不降）；②SM56 复核活跃缓冲并烧掉低于数据 MAX 的块。少任一步都会在业务保存时踩重复键。
2. NRLEVEL 是「已用到的水平/块顶」，不是「下一个号」；缓冲块顶小于 NRIV 属正常。真正的风险指标是缓冲 current 与数据表 MAX 的大小关系。
3. 报错文本会误导：撞键后程序常用残留的 sy-msgid 以 TYPE 'X' 重抛，业务看到的是「配置无效/已经存在改变的指针标识」等无关消息。看 dump 里的插入键值才能实锤（如尝试插入的凭证号、指针 ID）。
4. 号码对象与表要成对核查：变更指针→ALE_CP/BDCP2、成本对象→COKEY、采购凭证→EINKBELEG/EKKO/EKPO、SAPoffice→SO_OBJ_RAW/SO_OBJ_FOL/SO_OBJ_USR/SOOD、地址→ADRNR/ADRC/ADRVP、应用日志→APPL_LOG、归档→KALK、函数日志→ZFUNC_LOG。
5. 对齐只升不降是安全侧：浪费一些号可接受，绝不能降（会立即撞键）。烧号同样只前进，事后无需回退。

【适用场景】SCC/SCC9N 等客户端复制补表后出现的重复键、B2 050、DBSQL_DUPLICATE_KEY_ERROR、号码冲突类问题；任何 SAP 系统 NRIV 水平与业务表最大键不一致的排查。

## 2026-12-13 S/4HANA 测试系统应用层 CI 安装收尾：SAPinst 非阻塞报错、调度停用、内核 781→793 与 HANA Client/IGS 升级

【背景】基于生产库备份恢复出的租户，用 SWPM/SAPinst 安装 S/4HANA 2020 应用层（ASCS + 中央实例）。CI 安装到 92% 弹 Error「Immediate start not currently possible. Run report RS_SDM_CREATE_USER again manually.」，79% 环节 DDIC 口令校验反复失败（备份来自生产，口令已被生产侧改过）。安装完成后按测试机要求收尾：默认 client 切到业务客户端、停用继承自生产的后台调度、内核从 7.81 升到 7.93（含 HANA Client 2.30 与 IGS 7.40），并核对整套验证口径。

【做法】
1. SAPinst 一律逐屏核对、停在 Parameter Summary 等用户确认再执行。92% 的 RS_SDM_CREATE_USER 报错点 Ok 后继续到 100% 成功，属非阻塞遗留（同版本另一系统同为该现象，安装后从未补跑）；进度页标题短暂空白不代表卡死，看百分比。结束确认 sapinst 进程退出、4237 端口释放。
2. 恢复库的 DDIC 口令与安装输入不一致时，最直接修复是改租户库 USR02：从同版本同补丁系统复制该用户 PWDSALTEDHASH（同算法同迭代），同步 CODVN='H'、PWDSTATE=254、清 PWDLOCKDATE，改完立即用 startrfc 登录验证；改前留回滚 SQL。SAPinst 侧反复重试口令校验没有意义（库里的哈希就是错的）。
3. 默认 client：DEFAULT.PFL 加 login/system_client=<业务客户端>，sappfpar 回读生效值确认。
4. 停调度：DEFAULT.PFL 设 rdisp/btctime=0 + 实例 profile rdisp/wp_no_btc=1；停机窗口内把 TBTCO 里 STATUS='S'（已释放待启动）的继承作业批量转 'Z'，否则参数生效前的窗口仍可能拉起生产作业。重启后用 SM37/表核对「自启动以来已启动作业数」，除系统生成器作业外应为 0。
5. 内核升级（停机约 4 分钟）：
   - SAPEXE/SAPEXEDB 解包到中心目录 ct_run 的新目录。注意新 SAPEXE 不含 IGS 可执行、icmbnd 与 zipper：从对应版本 igsexe SAR 解出 15 个 IGS 文件放进新目录；icmbnd 拷入并保持 root:sapsys 4750；IGS helper SAR 改名 IGSHELPER.SAR 放入（ICM 解包 ITS 时要找它）。
   - HANA Client 用自带 hdbinst --batch --path=<ct_run>/hdbclient 安装；hdbclient.lst 必须用新客户端自带的那份（2.30 把 rtt/* 挪到 deprecated/rtt/*，沿用旧清单 sapcpe 会报缺文件），逐行验证清单内文件存在再交给 sapcpe。
   - 停两个实例 → mv 旧 ct_run 目录改名保留（回退用）→ 新目录改名就位 → sapcpe 按各实例 profile 的 Execute 行分发 → 把 15 个 IGS 文件手工铺到实例 exe（instance.lst 不含 IGS，SAP 安装时也是手工放）→ 起 ASCS 再起 CI。
6. 验证口径：sapcontrol GetVersionInfo 双实例=793 PL402；R3trans -d release 793 rc=0；dev_w0 里 DBHDBSLIB 793.02 且 SQLDBC 从实例 hdbclient 加载到 2.30.032；dev_disp dw_xml/dw_xtc 按 7930 加载；startrfc 分别登录 000 与业务 client；dev_w0/dev_disp 无 ERROR；IGS 三进程在跑；关键端口监听。dev_icm 若只有 /tmp/.sapstream 告警属无害。
7. 回退：停实例、两个目录名换回、sapcpe 重新分发、重启即可（旧内核与旧 client 都保留在旧目录里）。

【教训】
1. 远端批量脚本不要在有 set -e 的 shell 里用 `grep -c` 做等待计数——计数为 0 时返回码 1 会让脚本直接退出，出现「停了实例、换了目录、第二个实例没起」的半程状态。等待循环要 `|| true`。
2. 内核升级的隐藏依赖是 IGS/icmbnd/zipper/IGSHELPER：新 SAPEXE 不带、sapcpe 也不分发 IGS，漏了表现为 ICM 起不来或 IGS 仍是旧版；这几样要手工补 ct_run 与实例 exe。
3. HANA Client 升级以新包自带清单为准，别沿用旧 hdbclient.lst；换大版本时目录布局会变（顶层 rtt → deprecated/rtt），清单与文件必须逐行对上。
4. 停继承来的调度要「参数 + 数据」双管：只改 btctime 会在改参数到重启之间留窗口；只清 TBTCO 不设 btctime 重启后又会拉起。
5. 跨系统复制口令哈希可行的前提是同算法同迭代且无系统级 pepper，复制后必须用一次真实登录（RFC/GUI）验证，不能只看字段值。
6. SAPinst 的 92% 报错与 79% 口令校验失败这两类都属「可先绕过、事后确认」的环节，但每次都要在安装日志与最终检查清单中留记录，避免与真正的失败混淆。

【适用场景】SAPinst/SWPM 基于备份恢复租户安装 S/4HANA 测试系统（QAS/沙箱）、恢复库口令与安装输入不一致、SAP 内核 7.8x→7.9x 与 HANA Client/IGS 升级、停用系统复制继承的后台调度作业。

## 2026-12-13 把只读盘点变成执行级操作手册：SAP PO 开发系统改指本地 S/4 的字段级 Runbook

【背景】客户决定不重建 PO，只把旧 PO 开发系统访问 S/4 的三个通道改指本地 S/4（另有一套测试/生产系统后续照做）。此前已完成只读盘点：该开发系统 195 个通道只有 3 个真正访问 S/4（RFC 96 绑定、SOAP 出站 23、SOAP 入站 62），目标 S/4 尚缺客户端、对外 HTTP 端口、接口用户、登录组，且 XI 引擎的 ICF 服务未激活。用户要求把这些事实落成一份能照着做的详细操作手册，而不是又一份方案。

【做法】
1. 手册按「谁在哪个界面改哪个字段」组织：每章先给角色与前置，再给字段级表格（字段 / 旧值 / 新值 / 说明），然后保存与重启、验证、常见错误、回退。字段表的值全部取自只读实测，不写“按实际情况填写”。
2. 把目标系统的前置改动单列一章，并明确「单独审批、不在本次演练窗口内执行」。理由：目标侧建客户端、开端口、建用户属于另一套系统的变更，混进 PO 窗口会让回退边界和责任人说不清。
3. 变更顺序固定为「运行时 → 机制验证 → 设计时（SLD）」。通道参数是运行时，SLD 是设计时；回退反向，先回运行时再回 SLD，避免设计时先回导致运行时引用不存在对象。
4. 只核不做的项单独标注：入站通道在 PO 侧完全不动，只核对安全配置 5 项；集成引擎业务系统字段若界面灰色不可编辑，记录现状、不强行改，并写明它只阻塞 SOAP 业务级验证、不阻塞 RFC 机制验证。
5. RFC 从负载均衡改为直连时保留消息服务器与登录组字段不动——直连模式下不参与，但保留原值让回退只需改回地址与开关，减少回退动作数量。
6. 验证分层写清判据：L1 机制（通道能启动、单笔 RFC/SOAP 通）、L2 业务（抽 8 个代表性接口）、L3 入站、L4 异常与性能；并写明「L1 全过只算机制验证通过，不等于业务验证通过」。
7. 版式与保密自检固化成脚本：所有表格列宽合计 ≤ 正文宽度（页面宽减左右边距），PDF 导出后用 PyMuPDF 检查文本块是否越界，目录页码用 PDF 回读两轮直到稳定，全文用已知口令/账号模式做零命中扫描。

【教训】
1. 操作手册与方案的分水岭是「可执行性」：字段表必须给旧值、新值、界面路径和保存方式；只写“修改地址”等于没写。
2. 跨系统变更一定要切窗口、切审批。目标系统的前置项写在同一个文档里可以，但必须标明不在本窗口执行，否则执行人会顺手做掉，回退时无法界定责任。
3. 运行时与设计时的回退顺序不能反；文档里要写成硬规则，而不是留给执行人临场判断。
4. 灰色不可编辑的字段不要为了让文档“完整”而强行改；记录现状 + 说明影响范围（阻塞哪一层验证）比硬改安全。
5. 保密不是“记得删密码”，而是交付前跑模式扫描；本次对 9 个已知口令/账号模式扫描全零命中，才算过关。
6. 表格宽度、目录页码、文本越界这三项必须在最终 PDF 上验，不能只看 DOCX；WPS/Word 的渲染差异会让“看起来没超”的表实际超宽。

【适用场景】SAP PO/PI 通道改指（换 S/4、换客户端、换地址）、中间件 cutover 的操作手册与回退手册编写；任何需要把只读盘点结论转成执行步骤的运维文档。

## 2026-12-13 足球预测站每日终审：root 属主致服务 EACCES 与重试风暴的处置

【背景】足球预测站的每日自动终审在比赛日夜里卡住，批次状态停在 blocked，第二天复盘时才发现。同时另有两个旧批次每约十分钟无限重试，累计上百到两千多次。最终要求当天数据全部回填、账目结算并发布。

【做法】
1. 先看服务日志定位 EACCES：某日期派生目录与发布目录的文件属主是 root，而服务以专用低权限账号运行。根因是前一日有人以 root 手工执行过脚本。处置=全量 chown 回服务账号（先备份批次状态文件），随后手动触发 final 运行，一次成功。
2. 批次重试逻辑是「blocked 或 已审核但发布失败 的批次每 ≥10 分钟重试一次且无次数上限」。两个卡死源：一是旧草稿版本的发布目标已被后来的数据订正取代，发布守卫拒绝重建（原始基线不一致），永远不可能成功；二是外部数据源对不存在的联赛返回 HTTP 400，脚本直接抛错，而该日期早已过去。处置=把这两个批次状态改为 closed 并写明原因，重试自然停止；不删除历史。
3. 终审回填赛果时，有两条票腿因队名用了简称（与标准全名不互相包含）匹配不到场次。没有改匹配器去放宽（会引入误匹配），而是用「场次号 + 数据源的官方赛果行」做证据断言后补写比分：断言该行存在、主客队名完全一致、已完赛、比分一致，且不得覆盖已有比分。补完再跑结算并留备份。
4. 当日晚间比赛在凌晨已完赛的，提前做阶段复盘（非终审）回填比分并结算，正式终审仍留给次日清晨的定时任务；两者口径一致，阶段复盘只写「阶段复盘」标题，不冒充终审。
5. 所有线上写入都走「读取→深拷贝→修改→本地备份→写回→深比较回读」，确认线上与预期逐字节一致后才算完成。

【教训】
1. 服务以低权限账号运行时，任何手工运维脚本都不要用 root 直接跑；一旦留下 root 属主文件，定时任务会集体 EACCES。事后修复=先备份状态再全量 chown，不要只改出问题的单个文件。
2. 「无限重试」的批次要区分可恢复与不可恢复：源数据永久 400、旧版本发布目标已被取代，都属不可恢复，应显式关闭并记录原因，否则重试风暴会淹没真正的故障信号，也会让调度看似「在跑」。
3. 票腿结算依赖队名全名互相包含，简称或跨日场次会结算为空。此时票面结果其实已由比分决定，不要为了「全绿」去放宽匹配；用「场次号+官方赛果行」做证据补分，并断言不覆盖既有比分。
4. 当天已完赛的凌晨场可以提前回填并出阶段复盘，但不要抢跑次日的正式终审；标题与统计口径必须区分，避免把阶段数据当终审定稿。
5. 线上数据订正必须带本地备份和深比较回读；只回读「有值」不够，要断言整份 JSON 与预期一致。

【适用场景】定时任务型数据管道的属主/权限故障排查、批次重试风暴治理、赛果/比分回填的证据化数据订正。

## 2026-12-13 客户 SAP 架构汇报 PPT 的版本更新与版式三坑

【背景】客户 SAP 环境一天内状态变化（新应用三层上线、旧应用停用、测试系统装机完成、生产 HANA 暂为单机运行），需要把前一天的 7 页架构与计划 PPT 更新为当日版本，并保留旧版。

【做法】
1. 不覆盖旧文件：新建临时目录 + 新日期文件名，用 python-pptx 整册重建，旧版原样保留；PDF 用 PowerPoint COM 导出，脚本结尾强制 os._exit 防止 COM 进程残留挂死。
2. 先核对项目记忆文件里的当日事实，再逐页替换过时前提（如"测试系统尚未建立""临时占用备库"），而不是只改封面日期。
3. 版式自检固定三步：PyMuPDF 查页数与文本块越界（越界数必须为 0）→ 144dpi 渲染 PNG → 逐页目检。本机 Read 可直接看 PNG，OCR 在此场景反而失败。

【教训】
1. 组标题区高度要按「标题 + 副标题 + 与分隔线间距」计算：标题 0.28in + 副标题 0.22in 已占 0.60in，分隔线在 y+0.60，内容若从 y+0.50 起排就会压线并切到副标题下缘。内容起始应不小于 y+0.72，本次下移 0.14–0.18in 才清。
2. 卡片页正文只有 3–4 行时留出大片空白，看起来像没做完。补「关键数字」双块（浅底 + 大号彩色数字 + 小灰标签）比拉大字号或硬加正文更稳，信息密度也更高。
3. 三列对照页（风险 / 门禁 / 待确认）列内条目数 4 vs 5 vs 5 会一眼看出失衡；补一条真正有内容的第 5 条即可，不要用占位。
4. 文本块重叠告警要分辨真假：表格单元格内的分组抽取会误报重叠，最终以渲染图目检为准。
5. 版本更新类 PPT 的交付口径：新日期文件名 + 旧版保留 + 桌面同名 PDF，避免覆盖客户手里的上一版。

【适用场景】客户架构 / 计划类 PPT 的定期版本更新；用 python-pptx 重建固定版式时的间距与留白处理。

## 2026-12-13 客户汇报材料与内部执行文档分开出

【背景】同一份 SAP POD 改指向测试方案，内部执行版 29 页（含 24 条用例步骤、G1–G12、附录与签字表），用户需要向客户汇报，要求“再精简一点”。

【做法】
1. 不删不改内部详细版；另出 6 页客户汇报版，文件名带“客户汇报版”。
2. 客户版结构固定为：封面四点摘要（改动面小 / 可回退 / 分层验证 / 定位）→ 目的与结论 → 范围与现状 → 改动清单与回退 → 测试设计与通过标准 → 执行安排 → 前置与待确认 → 风险与下一步。
3. 只保留能支撑决策的数字（195 通道、3 个在用通道、181 绑定、139 ICO、T0 时间、回退 10–30 分钟、G1–G11），逐条用例步骤、附录、签字表留在详细版与 XLSX。
4. 客户版剔除内部用语（“拍板”等）与所有口令；沿用同一版式库，表格宽度统一 ≤16.2cm。
5. 版式自检：PDF 页数、文本块越界必须为 0，逐页渲染目检；表头孤行/表格跨页用强制分页规避。
6. 生成器复用：build_pod_summary.py 基于 pod_doc_style.py，与详细版同一套样式，后续改动只改内容不重排版。

【教训】
1. “精简”不是等比缩页，而是换结构：汇报版结论先行、只留决策数字；详细版保留执行细节。两版口径必须一致，避免客户看到的和执行的打架。
2. 客户文档里不能出现内部口头语（如“拍板”“凑数”）和口令；定稿前用关键词扫描一遍。
3. 长 URL、多列宽表容易越界；先算列宽合计 ≤ 正文宽度，再渲染用 PyMuPDF 检查文本块边界。
4. 表头与首行孤悬页底很扎眼；在表前强制分页比事后调行高更稳。

【适用场景】面客汇报版方案 / 测试计划 / 操作手册的从详细版派生；DOCX+PDF 交付前的版式自检。

## 2026-12-14 SAP 用户“复制”要按角色全集与生效值比对，而不是只建同名新号

【背景】已有两个 SAP 业务账号（事务码角色 + 公司代码附加角色），需要按用户要求“复制”成另外两个新账号，覆盖开发系统两个客户端与测试系统一个客户端。

【做法】
1. 先只读侦察：确认新账号在目标环境均不存在，并读出源账号的完整角色清单、UST04 参数文件、USR01 默认值（日期格式/小数点/语言）、登录数据与有效期。
2. 复用原建号配方（BAPI_USER_CREATE1 + COMMIT WAIT=X + BAPI_USER_ACTGROUPS_ASSIGN 完整角色清单 + COMMIT + 清 USRBF2/USRBF3），参数与源账号保持一致。
3. 角色赋予以“完整清单”提交（BAPI 是替换语义，漏一个就会把原角色弄丢）。
4. 终验不只看条数：事务码集合与源账号做差集；组织级对象逐对象比对生效值（字段/从值/到值），并单独检查目标值是否为通配；口令认证单独验证并区分“口令错误”与“登录成功但无 RFC 授权”。

【教训】
1. “复制账号”的验收标准是权限等价，不是“建号成功”。只对比事务码条数会漏掉组织级对象差异。
2. 生成参数文件的自建角色不会在 USR12 留授权行（运行时直接读 AGR_1251），验证必须用 SUSR_USER_AUTH_FOR_OBJ_GET 一类接口看生效值。
3. RFC 建连若报“No RFC authorization for function module RFCPING”，说明认证已通过、仅角色缺 S_RFC，不能当成口令错误；反之口令错会明确报名称或口令不正确。
4. 每环境每账号都留一份 UST04 / 事务码差集 / 组织级对象逐项比对结果，便于后续审计与回退。

【适用场景】SAP 用户批量复制 / 参照建号 / 权限迁移验收；任何“按某人复刻权限”的需求。

## 2026-12-15 远程重装老服务器操作系统：IPMI/KVM 键盘注入与重启复验

【背景】把一台 EOL 服务器（原数据库备机）从旧 SLES 重装为新的 SLES for SAP，全程远程（无现场人员），通过带外管理（IPMI SOL + 厂商 HTML5 远程控制台）操作。

【做法】
1. 先留旧系统媒体盘分区不格式化，重装时用旧系统自带内核 kexec 直接加载 install ISO 内核+initrd 进安装器，经 VNC/SSH 完成 YaST 安装。
2. 装后网络（bond/MTU/默认路由）、/etc/hosts、文件系统挂载全部用 UUID 写 fstab；配置完整备份。
3. 装后配置完成先做一次“普通重启”，测量停机时间（POST 约 6 分钟 + 启动约 90 秒），确认不靠临时内核参数也能自动恢复 SSH/网络/挂载。
4. 用 headless Chrome + CDP 操作厂商 HTML5 KVM 页面键盘。遇到修饰键卡死：CDP 合成键盘事件 location 恒为 0，页面 JS 的 keyup 处理因此跳过修饰键释放，Shift 一直按住（后续输入变大写/符号错乱）。解法：在页面上下文 `Runtime.evaluate` 派发 `KeyboardEvent('keyup',{key:'Shift',code:'ShiftLeft',keyCode:16,which:16,location:1,bubbles:true})` 到 window，触发页面的释放路径。
5. 远程控制台 canvas 截图可能比真实画面滞后数秒：批量输入后至少等 2–3 秒再截图核对，不要看到“少字”就补打（会打重）。

【教训】
1. 带外 KVM 的“画面冻结/卡死”经常是画面滞后或抓图时序问题，先用串口 SOL 日志确认系统真实状态，再下结论。
2. 临时在 GRUB 编辑界面加 debug 内核参数只对本次启动生效、不落盘；复验必须再走一次无参数普通重启。
3. 大容量盘刚 mkfs.xfs 后 df 显示 1–2% 已用是元数据开销，不是有文件。
4. 涉及生产备库的重装，攻击面控制为“只动待重装那台”，其余在线节点全程只读。

【适用场景】远程通过 IPMI/IMM/iDRAC 给老旧服务器重装系统；自动化操作 HTML5 远程控制台键盘；带外故障定位。


## 2026-12-15 SAP 旧系统手工导入传输请求：前置请求与无条件重导

【背景】把一个已释放到 QAS 的传输请求手工导入一套历史较老、未接入 TMS 自动分发链的 SAP 旧系统（生产客户端），导入后生成步骤失败，随后定位到缺失的前置请求。

【做法】
1. 旧系统手工导入：把 `cofiles/K<号>.<源SID>` 与 `data/R<号>.<源SID>` 传到目标系统 `/usr/sap/trans/`，属主 `sidadm:sapsys`、权限 660，先核 md5；备份 `buffer/<SID>`；`tp addtobuffer <请求> <SID> pf=<域参数文件>` → `tp import <请求> <SID> client=<客户端> pf=<域参数文件>`。`pf=` 不能省（否则报 transdir not set）。
2. 判断导入结果要分开看：R3trans `0000` 只代表数据入库；tp 返回码与 `ALOG`/`DEVG<请求>.<SID>` 才是生成结果。若 `PRD.ALL G 0008`，去 DEVG 看具体 include/行号与语法错误（如 `FORM 'xxx' 不存在`）。
3. 修缺前置：按生成的报错模块回溯函数组结构（主程序 INCLUDE 列表、FORM 所在 F01 include），找到携带缺失对象的前置请求（创建更早、同作者同模块），先投递并导入前置请求；注意前置请求的旧版本会把共享 include 覆盖回旧版，之后必须重导目标请求。
4. 重复导入：直接再 `tp import` 会被拒（rc=152，已导入完全）；用无条件模式 `U1`：`tp import <请求> <SID> client=<客户端> U1 pf=...`，再确认 ALOG `PRD.ALL G 0000` 与 DEVG `exit code 0` / `successfully generated`。
5. 终验用数据库侧证据：E070/E071 与源系统一致；TFDIR/ENLFDIR 里 5 个新函数模块及 AREA/ACTIVE 与源系统逐行对照；REPOSRC 里各 include（U01–U13、UXX、F01、主程序）的更新时间戳对得上。注意老内核与新内核写出的 REPOSRC.DATA 是压缩 BLOB 且体积不同，不能直接比 LENGTH 或 CAST；`tp import` 会改写 cofile 的 md5。

【教训】
1. 「Main import 0000」不等于导入完成；生成步骤失败通常不是目标系统问题，而是缺前置开发对象（include/FORM 未随请求带出）。
2. 旧系统长期不在分发链，历史上漏掉早期前置请求很常见；手工导入前先在源系统查该请求的「前序请求/任务」及对象列表（E071）。
3. 同一函数组的多个请求乱序导入会互相覆盖 include；正确顺序是前置请求 → 目标请求，必要时用 U1 重导目标请求收尾。
4. 只做过期请求的补导也要留 buffer 备份，且补导前置会顺带引入其其他对象（如已存在的包/开发类），需评估副作用并告知使用方。

【适用场景】SAP 手工 tp 导入、跨系统请求补齐、生成阶段语法/生成错误 (rc=8)、重复导入 0152 报错。
## 2026-12-15 SAP HANA 多级系统复制第三节点搭建：SSFS 同步、sr_enable 与 sr_register 要点

【背景】在已有主备（SiteA 主、SiteB 同步备）的 HANA 2.0 MDC 系统上，将另一台重装好的独立主机装成同版本同 SID 实例并注册为第三节点 SiteC（async/logreplay），形成主→备→第三级链式复制；要求主库零改动。

【做法】
1. 新节点安装同版本 HANA，SID/实例号与源一致，uid/gid 沿用现有系统，不加密、production，未签名介质需信任参数与忽略签名检查；装完先 HDB stop。
2. SSFS：从 SiteB 复制 SSFS_<SID>.DAT/KEY 覆盖新节点安装时自建的 SSFS（备份原文件），属主 sidadm:sapsys，DAT 644 / KEY 640，md5 比对一致。
3. 若主库不便改动，只在 SiteB 的 /etc/hosts 加第三节点主机名→IP 一行（先备份）；主库 hosts 不加也能看到第三节点（SR 拓扑由 SiteB 传播）。
4. SiteB 执行 `hdbnsutil -sr_enable --name=SiteB`（站点名必须与现有站点名一致），输出 successfully enabled system as system replication source site，sr_state 变 is source system: true，原 SiteA→SiteB 复制不受影响。
5. SiteC 执行 `hdbnsutil -sr_register --name=SiteC --remoteHost=<SiteB主机名> --remoteInstance=00 --replicationMode=async --operationMode=logreplay`，再 `HDB start`。sr_state 显示 online:true/async/logreplay/site id 3/active primary site 2。
6. 验证：在 primary 节点跑 systemReplicationStatus.py 能看到三级站点关系（SiteB→SiteC）；SystemDB/xsengine 先完成，大租户 indexserver 显示 INITIALIZING Full Replica x%（数小时量级，按 MB/s 推算）。
7. 清理：删临时推送用 SSH 密钥、authorized_keys 里的临时公钥、临时 ISO 与脚本。

【教训】
1. SLES15 SP7 最小装缺 libatomic1，HANA 安装预检报 gcc 13 assemblies 失败（SAP Note 3449186）；无外网时用本地 ISO repo：`zypper --no-refresh --non-interactive install libatomic1`（zypper 1.14.85 不支持 `-y` 简写）。
2. `-sr_enable` 用在已经是备库的 SiteB 上不会打断上层复制，站点名要填与 sr_state 一致的已有名称。
3. 多级 SR 只需在直接上游（SiteB）能解析第三节点主机名；注册命令不要加 `--srPort`（避免误用 xsengine 端口）。
4. 初始全量同步期间 SystemDB 先行完成；租户数据数百 GB 会更久，期间要监控防第三节点长期断链阻塞主库日志回收。

【适用场景】SAP HANA 2.0 MDC 多级 System Replication 第三节点/异地灾备搭建；HANA 安装预检缺依赖修包；只读保护主库下的备库侧配置变更。

## 2026-12-15 旧 OA（蓝凌 KMSS）待办审批自动化要点 + SAP 用户密码重置

【背景】企业旧 OA 待办（蓝凌 KMSS）节点审批需要填意见并点「通过」，直接模拟表单 POST 会失败，改走无头浏览器 CDP 成功。

【做法】
1. requests 会话登录（ACEGI 表单登录）拉待办列表拿到详情链接与流程/待办 id；另存 cookie 供浏览器使用。
2. 无头 Chrome（--headless=new --remote-debugging-port=窗口独立 profile）用 Network.setCookie 注入 cookie 打开详情页；确认表单存在、当前节点 XML 与任务 id 匹配。
3. 页面 textarea 填审批意见并派发 input/change 事件；确认单选框默认选中「通过」（handler_pass）；点提交按钮 `process_review_button`。
4. 提交响应「您的操作已成功！」；随后核对：待办列表少一条、流程审计接口（lbpmAuditNote listNote，需 fdModelId+fdModelName+formBeanName 全参）显示操作者/意见/时间。
5. 审批完把证据 HTML、payload、响应 body 落盘留档；关掉无头浏览器并删除临时 profile 目录。

【教训】
1. 直接 requests POST 旧 OA 详情的 publishDraft 会报「operating parameters must not be null」，因为缺少浏览器端 JS 动态生成的字段——不要省这一步，直接走 CDP 点击。
2. 浏览器打开详情可能从 http 自动跳转 https，cookie 设置要对当前域名有效。
3. 审批动作前做硬守卫（表单存在 + 节点 XML 含目标节点 + 任务 id + 通过单选框），任何不满足即中止。
4. SAP 侧重置类工单先 dry-run 查账号是否存在及锁定类型，再仅针对生产系统执行「改密+解锁+回读+新口令认证」；工单账号与姓名可用人员主数据反查确认一致。
5. 无头 Chrome 临时进程用完就停、临时 profile 用完就删，脚本与证据文件单独保留。

【适用场景】旧 OA/蓝凌流程节点审批自动化、密码重置类工单闭环、SAP 用户解锁与口令重置核验。

## 2026-12-16 用生产 HANA 备份重建 QAS 前的容量可行性评估（只读）

【背景】测试(QAS)客户端数据出现不一致，考虑用生产系统 HANA 备份重建测试环境；需要先只读判断测试机的 HANA 服务器资源是否撑得住生产备份的恢复与运行。

【做法】
1. 逐维度对比两台机（只用 SQL SELECT / M_* 视图 + 操作系统命令，不做任何修改）：HANA 版本与 OS、CPU 核数、物理内存、磁盘容量与已用、许可证上限、现有实例与租户、备份配置与最新备份。
2. 内存看三层：主机物理内存（free -g / M_HOST_RESOURCE_UTILIZATION）；各租户 M_SERVICE_MEMORY 的 TOTAL_MEMORY_USED_SIZE、PHYSICAL_MEMORY_SIZE、LOGICAL_MEMORY_SIZE；每个实例 global.ini 的 global_allocation_limit（以及主机计算的 ALLOCATION_LIMIT）。注意单机多实例时各实例限额之和可能超过物理内存，且已有租户已占用一部分。
3. 磁盘换算：生产租户数据卷 + 日志卷 + 若需本地暂存备份文件的大小，对比目标机 /hana 剩余空间；不要忘记恢复后日志与数据增长。
4. 备份侧：查 M_BACKUP_CATALOG 最近成功的 complete/log 记录与大小、M_BACKUP_CATALOG_FILES 的目的路径（backint 还是本地文件）、global.ini 的 [backup] 段和参数文件，确认备份链健康以及目标机是否有同款 backint 客户端和网络可达。
5. 恢复布局检查：目标机是否已有同名 SYSTEMDB/租户/实例号，同名冲突；生产备份包含哪些租户（如 SYSTEMDB + 主租户 + 附加租户），租户级恢复需要目标租户名可用。

【教训】
1. 版本、OS、许可、磁盘都常是"看起来够"，真正的硬约束往往是内存：生产主租户 TOTAL_MEMORY_USED 接近目标机整机物理内存时，与现有租户并行必不够；即使全停现有租户，若生产租户的 PHYSICAL_MEMORY_SIZE 超过目标机物理内存，也只能降配勉强运行，需如实说明风险。
2. 磁盘要把"恢复出的数据"和"若先落盘暂存的备份文件"分开算；直接走备份软件流式恢复可省一份暂存空间。
3. 单机多实例时，allocation_limit 是每实例的配置，可以先看"全停后主机上限"与"生产租户实际使用量"之差判断是否有余量，不要只看 free 的 available。
4. backint 备份恢复跨客户端（源客户端名≠目标客户端名）通常需要备份管理员授权，这是恢复前必须确认的前置条件。
5. 不能把生产 SYSTEMDB 备份恢复到已有其他实例/租户的机器上，需要新建或清空实例/租户，并留意同名租户冲突；评估报告应给出结论表 + 前置确认项，全程只读不改系统。

【适用场景】SAP HANA 测试环境/灾备环境的容量评估、是否可用生产备份重建、HANA 备份健康与恢复前置检查。

## 2026-12-17 SAP 权限/传输类 OA 工单三类处置：PRD 补传请求、专用单码角色、未释放请求留待办

【背景】SAP 生产系统（广药）OA 待办同日三单：QAS→PRD 传输单（两个请求号）、生产新增单事务码权限单、5 账号新增自定义事务码权限单。按既定规则（生产只动 PRD、权限可直接处理、传输按工单号不核内容、未释放不导、留待办不回复）分别处置。

【做法】
1. 传输单：先查源系统 E070 TRSTATUS 必须为 R 才导。目标 PRD 传输目录缺某请求的 cofile/data 文件时，从已验证的同款字节按 hex 通过 ABAP `OPEN DATASET ... IN BINARY MODE` + `TRANSFER` 写入目标 `/usr/sap/trans/cofiles|data`（属主/权限同目录内正常文件），回读 md5 一致；再用 FM `TRINT_TP_INTERFACE` 以 `SETTRANSFERRED` + IV_SYSTEM_NAME=PRD + IV_TRANSPORT_REQUEST 清「无数据」阻塞（返回 rc 0000/SLOG 行），最后 `TMS_MGR_IMPORT_TR_REQUEST` 先 TEST_IMPORT=X 再正式导入，逐个请求确认 TP 返回码 0000。
2. 终验看四层：ALOG 目标系统 `PRD:101 I 0000 <时间>`、E070 两单 TRSTATUS=R 且日期为当日、E071/E071K 与 QAS 逐行一致（E071K 还应与 DEV 一致）、业务表（如 T001L）关键键值与 QAS/DEV 零差异且记录相对变更前的变化行数。注意 `SETTRANSFERRED` 后 TMSBUFREQ 仍显示 NODATAFLG/IMPFLG 旧值属正常显示滞后，以 E070/ALOG 为准。
3. 权限单（单事务码）：为申请人新建只含一条 S_TCODE 的专用单码角色（不修改任何共享角色），AGR_1251 一行 TCD=<事务码>，PRGN_GEN_PROFILES_FOR_ROLES 生成自有参数文件，确认 UST10S/UST12/USR12 各 1 行；随后 `BAPI_USER_ACTGROUPS_ASSIGN` 以全量合并清单赋角色、`PRGN_GEN_PROFILES_FOR_ROLES(IV_USERCOMPARE='X')` 同步档案、必要时 `BAPI_USER_PROFILES_ASSIGN` 保底恢复原档案，再清 USRBF2/USRBF3 缓冲。
4. 终验：`SUSR_USER_AUTH_FOR_OBJ_GET` 对 S_TCODE 的生效值行数与唯一 TCD 数只增 1（新增恰为目标事务码），变更前集合为变更后子集（零丢失），原有其他授权对象生效值不变；角色持有者仅目标用户；保存变更前后完整快照 JSON；提醒用户重登生效。
5. 权限单（新增自定义事务码）：先查目标系统 TSTC/TADIR 是否已有该事务码（可跨 PRD/QAS/DEV 三系统用 `TCODE LIKE` 查），再查开发系统 E070/E071 定位携带 PROG/TRAN 对象的请求与 TRSTATUS/TARSYSTEM；未释放（D）或在目标系统不存在的，不建空角色、不改 SAP、不回复 OA，只在台账记录缺什么（哪个请求未释放、目标系统无此码），留待办等开发释放并传输后再授。
6. OA 同意提交后必须回查评论接口（commentPage）：经由无头浏览器渲染页面只能看到评论正文，审批弹窗富文本插入经常只落「同意」；用 `POST /api/workflow/core/common/comment/updateComment`（id/module/comment{id,targetId,module,content,originContent,rawContent,relevanceHasChange:'true',disableMessage:false}，HTML 用 `<div id="wea_rich_text_default_font" ...><p>意见</p></div>`）更新刚发的评论，再查 commentPage 确认 rawContent 已变为目标回复口径。

【教训】
1. 传输导入成功与否不要看 TMSBUFREQ 的 NODATAFLG/IMPFLG（可能一直停留在旧值），以目标系统 E070=R、ALOG `I 0000`、R3trans/tp 返回码与对象/业务数据比对为准。
2. 权限类工单优先「专用单码角色 + 全量合并赋角色」，不要改共享角色，也不要把带大权限的现有角色整包发出去；单事务码角色最小且可整角色撤回。
3. 权限申请附件里的合并单元格（如 F2:G6）在读取 xlsx 时要展开到每一行，否则会漏掉只出现在首行的所需事务码；账号大小写不敏感但回单/脚本用申请单原样。
4. 申请的自定义事务码在目标系统 TSTC 不存在时，不能凭空授 S_TCODE（不会生效且可能误导），要从开发请求链路（DEV E070/E071 → 释放 → QAS/PRD 导入）查阻塞点留待办。
5. 审批意见补救是常态操作：每次提交后都跑一次评论回查+updateComment 补字，不依赖弹窗里一次输入成功。

【适用场景】SAP 跨系统传输导入（含 cofile/data 缺失桥接与 SETTRANSFERRED）、OA 权限类工单最小授权建角色、OA 审批意见回查补救、未释放开发请求的待办处置。

## 2026-12-18 参数事务权限（AS08 资产编号维护）与口述需求纠偏

【背景】用户口述需求「新增生产机资产编号维护权限，权限对象 SNUMBER，事务代码 AS08，账号 GPC.FLSJ」。按 OA 工单与系统实查发现三处与口述不一致：账号多了一个点且拼写不同、对象名 SNUMBER 不存在、实际授权对象是 S_NUMBER。

【做法】
1. 先对 OA 工单：按事项关键词在待办里找到对应申请单，以单内原文确认账号与权限描述；再用 USR02 `BNAME LIKE` 实证账号是否存在（口述账号不存在时不要新建，按 OA 单/最相近实名处理并在最终回复写明）。
2. 查事务码真实校验：TSTC 看 PGMNA/DYPNO；TSTCP 看参数事务的 PARAM（AS08 为 `/NSNUM TNRO-OBJECT=ANLAGENNR`，指向程序 SAPMSNUM 与号码范围对象 ANLAGENNR）；读程序源码（MSNUMF01 FORM check_authority）确认 AUTHORITY-CHECK 的对象与 ACTVT 分支（'*'→全部维护，'02'→维护，'11'→改当前号，'03'→仅显示）。
3. 用 TOBJ/TOBJT 确认授权对象实名及字段（S_NUMBER：FIEL1=NROBJ、FIEL2=ACTVT），再查 PRD 现有 AGR_1251 中该对象/事务码先例，确认无现成角色可用后新建专用角色。
4. 多对象专用角色写法：AGR_1250 每个授权对象一行头（COUNTER 1..n、NODE 1,3,5…），AGR_1251 每字段一行（COUNTER 全局递增、NODE 2,4,…），AUTH 先填角色名，PRGN_GEN_PROFILES_FOR_ROLES 生成档案后系统会把 AUTH 改成生成的授权 ID（形如 T-PDxxxxxx_A）并回写 AGR_1016/UST10S/UST12/USR12。
5. 后续全量合并赋角色、生成参数文件（IV_USERCOMPARE='X'）、清 USRBF2/USRBF3 缓冲、终验（角色数/档案数/USR04、SUSR_USER_AUTH_FOR_OBJ_GET 生效值前后差异=只新增目标值且原集合保留、原对象授权行零丢失、USR02 未锁）。

【教训】
1. 用户口述权限需求常是转述/手抄，账号与权限对象名可能与系统实名有偏差；动手前必须对 OA 单原文 + 系统表实证，最终回复说明纠正依据。
2. 参数事务（AS08→SAPMSNUM、SNUM→SAPMSNUM 等）的权限对象不能只看 TSTCA（常为空），要看 TSTCP-PARAM 与程序 check_authority 源码；ACTVT 选能满足业务的最小值（维护='02' 即可，无需再给 03/11）。
3. 专用角色生成档案后，AGR_1250/AGR_1251 的 AUTH 字段会由角色名变为生成授权 ID（T-xx…_A），自动化守卫/dry-run 校验不能断言 AUTH==角色名，应按档案名前缀判断。
4. 多对象角色的行数口径：UST12 按字段逐行（3 个字段=3 行），USR12 按授权对象逐行（2 个对象=2 行），校验阈值别按字段数一刀切。
5. 一张 OA 单含多项权限、用户只口述其中一项时，只做被点名的那项；整单未做完不要回「已处理」，在回复里列明剩余项（哪个账号、缺什么、探测结果），避免工单状态与事实不符。

【适用场景】SAP 事务码最小权限开通（尤其是参数事务）、口述需求与 OA/系统实名的核对、专用角色创建与 PRGN 生成后的校验口径。

## 2026-12-18 同一 OA 工单分次处理与收尾回复（LSMW 专用单码角色）

【背景】同一张 OA 权限工单含两项（①某账号新增事务码 LSMW；②另一账号新增 AS08 资产编号维护）。此前只按用户口述做完了第 2 项且未回单；用户随后说「第一项也处理并回复」。

【做法】
1. 先只读探测目标账号：USR02 存在/未锁，列出原角色、档案、生效 S_TCODE，确认 LSMW 尚未生效；再把系统中现有含 LSMW 的角色全部枚举（行数、授权对象、持有者），确认它们都是多持有者的大角色（含 S_DEVELOP 等），不适合整包发出；结合退回意见「LSMW 只允许一个用户」，决定新建只含 S_TCODE TCD=LSMW 一行的专用单码角色。
2. 建角色：角色名/档案号先查空闲；AIR 写 AGR_DEFINE/AGR_TEXTS/AGR_FLAGS/AGR_TIME/AGR_TIMEC/AGR_1250/AGR_1251 → PRGN_GEN_PROFILES_FOR_ROLES → 校验 AGR_1016 GENERATED=X、UST12/USR12。
3. 赋角色：BAPI_USER_ACTGROUPS_ASSIGN 全量合并（原角色带原 FROM_DAT/TO_DAT 回填 + 新角色当天~99991231）→ PRGN_GEN_PROFILES_FOR_ROLES IV_USERCOMPARE='X' → BAPI_USER_PROFILES_ASSIGN 合并原档案 → 清 USRBF2/USRBF3 → 独立回读终验（角色/档案数各 +1、原集合零丢失、生效 TCD 前后差集只有目标项、角色持有者仅目标账号、用户未锁、缓冲为 0）。
4. 回单：审批弹窗提交后评论仍只落「同意」→ 用 updateComment 补成「已处理」并回查 commentPage 的 rawContent；确认节点流转到「申请人确认」；把同一张单的两项明细合并写进一条处理登记（含两套角色/档案/生效值/快照文件名与 OA 回复时间），避免分次处理漏记。

【教训】
1. 一张单分次处理：先做的项可以先把 SAP 变更和记录落好，但整单不要提前回「已处理」；最后一项完成后统一回单并把全部子项写进同一条登记。
2. 系统里同名事务码的现成角色常是大角色多持有者（含开发/调试等宽权限），不要图省事复用；按「专用单码角色 + 全量合并」建新角色，既能满足最小授权也便于整角色撤回。
3. 审批脚本提交成功后在末尾打印页面正文可能因控制台编码异常报错退出（发生在提交动作之后）：以落盘的提交后页面文本（标题/流转记录）为准，再用评论接口回查意见是否落库。
4. 只读确认待办状态/评论时注意新 OA 评论列表只显示精简内容且会带出引用块，要用评论 id 精确定位自己刚发的那条。

【适用场景】同一 OA 工单多项权限分次收尾、SAP 单事务码专用角色新建与合并赋权、OA 审批意见回查与补字。


## 2026-12-18 权限投诉复核：系统已含但建号后无人重登（CY_JK_3PL_ZL）

【背景】广药 OA 单 1347697047449395201 建号 CY_JK_3PL_ZL 并授 VL01N 相关权限（专用角色 ZCY_JK_3PL_ZL 4 对象 21 行：S_TCODE VL01N；V_LIKP_VST ACTVT 01/02/03/04/85 + VSTEL F001~FT01；V_VBAK_AAT；V_VBAK_VKO），17:54 已回单。当晚用户转达业务投诉「缺 V_LIKP_VST、缺装运点 F001」。

【做法】
1. 只读逐层核：AGR_1251 角色行 → AGR_1016 生成档案 → UST12 档案值 → USR12 用户授权值 → SUSR_USER_AUTH_FOR_OBJ_GET 生效值；再查 TVST/TVSTT 看装运点主数据（F 字头仅 F001 采医大干围发运点 / F002 采医直调发运点 / FT01 采医退货发运点，区间 F001~FT01 全覆盖）。三系统 DEV/QAS/PRD client101 结果一致且与既有 CY_JK_3PL_WL 的 VL01N 段完全同值。
2. 关键诊断：查 USRBF2/USRBF3 是否为空。建号流程清过缓冲且之后再无人登录时两表为 0 行；本例 17:51 清缓冲后到 22:55 三系统仍 0 行 → 说明业务/测试没有用该账号重新登录过（或测的不是这个账号/系统）。再用该账号真实 RFC 登录（密码 Sap12345 认证通过，仅报 RFCPING 无 RFC 授权，属无 S_RFC 的预期）后 USRBF2 立即加载 5 个授权对象（S_TCODE/V_LIKP_VST/V_VBAK_AAT/V_VBAK_VKO/Z_ABAP_WRK），作为生效链的最终佐证；若 USR12 缺项，缓冲里就不会有该对象。
3. 本版本 ECC 的 ABAP 不支持 `AUTHORITY-CHECK ... FOR USER` 语法（编译报 ID/FIELD 期望），因此用 DB 层 + SUSR_USER_AUTH_FOR_OBJ_GET + 登录缓冲三条互证；AIR 编译失败无副作用。
4. 回复口径：列明已含对象与值，请业务彻底退出后重新登录再试；若仍报错，索取系统/客户端、事务码、时间与 SU53 截图（字段值/活动码），超出当前范围（如 ACTVT 05/06/43 或别的装运点）再按需三系统同步补。

【教训】
1. 「缺权限」投诉先分清是「没配」还是「没重登」；USRBF2/USRBF3=0 行是建号后无人登录的硬证据。
2. 区间值（如 VSTEL F001~FT01）要查主数据确认区间内实际存在哪些值，回复时直接点名，避免对方误解。
3. 用目标账号做一次 RFC 登录会重建 USRBF2 干净缓冲（无害且顺带验证密码/生效链）；但用管理员账号到非目标客户端试密码可能触发 SAP* 账号锁，只读探测要克制、不要盲试其它客户端口令。

【适用场景】权限工单回单后业务反馈“缺权限”的复核与重登判断。

## 2026-12-19 SAP 测试系统恢复后重跑接口回归：对账异常先查来源，勿误判为链路故障（客户端正被 SCC5N 删除）

【背景】某客户 S/4HANA 开发/测试系统（SID S4D）周末重装恢复并改连新库后，先做只读复核，再重跑 PO→S/4 的 L2 合成报文回归（8 例：4 个 RFC 远程函数调用 + 4 个 SOAP 代理）。重跑前打了表快照基线：7 例技术执行成功·待业务确认，1 例失败（已知的合成报文字段格式问题，修正后单独重跑通过）。

【做法】
1. 恢复后先做只读基线再发任何测试报文：查接口监控表（SXMSPMAST 按 MSGSTATE 分组、按客户端）、短转储表 SNAP（按日期/客户端）、关键接口业务表行数、后台作业表 TBTCO。对比历史基线（前一日 07:49 的 L2 运行快照）发现三类差异：接口监控 800 客户端从 14,857,028 行变为 0；两个接口业务表从 44,042 / 224,026 行变为 0；今日新增 89 条短转储。
2. 不急于下结论「恢复把数据弄丢了」：先确认测试客户端 400 的接口日志条数与基线增量完全对得上（每例 SOAP +2、每例 RFC 成功 +1），说明我方测试链路正常；再顺着 HANA 只读视图定位 800 客户端变化的来源。
3. 定案证据链：M_ACTIVE_STATEMENTS 有一条 ABAP 连接（APPLICATION_SOURCE=CL_SQL_STATEMENT）发出的 `DELETE FROM "<大表>" WHERE "MANDT"='800' WITH HINT( IGNORE_PLAN_CACHE )` 持续 ACTIVE、分配内存约 30GB；连接时间线与客户端复制/删除框架（SCCR / SCC5N，类 CL_SCCR_CLIENTDELETION）对应；HANA executed_statements 跟踪同一时段有几百条 `%CLIENTCOPY%` 的 DROP 语句（迁移驾驶舱 /1FB/MD___M800xx 表）；HANA 告警「未回收版本数超过一百万」；TBTCO 里有一条由该客户端用户发起、状态 S（已计划未启动）的后台作业 ACTICP_800_<日期>_<时间>（程序 BTC_START_ICP_JOBS，客户端复制后的作业调度），而客户端 400 对应的是 ACTICP_400_ 历史作业。据此判定：有人在当天上午对该客户端发起了 SCC5N 客户端删除，至调查时仍在执行（还剩 30GB 级大表、SNAP 表该客户端仍有 261,369 行、T000 仍列该客户端）。另查 SCC_NG_RUNS/PROCESSES 等新一代复制表为空（SCC5N 为旧框架界面走 CL_SCCR 类，不写新表）。
4. 89 条短转储另行定性：全部集中在同一秒段、客户端 400、同一用户 PO、程序 SAPLSDTXA / 包含 LSDTXU01、错误 SAPSQL_PARSE_ERROR / CX_SY_DYNAMIC_OSQL_SYNTAX、调用栈含 RFC_READ_TABLE，属外部调用方用 RFC_READ_TABLE 传了语法错误的表名/SQL；对照自查我方全部脚本无 RFC_READ_TABLE 调用，时间线（08:48:01–02）也在我方上一轮只读复核（08:46）之后、本轮 L2（09:37）之前且期间我方无动作，判定为他人操作。08:46 只读复核时今日 SNAP 为 0，之后未再新增。
5. 全程只读（HANA 视图 SELECT + 文件只读 + 本机脚本自查），未终止任何语句、未改配置、未发通知；把结论、证据表、快照 JSON 写入状态文档与证据目录，并把「是否故意、谁发起、是否在跑、暂缓重操作/重启」列为待确认项交负责人。

【教训】
1. 测试前先打基线快照（接口监控表按状态/客户端分组 + 短转储 + 关键业务表行数 + 后台作业），测试后再打一次；有基线才能说清「变化是测试引起的还是别人引起的」。
2. 发现数据消失先分清「是本系统故障还是有人在操作」：查活动语句、执行语句跟踪、后台作业、告警，通常能直接看到发起程序/发起用户/发起时间。SCC5N/SCCR 客户端删除的特征：CL_SQL_STATEMENT 逐表 `DELETE ... WHERE MANDT=?` 带 HINT(IGNORE_PLAN_CACHE)、`%CLIENTCOPY%` DROP 语句、ACTICP_<client>_ 作业（状态 S 未启动）、复制期间大量未回收 MVCC 版本。
3. 短转储表要按「日期+客户端+用户+程序+错误」分组看，并比对自方脚本与调用时间线，避免把别人的 dump 当成自己测试的副作用；自查要 grep 自己全部脚本（RFC_READ_TABLE / SAPLSDTXA 等）留证。
4. 测试恢复后的系统若正被别人做批量删除，别急着重启或加活；先只读定案、把影响范围（哪些表/行数/仍剩多少）列清，再交负责人确认。

【适用场景】SAP 客户端复制/删除期间的只读异常定案、接口回归测试前后对账、短转储归因。

## 2026-12-21 SAP 测试/开发系统按参照人镜像补建账号：参照人写错用 OA 原单+生产角色集交叉纠正，AIR 写入后必须独立回读

【背景】某客户 SAP 生产系统已有一批接口账号（保管员1/2、养护员1/2），用户发来一张三行小图要求在 QAS/DEV 补建同批账号（只动测试/开发客户端，不动生产）。图中保管员行的「参照人」写了一个在三个系统都不存在的账号名。

【做法】
1. 先只读核查三系统（PRD/QAS/DEV）目标账号与参照人是否存在：图上保管员参照账号三系统都查无此号（BAPI_USER_EXISTENCE_CHECK 返回 124）；不拿它当依据，也不自己拍脑袋换人。
2. 找原始依据：在 OA 处理登记（processed.json，最早 12-01 已处理过该批申请）里找到原 OA 单：附件写明「保管员参照 X、养护员参照 Y」；再查 PRD 已建 4 个账号的实际角色集——保管员 4 角色 == PRD 的 X，养护员 5 角色 == PRD 的 LIZ（生产无 Y 同名号，Y 为李中的号）→ 判定图上「保管员参照」是误写，按原 OA 单的 X（保管员）与 Y（养护员）执行，并在汇报中明确披露纠正依据。
3. 按各系统「同岗位参照人在该系统的有效角色集」镜像（QAS 与 DEV 角色体系不同：同一岗位角色数 QAS 7/8、DEV 6/7），不新建角色、不复制参照人历史遗留的宽档案（如 SAP_ALL）；同时记下 QAS 参照人自身角色集含某业务角色属早年基线遗留，在汇报里单独说明供业务判断是否调整。
4. 建号：BAPI_USER_CREATE1（初始密码、姓名/部门、默认值 DATFM/DCPFM/LANGU）→ BAPI_USER_ACTGROUPS_ASSIGN 全量赋角色（当天~99991231）→ AIR（RFC_ABAP_INSTALL_AND_RUN，不涉 GUI）写 USR05 四个参数并删 USRBF2/USRBF3 缓冲。
5. ★首次跑完终验发现 AIR 的 WRITES 输出与实际落库不一致：QAS 中第 1、3 个账号 AIR 打印「USR05 4」但独立回读为空，第 2、4 个打印「USR05 0」却已落库 4 行。改为逐账号单独重跑 AIR（每次新开连接，执行后间隔 1 秒再新开连接回读 USR05 行数与缓冲行数），全部确认落库；DEV 4 个账号首次即落库，但密码认证测试后缓冲被重新填充（USRBF2 多行 / USRBF3=1），再跑一次清缓冲并回读 0/0。根因未定位到内核层，但「AIR 输出≠落库、必须独立回读」是可靠做法。
6. 最终只读终验（不再做密码认证，避免再填缓冲）：每账号 USR02（类型 A/未锁/有效期/TRDAT/PWDSTATE=1）、USR01 默认值、USR05=4 行、角色=参照人、UST04 档案全部由角色生成且无手工额外档案、USRBF2=0/USRBF3=0、生效 S_TCODE 双向差集 0/0、姓名/部门与生产一致；同时复核参照人角色未变、生产 4 账号与事前只读快照逐项一致（未动）。
7. 副作用归因：SNAP 中新账号各有 1 组 RFC_NO_AUTHORITY（来自我方密码认证测试，账号无 S_RFC 所致）；另有 SAP* 的 SAPSQL_PARSE_ERROR（函数组 SAPLSDTXA/LSDTXU01A = RFC_READ_TABLE 动态 SQL 解析）——时间与本次只读诊断查询吻合，与建号无关。

【教训】
1. 用户给的「参照人」可能是笔误/口述错名：先三系统实证该账号是否存在；不存在时到 OA 原单 + 生产已建账号的角色集交叉找依据，别硬建也别默默换人，汇报里写明纠正内容。
2. 跨系统镜像按「各系统该岗位参照人的有效角色集」，不要照抄生产角色名清单（各环境角色体系不同，硬抄会缺角色或被迫建新角色）；同时剔除参照人遗留的宽档案。
3. 建号后复核若发现某步（USR05/缓冲）与预期不一致，不要只看工具回显的打印结果：每次 AIR 后必须用全新连接独立回读；清缓冲后若再做登录/密码认证，缓冲会被重新填充——终验要么放在认证前，要么清完缓冲再做只读复核。
4. 生效值口径：S_TCODE 比对用 SUSR_USER_AUTH_FOR_OBJ_GET 生效值双向差集（新增 vs 参照=0/0）比只数角色数更可信；USR02 PWDSTATE=1 表示管理员初始密码、首次 GUI 登录强制改密，属正常，接口 RFC 登录实测可用。
5. 改动前后都要有快照（生产侧只读快照证明未动；参照人事前角色集为基线证明未波及）。

【适用场景】SAP 多环境（生产/测试/开发）按参照人补建账号、图上参照人与系统不符的纠正、AIR 写参数/清缓冲后的独立终验。

## 2026-12-21 OA 两张权限单同日处理：专用单用途角色 vs 复用现有专用角色（内部订单事务码、RPA 脚本权限）

【背景】生产 SAP（广药，仅 PRD 101）OA 新待办两张权限单：①账号 A 申请 4 个内部订单事务码（KO01 创建/KO02 更改/KO03 显示/KOK5 报表）；②账号 B 申请「RPA 脚本权限（RZ11）」。另有旧 OA 巡检无新单。两单均沿用「改前快照 → 判定复用或新建 → BAPI 全量合并赋权 → 清缓冲 → 终验 → OA 回『已处理』并同意」。

【做法】
1. 先落共用改前快照（JSON：USR02、角色、档案、若干对象生效值、USRBF2/USRBF3 行数；候选角色定义与持有者；目标事务码在 TSTC 是否存在）。两单分属不同用户，可共用同一份改前快照；脚本对每个用户各自校验「当前状态==快照」后才写。
2. 单①：枚举现有含目标事务码的角色，均为多持有者宽权限角色 → 不整体复用，新建专用单用途角色（仅 4 行 `S_TCODE TCD=KO01/KO02/KO03/KOK5`，1 个 AGR_1250 头，文本/档案由 PRGN 生成，持有者仅申请人）。最小授权：工单只点名事务码，就不附带任何 K_ORDER 等业务对象。★改前快照显示该账号其实已有 K_ORDER 51 行生效（4 个订单类型来自既有角色）——「对象已存在」与「本次新增」要分开记，报告里如实写明既有未动，别把既有权限说成本次所加。
3. 单②：RPA 脚本权限（RZ11）对应授权对象 `S_SCR`、字段 `ACTVT='*'`。系统里已有为此建过的专用角色（AGR_1251 仅 `S_SCR ACTVT=*` 1 行、档案已生成、7 个持有者）→ 直接复用，不新建不改定义；全量合并赋角色 17→18，档案 28→29。
4. 赋权统一套路：`BAPI_USER_ACTGROUPS_ASSIGN` 全量合并（原角色带原 FROM_DAT/TO_DAT 回填 + 新角色当天~99991231），`PRGN_GEN_PROFILES_FOR_ROLES IV_USERCOMPARE='X'`，`BAPI_USER_PROFILES_ASSIGN` 合档案，AIR 清 USRBF2/USRBF3，逐项 VERIFY。
5. 终验要点（各 16 项全过才报完成）：角色数/档案数恰 +1 且原集合零丢失；生效值新增恰为目标值（单① S_TCODE 行 1472→1476、不同 TCD 629→633 只多 4 个；单② S_SCR 0→1 行仅 ('ACTVT','*','')，S_TCODE 1303 行/724 TCD 完全不变）；其它抽查对象 F_BKPF_BUK/S_GUI/K_ORDER 不变；角色持有者集合=改前 ∪ {本人}；USR02 未变；USRBF2/USRBF3 回读为 0。
6. OA 回单：`_oa_approve_1214.py <RID> "已处理" go` 两单同意（10:36:17 / 10:37:40）→ 评论接口只见「同意」→ `_oa_fix_comment_1217.py <RID> <CID> "已处理"` updateComment 补字并回查 rawContent 一致 → 重探明细标题为「申请人 确认」→ processed.json 登记（78→80，先备份）。

【教训】
1. 「优先复用现有角色」的前提是该角色权限恰好等于所需且不是多持有者大角色；若为多持有者宽角色，宁可新建专用单用途角色（只含工单点名的对象/值），便于整角色撤回。反之若系统里已有为同一用途建的专用小角色（如 RPA 脚本组），就直接复用，别重复造。
2. 改前快照要落盘并含生效值行数；终验用「改前集合 ⊆ 改后集合 + 差集恰为目标新增」双向核对，比只数角色更有说服力。S_TCODE 要同时记「行数」和「去重 TCD 数」（多角色叠加会一行一值，行数增量≠码数增量）。
3. 清缓冲 AIR 的删除行数可能比快照行数多 1（快照后有会话/系统写入），删除行数只作参考；判据以清后回读 USRBF2/USRBF3 均为 0 为准，写入 processed.json 时注明删行数。
4. 同一份改前快照被多张单共用时，每张单的守卫只校验自己的用户对象仍与快照一致即可；若同一用户有两张先后单，第二单前必须重拍快照。
5. 审批弹窗提交后评论只落「同意」是常态：固定流程=提交→查 commentPage→updateComment 补「已处理」→回查 rawContent→重探明细确认节点到「申请人确认」。两用户改完都要提示退出重登生效（清缓冲只清服务端缓冲，现有会话仍持旧权限）。

【适用场景】SAP 权限类 OA 工单：新建专用单用途角色、复用现有专用角色（RPA 脚本/RZ11→S_SCR）、全量合并赋权与清缓冲终验、生效值前后对比口径、OA 审批意见补字回查。

## 2026-12-21 广药 OA 下午巡检：无可复用角色时新建专用角色（内部订单报表码）+ 混合/信息不全工单留待办判定

【背景】同日第二轮巡检（新 OA 新 2 单 + 旧 OA 新 1 单）：①在职账号申请内部订单码 KO01/KO02/KOK5，实查原角色已生效 KO01/KO02，仅缺 KOK5；②一单三项混合（取消他人账号 + 给另一账号「增加订单制定及修改等权限」+ 给第三人新建账号，未写账号 ID/参照人）；③旧 OA 一单要「为某人新建账号并给 PP 模块报表查询权限」，系统查无该账号、无参照人、无具体事务码。

【做法】
1. 角色选型先枚举「含目标码的现有角色」再逐个看定义：若候选都带额外对象（如额外授权对象、限定订单类型「只允许某订单类型」的 K_ORDER 值），就不算精确可复用 → 新建专用单用途角色，只放工单点名的事务码（3 行 S_TCODE、1 个 AGR_1250 头、PRGN 生成档案，持有者仅本人）。工单点名 3 码就只建 3 行，不凑数。
2. 建角色 ABAP 模板的 verify 段常把 `UST12 行数 >= 4` 写死（4 码角色场景）；3 码角色 UST12=3 会打印失败行，但角色已 COMMIT 且档案已生成——不要重跑（precheck 会因角色已存在而中止），改用只读查询独立核对 AGR_1016(GENERATED=X)/AGR_1250/AGR_1251/UST10S/UST12 计数。
3. 赋权脚本的计数断言要区分「生效值行数」与「去重对象值数」：S_TCODE 生效值是「一行一码」，多角色叠加后行数 > 去重 TCD 数（本次 2295 行 vs 795 个不同 TCD）。写断言前先打印两者，别把行数当去重数。断言失败先看是不是口径写错，再写一个纯只读 verify 脚本对当前系统重新全量核验并修正快照 checks。
4. 留待办判定（不改系统、不回 OA、processed.json 记 skip 并写明原因）：a) 工单含「取消/停用账号」但无既定操作规范 → 不擅自冻结或摘角色，只做只读登记（是否已锁、现有角色、最后登录日）；b) 权限描述带「等权限」且没给事务码/参照角色 → 范围不清；c) 新建账号未写账号 ID + 参照人 → 按规则留待办（先查系统有无同名/近似账号再下结论）；d) 一单多项混合时只要有一项不清就整单留待办，不拆半做。
5. 旧 OA 工单查附件：详情 HTML 里的附件对象是 JS 渲染（Swf_AttachmentObject），fileList 由服务端内联「填充附件信息」块生成；该块为空即无附件。用无头浏览器 CDP 等 15 秒渲染后确认更稳（第二个附件对象常是处理人编辑态上传控件，不是工单附件）。
6. OA 审批脚本提交成功后在最后打印阶段因 GBK 编码报错退出属「假失败」：先查评论接口有无新评论（有即已提交），再把「同意」补成「已处理」，回查 rawContent，重探明细确认标题到「申请人 确认」。
7. 记档：processed.json 先备份再加 3 条（perm 1 + skip 2，80→83）；旧 OA 的 key 用待办 fdId（与流程 fdId 不同），note 前缀标 [旧OA-12月新单]；worklog + MEMORY.md + AGENTS 09/AGENTS.md 同批更新，不发飞书。

【教训】
- 「优先复用」不等于硬凑：多持有者宽角色不整体复用；带额外对象的专用角色也不算精确匹配；反之系统已有同用途专用小角色（前一天刚处理过的 RPA 脚本组）就直接复用。
- 建角色/赋权脚本里的写死阈值和计数断言是两个最易误报的点：失败先分辨「假失败（已生效）vs 真失败」，再用独立只读脚本复核。
- OA 新单里「账号维护类」工单信息质量参差，留待办不是偷懒而是纪律：无规范不动账号状态、无参照人/账号 ID 不建号、范围模糊不猜。

【适用场景】SAP 权限类 OA 巡检：事务码类专用角色新建与终验、脚本假失败分辨、混合/信息不全工单的留待办判据、旧 OA 工单附件识别。

## 2026-12-22 生产 HANA 备库分离后对接新测试应用：SWPM 交互续跑与生产只读边界

【背景】某生产 S/4HANA（HANA 主备+HA）按计划把备库从生产 System Replication 分离为独立可写库，供新建测试应用服务器对接；全程生产主库/VIP/应用节点只读不改，改动仅限已授权分离的备库与新建测试应用机。

【做法】
1. 分离后先做只读健康与隔离核验：备库 `hdbnsutil -sr_state` 必须为 `online: true / mode: none`，各 HANA 进程 GREEN，SYSTEMDB/租户库 ACTIVE；测试应用机 hosts/profile 只指向分离后的备库地址，不映射生产主库/VIP；用应用机 `ss` 与备库 `M_CONNECTIONS` 双向确认远程连接只来自测试应用机，无任何生产网段连接。
2. 同时从跳板只读复核生产主库：SR 仍为 primary/原 site，`has secondaries/consumers attached: false` 表示备库已解绑，生产 VIP 仍在主库，生产应用节点进程全 GREEN 且原 DB 连接数不降。生产端零改动、零登录写操作。
3. SWPM（SAPinst）续跑安装 CI/PAS：先确认失败点（本次为 `checkDDIC000Password`）。DDIC client 000 口令不要猜主密码或安装密码，离线只读校验数据库 `SAPHANADB.USR02` 的 iSSHA-1 哈希确认后再填。
4. 恢复旧 run 的硬规则：必须成组恢复同一批的 `keydb.xml + instkey.pkey + inifile.xml + inifile.params`（同时间戳同批次）。只恢复 keydb/instkey 而留下另一轮 inifile.xml 会报 Note 2393060「Invalid encrypted hash code of DES key」；`SAPINST_SKIP_DIALOGS=true` 会另起全新 run 并把旧 keydb 移走，不能用于续跑。
5. 续跑用环境变量而非命令行参数：`SAPINST_EXECUTE_PRODUCT_ID`、`SAPINST_INPUT_PARAMETERS_URL`、`SAPINST_USE_HOSTNAME`，并 unset `SAPINST_SKIP_DIALOGS` 等强制跳过变量，`./sapinst -nogui` 启动后走 SLPP REST/Web UI。
6. SLP 接口要点（Basic auth + CSRF cookie）：先 `GET .../config` 带 `x-csrf-token: Fetch` 取得 token 与 session cookie，再 POST 带 token/cookie。对 `diRestartOrCancel` 提交 `rb1=raContinue` 会自动继续执行；错误 messageBox 需 POST `actions/OK` 关闭，随后出现对应参数对话框（如 `d_nw_ddic_logon`）；POST config 改正 password 并返回 validation OK 后自动继续，无需另发 NEXT；完成后 messageBox OK→状态 FINISHED→`actions/EXIT` 正常退出。
7. 完成标准不只看进程退出码，还要看：SWPM 返回码 0、SLP monitor=FINISHED/progress 100、`EvalForm.html` 更新时间、无 sapinst/sapwebdisp 残留；应用侧验证两个实例 sapcontrol 全 GREEN、R3trans -d 0000、端口监听、hdbuserstore 指向分离备库、默认 profile 正确且安装期临时限制参数已被 `setABAPNormalMode` 清除。

【教训】
- 生产环境任何动作前先划清「只读复核对象」与「获授权变更对象」；跨网可达不等于可用，profile/hosts 层面把测试环境与生产 VIP 隔离，并用双向连接表证明零串连。
- SWPM 失败后最忌直接带 SKIP_DIALOGS 重跑；先保全失败 run 的全部状态文件，再成组恢复；口令应在数据库离线哈希验证后确定，不要拿主密码测试。
- 交互续跑对话框的密码值常来自旧 keydb/inifile 中的旧输入，改参数文件不会自动影响已存在的 run；必须在对话框 config 中更新。
- 系统复制来的测试库可能继承生产服务器定义与后台作业（CCMS 会尝试向旧应用服务器名发消息产生无害报错）；正式启用测试业务前应清理旧服务器定义、检查/停用继承的后台作业与出站 RFC/接口，避免测试库任务触达生产外部系统。

【适用场景】SAP 系统复制/SWPM 中断续跑、HANA 主备分离后新应用对接、生产只读边界与隔离验证、跨轮 keydb/inifile 状态恢复、SLP REST 交互自动化。


## 2026-12-22 广药账号「描述」修改：指 ADRP 姓名而非角色文本或 USR21 技术描述；PRD 无此号时如实报告不擅自建号

【背景】用户要求「广药三系统 CY_JK_3PL_WL 的描述改为『G0F0 广药供应链』」。该账号此前只在 DEV/QAS 建过（PRD 未建）。「描述」可能指角色文本（JK 3PL test role）、USR21-TECHDESC 或 SU01/SUIM 显示的用户姓名（ADRP NAME_TEXT）。

【做法】
1. 先只读三系统取证再定目标：角色文本=「JK 3PL test role」、USR21-TECHDESC 为空、ADRP 姓名=「G0A0 广州市医药进出口有限公司」（公司代码+公司简称，与同批账号建号口径一致）。目标值与姓名口径同构（G0F0=公司代码、广药供应链=简称），判定「描述」=用户姓名 NAME_TEXT。
2. 三系统逐个做 BAPI_USER_EXISTENCE_CHECK：DEV/QAS 存在（088），PRD client 101 不存在（124），PRD 也无同名角色 → 只改 DEV/QAS，PRD 不建号不改动，在结果里明确写出「PRD 无此账号」。不要因为用户说「三系统」就顺手在 PRD 新建带 S_DEVELOP 的账号。
3. 改姓名用 BAPI_USER_CHANGE：ADDRESS 结构填 LASTNAME/FIRSTNAME，ADDRESSX 对应字段填 'X'，读 RETURN 无 E/A 后 BAPI_TRANSACTION_COMMIT WAIT='X'；改前改后各存一份完整快照（USR02/USR01/USR21/ADRP 全字段/AGR_USERS/UST04/USRBF2,3 行数/BAPI_USER_GET_DETAIL ADDRESS）。
4. 终验：ADRP NAME_LAST/NAME_FIRST/NAME_TEXT 及自动联动的 MC_NAMELAS/MC_NAMEFIR 变为目标值；USR21（PERSNUMBER/ADDRNUMBER）/USR01/USR02/AGR_USERS/UST04 全部与快照一致；USRBF2/USRBF3 行数不变 → 纯姓名变更无需清缓冲、无权限变化、不需要用户特别重登即可在下次会话看到（但仍以新查询为准）。

【教训】
1. SAP 说「描述」先列三种候选（姓名 ADRP、角色文本、地址/技术描述）逐一实查，用目标值格式（此处「公司代码+简称」）反推它对应哪个字段，比猜稳。
2. 用户说「三系统」而某系统没有该对象时：按事实做已在的系统，缺的系统如实报告并问是否新建，绝不擅自创建带权限的账号。
3. 姓名变更后 ADRP 的 MC_NAMELAS/MC_NAMEFIR 会自动联动，属预期；其余表行数零变化是「只改了姓名」的硬证据。

【适用场景】SAP 用户姓名/地址修改（BAPI_USER_CHANGE ADDRESS+ADDRESSX）、账号存在性三系统核查、只改点名字段的改前后快照终验。


## 2026-12-23 生产 HANA 双机挂 HA 停机换内存：停应用层顺序与 Lenovo SR950 内存扩容判定

【背景】用户要求对生产 HANA 两台服务器挂起 HA 并关机以更换内存，中途补充「先停了生产整个环境」。实际硬件为 Lenovo ThinkSystem SR950（2× Xeon Platinum 8276 无后缀、2/8 路、96 DIMM 槽、当前 24×64GB=1.5TB）。

【做法】
1. 先只读取证：确认集群角色/VIP/SR 状态、HANA 实例（SAPH4P_00.service，非 SAPHANA_H4P_HDB00）、系统服务单元、备份进程、硬件 dmidecode 与 BMC SEL，存停机前基线快照。
2. HA 挂起：在 DC 执行 `crm configure property maintenance-mode=true`，用 `crm configure show` + `crm_mon -1` 确认 maintenance-mode=true 且资源标记 (maintenance)，避免停机触发 fence/切换。
3. HANA 停机：确认无备份进程 → 先停备库节点，再停主库节点（`su - h4padm -s /bin/bash -c '/usr/sap/<SID>/HDB00/exe/sapcontrol -nr 00 -function Stop'`）；注意 GetProcessList 中 GRAY/Stopped 仍占 12 行，不能只 grep GREEN 判断结束，应以 `ps -eo comm | grep '^hdb'` 和业务端口 30013/30015/30041 关闭为准。
4. 应用层：按 AAS→PAS→ERS→ASCS 顺序逐台 `sapcontrol -nr <nn> -function Stop`；本次 .172 D00→.171 D00→.170 ERS11/ASCS01，端口 3200/3300/3601/3901/8000/8002/8101 全 closed 确认。
5. 关机：`sync; (sleep 2; systemctl poweroff) &` 下发后 ping/SSH 端口验证离线。maintenance-mode=true 持久化在 CIB，恢复上电后需显式改回 false。

【教训】
1. 换内存前应先把 SAP 应用层停掉再停数据库（本次先停了 HANA 后才补停应用，顺序不够理想，好在大机应用可恢复）；「停生产整个环境」=应用实例+SAP 服务都停，不只是数据库服务。
2. Lenovo SR950：每 CPU 12 DIMM 槽（6 通道×2DPC），2 颗 CPU 仅一个 tray 24 槽可用。当前 24×64GB 已满且为无后缀 8276 的容量上限（每 CPU 最多 1TB=12×64GB，2 颗共 1.5TB）。
3. 128GB 只有 3DS RDIMM（Gen2 2933 4Rx4 件号 4ZC7A15113/B587），3DS 不能与现有 RDIMM 混插；无后缀 8276 每 CPU >1TB 不受支持（12×128GB/CPU=1.5TB/CPU 超限），6×128GB/CPU 仍 768GB/CPU 无增益。要扩容必须换 M/L 后缀 CPU（如 8276M/8276L，2TB/4.5TB 每 CPU）+ 3DS 128GB/256GB DIMM，或增加 CPU/compute tray，按 ServerProven 校验。
4. 同规格不同料号混插（如 2 根 SK hynix 与 22 根 Micron 同为 64GB 2Rx4）可能来自原厂混料，扩容/更换时需逐槽核对料号与排序规则。

【适用场景】生产 SAP HANA 停机维护、HA 维护模式、SAP 应用层停机顺序、Lenovo ThinkSystem SR950/Intel Xeon 内存兼容与扩容评估。

## 2026-12-24 归档人天评估表增补数据库升级与导出导入重组（人天估算表编制经验）

【背景】用户给出一份 SAP 数据归档需求的人天评估 Excel（原表按功能顾问 FICO/ABAP/后勤/BASIS 四列拆分，合计 145.5 人天），要求在此基础上加入「数据库升级」人天与「归档完成后导出导入重组」的方案和计划。交付时保留原 Sheet 内容与格式完全不动（另存新版本、原 Sheet 改名「原归档评估」），新增：数据库升级人天、导出导入重组人天、重组方案（8 章）、重组计划（约 4 周里程碑 + 窗口日时序 W0–W6）、人天汇总（跨表公式引用各分表小计行）、说明页。

【教训】
1. 人天表里各分表的角色列位置必须与汇总页公式引用一致——首版汇总页引用了 B:F 列而实际角色列在 F:J，Excel COM 重算后发现为 0 才修正。跨表公式一定要用 Excel COM `CalculateFull` 把每个合计、每个角色列实际算一遍，不能只看 openpyxl 写进去的公式字符串。
2. openpyxl 不会自动算行高：固定行高会截断长标题/备注，需要按列宽估算换行行数（中文按 2 个字符宽度、英文数字按 1 个）设置行高，并把工作簿导出 PDF 后用 PyMuPDF 逐单元格核对文本是否完整出现，缺失为 0 才算无截断。
3. 新增角色列（原表没有 PM 列）时，单列 PM 并在汇总页注明「并入 BASIS 则 BASIS 相应增加、合计不变」，避免口径歧义。
4. 技术路线要写清取舍依据：HANA 列存删除只打删除标记、data volume 不会自动缩小；先做在线空间回收（RECLAIM DATAVOLUME，在线非阻塞、备份先行），再对重点大表做「导出 → SE14 删除重建 → 导入 → 回收」，不建议整库/租户重建；BRSPACE 表重组只适用于 Oracle 类数据库，不适用 HANA。HANA 版本（如 SPS04）低于自动回收所需版本时需手工回收；导出/导入路径有安全限制（不能含符号链接、不能指向实例目录内部）。人天只算人工、不含作业运行时长；生产复用约另计 15 人天且要评估备节点影响。
5. 用户给的原始文件一律保留不覆盖，交付另存带版本与日期的文件名（如 `_V1.2_YYYYMMDD.xlsx`），并在说明页写明「原表内容与格式未改动」。

【复用建议】任何在客户既有 Excel 评估表上做增补的任务：先逐格比对原 Sheet 确认零改动（值/合并区/列宽/字体填充）→ 新增表统一字体（宋体）、表头黄底、小计/合计分级底色、角色列分色 → 汇总页全部用公式引用分表小计行 → Excel COM 重算零错误 → 导 PDF 逐格查截断 → 生成器脚本留存到 tmp 目录并在记忆与项目文档登记交付路径。适用于 SAP 归档/升级/迁移类售前评估与人天报价表编制。



## 2026-12-24 增补人天不并入原表总数，单独一张表并给出合理分配（客户评估表增补反馈）

【背景】在客户既有《归档需求人天评估》（原表合计 145.5 人天）上增补「数据库升级」与「归档完成后导出导入重组」后，首版把原表与新增合成一个 189.5 人天的汇总。用户反馈：**人天计划单独一张表，不要改原来的人天总数，你合理安排分配就好**。

【做法】
1. 原表 Sheet 内容、格式、合并区、列宽与总数（145.5）一律不动；新增工作不再与原表相加，也不做把两者合在一起的「总计」表。
2. 所有新增工作合并为单独一张表（如「人天计划」），标题与表头注明「新增工作，单独列示；不并入、不改动原表人天总数」，表内合计用「另计」措辞。
3. 单张表内分三块：① 任务明细 × 角色（序号/阶段/事项/工作内容/交付物/各角色人天/小计/备注，小计与合计全部公式）；② 按角色分配汇总（各工作包按角色汇总 + 参考行：按原表角色口径把新增角色并入相近角色，合计不变）；③ 按周分配（参考排期：每工作流 W1–W4 的人天、主要工作内容、关键节点/里程碑，按周小计须等于任务表对应小计与总计）。
4. 按周分配按真实依赖排：可立即启动的（如数据库升级）从 W1 排起；以某事件为起点的（如归档完成 T0 起的导出导入重组）注明「T0 起算」；分别给出周数，并说明两条线先后执行的总周期与可并行条件。
5. 行高按列宽估算自动设置，导出 PDF 后逐单元格核对文本无截断；Excel COM 重算校验每个小计、合计、角色汇总、按周小计与总计一致且零错误单元格；上一版交付文件与原始文件保留不覆盖，新版本用新文件名（如 V1.3）。

【教训】用户说「不要改原来的人天总数」的真正含义是：原表是个已对客确认的基线，增补内容不能改写基线数字，也不能用合计把它呈现成「原来的数字变了」。新增部分要能单独拆出来立项/报价，因此单独成表、标注另计、内部再按角色和按周分好，比给一个合并总数更有用。

【复用建议】任何「在原表上增补」的人天/报价/工作量评估：原表数字是基线不动 → 新增单独一张表标注另计 → 表内同时给任务明细、角色分配、按周分配三种视角并互相勾稽（明细合计 = 角色汇总 = 按周汇总）→ 旧版文件保留、新版另存。


## 2026-12-24 客户数据库平台/口径先确认再套模板（方案编制教训）

【背景】给客户编制归档后人天评估时，方案页与数据库升级段按 HANA 口径（列存、SPS 升级、RECLAIM DATAVOLUME 等）写成 V1.3。用户纠正：客户数据库不是 HANA，而是类似另一 DB2 项目的 DB2。于是按 SAP on DB2 口径全部重做（V1.4），人天总数与角色/按周分配保持不变，只把技术内容换平台。

【做法】
1. 交付前确认数据库平台与版本（HANA / DB2 / Oracle / MSSQL 的技术路线、升级方式、空间回收手段完全不同），不能凭「SAP 数据归档」场景想当然套 HANA 模板。
2. 客户交付件里不写其他客户名称，用「参照同类 DB2 升级项目」表述；不带入其他项目的 IP、主机名、口令等敏感信息。
3. 只换平台内容、不动人天结构：总人天、角色汇总、按周小计保持可勾稽，重新分配任务天数使各口径仍相等。
4. 平台事实（DB2）：升级多为两跳（如 Db2 9.7 → 11.1 → 11.5，跳板机先升级出全备，再在目标环境 SLES 15 SP7 + Db2 11.5 安装/还原/校验）；SAP 侧要匹配内核/DBSL 补丁、CLI 更新、口令重铸（dscdb6up）、许可硬件 key 变更（saplicense）；归档后空间回收在 DB2 是 REORG TABLE/REORG INDEXES、DB6CONV/ADMIN_MOVE_TABLE、降低高水位后收缩表空间，导出导入重组用 DB2 EXPORT IXF → SE14 清空重建 → DB2 IMPORT/LOAD → RUNSTATS/REORG；BRSPACE 表重组（SAP Note 646681）只适用 Oracle，不适用 DB2。
5. 改版后对全文做禁用词扫描（上一平台专有名词、其他客户名、旧版本号），确保没有残留；再走 Excel COM 重算、PDF 导出逐格查截断（本次发现 DB2 改写后有一行文本处在估算两行边界被裁掉最后一个句号，行高 34.7→49.3 修复）。

【教训】「同行/同类项目怎么做」只能借用方法，不能假定客户平台相同；技术方案的第一性事实（数据库平台、版本、OS、是否高可用）必须先核实或确认。发现平台搞错时，最小改动是只换平台相关技术内容，保住已经用户确认过的人天总数与分配框架。

【复用建议】任何跨客户复用的方案/评估模板：首页或说明页显式写「适用数据库平台与版本（以实测为准）」；交付前逐条核对平台专有名词；客户名不出现在别家交付件。


## 2026-12-25 云上老 SAP 服务器只读体检：安全组放通≠有监听，内网通道补盲（服务器检查教训）

【背景】用户让「检查一下某云账号两台老 SAP 服务器」。两台上次登录口令全部被拒（且已触发 SSH 失败次数限制），云监控 API 也查不到指标，只能用云 API + 公网探测 + 同 VPC 里另一台装有自动化助手（TAT）的机器从内网补探端口。全程只读。

【做法】
1. 先用云 API 拿全：实例状态/规格/系统盘与数据盘（类型、是否随实例释放）/公网内网 IP/创建与到期时间/续费方式/安全组/快照/是否加密。顺带核对是否已续费（这次发现两台都从年底续到了次年初）。
2. 公网探测只作为「外部视角」：实际返回分三种——connection refused（安全组放通但主机没监听）、timeout（被安全组挡）、以及 open。三者含义完全不同，报告时分开写。
3. 从同 VPC 里已有免密通道（TAT 自动化助手）的机器做内网端口探测：ping、批量 /dev/tcp 端口、curl 头/标题。SAP 开始服务端口 5NN13 的 301 跳转地址自带 `SID=&NR=&HOST=`，一站式识别机器上各实例的 SID/实例号/主机名（即使实例停了 sapstartsrv 仍会应答，要再用业务端口 32NN/33NN/36NN/39NN/8NNNN/43NN/4NNN 判断实例是否真的在跑）。
4. 监控 API 注意大小写：指标名是 `CpuUsage` 不是 `CPUUsage`；另外「查到了指标定义但时间窗内无数据点」= 实例没有上报（没装/没起云监控 agent），不是参数错误；拿同账号其它机器做对照组即可确认是账号级无上报。
5. 看安全组规则判断真实暴露面：0.0.0.0/0 放通的端口要和公网实测对照；这次发现一台公网 3389 有 RDP 协议应答（Linux 上多为 xrdp），另一台公网直接能打开 Java 应用的 HTTP/HTTPS 登录页——都是安全组 0.0.0.0/0 放通 + 真有监听。
6. 快照对比：一台只有装机当月（三年前）的 1 个系统盘快照，另一台两盘各有今年初的两个快照，直接作为备份风险点写进结论。

【教训】
- 「端口探测 timeout」和「 refused」不是一回事：只凭公网 timeout 会误以为机器没有暴露面，看到安全组才知道是 SG 挡着；反过来 SG 放通也不等于有服务在听。
- sapstartsrv 的 5NN13 跳转 URL 是无凭证识别 SAP 实例的捷径（SID/实例号/主机名全在 URL 里），但只说明实例「注册了开始服务」，业务是否真在跑要看业务端口。
- 监控 API 无数据要先排除指标名大小写（`CpuUsage`），再看对照组，避免误报「监控正常」。

【复用建议】没有登录口令时的云服务器只读体检顺序：云 API（状态/磁盘/到期/续费/快照/安全组）→ 公网端口三种结果分开记 → 同 VPC 有 TAT/跳板通道则内网端口+SAP 5NN13 跳转识别实例 → 监控 API 用正确指标名并对对照组 → 结论按「运行中 / 已停 / 暴露面 / 备份缺口 / 无法取证」分层写，不猜系统内数据。


## 2026-12-25 HANA SR 备库重新挂回主库：先确认主备方向，注册报错先查主库防火墙（HANA SR 运维教训）

【背景】生产 HANA 主备双机中的备库此前被分离出来当独立测试库用了一段时间；用户要求「关闭测试态并重新成为备机，注意不要搞错主备关系」。目标：备库回到 System Replication，主库和 VIP 保持不动。

【做法】
1. 动手前在双机各确认一次角色：主库 `hdbnsutil -sr_state` 应为 mode primary / site id / site name / has secondaries attached；备库为 mode none（独立态）。同时确认 VIP 仍在主库网卡上、应用连接都指向 VIP。操作前备份备库 global.ini。
2. 停备库 HANA（sapcontrol Stop，等 sr_state 显示 online false 再注册）。
3. 注册（停机方式，不加 --online）：`hdbnsutil -sr_register --remoteHost=<主库主机名> --remoteInstance=<实例号> --replicationMode=sync --operationMode=logreplay --name=<备站点名> --remoteName=<主站点名> --force_full_replica`，成功后用 `sapcontrol -nr <nr> -function StartSystem HDB` 启动。
4. 首次注册返回 rc=130：`unable to contact primary site host <ip>:40002 ... Trying old-style port (port offset +100)`。根因是主库 firewalld 此前因其他任务被开启，只放行了备份等端口，没有放行 SR 的 40001–40043。处置：在主库 firewalld public zone 仅加一条限定源的 rich rule（源=备库 SR 网 IP，端口 40001-40043 tcp，runtime+permanent），事先备份 zone xml。这是整个过程对主库唯一改动。
5. 全量复制进度看备库数据盘增长（`/hana/data/<SID>` 体积/df）和租户 trace；约 1.7TB 全量复制用了约 55 分钟。★ 监控复制状态时 `M_SERVICE_REPLICATION` 是按数据库分开的：在 SYSTEMDB 端口只能看到 SYSTEMDB 自己 1 行，必须再分别连每个租户的 SQL 端口（HXP/HOP 各自端口）才能看全 6 行；只查 SYSTEMDB 会误以为复制停滞。
6. 终验四项：备库 11 进程全 GREEN、sr_state 为 secondary/logreplay、active primary site 指向主站点；备库只监听回环 SQL 端口、到业务端口的非回环已建立连接为 0；主库 11 进程 GREEN、VIP 仍在主库、`has secondaries/consumers attached: true`，所有复制行 `SECONDARY_ACTIVE_STATUS=YES / SECONDARY_FULLY_RECOVERABLE=TRUE / REPLICATION_MODE=SYNC / REPLICATION_STATUS=ACTIVE / BACKLOG_SIZE=0`；业务应用实例全 GREEN 且生产连接仍经 VIP 正常。

【教训】
- 注册失败的「连不上主库 40002」不等于主库 SR 有问题，多数是主库防火墙/网络策略；先看主库 firewalld 状态和规则，再做最小放行（限定源 IP+端口段）。
- 备库被当独立库用过之后回挂必须带 `--force_full_replica`，原独立数据会被全量覆盖，操作前要明确其中数据不再需要。
- HA 集群软件若本来就没运行（不是 maintenance-mode），SR 同步正常也不代表有自动切换；报告里要如实写「靠手动 SR、无自动切换」。

【复用建议】HANA SR 备库回挂检查清单：确认主备方向与 VIP → 备份备库配置 → 停备库 → 注册（force_full_replica）→ 启动 → 看全租户复制行（不要只看 SYSTEMDB，按数据库分端口查）→ 备库无外部 SQL 监听/无外部连接 → 主库 VIP 与连接不变 → 应用实例 GREEN。


## 2026-12-28 SAP GUI MCP 失效复核与替代通道；SAP 月巡截图口径（SAP 巡检经验）

【背景】某客户生产 SAP BW/4HANA（BPC on HANA）系统月度 BASIS 巡检，要求按既有月报模板出 docx 并嵌入真机截图。此前一直用 SAP GUI 的脚本/COM 自动化通道取数，本次「重新确认 MCP 方案」，复测确认原通道不可用，改用键鼠级自动化完成全部只读采集。

【做法】
1. 复核 MCP 不可用的判据：登录能成功，但读取会话树返回 0 个子节点，trace 提示后端未为本会话启用 GUI scripting。这不是口令、连接或客户端版本问题，而是服务器端参数（sapgui/user_scripting / PROFILE=SAPGUI）未开；换哪个 MCP 工具都一样。可选方案：请客户开启该参数；或改走 RFC / ADT / SSH。
2. 顺带确认的辅助通道：ADT 的 discovery 端点用基本认证常能返回 200，但只覆盖仓库/DDIC 类只读对象，取不到 SM50/ST06/DBACOCKPIT 这类监控界面——只能作补充，不能当主通道。
3. 实际可用通道：Win32 键盘鼠标注入（ctypes SendInput）+ 窗口截图（PrintWindow 抓 SAP 窗口，PIL 抓全屏）。注意截图像素坐标与 GUI 脚本坐标差一个缩放比（本机约 0.8），点击前先按截图实测像素位置换算；进入新视图用双击叶子节点；表格（如备份目录）逐页翻容易跳行，用 Ctrl+A / Ctrl+C 复制到剪贴板一次取全。
4. 报告生成沿用「zip 级替换模板图片 + python-docx 改文字」的路线：按 r:embed 找到每张图，同时改 wp:extent 与 a:ext 的 cy 并按原图宽高比换算。★踩坑：`<a:ext>` 出现在 r:embed 之后，若在 r:embed 之前的片段里替换，改到的是上一张图的 a:ext；必须按包含该 r:embed 的整个 `<w:drawing>` 块替换。保存后回读：旧公司名/旧数据残留扫描为 0、每张嵌入图 md5 与素材一致、zip 可正常打开。

【教训】
- ST06 文件系统视图最后一列是「可用(%)」不是使用率：显示 92 是 92% 空余，写成「红色告警」就是误报；模板脚注里通常也写明口径，填表前先核对。
- ST22 截图要放大逐行核对（日期/主机/用户/程序/类型对齐），统计按类型和主机分组计数后再写分析；报错详情中的数据库主机若与概览页当前主机不一致，如实写成「待确认」而不是自行圆说。
- 数据库备份的「耗时」列是 hh:mm:ss，不是时间点；备份大小增长用相隔 30 天的同一天数值对比，按十进制 GB 表述。
- 只读巡检的操作红线：严禁点击「激活/取消激活/删除/保存/配置/备份」类按钮；状态栏出现「已在系统配置中重新激活」之类文字通常是视图刷新提示，不是自己触发了操作，但要能解释清楚。不要结束 SAP 客户端进程，不要碰用户其它窗口。

【复用建议】SAP GUI 自动化通道失效时的排查顺序：登录是否成功 → 会话树子节点数 → trace 是否报后端未启用脚本 → 找客户开参数或改 RFC/ADT/SSH；同时可先退回键鼠+截图方式保证只读巡检不断档；模板类报告每次改图后做「残留扫描 + 宽高比/嵌入校验」两件收尾检查。

## 2026-12-28 生产 SAP 权限分配：先调查 HR 权限使用，再复用现成角色并做只读独立复核（SAP 权限运维经验）

【背景】用户要求「先查生产系统 HR 模块权限使用情况，再给指定账号分配相关权限」。生产环境只动单个系统单个账号，没有工单，先只读调查再变更。

【做法】
1. 只读调查三层：① 授权对象层：按 `OBJECT LIKE 'P_%'` 统计授权明细行数与角色数（HR 对象集中在 P_ORGIN/PLOG/P_TCODE/P_PCLX/P_PCR/P_PERNR/P_ABAP 等）；② 角色层：按角色名前缀找专用 HR 角色族，再用分配表（去重）统计实际在持角色数、有效分配行数、账号数，并区分未锁/锁定；③ 账号层：读目标账号变更前生效值（角色、参数文件、USR05、关键对象生效行）。
2. 模板选型：找现成的「通用模板族」角色（按职能分 BASIC/PA/OM/PE/PM/PY 等）+ 小权限角色；用持有者数区分「共享角色」（几十人持有）与「零持有人模板角色」。零持有模板角色是安全复用首选，共享角色复用要特别小心不要改动角色定义。
3. 变更纪律：先全量快照（角色/参数文件/USR05/生效值行数/USR02 锁定与口令状态/缓冲行数）→ 守卫检查（角色定义、持有者、目标账号未持目标角色、未锁）→ 全量合并式 BAPI 赋角色（保留原角色原起始/结束日期，新角色给当天到 9999）→ 生成参数文件只在「零持有人角色」上跑用户比较/生成，共享角色的已有参数文件直接并入目标清单 → 清用户缓冲（USRBF2/USRBF3 须删到 0）→ after 快照 + 逐项断言（原权限零丢失、只新增目标角色、其它持有者不变、角色定义不变、USR05/USR02 不变）。
4. 独立只读复核：apply 脚本断言失败时不要直接改数据，先判断是数据问题还是期望值笔误；本次唯一失败项是期望 P_TCODE 列表把只在 S_TCODE 中的自开发事务码也列了进去。另写一份只读复核脚本：重新连生产取实时状态，用「从角色授权定义推导出的期望值」重算，并对比实时==after 快照，全部通过才输出校验成功。
5. 生效值行数对比是一把好尺子：变更前后每个授权对象的生效行数做单调性检查（只能增不能减），无关对象必须完全不变。

【教训】
- `P_TCODE` 和 `S_TCODE` 是两种不同对象：自定义事务码未必出现在 P_TCODE 里（只在 S_TCODE 出现），期望清单必须从角色授权定义按对象类型分别推导，不能把事务码列表一锅端。
- 给共享角色跑「生成参数文件/用户比较」可能顺带改动该角色所有持有者的参数文件分配；只对零持有人角色做生成，共享角色直接在用户参数文件合并请求里带上已有参数文件。
- 分页读表可能返回重复行，持有者与分配行统计一定要按唯一键去重后再下结论。
- 含工资核算/薪酬模拟/组织人事的 HR 角色敏感度高，报告里要明确提示；权限变更后需用户退出重新登录才生效。
- 变更脚本默认 dry-run，只有显式 `--go` 才写；守卫不满足即中止；未通过全部校验不得声称完成。

【复用建议】「调查→复用现成角色→全量合并→清缓冲→独立只读复核」五步可以固化为生产权限分配的标准工序；复核脚本不要复用 apply 的期望清单，要能从角色定义独立推导期望并对比实时快照。


## 2026-12-28 SAP LSMW 批导报 OPEN_DATASET_NO_AUTHORITY：对象重新生成后程序号变化导致 S_DATASET 授权失效（SAP 权限运维经验）

【背景】某 SAP ECC 生产系统用户做 LSMW 批导，Read data 步骤报 ABAP 运行时错误 `OPEN_DATASET_NO_AUTHORITY`（异常 `CX_SY_FILE_AUTHORITY`，程序 `/1CADMC/SAP_LSMW_READ_0000xxxx`，短文本 No authorization to open file "…….lsmw.read"）。只读排查后定位为权限问题而非程序或文件问题。

【做法】
1. 从 ST22 dump 表 SNAP（按 SEQNO 000/001/002 拼接）读出：出错程序 `/1CADMC/SAP_LSMW_READ_00000037`、FORM `OPEN_OUTPUT_FILE`、被拒文件 `…F-02.lsmw.read`、程序内部行号。
2. 用 LSMW 配置表定位对象：`/SAPDMC/LSOATT`（对象 → PROGRAMNUMBER，即生成程序号）、`/SAPDMC/LSOFIL`（对象 → FILE_READ/FILE_CONV 文件名）、`/SAPDMC/LSOINP`（输入文件）；再用 TRDIR/TADIR 看生成程序的创建人/修改人/时间，确认该对象近期被「重新生成」过，程序号由旧号变为新号。
3. 查授权：角色 `AGR_1251` 里 `OBJECT='S_DATASET'` 按授权档案聚合看 PROGRAM/FILENAME/ACTVT；全表搜 `PROGRAM LIKE '%新号'` 是否任何角色有授权；再看角色持有者 `AGR_USERS`、用户生效值 `SUSR_USER_AUTH_FOR_OBJ_GET`。
4. 结论模式：S_DATASET 的 PROGRAM 字段按「生成程序名」精确写法授权（如 `/1CADMC/SAP_LSMW_READ_00000023`），LSMW 对象一旦重新生成拿到新程序号（…00000037），旧授权全部作废；用户另一个带通配 PROGRAM=`*`/FILENAME=`*` 的角色往往只有读权限（ACTVT 33/A6），不含写（34），所以读输入文件可以、写 .lsmw.read/.lsmw.conv 被拒。全系统查无任何角色授权新程序号。

【教训】
- S_DATASET 的 ACTVT 口径：33=读、34=写或删、A6=带过滤读、A7=带过滤写；`OPEN DATASET … FOR OUTPUT` 检查 34（带 FILTER 则 A7），报错即 `OPEN_DATASET_NO_AUTHORITY`。
- LSMW 生成程序号（READ/CONV）不是固定不变的，重新生成对象（改结构/映射/另存等）可能分配新号；把程序号写死在角色授权里迟早失效。长期做法是 PROGRAM 用通配（如 `/1CADMC/SAP_LSMW_*`），或把「重新生成 LSMW 对象后同步更新角色授权」写进操作流程。
- 排查时同时看对象当前的 PROGRAMNUMBER、TRDIR 的最近修改时间、以及 dump 里程序名，三者互相对上才能定案；只看报错文本容易误判为文件权限或路径问题。
- 同角色持有人都可能踩雷（本次另一名同角色用户当天也有一条同错误 dump），报错次数可用 SNAP 按用户+日期统计。
- RFC 读表注意：RFC_READ_TABLE 的 OPTIONS 每行上限约 72 字符，超长会报动态条目解析错误并使连接失效；每次查询用独立连接、长条件改 LIKE + 程序侧过滤。

【复用建议】「OPEN_DATASET_NO_AUTHORITY → SNAP 取程序名和文件名 → LSOATT/LSOFIL 对对象 → TRDIR 看是否刚重新生成 → 查角色 S_DATASET 有没有这个程序号的 34 写授权」五步可直接复用；修复时照旧授权条目样式给新程序号补 33/34/A6/A7，生成参数文件并让用户重登，改前先做快照。


## 2026-12-28 SAP LSMW 批导文件写权限修复：直接补 S_DATASET 授权 + PRGN 重生成 + 清缓冲 + before/after 快照复核（SAP 权限运维经验）

【背景】承接同日「LSMW 重新生成后程序号变化导致 S_DATASET 授权失效」的只读定位，用户确认后在生产系统执行修复：给受影响的授权角色（旧式 AGR_1250/AGR_1251 结构，经由授权档案 profile 生成）追加 3 档 S_DATASET 授权，并让 PRGN 重生成 profile、清用户缓冲、逐项复核。

【做法】
1. 改前全量快照（独立脚本逐表落 JSON）：角色表 AGR_1250/1251/1252/1016/DEFINE/TEXTS/FLAGS/TIME/TIMEC/USERS、profile 表 USR10（不选 3750 长字段）/UST10S/USR12/UST12、每名持有人 UST04、USR02、USRBF2/USRBF3 行数、`SUSR_USER_AUTH_FOR_OBJ_GET` 的 S_DATASET 生效值。
2. 先查空：全系统该授权对象下 `LIKE '%新程序号%'` 0 行、拟用的授权 ID 在角色和派生表里均未占用、当前 max(COUNTER)/max(NODE) 顺延即可。
3. 追加授权照旧档结构 1:1 拷贝：每档 = 1 条 AGR_1250 头（OBJECT=S_DATASET、AUTH=新授权ID、NODE=新号、ATEXT 抄同对象旧行）+ 3 组 AGR_1251 值（ACTVT 33/34/A6/A7 共用一个 new node；FILENAME 一个 node；PROGRAM 一个 node），共 6 行/档；本次 3 档 = 18 行。关键：ACTVT 四个值必须挂在同一个 node 下才是一次授权。
4. `PRGN_GEN_PROFILES_FOR_ROLES`（IT_ROLES 只填 AGR_NAME，IV_USERCOMPARE='X'）生成授权档案 → 派生表自动出来（本例 UST10S/USR12 18→21、UST12 104→122），ET_RETURN 无 E/A 即成功。
5. 清缓冲：`DELETE FROM usrbf2/usrbf3 CLIENT SPECIFIED WHERE mandt = sy-mandt AND bname = 用户`（4 人），再 SELECT COUNT 回读 0；否则用户不重登旧缓冲里仍是旧权限。
6. 改后快照 + 自动对比脚本，判据全过才报成功。

【教训】
- PRGN 重生成会顺带刷新元数据：角色的 CHANGE_DAT/TIM/USR、USR10 的 MOD*/NRAUT（授权条数，18→21 对应 NRAUT 398→464）、USR12 既有行的 MOD* 时间戳全部变成当前操作者和时间——这不是权限变化，对比时要区分「权限字段」和「PRGN 刷新字段」，避免误报回退；真正要保证的是旧行逐字段原样保留。
- 授权档结构：每档 S_DATASET = 6 条值行、4 个 node（头 node + ACTVT node + FILENAME node + PROGRAM node），ACTVT 的 33/34/A6/A7 共享同一 node；照抄同角色旧档的 MODIFIED/NEU（U/O）即可通过派生。
- 生效值 `SUSR_USER_AUTH_FOR_OBJ_GET` 返回的 VALUES 是按授权逐条展开（不去重），判定增量时要用 Counter 差集：本次每名用户恰好 +18 行（ACTVT 各 +3、FILENAME read +2/conv +1、PROGRAM READ 新号 +1/CONV 新号 +2），旧值零减少。
- AIR（RFC_ABAP_INSTALL_AND_RUN）编译失败不会执行任何写入；ABAP 7.40 上 `SELECT a b c FROM tab INTO (x,y,z) WHERE …` 不带 SINGLE 会被当成 SELECT loop 要求 ENDSELECT，务必 SELECT SINGLE。每行 ≤70 字符、不含 @。
- 写生产前先确认自己用的 RFC 账号有跑 AIR 的权限（本例该账号只挂 SAP_ALL 一个 profile 即可）；未动模板角色和其他用户，范围严格点名。

【复用建议】「快照 → 查空 → 照旧档补授权 → PRGN 重生成 → 清缓冲 → 快照 → 自动 diff 判 SAP_CHANGE_VERIFIED」可作为 SAP 角色授权追加的标准收尾流程；回退=按 before 快照删新增 COUNTER 行 → 重跑 PRGN → 清缓冲。

## 2026-12-28 方案简化版配套简化人天消耗计划 xls：双表 + 公式联动，Excel COM 转 .xls（方案交付经验）

【背景】承接同日「Proxmox VE 应用层高可用方案简化版」（桌面 docx+pdf 3 页），用户追加「同时输出 xls 的简化人天消耗计划」：只要人天消耗计划，不求详细文档。

【做法】
1. 口径与简化版方案一致：2 节点 Proxmox VE（本地 ZFS 镜像 + pvesr + QDevice）、HANA 保持物理机 + HANA SR；按 6 阶段 16 项任务拆「平台工程师 / SAP BASIS」两列人天，合计 15.0 人天（平台 11.0 + BASIS 4.0）。
2. 工作簿 2 个 Sheet：「人天计划」= 标题/副标题/范围行 → 表头（冻结 A5、打印标题行 4:4）→ 阶段标题行 → 任务行（序号/工作项/工作内容/两列人天/小计公式 =D+E）→ 阶段小计（SUM 回本阶段任务行）→ 合计（=SUM(各阶段小计行)）；表末说明写清人天口径与不含项。「汇总」= 按角色（人天+占比公式）／按阶段（带周次）／按周分配（4 周，跨表引用人天计划的阶段小计），修改任务人天后自动联动。
3. 版式：横版 A4 fitToWidth=1、页脚页码 &P/&N；openpyxl 只能写 xlsx，再用 Excel COM（DispatchEx("Excel.Application")，Visible=False，DisplayAlerts=False）打开 → CalculateFullRebuild 回读关键单元格 → SaveAs(..., FileFormat=56) 存 .xls → ExportAsFixedFormat(0, pdf) 出预览；fitz 渲染 PNG 逐页目检。
4. 排版细节：阶段标题孤行用 `ws.row_breaks.append(Break(id=阶段标题行-1))` 在阶段四前手动分页（第一页=阶段一~三，第二页=阶段四~六+合计+说明）；工作项列宽需 ≥ 最长中文标题字数×2+3，否则末字被折行；说明行按合并列总宽估算是否换行，避免单字孤行。

【教训】
- openpyxl 写的公式不计算缓存值，需在 Excel COM 里 CalculateFullRebuild 并回读校验数值（本次 D/E/F=11.0/4.0/15.0，按周 4.5/6.0/3.0/1.5）。
- Excel COM FileFormat=56 即 .xls；重开 .xls 确认公式仍保留（=SUM(...)）而非被压成值。
- 简化计划默认不单列项目管理人天（已含在各阶段内），并在说明写明不含项（硬件上架/网络/HANA 层/采购订阅/UPS 机房/现有开发测试环境）。

【复用建议】「简化方案 docx+pdf」+「简化人天计划 xlsx/xls」可作一对交付：口径统一、表格数字全部公式联动、按周分配用跨表引用，用户改任一人天即自动汇总。

## 2026-12-28 服务器需求 xls：需求清单 + 配置核对双表（方案配套表格经验）

【背景】承接同日 Proxmox VE 应用层高可用方案简化版 + 简化人天计划，用户追加「也出个服务器需求xls」（前一轮刚问过「cpu频率知道嘛」——原方案只写机型，未指定 CPU 型号与主频）。

【做法】
1. 口径照完整版 V1.2 第三节「软硬件配置（每台 2288H V3）」原文拆项，不新增承诺；只给需求与核对模板，不编造 CPU 型号/主频/容量数值。
2. Sheet1「服务器需求」：4 列（序号/需求项/需求内容/关键提示确认），分四节——集群节点 10 项（每项一条需求 + 右侧一句关键提示）、配套组件 3 项（QDevice 仲裁、NFS 共享、备份配套）、现有设备 2 项（HANA RH5885H V3 ×2 保持现状、SR650 不纳入）、说明 5 条（明确写「方案未指定具体 CPU 型号与主频；2288H V3 为机型、CPU 为选配 E5-2600 v3/v4 系列，主频随 SKU；常见 SKU 主频示例（非指定配置）…；查询方式 iBMC/BIOS 或 lscpu、dmidecode」）。
3. Sheet2「配置核对」：上半 = 服务器配置登记（设备/PVE 节点 1/2、QDevice、HANA 物理机×2、NFS；列含 CPU 型号/主频/核心数×颗数/内存/磁盘配置/RAID 卡模式/iBMC 地址/核对状态/备注，待填写；HANA 行标「待现场填写/保持现状」）；下半 = 待确认事项 10 项（主机名 IP iBMC、CPU 型号主频、内存、磁盘、网卡、RAID 模式、QDevice、NFS、备份、订阅），右侧留浅黄「确认结果（待填写）」列供打印会签。
4. 版式复用 build_pve_effort_xls.py 的 cell/mcell/est_lines/配色；横版 A4 fitToWidth=1、页脚页码；Excel COM 转 .xls + 导预览 PDF。

【教训】
- openpyxl `Break(id=k)` 是「第 k 行之后分页」（下一行开头），不是「第 k 行之前」；Section 标题行 H 想放到下一页要写 Break(id=H-1)，写成 Break(id=H) 会把标题孤零零留在上一页底部。
- 中文单元格「最后一个句号/单字被折到第二行」靠列宽 + 实测字符宽度（ord>255 计 2）压到剩 1 行；改文本时把「总量→用量」这类等长替换没用，必须真删字。
- 目标文件若被 Word/WPS 占用不要动（桌面上用户改名的简化版 docx 有 ~$ 锁文件，本次输出新文件名避开）；
- 用户问过 CPU 频率但原方案没写——交付服务器需求表时把「方案未指定具体型号/主频」写在需求行与注里，并给出「登记到配置核对表」的落点，比含糊写一个 SKU 更稳。

【复用建议】「需求清单（口径来源逐项）+ 配置核对/待确认登记（留空待填）」两 Sheet 结构适合任何只有机型没有实测配置的售前方案；交付 xls 同时给 xlsx，用 Excel COM 回读两表与 PDF 文本完整性校验（fitz 对比每个非空单元格归一化后是否出现，missing=0 即无截断）。

## 2026-12-28 服务器需求表按用户口径改版：SR650 复用为 QDevice 仲裁主机 + NAS（NFS）

【背景】服务器需求 xls 首版把现有 SR650 写成「开发测试环境，不纳入本次范围」；用户当场拍板「那用SR650来做QDE主机和NAS吧」——复用为第三票仲裁主机与 /sapmnt、/usr/sap/<SID> 的 NFS 服务器，不加入 Proxmox 集群、不纳入 ZFS 复制与 HA。

【做法】
1. 两表同步改口径：Sheet1 二、配套组件 QDevice 行→SR650 部署 corosync-qnetd（不安装 Proxmox、不加入集群、不承载被保护虚拟机；Expected votes = 3）；NFS 行→SR650 兼作 NAS / NFS 服务器导出 /sapmnt、/usr/sap/<SID>；三、现有设备标题改「HANA 保持现状；SR650 复用为配套主机」；说明新增共享依赖提示（SR650 停机 NFS 不可用影响 SAP 应用服务器；若同时一台 PVE 节点故障则集群失去仲裁、无法自动切换）。
2. Sheet2 配置登记 6→5 行（QDevice 与 NFS 合并为 SR650（QDevice + NAS）一行）、待确认事项 10→11 项（新增「SR650 原用途与资源」，网络补 qnetd TCP 5403），注 1–4 同步。
3. 重新跑生成器覆盖同名 xlsx/xls，再全量校验。

【教训】
- 估行函数按标称列宽会低估 10.5pt 字号的实际换行：173 单位 / 88 列宽估 2 行、实际折 3 行，末行「需确认。」被行高裁掉（fitz 全单元格文本比对 missing=1 抓到）→ 需求内容列估行宽度减 4 单位余量；有裁剪风险的行按「标称宽度−4」估。
- 窄列（宽 10–11）放 5 个汉字「待现场填写」会二次折行挤在一起，登记表窄列统一用「待填写」。
- 改需求口径会牵动两张表与说明：配套组件、现有设备、待确认事项、备注条一起改，并写清共享依赖/风险边界；用户只点名服务器需求 xls 时，别顺手改被占用的 docx 或未点名的其他生成器，改完如实说明哪些文件仍是旧口径。

【复用建议】用户中途改架构口径：先改生成器再重生成同名文件，用「fitz 全单元格文本比对 + 逐页 PNG 目检 + Excel COM 回读 .xls」三件套验收；文字比对能抓到肉眼看漏的末行裁切。

## 2026-12-28 定案两节点 + 现有 SR650 QDevice/NAS，四件套同步更新 + 2288H V3 1.2TB SATA 改造评估

【背景】用户先问「为什么不能用 SR650 共用做第三节点」「SR650 改造 Proxmox 节点需求是什么」，最终拍板「那还是两节点+650作为QDEVICE方案吧，2288h旧服务器只有1.2T的sata 是否需要改造」「所以更新一下方案」。此前只改了服务器需求 xls，方案 docx/pdf 与简化人天计划仍写「SR650 不纳入」，本次把 12-28 的四套交付件全部对齐。

【结论口径】
1. 架构锁定：2 台现有华为 2288H V3 组成 Proxmox VE 9.3 集群 + 本地 ZFS mirror + pvesr 异步复制；现有 SR650 只做 QDevice（corosync-qnetd 第三票，Expected votes = 3）与 NAS/NFS（/sapmnt、/usr/sap/<SID>），不安装 Proxmox、不加入集群、不纳入 ZFS 复制/HA。风险边界写明：SR650 停机时 NFS 不可用会影响 SAP 应用服务器；若同一时间一台 PVE 节点故障，集群失去仲裁无法自动切换。HANA 仍在 RH5885H V3×2 物理机 + HANA SR，不虚拟化、不纳入。
2. 现有 1.2TB SATA 评估：先核实每台物理盘数量/类型（HDD 还是 SSD）与 RAID 模式；单盘或硬件 RAID 逻辑卷不能直接给 ZFS，须改成 ≥2 盘 ZFS mirror（RAID 卡设 JBOD/HBA 直通，或加 HBA 卡）；2×600GB 镜像可用仅约 0.6TB 偏紧；建议每节点 2 块企业级 SSD（单块 ≥960GB，稳妥 1.92TB）做 ZFS RAID1（ashift=12）。容量公式：每节点可用容量 ≥ 全部 SAP 应用虚拟机磁盘分配总和 × 1.2（同一份容量要放本机 VM 和对端副本，镜像可用≈单盘容量）。旧盘先备份再重装 Proxmox VE 9.3，旧盘不作生产 VM 存储；不要用 SR650 的 NFS 存 VM 磁盘。硬件改造与旧盘数据迁移不在 15.0 人天内（列为前提/待确认）。

【四件套更新（桌面同名覆盖；旧 12-25 V1.2 四件未动；更新前六件备份在 tmp 目录）】
- 方案 docx + PDF：副标题写 2×华为 2288H V3（现有）| 无共享存储 | Proxmox VE 9.3；新增「现有磁盘与改造」「容量口径」；关键指标表加 仲裁/共享目录 NFS/存储改造；边界 5 条含 SR650 依赖/存储前提/复制≠备份（含 SR650 NFS）/支持边界 SR650 原用途待确认。
- 简化人天计划 xlsx/xls：任务描述补现有盘核实/改造/SSD/容量公式，合计不变 15.0 = 平台 11.0 + BASIS 4.0，按周 4.5/6.0/3.0/1.5；硬件改造不含。
- 服务器需求 xlsx/xls：需求加 1.2TB SATA 核实改造、2×企业 SSD、容量×1.2、旧盘备份重装、不用 SR650 NFS 存 VM 盘；待确认 12 项（新增「1.2TB SATA 改造与旧盘处置」），注 1–5。
- 架构图（build_pve_doc.py）：节点副标题「2288H V3（现有）· ZFS」；橙色框改「现有 SR650：QDevice 第 3 票仲裁（corosync-qnetd）/ 兼作 NAS / NFS：/sapmnt、/usr/sap/<SID>（不加入集群）」，两节点虚线连到该框。

【教训】
- openpyxl 工作表一旦设 fitToHeight=2，手动 Break 分页会被忽略，阶段标题会孤零零留在上一页底部；排版回退 fitToHeight=0，靠手动分页 + 按字数估行高 + 页边距上下 0.4 收进 3 页。
- 桌面 docx 被 WPS 打开（保存态）时生成器报 PermissionError：不要杀 WPS 进程；用 Restart Manager 查占用 PID，再用 WPS COM 只关闭那一篇已保存文档即可重建，其他文档不受影响。
- 架构图卡片副标题加长（ZFS mirror）会溢出卡片并与相邻标签（corosync 心跳）重叠；短标签「ZFS」并在渲染 PNG 上目检。
- 「共享仲裁主机 ≠ 集群节点」的依赖要双向写：SR650 故障时短期只掉仲裁（既有两节点仍可跑、单点故障不再自动切），同时 NFS 不可用影响 SAP 应用服务器；两条都写进边界和待确认。
- 改架构口径要把全部同批交付件（docx/pdf、人天计划、服务器需求、架构图、生成器）一起同步，并在交付说明里点明旧 12-25 V1.2 原件保持不动。

【复用建议】Proxmox 两节点 + QDevice 方案：QDevice 可复用现有服务器并兼作 NFS，但必须标注「不加入集群、不纳入复制/HA、既是仲裁单点也是 NFS 单点」；旧机磁盘先查盘数/类型/RAID 模式再谈 ZFS，容量按「节点可用 ≥ 全部 VM 磁盘×1.2」估算。


## 2026-12-28 改定三节点（退役 SR650，多买两台 2288H：pve3 + 独立 NAS），Proxmox 四件套再同步

【背景】同一天用户先拍板「两节点 + 现有 SR650 作 QDevice/NAS」，随后追问「其实退役 SR650 多买两台 2288H 会不会更好」，最终指令「按 3 节点更新」。结论：两台新购华为 2288H 分别做第 3 个 Proxmox VE 节点（pve3）与独立 NAS/NFS，SR650 退役，架构由「2 节点 + QDevice」改为「3 节点自然多数」。

【结论口径】
1. 架构：现有 2 台 2288H V3（pve1/pve2）+ 新购 2288H ×1（pve3）组成 Proxmox VE 9.3 三节点集群；三节点 3 票自然多数（quorum = 2），任一节点故障仍保有仲裁，无需 QDevice。
2. 新购另一台 2288H 作独立 NAS / NFS（导出 /sapmnt、/usr/sap/<SID>），不加入集群、不纳入 ZFS 复制与 HA；NAS 停机仍会影响 SAP 应用服务器。
3. 存储：每节点本地 ZFS RAID1（mirror，ashift=12）；pvesr 异步复制每台 VM → 一个指定对端节点（共 2 份副本，三节点均衡分布）。容量：每节点 ≥（本地 VM + 本地副本）×1.2，均衡时 ≈ 全部 ×2/3×1.2（保守 ≥ 全部 ×1.2；双对端 3 份 ≥ 全部 ×2.2）；不要用 NAS NFS 存 VM 磁盘。
4. 现有 2288H V3 每台 1.2TB SATA 需核实盘数/类型/RAID 模式，建议改造为 2×企业级 SSD（≥960GB，稳妥 1.92TB）做 ZFS 镜像；旧盘先备份再重装。
5. RTO 1–2 分钟 / RPO 1–5 分钟；新购 pve3 与现有节点可能 CPU 跨代 → 在线热迁移需验证 CPU 兼容性（HA 重启不受影响）；HANA 保持 RH5885H V3 ×2 物理机 + HANA SR 不变；SR650 原数据与开发测试用途确认迁移后退役。

【四件套更新（桌面同名覆盖；旧 12-25 V1.0/V1.1/V1.2 未动；更新前备份在 tmp 目录）】
- 方案 docx + PDF：5 页，副标题「3 × 2288H（现有 2 + 新购 1）｜新购 2288H 独立 NAS｜Proxmox VE 9.3」；摘要/技术要点/关键指标/边界全部改为三节点口径（quorum = 2、无需 QDevice、SR650 退役）。
- 简化人天消耗计划 xlsx/xls：17 项任务 6 阶段，合计 16.5 = 平台工程师 12.5 + SAP BASIS 4.0；按阶段 1.5/4.0/3.5/2.5/3.5/1.5；按周 5.5/6.0/3.5/1.5；新增「新 NAS（2288H）部署与共享目录」、pvesr 每台 VM 指定对端、三节点故障切换测试、在线热迁移含 CPU 兼容性；不含硬件采购/SSD/HBA 改造。
- 服务器需求 xlsx/xls：4 页（2+2）。Sheet1「服务器需求」14 项 = PVE 集群节点 10 项 + 配套组件 2 项（NFS＝新购 2288H 独立 NAS；备份 PBS）+ 现有设备 2 项（HANA 物理机保持；SR650 退役）+ 说明 7 条。Sheet2「配置核对」配置登记 7 行（pve1/pve2/pve3、NAS 新购、SR650 退役、HANA 1/2）+ 待确认事项 13 项 + 注 1–5。
- 架构图（build_pve_doc.py）：三节点 + 独立 NAS 框，去掉 QDevice 框。

【教训】
- 架构第三改（2 节点→2 节点+SR650→3 节点）时，每改一次都要把同批四套交付件与架构图一起改，旧稿保持不动，生成器备份用不同后缀（如 .bak_2node_YYYYMMDD / .bak_pre_layout_YYYYMMDD）避免互相覆盖。
- Excel 估行用「字符单元数 ÷ 列宽」会因英文单词（QDevice、NAS 等）不能断词而低估行数；必须用导出 PDF 做全单元格文本比对（fitz 提取 + missing 计数）兜底，并以逐页 PNG 目检确认。
- 排版超页不要默认缩字号：先查渲染几何（A4 横向可用底限约 570pt，页脚在 576pt 以下独立），再微调页边距（上 0.3 / 下 0.35 英寸）、表头行高（26→24、24→22）、把最长的待确认项与注 4 精简一档，往往就能从 6 页收回 4 页且不裁字。
- 窄列备注（宽 16 的列里写英文词）要按「至少 4 行」预留行高；改了措辞后用 PDF 文本比对确认末行没被裁。

【复用建议】Proxmox 三节点方案的标准口径：3 票自然多数 quorum = 2、无需 QDevice、pvesr 每台 VM 复制到指定对端（2 副本均衡）、本地 ZFS mirror、容量公式 ×1.2、独立 NAS 只放共享目录不存 VM 盘、CPU 跨代热迁移属条件项；交付件验收三件套 = fitz 文本比对 0 缺失 + 逐页 PNG 目检 + Excel COM 重算回读。


## 2026-12-28 SAP 后台作业：用 BAPI_XBP_JOB_HEADER_MODIFY 把被批量置 Z 的周期作业恢复排队

【背景】某 S/4HANA 测试环境曾因装机收尾批量 `UPDATE TBTCO SET STATUS='Z' WHERE STATUS='S'` 留下 249 个 Cancelled 作业。用户圈选其中 3 个 SD 开票周期作业要求恢复运行。只改这 3 个，其余 246 个 Z 不动，同 JOBCOUNT 的其他作业也不动。

【结论口径】
1. 通道：RFC 用户登录后先 BAPI_XMI_LOGON(INTERFACE='XBP', VERSION='3.0')，再逐个 BAPI_XBP_JOB_HEADER_MODIFY：JOBCOUNT/JOBNAME/EXTERNAL_USER_NAME + JOB_HEADER(BP20HEAD) 设 SDLSTRTDT/SDLSTRTTM、PRD*(00/00/001/00/00)、PERIODIC='X'，MASK-STARTCOND='X'；DONT_RELEASE 不传→自动 release，STATUS Z→S；最后 BAPI_XMI_LOGOFF。三个 RETURN 全初始即成功。
2. LASTSTRTDT/LASTSTRTTM 必须留初始（不能设空串，RfcSetChars 对 DATS/TIMS 设 '' 报 rc=22）；留初始才会按新排期再次运行。
3. 排期必须早于目标时刻执行：CHECK_DTTM_1010 把过去 ≤3720s 的排期改成当前时间，更早报 STARTDATE_IN_THE_PAST。
4. RELEASE 写 TBTCS 是按 JOBNAME+JOBCOUNT 删插，同 JOBCOUNT 的其他 JOBNAME 行不受影响。
5. BP_JOB_MODIFY 非 RFC-enabled（rc=5, 410），要用 BAPI_XBP_JOB_HEADER_MODIFY。
6. 验证：HANA 直查 TBTCO/TBTCS/TBTCP/TBTCCNTXT 前后快照逐字段对比；状态计数 Z 249→246、S 117→120；其余 Z 全字段不变；SNAP 当天 0 新增。

【教训】
- 恢复作业前先抓 before 快照（目标行全字段 + 全表状态计数 + Z 列表），改后按快照逐字段 diff，非目标行必须 diff 为空。
- 周期作业的 SDLSTRTDT 改到新日期时 LASTSTRTDT/LASTSTRTTM 要清回初始，否则会被判 LAST_STARTDATE_IN_THE_PAST。
- 变更脚本别用 stdin heredoc 喂 python（3.14 会崩），一律写 .py 文件再执行。

【复用建议】SAP 后台作业"恢复一批被取消的周期作业"标准流程：BAPI_XMI_LOGON → BAPI_XBP_JOB_HEADER_MODIFY(MASK STARTCOND=X, 设 SDLSTRTDT/SDLSTRTTM/PRD*/PERIODIC) → BAPI_XMI_LOGOFF → HANA 复核 TBTCO/TBTCS/TBTCP + SNAP 计数。


## 2026-12-29 客户 HA 文档合集整理：桌面散件移动、归档件复制留原件、md5 校验、清单记录来源

【背景】用户要求「整理所有广药高可用相关文档放在桌面建立一个叫广药高可用实施文档」的文件夹。相关文档散落在桌面顶层（近期 PPT/PDF 交付件）和多个按日期命名的归档目录（文档归档）里。

【做法】
1. 先搜索再判定：按「客户名/高可用/HA/灾备」搜桌面、各归档目录与临时工作目录，逐个预览 docx/xlsx/pptx 内容确认是否属于 HA 范畴；合同报价类单列「05-合同与报价（参考）」并注明属参考资料。
2. 桌面顶层散件用 mv 移入（桌面变干净）；归档目录里的原件用 cp -p 复制，原件保留不动，清单里写明每个文件的归档来源路径。
3. 建一份 `00-文档清单.md`：目录结构树 + 每个文件一行说明（页数/内容要点）+ 归档来源路径。
4. 收尾逐一 md5sum 与原件比对（目录树内文件逐一比对，截图目录做 md5 排序比对），并确认桌面顶层不再有散件。

【教训】
- Git Bash 的 mv 不支持 -p 选项（报 unknown option），用普通 mv；cp 支持 -p。
- 用 python 预览 xlsx 打印含 emoji/警告符号的单元格会触发 GBK UnicodeEncodeError，只是打印问题，不影响读取和整理。

【复用建议】「整理某主题文档成一个文件夹」标准四步：全盘搜候选 → 预览确认相关性与分类 → 桌面件移动、归档件复制并保留原件 → 00-文档清单.md + md5 全量校验。


## 2026-12-29 客户季度巡检报告"输出"：先查历史交付件与归档、按原口径交付不重采数据

【背景】用户说「输出广乘宜昌3季度巡检报告」。该客户季度巡检（3月/6月/10月命名，正文写"本季度"）此前已完成：三季度报告即 2026-11-01~03 采集的《广乘宜昌SAP PRD/DEV/QAS 2026年10月检查报告》，11-23 随桌面 5 天归档被移入 `D:\桌面整理\归档_20261123\`，桌面已无该客户任何文件。

【做法】
1. 先在桌面、归档目录（`D:\桌面整理\归档_YYYYMMDD\`）和 memory 记录里找历史交付件，确认「3季度」对应哪套文件（看封面日期与正文季度措辞），不急着重新登录采集。
2. 交付=把归档原件 `cp -p` 回桌面，保留原文件名（沿用交付月份命名「2026年10月检查报告」，不擅自改名），逐个 md5 与归档原件比对。
3. 回复时给出三份文件名、封面日期、关键结论摘要，并提示若指的是四季度/年底巡检需重新采集；同步记录 local memory + AGENTS 项目文件 + 档案库。

【教训】
- "输出某客户某季度报告" 大概率是找回已交付件，不是重新做；先搜归档再说。
- 归档清单 `archive_manifest_YYYYMMDD.json` 里有原始路径和 mtime，可快速确认文件来源与归档时间。
- 季度巡检交付命名沿用客户既有口径（该客户按交付月「X月检查报告」且封面日期写季度末），不要按口头说法改名。

【补记 2026-12-29】用户反馈「不需要细分目录都放在一个文件夹就可以了」：文档合集最终改为平铺单目录（所有文件放根目录、删除空子目录），不要再预设分类子目录，除非用户明确要求分层。

## 2026-12-29 用既有切换记录编制「主备切换测试报告」：先判资料够不够，100% 只算已实测用例，数据一致性用基线比对说话

【背景】用户要求：看之前新 PRD（HANA 主备 + Pacemaker/SAPHANA 集群）切换记录够不够做切换测试报告，报告里要主节点切换成功率 100%、说明切换过程中数据一致性和完整性、结论验证通过。

【做法】
1. **先回答"够不够"再动笔**：把记录按"实测过的场景"与"没测过的场景"分开。已实测＝计划内主备接管、自动重注册、VIP 漂移连通；没实测＝物理断电/STONITH 实际隔离、网络分区或单心跳环断链、双主保护窗口数据比对、第三站点接管、上线后生产态再切换、PITR。报告第 7 章把 6 项未覆盖逐条列成"待补测"，避免把没测过的东西写成已通过。
2. **100% 的口径要能逐条对上证据**：只统计测试用例——接管 3/3 + 自动重注册 3/3 + VIP 1/1 = 7/7 = 100%。期间一次非计划事件（整机重启触发 token 超时 → 隔离 → 备库提升；根因是人工操作与集群资源管理争抢 + 注册命令误填站点名而不是对端主机名）单独用一节如实披露，**不计入成功率**；并写明当时 VIP 中断约 3 分 51 秒、RPO=0，如果应用直连旧主地址不走 VIP 会有一个约 29 秒的潜在丢写窗口。
3. **数据一致性/完整性要落到可核对的数字**：复制机制层用 sync+logreplay 说明 RPO=0；迁移切换用基线对齐报告的 18 项全一致差异 0、13 张关键表行数、备份文件大小+md5+hdbbackupdiag 三重校验、RECOVER 用时约 21 分钟、切换后应用实例全 GREEN、次日只读复核（服务/复制/主节点/VIP/应用连通/登录用户数）。旁证放迁移演练（端到端 4 小时 01 分 55 秒）。
4. **统计口径、结论与边界写在同一份报告里**：结论"验证通过"后紧跟"适用范围与边界"；第 1 章单独写记录来源与统计口径，避免读者把未覆盖项当成已通过。

【经验/教训】
- 报告里的"100%"必须限定为"已执行测试用例 7/7"，非测试事件另节披露；这比模糊的"切换全部成功"更经得起追问。
- 计划内切换的 VIP 中断时间、潜在丢写窗口（应用不走 VIP 时）要在正文写明，不能只写"RPO=0"。
- 文档校验流水线可复用：python-docx 生成 → Word COM 更新目录/域并导出 PDF → PyMuPDF 逐 span 查左右/底部溢出、重叠、页脚、目录页码与书签一致性、口令模式扫描（PDF 文本 + docx 各 XML 部件）。
- 本机 `Word.Application` ProgID 可能被 WPS 接管（导出 PDF 创建者显示 WPS），但目录/书签/分页仍正确，别误判导出失败。
- 目录/项目文件夹被其他会话按用户要求扁平化为单目录时，报告应随之放到根目录并同步修改附录里的路径，不要重建子目录。

【复用建议】"从历史记录出测试/验收报告"四步：①列出记录索引并判定够不够、缺什么；②按测试用例给成功率和口径，非测试事件另列且不计分；③一致性与完整性用机制 + 基线比对数字 + 迁移后复核三层；④未覆盖项单列一章。

## 2026-12-29 巡检报告「要实际数据」：归档复制件被拒后实时重采；登录被拒 1-2 次就停

【背景】用户要「输出某客户 3 季度巡检报告」，先按经验把归档里的 Q3 三份报告复制回桌面，被用户否掉：「你连不到客户环境嘛？为何不更新实际数据」。改为实时登录重采，产出 PRD、QAS 两份 12 月报告（日期写当天），DEV 因登录被拒未刷新。

【做法】
1. 用本月模板原位改造：python-docx 按段落精确匹配替换文字、按标题 Paragraph 对象锚点 addnext 插入新截图（不要用段落下标，插一张就错位）；完成后校验：段落数/图片数、每张图的 r:embed→blob md5 与源 PNG 逐一对应且落在预期标题之后、旧日期/旧数值残留为 0。
2. 三个系统并行核对：能连上的立刻采（PRD 22 图、QAS 20 图），不能连的如实报缺，不拿归档件冒充。
3. GUI 多会话安全：本机同时挂着用户其他会话（含别的客户生产会话）时，绝不能 taskkill saplogon；只通过 sapshcut 新开目标 SID 连接并按 SystemName 过滤采集。
4. 登录被拒处置：sapshcut 带 -pw 被服务端拒时，会话会停在 client 000 登录屏并保留「名字.口令不正确」提示；COM 补填同样被拒。最多试 1-2 次即停，防账号锁定，把「哪个系统连不上+报错原文+需要用户确认/重置密码」写进交付说明。

【经验/教训】
- 「输出报告」先问一句是不是要实时数据（或直接按「连得上吗？要更新实际数据」默认）；归档模板只作格式底板，截图与数值必须当天实采。
- 截图/文字替换用锚点对象 + 逐项校验（md5 映射、残留扫描），比人工目检可靠。
- 多客户会话共处一个 SAP GUI 进程时，任何重启/杀进程操作都要先查会话列表。

【复用建议】巡检批量出报告流水线：先探活会话 → 缺哪个用 sapshcut 新开 → 采图到月份目录 → 读图取数 → 模板重建 → 自动校验 → 写 worklog/索引。


## 2026-12-31 SAP HANA HA 双机 + 应用三台「换内存窗口」全部关机：先挂维护模式 → 停应用 → 停 HANA（先备后主）→ 逐台 poweroff

【背景】客户新 PRD 环境（S/4HANA 应用三台 + HANA 主备双机，Pacemaker/SAPHANA 集群 + 浮动 VIP，HANA 实例与租户各一）进入硬件换内存窗口，要求「HA 挂起并全部关机」。范围只限该套新 PRD（双机 + 三台应用），同网段其它租户/系统一律不动。

【做法】
1. 先只读基线：集群主备角色与 VIP 归属、HANA 进程全绿、各应用实例与进程、端口；顺带发现一台应用节点的 PAS 实例其实自更早一次主机重启起就是 GRAY/Stopped（只有 sapstartsrv 在），确认后不「补停」，随主机一起关并在交付里写明恢复时要一并拉起。
2. 挂 HA：在主节点 `crm configure property maintenance-mode=true`（或 `crm property set maintenance-mode=true`），回读 crm_mon 确认 `*** Resource management is DISABLED ***`、资源标 `(maintenance)`。维护模式写进 CIB，重启后仍然生效。
3. 停应用层：先停 ASCS 的 ERS/ASCS 实例（sapcontrol -nr 11 / 01 -function Stop），再停各 PAS 的 D00（-nr 00）；每次 Stop 是异步的，轮询到 GRAY/Stopped 并确认 3200/3300/8000 端口无监听。
4. 停 HANA：先备节点后主节点，`su - <sid>adm -s /bin/bash -c 'sapcontrol -nr 00 -function Stop'`，轮询到 GRAY/Stopped、确认 hdb 进程为 0、SQL 端口无监听。此时集群维护模式仍开，不要关。
5. 关机：HANA 双机 `sync; systemctl poweroff --no-block`，再关三台应用；等主机掉线（VIP 通常随主节点一起消失）。
6. 终验：逐 IP ping 全不通 + 22 端口连接超时，记录时间戳。全程记录 SHA/时间线/每步回显，落盘证据目录。

【教训】
- 维护模式是持久化到 CIB 的，重启后不会自动解除；恢复时必须显式 `crm configure property maintenance-mode=false`，否则节点起来也不管理资源、VIP 不会飘。
- HANA 在集群里通常是 `Autostart=0`（由集群 RA 拉起），关机后开机不会自启，恢复要走「先起 HANA/SR → 集群收敛 → 关维护模式 → VIP → 起应用」的顺序。
- 停机前一定要逐台核对应用实例实际状态：曾有一台 PAS 其实早已 GRAY，直接「停」会误报失败或漏报，要在报告里单独提醒恢复时把它一起启动。
- 中文 Windows 控制台打印带 `−`、emoji 的文本会 GBK 报错，输出加 `PYTHONUTF8=1` 只是显示问题，不影响执行。
- 关机前最后一步 `sync` 再 `poweroff --no-block`；ping 刚掉线的那一秒可能仍有回包，属正常收尾延迟，等十几秒再看。

【复用建议】「HA 环境整机关机/换硬件窗口」标准顺序：只读基线（含发现已停实例）→ 挂维护模式并回读 → 停应用（ERS/ASCS → PAS）→ 停 HANA（备 → 主）→ 主机 poweroff → ping/端口终验。恢复按相反顺序并记得关维护模式；恢复前先确认 HANA 不自启的配置。文档里写清「恢复时必须做」的 3-4 条清单（关维护模式、先起 HANA、拉起早已停的实例）。


## 2026-12-31 SAP 传输请求跨 DEV→QAS→PRD 全链：传输目录不共享时的可靠做法与三个坑

【背景】客户 SAP 三系统（DEV→QAS→PRD，同一传输域）的 /usr/sap/trans 不是共享目录，QAS/PRD 也没有可直接用的 OS 通道，只能经 RFC（ABAP 远程安装并运行）操作文件系统。口述收到一个已释放的传输请求（新事务码 + 对应报表程序，请求内含 1 任务 CORR、2 对象、0 表键），要求一路导到 PRD。先做变更前后表行数快照，导完逐表核对：E070/E07T/E071/E071K、TADIR、TSTC/TSTCT、TRDIR、REPOSRC。

【做法】
1. DEV 取请求文件：K<号>.DEV（cofile，几百字节）与 R<号>.DEV（数据，几十 KB），记录字节数与 md5。
2. 桥接到下一系统：把二进制转成大写十六进制文本，经 RFC 写的 ABAP 程序（OPEN DATASET ... IN BINARY MODE，X = H 转二进制）分块落盘到对方 data 目录，回读十六进制比对 md5，两系统一致才算写入成功。
3. QAS：在 QAS 上 addtobuffer + SETTRANSFERRED（因文件是手工落地，SETTRANSFERRED 把状态标成已传输），再用 TMS_MGR_IMPORT_TR_REQUEST 先试装（IV_TEST_IMPORT='X'）看到 TP 0000，再真装（留空），看 R3trans finished (0000)。
4. QAS→PRD 同法再做一遍；PRD 侧 SETTRANSFERRED 用 TRINT_TP_INTERFACE，维护缓冲用 TMS_TP_MAINTAIN_BUFFER（ADDTOBUFFER）。
5. 终验：三系统 E071/E071K 条数与任务释放状态逐行比对；对象级核对；PRD 用 READ REPORT 读回程序源码（行数/字符数）证明活动源码已生效；前后快照只允许出现恰好预期的增量。

【教训】
- 试装 TP 0000 不代表缓冲里有这个请求：PRD 上试装 0000 后首次真装仍报 TP 0152「缓冲里找不到该请求」，必须先 ADDTOBUFFER 再真装；ADDTOBUFFER 的 WARN 0116（CLIENT ignored）是无害提示。QAS 上因为先前 addtobuffer 过才一次通过。
- 传输日志文件名会随日期递进（ALOG<nnnn>.QAS/.PRD），当天别猜号码，直接列 /usr/sap/trans/log 目录找最新；另外某系统的「取日志」函数返回的文件名可能其实是对端系统名，以本机实际目录为准。数据文件导入后的 DEVA 日志不一定留在 log 目录，不能据此判失败。
- RFC 跑的 ABAP 小程序有语法子集限制：SELECT COUNT(*) 带 WHERE 会被拒（Use of Open SQL additions），改用 READ REPORT ... INTO 内表逐行统计长度；绝对不能用 REPOSRC 直查代替。
- 请求里没带的旧对象不要顺手处理：DEV 里可能存在同族旧事务码的 TADIR 条目但从未随请求走出 DEV，QAS/PRD 查无此码属正常。
- 传输请求不涉及权限表/用户，不需要清缓冲；但涉及新事务码时，业务/测试人员要重新登录或换事务才能看到。

【复用建议】非共享传输目录的三系统导入固定流程：DEV 取 K/R+md5 → 十六进制经 RFC 写对端并回读校验 → addtobuffer + SETTRANSFERRED → 试装 P 看 TP 0000 → 真装 I 看 TP 0000 与本机日志 I 0000 → 逐表/逐对象终验 + 前后快照比对。任何一步出现 0152 先想到缓冲，不要重复真装。
