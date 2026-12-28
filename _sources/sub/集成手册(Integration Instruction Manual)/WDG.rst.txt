===================
WDG
===================

1 术语与简写 (Terms and Abbreviations)
============================================================================

1.1 术语 (Terms)
----------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - 受监督实体(Supervised Entity)
      - Supervised Entity，受WdgM监督的软件单元（SWC、Runnable或BSW模块），由检查点集合构成(Supervised Entity, a software unit supervised by WdgM (SWC, Runnable, or BSW module), composed of a set of checkpoints)
    * - 检查点(Checkpoint)
      - Checkpoint，受监督实体代码中的监督点，执行到该点时调用WdgM_CheckpointReached上报(Checkpoint, a supervision point in the code of a supervised entity; when execution reaches this point, WdgM_CheckpointReached is called to report it)
    * - 存活监督(Alive Supervision)
      - Alive Supervision，统计监督参考周期内检查点到达次数，与期望次数比对，监督周期型任务是否按频度执行(Alive Supervision, counts the number of checkpoint arrivals within a supervision reference cycle and compares it with the expected count to supervise whether a periodic task executes at the required frequency)
    * - 截止时间监督(Deadline Supervision)
      - Deadline Supervision，统计两个检查点（起始/结束）之间的执行时间，与配置的最小/最大时限比对(Deadline Supervision, measures the execution time between two checkpoints (start/end) and compares it with the configured minimum/maximum deadline)
    * - 逻辑监督(Logical Supervision)
      - Logical Supervision，监督检查点的执行顺序是否与配置的程序流图一致，分内部图（实体内）与外部图（跨实体）(Logical Supervision, checks whether the execution order of checkpoints is consistent with the configured program flow graph, divided into internal graphs (within an entity) and external graphs (across entities))
    * - 本地监督状态(Local Supervision Status)
      - Local Supervision Status，单个受监督实体的监督结果状态，分OK/FAILED/EXPIRED/DEACTIVATED(Local Supervision Status, the supervision result status of a single supervised entity, categorized as OK/FAILED/EXPIRED/DEACTIVATED)
    * - 全局监督状态(Global Supervision Status)
      - Global Supervision Status，所有受监督实体本地状态的汇总结果，决定是否继续喂狗(Global Supervision Status, the aggregated result of the local statuses of all supervised entities, determining whether to continue feeding the watchdog)
    * - 触发条件(Trigger Condition)
      - Trigger Condition，WdgM通过WdgIf_SetTriggerCondition下发的喂狗许可时间(毫秒)，驱动换算为内部计数，计数耗尽后停止喂狗，硬件看门狗超时复位(Trigger Condition, the watchdog feeding permission time (in milliseconds) issued by WdgM via WdgIf_SetTriggerCondition; the driver converts it into an internal counter, and when the counter is exhausted, watchdog feeding stops and the hardware watchdog resets on timeout)

1.2 简写 (Abbreviations)
--------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - WdgM
      - Watchdog Manager
      - 看门狗管理模块，实现监督策略与喂狗决策(Watchdog Manager module, implements supervision strategies and watchdog feeding decisions)
    * - WdgIf
      - Watchdog Interface
      - 看门狗接口模块，抽象多路看门狗设备(Watchdog Interface module, abstracts multiple watchdog devices)
    * - Wdg
      - Watchdog Driver
      - 看门狗驱动模块，直接操作硬件看门狗(Watchdog Driver module, directly operates the hardware watchdog)
    * - SE
      - Supervised Entity
      - 受监督实体(Supervised entity)
    * - CP
      - Checkpoint
      - 检查点(Checkpoint)
    * - GPT
      - General Purpose Timer
      - 通用定时器模块，提供喂狗触发源与截止时间监督时间基准(General Purpose Timer module, provides the watchdog feeding trigger source and the time base for deadline supervision)
    * - DEM
      - Diagnostic Event Manager
      - 诊断事件管理模块，记录WdgM上报的监督失效事件(Diagnostic Event Manager module, records supervision failure events reported by WdgM)
    * - BSWM
      - Basic Software Mode Manager
      - 基础软件模式管理模块，处理WdgM全局模式联动(Basic Software Mode Manager module, handles WdgM global mode coordination)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行 WdgM 看门狗管理协议栈集成，涵盖前置模块配置、WdgM监督配置、测试代码集成、状态机排查及常见问题调试。由于各项目的需求不同，集成示例不会针对特定的商业项目做详细讲解。

This integration manual is used to guide customers in integrating the WdgM watchdog management protocol stack, covering prerequisite module configuration, WdgM supervision configuration, test code integration, state machine troubleshooting, and common problem debugging. Since the requirements of each project differ, the integration examples do not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能。

This section introduces the functions of each protocol stack module.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - WdgM
      - 看门狗管理核心层，实现存活监督、截止时间监督、逻辑监督三种监督机制，汇总本地/全局监督状态，决策喂狗与复位。(The core watchdog management layer implements three supervision mechanisms: alive supervision, deadline supervision, and logical supervision. It aggregates local/global supervision statuses and decides on watchdog feeding and reset.)
    * - WdgIf
      - 看门狗接口层，统一抽象内部/外部看门狗设备，提供模式设置与触发条件设置接口。(The watchdog interface layer uniformly abstracts internal/external watchdog devices and provides interfaces for mode setting and trigger condition setting.)
    * - Wdg
      - 看门狗驱动层，操作硬件看门狗寄存器，实现模式切换、喂狗与触发条件计数管理。(The watchdog driver layer operates hardware watchdog registers and implements mode switching, watchdog feeding, and trigger condition counter management.)
    * - Gpt
      - 提供喂狗周期触发源（通知函数调用Wdg喂狗接口）及截止时间监督所需的时间基准。(Provides the periodic watchdog feeding trigger source (the notification function calls the Wdg feeding interface) and the time base required for deadline supervision.)

2.3 集成介绍 (Introduction to Integration)
------------------------------------------------------------------------------------

集成WdgM协议栈有 3 个关键步骤：

There are three key steps to integrate the WdgM protocol stack:


1.在 BSW 工具中配置 WdgIf 及 WdgM 受监督实体、检查点与监督参数；

1.Configure WdgIf and WdgM supervised entities, checkpoints, and supervision parameters in the BSW tool;

2.同步 RTE 与 OS，配置 WdgM_MainFunction 调度任务，生成配置代码；

2.Synchronize RTE and OS, configure the WdgM_MainFunction scheduling task, and generate configuration code;

3.在受监督代码中插入检查点调用，编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

3.Insert checkpoint calls in the supervised code, and compile the BSW basic software, SWC application software, and configuration code to generate an executable file.


3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

WdgM 协议栈的集成以 BSW 工具配置为主：WdgIf 提供喂狗硬件通路，WdgM 模块定义受监督实体、检查点与监督策略，OS 提供周期调度与时间基准，Dem/BswM 提供失效事件记录与模式联动。应用侧可选地在 SWC 工具中通过 WdgM 服务接口声明服务端口，由 RTE 生成检查点访问接口。具体流程参见 4.2 ～ 4.6 章节。

The integration of the WdgM protocol stack is mainly based on BSW tool configuration: WdgIf provides the hardware path for watchdog feeding, the WdgM module defines supervised entities, checkpoints, and supervision strategies, the OS provides periodic scheduling and a time base, and Dem/BswM provide failure event recording and mode coordination. On the application side, service ports can optionally be declared through the WdgM service interface in the SWC tool, and RTE generates checkpoint access interfaces. For the specific flow, refer to sections 4.2 to 4.6.


3.2 WdgIf配置 (WdgIf Configuration)
----------------------------------------------------------------------

在 WdgIfInternalDevice 中配置设备索引 Device Index，并通过 SetMode Function、TriggerCondition Function 映射对应 Wdg 驱动的服务函数，Driver Ref 引用驱动实例。多路看门狗（内部+外部）场景需逐一配置设备索引，供 WdgMTrigger 引用。

Configure the device index (Device Index) in WdgIfInternalDevice, map the corresponding Wdg driver service functions through SetMode Function and TriggerCondition Function, and reference the driver instance through Driver Ref. In a multi-watchdog (internal + external) scenario, configure each device index individually for reference by WdgMTrigger.


WdgIfInternalDevice配置如下图：

The WdgIfInternalDevice configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw003.png
    :align: center


3.3 协议栈WdgM配置 (Protocol Stack WdgM Configuration)
------------------------------------------------------------------------------------------------------------

3.3.1 通用配置(WdgMGeneral) (General Configuration (WdgMGeneral))
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMDevErrorDetect
      - 开发错误检测开关，调试阶段建议开启(Development error detection switch; recommended to be enabled during debugging)
    * - WdgMOffModeEnabled
      - OFF模式使能，需支持刷写/休眠停狗时必须开启(OFF mode enable; must be enabled when support for stopping the watchdog during flashing/sleep is required)
    * - WdgMVersionInfoApi
      - 版本信息API开关，本工程关闭(Version information API switch; disabled in this project)
    * - WdgMSwClusterSupport
      - 开关集群（跨核开关组）支持，本工程关闭(Switch cluster (cross-core switch group) support; disabled in this project)
    * - WdgMImmediateReset
      - 全局EXPIRED后是否立即复位；false时延迟WdgMExpiredSupervisionCycleTol个监督周期(Whether to reset immediately after a global EXPIRED; when false, delay by WdgMExpiredSupervisionCycleTol supervision cycles)
    * - WdgMEnableTimeoutDetection
      - 截止时间监督超时检测开关；关闭时起始检查点后缺失结束检查点不判违规，仅评估实际到达的结束检查点(Deadline supervision timeout detection switch; when disabled, a missing end checkpoint after the start checkpoint is not considered a violation, and only the actually reached end checkpoints are evaluated)

WdgMGeneral配置界面如下图：

The WdgMGeneral configuration interface is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw004.png
    :align: center

受监督实体与检查点同样在 WdgMGeneral 下配置：WdgMSupervisedEntity 定义实体（WdgMSupervisedEntityId），其下配置若干 WdgMCheckpoint（WdgMCheckpointId）。检查点 ID 在实体内唯一，应用代码通过 SE ID + CP ID 调用 WdgM_CheckpointReached 上报。实体参数还包括：WdgMInternalTransitionId、WdgMOSCounter（关联时间基准）、WdgMInternalCheckpointInitialRef/FinalRef（内部图初始/结束检查点）、WdgMMainFunctionRef（关联主函数）。

Supervised entities and checkpoints are also configured under WdgMGeneral: WdgMSupervisedEntity defines an entity (WdgMSupervisedEntityId), under which several WdgMCheckpoints (WdgMCheckpointId) are configured. The checkpoint ID is unique within the entity, and the application code reports through WdgM_CheckpointReached using SE ID + CP ID. Entity parameters also include: WdgMInternalTransitionId, WdgMOSCounter (associated time base), WdgMInternalCheckpointInitialRef/FinalRef (initial/final checkpoints of the internal graph), and WdgMMainFunctionRef (associated main function).


受监督实体参数配置如下图：

The supervised entity parameter configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw006.png
    :align: center


3.3.2 模式配置(WdgMConfigSet) (Mode Configuration (WdgMConfigSet))
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

WdgMConfigSet 下配置若干 WdgMMode，并通过 WdgMInitialMode 指定初始模式。每个 WdgMMode 定义该模式下的监督策略与喂狗通路，包含模式级参数、WdgMLocalStatusParams、WdgMTrigger、WdgMMainFunctionModeProps 及三种监督机制，分别见 4.3.2.1 与 4.3.2.2。

Several WdgMModes are configured under WdgMConfigSet, and the initial mode is specified through WdgMInitialMode. Each WdgMMode defines the supervision strategy and watchdog feeding path for that mode, including mode-level parameters, WdgMLocalStatusParams, WdgMTrigger, WdgMMainFunctionModeProps, and three supervision mechanisms, as described in 4.3.2.1 and 4.3.2.2 respectively.


3.3.2.1 模式参数、WdgMLocalStatusParams、WdgMTrigger与WdgMMainFunctionModeProps (Mode Parameters, WdgMLocalStatusParams, WdgMTrigger, and WdgMMainFunctionModeProps)
****************************************************************************************************************************************************************************************************************************************************************************************************************************************

3.3.2.1.1 模式参数 (Mode Parameters)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMModeId
      - 模式编号，WdgM_SetMode按该编号寻址(Mode number, addressed by WdgM_SetMode according to this number)
    * - WdgMExpiredSupervisionCycleTol
      - 全局EXPIRED后容忍的监督周期数，期间保存失效快照，超时后停止喂狗触发复位(Number of supervision cycles tolerated after a global EXPIRED; during this period, a failure snapshot is saved, and after timeout, watchdog feeding stops and a reset is triggered)

模式参数页配置如下图：

The mode parameter page configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/mode_param.png
    :align: center


3.3.2.1.2 WdgMLocalStatusParams
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

逐SE关联，每个容器包含一个受监督实体引用与WdgMFailedAliveSupervisionRefCycleTol：存活监督失效的容忍参考周期数，超过后本地状态由FAILED进入EXPIRED。

Associated per SE, each container contains a reference to a supervised entity and WdgMFailedAliveSupervisionRefCycleTol: the tolerated number of reference cycles for an alive supervision failure, beyond which the local status changes from FAILED to EXPIRED.


.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMLocalStatusSupervisedEntityRef
      - 关联本模式下参与状态评估的SE(References the SE participating in status evaluation in this mode)
    * - WdgMFailedAliveSupervisionRefCycleTol
      - 存活监督失效容忍参考周期数，工程实例为0(Tolerated reference cycles for an alive supervision failure; 0 in the project example)

WdgMLocalStatusParams页配置如下图：

The WdgMLocalStatusParams page configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/mode_localstatus.png
    :align: center


3.3.2.1.3 WdgMTrigger
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMTriggerWatchdogRef
      - 引用WdgMWatchdog（最终引用WdgIfDevice），建立本模式到看门狗设备的通路(References WdgMWatchdog (ultimately referencing WdgIfDevice) to establish the path from this mode to the watchdog device)
    * - WdgMWatchdogMode
      - 本模式对应的WdgIf模式（WDGIF_OFF_MODE/SLOW_MODE/FAST_MODE）(The WdgIf mode corresponding to this mode (WDGIF_OFF_MODE/SLOW_MODE/FAST_MODE))
    * - WdgMTriggerConditionValue
      - 触发条件时间，单位毫秒；驱动按模式刷新周期换算为喂狗计数，全局EXPIRED后停止更新，计数耗尽即停喂。工程实例配5000，约5s后复位(Trigger condition time in milliseconds; the driver converts it into a watchdog feeding count according to the mode refresh period, stops updating after a global EXPIRED, and stops feeding when the count is exhausted. The project example is configured as 5000, resulting in a reset after about 5 s)

WdgMTrigger页配置如下图：

The WdgMTrigger page configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/mode_trigger.png
    :align: center


3.3.2.1.4 WdgMMainFunctionModeProps
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMMainFunctionModePropsMainFunctionRef
      - 关联本模式对应的WdgM_MainFunction(References the WdgM_MainFunction corresponding to this mode)
    * - WdgMMainFunctionModePropsTimePeriod
      - 模式属性周期，须等于WdgM_MainFunction调度周期，工程实例0.01s(Mode property period, which must equal the WdgM_MainFunction scheduling period; 0.01 s in the project example)

WdgMMainFunctionModeProps页配置如下图：

The WdgMMainFunctionModeProps page configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/mode_props.png
    :align: center


3.3.2.2 三种监督机制配置 (Configuration of Three Supervision Mechanisms)
************************************************************************************************************************************************

3.3.2.2.1 存活监督(WdgMAliveSupervision) (Alive Supervision (WdgMAliveSupervision))
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMAliveSupervisionCheckpointRef
      - 受监督的检查点引用(Reference to the supervised checkpoint)
    * - WdgMSupervisionReferenceCycle
      - 监督参考周期，为监督周期的整数倍(Supervision reference cycle, an integer multiple of the supervision cycle)
    * - WdgMExpectedAliveIndications
      - 参考周期内期望的检查点到达次数，须与受监督任务实际周期匹配(Expected number of checkpoint arrivals within the reference cycle, which must match the actual period of the supervised task)
    * - WdgMMinMargin / WdgMMaxMargin
      - 期望次数的下/上偏差容忍，须覆盖任务调度抖动(Lower/upper deviation tolerance of the expected count, which must cover task scheduling jitter)

存活监督配置如下图：

The alive supervision configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw007.png
    :align: center


3.3.2.2.2 截止时间监督(WdgMDeadlineSupervision) (Deadline Supervision (WdgMDeadlineSupervision))
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1

    * - 配置项(Configuration Item)
      - 说明(Description)
    * - WdgMDeadlineStartRef / WdgMDeadlineStopRef
      - 计时起始/结束检查点引用(References to the start/end checkpoints for timing)
    * - WdgMDeadlineMin / WdgMDeadlineMax
      - 两检查点间允许的最小/最大执行时间(秒)，单位换算依赖OS Counter分辨率(Minimum/maximum allowed execution time (seconds) between the two checkpoints; unit conversion depends on the OS Counter resolution)

截止时间监督配置如下图：

The deadline supervision configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw008.png
    :align: center


3.3.2.2.3 逻辑监督(内部图 WdgMInternalTransition / 外部图 WdgMExternalLogicalSupervision) (Logical Supervision (Internal graph WdgMInternalTransition / External graph WdgMExternalLogicalSupervision))
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

内部图：在实体内配置 WdgMInternalTransition（源检查点→目标检查点）及初始/结束检查点引用，监督实体内程序执行顺序。外部图：配置 WdgMExternalTransition 跨实体引用（源SE+CP→目标SE+CP），用于跨实体、跨核的程序流监督，需使能多核支持。

Internal graph: configure WdgMInternalTransition (source checkpoint → target checkpoint) and the initial/final checkpoint references within an entity to supervise the program execution order inside the entity. External graph: configure WdgMExternalTransition cross-entity references (source SE+CP → target SE+CP) for cross-entity and cross-core program flow supervision, which requires enabling multi-core support.


逻辑监督配置如下图：

The logical supervision configuration is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw009.png
    :align: center


3.3.3 模式切换与BswM联动 (Mode Switching and BswM Coordination)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

启动、休眠、刷写等阶段无需监督时，通过 WdgM_SetMode 切换至停用对应SE的模式或WDGM_MODE_OFF；WdgM全局状态变化经RTE模式端口上报BswM，由BswM规则触发延时关闭、故障灯等联动动作。

When supervision is not required during startup, sleep, flashing, and other phases, switch to a mode that deactivates the corresponding SE or to WDGM_MODE_OFF via WdgM_SetMode. WdgM global status changes are reported to BswM through the RTE mode port, and BswM rules trigger coordinated actions such as delayed shutdown and warning lamp activation.


3.4 RTE/OS配置 (RTE/OS Configuration)
--------------------------------------------------------------------------

在 OS 中配置周期任务调度 WdgM_MainFunction，任务周期须等于 WdgMMainFunctionModePropsTimePeriod（常用10ms任务）；受监督应用Runnable所在任务的周期须与存活监督期望次数匹配。应用SWC若使用WdgM服务接口，在Rte Editor中完成端口映射后同步Rte-Os。

Configure a periodic task in the OS to schedule WdgM_MainFunction; the task period must equal WdgMMainFunctionModePropsTimePeriod (a 10 ms task is commonly used), and the period of the task hosting the supervised application Runnable must match the expected count of alive supervision. If the application SWC uses the WdgM service interface, complete the port mapping in the Rte Editor and then synchronize Rte-Os.


本工程实际由10ms BSW任务调度WdgApp_10msMainFunction，WdgM_MainFunction在其内部按控制字条件调用。

In this project, WdgApp_10msMainFunction is actually scheduled by a 10 ms BSW task, and WdgM_MainFunction is called inside it according to the control word condition.


3.5 配置代码生成 (Configuration Code Generation)
------------------------------------------------------------------------------------------------

在 Autosar Explorer 中展开 BSW_Builder，选择 WDG 节点，单击右键弹出 Validate All 和 Generate All 菜单。左键单击 Validate All 对各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。校验通过后左键单击 Generate All 生成配置文件（WdgM_Cfg.c/h、WdgM_PBcfg.c等）。

In Autosar Explorer, expand BSW_Builder, select the WDG node, and right-click to bring up the Validate All and Generate All menus. Left-click Validate All to validate each configuration option; if no error message is displayed, the validation passes. If there are error messages, modify the configuration according to the prompts. After validation passes, left-click Generate All to generate configuration files (WdgM_Cfg.c/h, WdgM_PBcfg.c, etc.).

Validate/Generate菜单如下图：

The Validate/Generate menu is shown in the figure below:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/WDG/bsw011.png
    :align: center


3.6 工程配置实例 (Project Configuration Example)
------------------------------------------------------------------------------------------------

本节配置监督周期10ms，WdgApp_10msMainFunction由10ms BSW任务调度。

This section configures a supervision cycle of 10 ms, with WdgApp_10msMainFunction scheduled by a 10 ms BSW task.


3.6.1 受监督实体与检查点 (Supervised Entities and Checkpoints)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 实体(Entity)
      - 检查点(Checkpoint)
      - 用途(Purpose)
    * - SE0（Id=0，OS Counter为SystemTimer_Core_0）(SE0 (Id=0, OS Counter is SystemTimer_Core_0))
      - CP0
      - 存活监督点，兼内部图INIT(Alive supervision point, also the internal graph INIT)
    * - /
      - CP1
      - 截止时间监督START，兼内部图FINAL(Deadline supervision START, also the internal graph FINAL)
    * - /
      - CP2
      - 截止时间监督STOP，兼外部图INIT(Deadline supervision STOP, also the external graph INIT)
    * - SE1（Id=1）(SE1 (Id=1))
      - CP0
      - 外部图FINAL(External graph FINAL)

3.6.2 模式参数 (Mode Parameters)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 参数(Parameter)
      - Mode_0（初始模式）(Mode_0 (initial mode))
      - Mode_1
    * - WdgMExpiredSupervisionCycleTol
      - 3
      - 3
    * - WdgMTriggerConditionValue
      - 5000
      - 5000
    * - WdgMWatchdogMode
      - WDGIF_SLOW_MODE
      - WDGIF_SLOW_MODE
    * - 存活监督 SE0_CP0(Alive supervision SE0_CP0)
      - 参考周期1，期望1，MinMargin=0，MaxMargin=0(Reference cycle 1, expected 1, MinMargin=0, MaxMargin=0)
      - 未配置(Not configured)
    * - 截止监督 CP1→CP2(Deadline supervision CP1→CP2)
      - DeadlineMin=0，DeadlineMax=50ms
      - DeadlineMin=10ms，DeadlineMax=30ms
    * - 外部逻辑 SE0_CP2→SE1_CP0(External logic SE0_CP2→SE1_CP0)
      - 已配置(Configured)
      - 未配置(Not configured)
    * - WdgMLocalStatusParams
      - SE0、SE1（FailedAliveSupervisionRefCycleTol=0）
      - 仅SE0(SE0 only)

3.6.3 喂狗链路 (Watchdog Feeding Chain)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 配置(Configuration)
    * - WdgIf
      - 内部设备WdgIfInternalDevice_0（索引0），SetMode/SetTriggerCondition映射至Wdg_17_Scu驱动(Internal device WdgIfInternalDevice_0 (index 0), with SetMode/SetTriggerCondition mapped to the Wdg_17_Scu driver)
    * - WdgM
      - 两模式均引用WdgMWatchdog_0至WdgIfInternalDevice_0，OK状态每周期下发TriggerCondition=5000(Both modes reference WdgMWatchdog_0 to WdgIfInternalDevice_0, and issue TriggerCondition=5000 every cycle in the OK state)


4 协议栈代码集成注意事项 (Protocol Stack Code Integration Considerations)
==================================================================================================================================================

针对集成过程中 WdgM 协议栈的特殊要求和用户经常出现的问题，归类总结形成WdgM协议栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

For the special requirements of the WdgM protocol stack during integration and the problems frequently encountered by users, categorize and summarize them to form a WdgM protocol stack integration constraint checklist. Users need to troubleshoot the constraint items in the table one by one to avoid integration issues.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 初始化顺序为：Mcu_Init，Gpt_Init，Wdg_Init，WdgIf_Init，WdgM_Init。Wdg_Init后硬件看门狗已开始计时，WdgM_Init与喂狗定时器启动必须在看门狗超时前完成。(The initialization order is: Mcu_Init, Gpt_Init, Wdg_Init, WdgIf_Init, WdgM_Init. After Wdg_Init, the hardware watchdog starts counting, and WdgM_Init and the watchdog feeding timer must be started before the watchdog times out.)
    * - 2
      - 周期函数(Periodic function)
      - WdgM_MainFunction调度周期必须与WdgMMainFunctionModePropsTimePeriod严格一致；喂狗触发源启动后不可随意停止。(The WdgM_MainFunction scheduling period must be strictly consistent with WdgMMainFunctionModePropsTimePeriod; the watchdog feeding trigger source must not be stopped arbitrarily after it is started.)
    * - 3
      - 栈(Stack)
      - 根据WdgM_MainFunction所在OS任务，需分配足够栈空间。(Sufficient stack space must be allocated according to the OS task in which WdgM_MainFunction resides.)
    * - 4
      - 头文件(Header file)
      - 添加WdgM协议栈代码之后，用户需更新集成开发工具中的头文件路径。调用WdgM_CheckpointReached的源文件，需包含WdgM.h。(After adding the WdgM protocol stack code, users need to update the header file path in the integrated development tool. Source files that call WdgM_CheckpointReached must include WdgM.h.)
    * - 5
      - 存活监督(Alive supervision)
      - WdgMExpectedAliveIndications须等于参考周期内任务实际执行次数，WdgMMinMargin/WdgMMaxMargin须覆盖调度抖动，否则误报EXPIRED导致复位。(WdgMExpectedAliveIndications must equal the actual number of task executions within the reference cycle, and WdgMMinMargin/WdgMMaxMargin must cover scheduling jitter; otherwise, a false EXPIRED will result in a reset.)
    * - 6
      - 截止时间监督(Deadline supervision)
      - WdgMDeadlineMin/Max单位换算依赖OS Counter分辨率，须确认Counter周期配置正确；时限须考虑中断与任务抢占抖动。(The unit conversion of WdgMDeadlineMin/Max depends on the OS Counter resolution; confirm that the Counter period is configured correctly, and the deadline must account for interrupt and task preemption jitter.)
    * - 7
      - 模式切换(Mode switching)
      - 启动初始化、休眠、诊断刷写等阶段须通过WdgM_SetMode切换模式或停用相关SE，避免监督误触发复位；切OFF前确认WdgMOffModeEnabled已使能且Wdg驱动支持OFF模式。(During startup initialization, sleep, diagnostic flashing, and other phases, switch modes or deactivate the relevant SEs via WdgM_SetMode to avoid false supervision-triggered resets; before switching to OFF, confirm that WdgMOffModeEnabled is enabled and the Wdg driver supports OFF mode.)
    * - 8
      - 失效处理(Failure handling)
      - 全局EXPIRED后WdgM停止更新触发条件，触发条件计数耗尽后停止喂狗，硬件看门狗超时复位；须确认WdgMExpiredSupervisionCycleTol内完成失效快照保存。(After a global EXPIRED, WdgM stops updating the trigger condition; when the trigger condition count is exhausted, watchdog feeding stops and the hardware watchdog resets on timeout. Confirm that the failure snapshot is saved within WdgMExpiredSupervisionCycleTol.)


5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

本节测试应用WdgApp挂接于10ms BSW任务（Rte.c中调用WdgApp_10msMainFunction），通过CAN报文注入故障：0x100为主机下发的控制报文，0x101为10ms周期状态上报报文，0x102为1s周期系统tick报文。检查点触发序列为SE0_CP0→SE0_CP1→SE0_CP2→SE1_CP0。

The test application WdgApp in this section is attached to a 10 ms BSW task (Rte.c calls WdgApp_10msMainFunction), and faults are injected through CAN messages: 0x100 is the control message sent by the host, 0x101 is the 10 ms periodic status report message, and 0x102 is the 1 s periodic system tick message. The checkpoint trigger sequence is SE0_CP0→SE0_CP1→SE0_CP2→SE1_CP0.


5.1.1 0x100 控制报文定义 (0x100 Control Message Definition)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 字节(Byte)
      - 含义(Meaning)
    * - B0 ctrlMask
      - 故障注入位掩码，见位定义表(Fault injection bit mask, see the bit definition table)
    * - B1 blockCycles
      - 故障维持的10ms周期数；0=持续生效，N=维持N周期后自动撤销(Number of 10 ms cycles for which the fault is maintained; 0 = persistently effective, N = automatically withdrawn after N cycles)
    * - B2 delayMs
      - CP1→CP2跨周期延时，取10ms整数倍，0到非0上升沿单次启动；常规测试应发0(Cross-cycle delay from CP1 to CP2, in integer multiples of 10 ms; a single start on the 0-to-nonzero rising edge; send 0 for normal tests)
    * - B3 trigBlock
      - bit0=1时跳过WdgM_MainFunction调用（R2路径）(When bit0=1, skip the WdgM_MainFunction call (R2 path))
    * - B4~B7
      - 保留，发0(Reserved, send 0)

5.1.2 B0 ctrlMask 位定义 (B0 ctrlMask Bit Definition)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - 位(Bit)
      - 含义(Meaning)
    * - bit0
      - 屏蔽SE0_CP0(Mask SE0_CP0)
    * - bit1
      - 屏蔽SE0_CP1(Mask SE0_CP1)
    * - bit2
      - 屏蔽SE0_CP2时一并屏蔽SE1_CP0(Mask SE1_CP0 together when masking SE0_CP2)
    * - bit3
      - 屏蔽SE1_CP0(Mask SE1_CP0)
    * - bit4
      - 保留，发0(Reserved, send 0)
    * - bit5
      - 1=切Mode_1，0=切回Mode_0(1 = switch to Mode_1, 0 = switch back to Mode_0)
    * - bit6
      - CP0单周期额外触发2次（共3次）(Trigger CP0 two additional times in a single cycle (three times in total))
    * - bit7
      - 外部逻辑乱序（先SE1_CP0后SE0_CP2）(External logic out of order (SE1_CP0 first, then SE0_CP2))

集成步骤：遵循第5章约束清单核查；WdgApp.c加入编译，CanIf上层回调函数名与配置注册名一致；编译链接后烧写。

Integration steps: follow the constraint checklist in Chapter 5 for verification; add WdgApp.c to the build, ensure the upper-layer CanIf callback function name matches the configuration registration name; compile, link, and flash.


.. code-block:: c

        /* 10ms测试主处理，由Rte.c的10ms BSW任务调用 */
        /* 10ms test main handler, called by the 10ms BSW task in Rte.c */
        void WdgApp_10msMainFunction(void)
        {
            uint8 ctrlMask;
            uint8 effectiveMask;
            uint8 mainFuncSuppress;

            /* 临界区读取0x100控制字快照：ctrlMask/blockCycles/delayMs/trigBlock */
            /* Read the 0x100 control word snapshot in the critical section: ctrlMask/blockCycles/delayMs/trigBlock */
            /* bit5边沿调用WdgM_SetMode切换Mode_0/Mode_1 */
            /* On a bit5 edge, call WdgM_SetMode to switch between Mode_0/Mode_1 */
            /* 按blockCycles与blockRemain计算本周期effectiveMask */
            /* Calculate the effectiveMask for this cycle based on blockCycles and blockRemain */

            /* CP0：存活监督点，bit0屏蔽，bit6额外触发2次 */
            /* CP0: alive supervision point, masked by bit0, triggered 2 additional times by bit6 */
            if ((effectiveMask & WDGAPP_MASK_DISABLE_CP0) == 0u)
            {
                (void)WdgM_CheckpointReached(
                    WdgMConf_WdgMSupervisedEntity_WdgMSupervisedEntity_0,
                    WdgMConf_WdgMCheckpoint_SE0_WdgMCheckpoint_0);
            }

            /* CP1：截止监督START */
            /* CP1: deadline supervision START */
            (void)WdgM_CheckpointReached(
                WdgMConf_WdgMSupervisedEntity_WdgMSupervisedEntity_0,
                WdgMConf_WdgMCheckpoint_SE0_WdgMCheckpoint_1);

            /* CP2与SE1_CP0成对闭合；delayMs启动跨周期等待时到期同相位补打 */
            /* CP2 and SE1_CP0 are closed as a pair; when delayMs starts a cross-cycle wait, make up the trigger in the same phase upon expiry */
            WdgApp_FireCp2AndSe1(effectiveMask);

            /* 刷新0x101状态缓存并周期发送；tick自增；0x102每100周期发送1次 */
            /* Refresh the 0x101 status cache and send periodically; tick increments; 0x102 is sent once every 100 cycles */

            /* B3 bit0=0：评估监督并下发触发条件；bit0=1：跳过（R2路径） */
            /* B3 bit0=0: evaluate supervision and issue the trigger condition; bit0=1: skip (R2 path) */
            mainFuncSuppress = (uint8)((trigBlock & WDGAPP_TRIG_BLOCK_MAINFUNC) != 0u);
            if (mainFuncSuppress == 0u)
            {
                WdgM_MainFunction();
            }
        }

        /* CP2与SE1_CP0成对触发，屏蔽位生效 */
        /* CP2 and SE1_CP0 are triggered as a pair, with masking bits applied */
        static void WdgApp_FireCp2AndSe1(uint8 effectiveMask)
        {
            if ((effectiveMask & WDGAPP_MASK_DISABLE_CP2) == 0u)
            {
                (void)WdgM_CheckpointReached(
                    WdgMConf_WdgMSupervisedEntity_WdgMSupervisedEntity_0,
                    WdgMConf_WdgMCheckpoint_SE0_WdgMCheckpoint_2);
                if ((effectiveMask & WDGAPP_MASK_DISABLE_SE1_CP0) == 0u)
                {
                    (void)WdgM_CheckpointReached(
                        WdgMConf_WdgMSupervisedEntity_WdgMSupervisedEntity_1,
                        WdgMConf_WdgMCheckpoint_SE1_WdgMCheckpoint_0);
                }
            }
        }


5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

1.正常运行：0x101报B0=0（Global OK），SE0/SE1本地状态OK，触发条件每周期刷新，ECU不复位；0x102 tick每1s加100。

1.Normal operation: 0x101 reports B0=0 (Global OK), the local statuses of SE0/SE1 are OK, the trigger condition is refreshed every cycle, the ECU does not reset, and the 0x102 tick increases by 100 every 1 s.

2.R1 监督违规复位：0x100置故障位，检查点缺失、超频或乱序后本地状态判EXPIRED，Global经EXPIRED（0x101 B0=2，约3帧）转STOPPED（B0=3），停止喂狗后硬件复位；0x102 tick归零确认复位，B3记录首个失效SE。

2.R1 supervision violation reset: 0x100 sets the fault bits; after a checkpoint is missing, over-frequency, or out of order, the local status is judged as EXPIRED, and the Global status goes through EXPIRED (0x101 B0=2, about 3 frames) to STOPPED (B0=3). After watchdog feeding stops, a hardware reset occurs; the 0x102 tick returns to zero to confirm the reset, and B3 records the first failed SE.

3.R2 喂狗中断复位：0x100 B3 bit0=1跳过WdgM_MainFunction，监督状态保持OK但触发条件停止更新，5000ms触发时间耗尽约5s后硬件复位；0x101 B6回显抑制状态。

3.R2 watchdog feeding interruption reset: 0x100 B3 bit0=1 skips WdgM_MainFunction; the supervision status remains OK but the trigger condition stops being updated, and a hardware reset occurs about 5 s later when the 5000 ms trigger time is exhausted; 0x101 B6 echoes the suppression status.

4.截止时间监督边界：切Mode_1后B2=40启动跨周期延时，CP1→CP2 Δt=40ms越Max=30ms上界；等待周期状态仍OK，STOP到达周期判违规，0x101下一周期可见EXPIRED。

4.Deadline supervision boundary: after switching to Mode_1, B2=40 starts a cross-cycle delay, and CP1→CP2 Δt=40 ms exceeds the upper bound Max=30 ms; the status is still OK in the waiting cycle, a violation is judged in the cycle when STOP arrives, and EXPIRED can be seen in the next cycle of 0x101.


6 常用状态机以及常见问题调试指导 (Common State Machines and Frequently Asked Questions Debugging Guide)
==============================================================================================================================================================================================================

6.1 监督相关的状态机 (Supervision-Related State Machines)
------------------------------------------------------------------------------------------------------------------

6.1.1 本地监督状态机 (Local Supervision State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

通过 WdgM_GetLocalStatus 查询，单个受监督实体监督正常时处于 WDGM_LOCAL_STATUS_OK 状态。

Queried through WdgM_GetLocalStatus, a single supervised entity is in the WDGM_LOCAL_STATUS_OK state when supervision is normal.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - WDGM_LOCAL_STATUS_OK
      - 监督正常，三种监督结果均通过。(Supervision is normal and all three supervision results pass.)
    * - WDGM_LOCAL_STATUS_FAILED
      - 监督失效但未超容忍周期，监督恢复正常后可回到OK。(Supervision has failed but the tolerated cycles have not been exceeded; it can return to OK after supervision recovers.)
    * - WDGM_LOCAL_STATUS_EXPIRED
      - 失效超过容忍周期，不可自动恢复，触发全局EXPIRED并最终复位。(The failure has exceeded the tolerated cycles, cannot be recovered automatically, and triggers a global EXPIRED and ultimately a reset.)
    * - WDGM_LOCAL_STATUS_DEACTIVATED
      - 当前模式下该受监督实体被停用，不参与全局状态汇总。(In the current mode, the supervised entity is deactivated and does not participate in the global status aggregation.)


6.1.2 全局监督状态机 (Global Supervision State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

通过 WdgM_GetGlobalStatus 查询，持续喂狗的前提是处于 WDGM_GLOBAL_STATUS_OK 状态。

Queried through WdgM_GetGlobalStatus, the prerequisite for continuous watchdog feeding is being in the WDGM_GLOBAL_STATUS_OK state.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - WDGM_GLOBAL_STATUS_OK
      - 所有实体本地状态正常，周期更新触发条件并喂狗。(The local statuses of all entities are normal, and the trigger condition is updated and the watchdog is fed periodically.)
    * - WDGM_GLOBAL_STATUS_FAILED
      - 存在实体FAILED但无EXPIRED，仍继续喂狗。(An entity is FAILED but none is EXPIRED, and watchdog feeding continues.)
    * - WDGM_GLOBAL_STATUS_EXPIRED
      - 存在实体EXPIRED，停止更新触发条件，延迟WdgMExpiredSupervisionCycleTol个监督周期后停止喂狗。(An entity is EXPIRED; updating the trigger condition stops, and watchdog feeding stops after a delay of WdgMExpiredSupervisionCycleTol supervision cycles.)
    * - WDGM_GLOBAL_STATUS_STOPPED
      - 已停止喂狗（如调用WdgM_PerformReset），等待硬件看门狗复位。(Watchdog feeding has stopped (for example, WdgM_PerformReset is called), waiting for the hardware watchdog reset.)
    * - WDGM_GLOBAL_STATUS_DEACTIVATED
      - 当前为OFF模式，停止监督与喂狗，用于刷写/休眠场景。(The current mode is OFF, with supervision and watchdog feeding stopped, used for flashing/sleep scenarios.)


6.1.3 WdgIf模式 (WdgIf Mode)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

通过 WdgIf_GetMode 查询，WdgMWatchdogMode 与WdgIf模式的对应关系如下。

Queried through WdgIf_GetMode, the correspondence between WdgMWatchdogMode and WdgIf modes is as follows.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - WDGIF_OFF_MODE
      - 看门狗关闭，停止喂狗要求，仅硬件支持关闭时可用。(The watchdog is off and the feeding requirement stops; available only when the hardware supports shutdown.)
    * - WDGIF_SLOW_MODE
      - 慢速模式，长超时时间，常用于启动/初始化阶段。(Slow mode with a long timeout, commonly used during startup/initialization.)
    * - WDGIF_FAST_MODE
      - 快速模式，短超时时间，常用于正常运行阶段。(Fast mode with a short timeout, commonly used during normal operation.)

6.2 常见问题调试指导 (Frequently Asked Questions Debugging Guide)
----------------------------------------------------------------------------------------------------------------------------------

1. 上电后立即复位

   排查Wdg_Init到WdgM_Init之间耗时是否超过看门狗超时时间；确认喂狗触发通道已启动且正常运行；确认初始模式下配置了有效的WdgMTrigger通路。

1. Reset immediately after power-on

   Check whether the time from Wdg_Init to WdgM_Init exceeds the watchdog timeout; confirm that the watchdog feeding trigger channel has been started and is operating normally; confirm that a valid WdgMTrigger path is configured in the initial mode.

2. 运行一段时间后周期性复位

   排查WdgM_MainFunction是否被调度、调度周期是否与WdgMMainFunctionModePropsTimePeriod一致；断点确认WdgM_CheckpointReached是否正常调用；通过WdgM_GetLocalStatus定位失效的SE。

2. Periodic reset after running for a period of time

   Check whether WdgM_MainFunction is scheduled and whether the scheduling period is consistent with WdgMMainFunctionModePropsTimePeriod; use breakpoints to confirm whether WdgM_CheckpointReached is called normally; locate the failed SE through WdgM_GetLocalStatus.

3. 存活监督误报EXPIRED

   核对WdgMExpectedAliveIndications与任务实际执行次数是否一致；排查任务是否被高优先级任务或中断长时间阻塞；适当放宽WdgMMinMargin/WdgMMaxMargin覆盖调度抖动。

3. False EXPIRED of alive supervision

   Check whether WdgMExpectedAliveIndications is consistent with the actual number of task executions; check whether the task is blocked for a long time by higher-priority tasks or interrupts; appropriately relax WdgMMinMargin/WdgMMaxMargin to cover scheduling jitter.

4. 截止时间监督误报

   核对WdgMDeadlineMin/Max单位与OS Counter分辨率换算是否正确；实测起始/结束检查点间执行时间，时限须覆盖中断与抢占抖动。

4. False alarm of deadline supervision

   Check whether the unit conversion of WdgMDeadlineMin/Max and the OS Counter resolution is correct; measure the actual execution time between the start/end checkpoints, and the deadline must cover interrupt and preemption jitter.

5. 逻辑监督失效

   核对WdgMInternalTransition/ExternalTransition配置与实际代码执行顺序是否一致；初始化等一次性顺序差异建议拆分模式，避免与周期流程混用同一张图。

5. Logical supervision failure

   Check whether the WdgMInternalTransition/ExternalTransition configuration is consistent with the actual code execution order; for one-time order differences such as initialization, it is recommended to split modes to avoid sharing the same graph with periodic flows.

6. 刷写或休眠期间复位

   确认进入刷写/休眠前已调用WdgM_SetMode切换至WDGM_MODE_OFF或停用相关SE；确认WdgMOffModeEnabled已使能且Wdg驱动支持关闭看门狗。

6. Reset during flashing or sleep

   Confirm that WdgM_SetMode has been called to switch to WDGM_MODE_OFF or deactivate the relevant SEs before entering flashing/sleep; confirm that WdgMOffModeEnabled is enabled and the Wdg driver supports shutting down the watchdog.

通用排查办法：

General troubleshooting methods:


1.先排除硬件问题，确认复位原因：通过Mcu_GetResetReason确认是看门狗复位而非电源/外部复位。

1.First, rule out hardware problems and confirm the reset cause: use Mcu_GetResetReason to confirm that it is a watchdog reset rather than a power/external reset.

2.排查状态机：依次调用WdgM_GetGlobalStatus与WdgM_GetLocalStatus定位失效实体，读取Dem中监督失效事件的快照数据确认失效类型（存活/截止时间/逻辑）。

2.Investigate the state machine: call WdgM_GetGlobalStatus and WdgM_GetLocalStatus in sequence to locate the failed entity, and read the snapshot data of the supervision failure event in Dem to confirm the failure type (alive/deadline/logical).

3.排查调度问题，通过Debug断点确认WdgM_MainFunction周期调度、喂狗触发正常运行、WdgM_CheckpointReached按预期调用。

3.Investigate scheduling problems: use Debug breakpoints to confirm the periodic scheduling of WdgM_MainFunction, the normal operation of watchdog feeding triggers, and that WdgM_CheckpointReached is called as expected.

4.喂狗链路排查：

4.Investigate the watchdog feeding chain:

   - 决策方向：WdgM_MainFunction评估后是否调用WdgIf_SetTriggerCondition更新触发条件计数，WdgIf_SetMode下发的模式是否与WdgMWatchdogMode一致。

   - Decision direction: whether WdgM_MainFunction calls WdgIf_SetTriggerCondition to update the trigger condition count after evaluation, and whether the mode issued by WdgIf_SetMode is consistent with WdgMWatchdogMode.

   - 执行方向：Wdg喂狗接口是否按周期执行，触发条件计数是否在全局EXPIRED后按预期递减至0并停止喂狗。

   - Execution direction: whether the Wdg feeding interface executes periodically, and whether the trigger condition count decreases to 0 as expected after a global EXPIRED and stops feeding the watchdog.
