===================
XCP
===================

1 术语与简写 (Terms and Abbreviations)
============================================================================

1.1 术语 (Terms)
--------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - 测量变量(Measurement Variable)
      - Measurement Variable，应用层中用于观测的变量，XCP通过DAQ列表异步上传(Measurement Variable: a variable in the application layer used for observation, uploaded asynchronously by XCP through the DAQ list)
    * - 标定变量(Calibration Variable)
      - Calibration Variable，应用层中可被标定的参数，XCP通过内存地址读写(Calibration Variable: a parameter in the application layer that can be calibrated, read and written by XCP through memory addresses)
    * - DAQ列表(DAQ List)
      - Data Acquisition List，测量变量异步上传的数据采集列表(Data Acquisition List: a data acquisition list for asynchronous upload of measurement variables)
    * - STIM列表(STIM List)
      - Stimulation List，激励数据异步下发的数据激励列表(Stimulation List: a data stimulation list for asynchronous download of stimulation data)
    * - 萃取文件(Extraction File)
      - EcuExtract，SWC工具导出的应用层组件描述文件(EcuExtract: an application layer component description file exported by the SWC tool)

1.2 简写 (Abbreviations)
------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - BSW
      - Basic Software
      - 基础软件层(Basic software layer)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)
    * - XCP
      - Universal Measurement and Calibration Protocol
      - 通用测量与标定协议(Universal Measurement and Calibration Protocol)
    * - A2L
      - ASAM 2MC ECU Description
      - ECU测量标定描述文件(ECU measurement and calibration description file)
    * - DAQ
      - Data Acquisition
      - 数据采集，异步上传测量变量(Data acquisition, asynchronously uploading measurement variables)
    * - STIM
      - Stimulation
      - 数据激励，异步下发激励数据(Data stimulation, asynchronously downloading stimulation data)
    * - MTA
      - Memory Transfer Address
      - 内存传输地址(Memory transfer address)
    * - ODT
      - Object Descriptor Table
      - 对象描述表，DAQ列表的组成单元(Object Descriptor Table, a constituent unit of a DAQ list)
    * - CANIF
      - CAN Interface module
      - CAN接口模块(CAN interface module)
    * - ETHIF
      - Ethernet Interface module
      - 以太网接口模块(Ethernet interface module)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行 XCP 标定协议栈集成，涵盖SWC配置、BSW配置、测试代码集成、状态机排查及常见问题调试。由于各项目的需求不同，集成示例不会针对特定的商业项目做详细讲解。

This integration manual is used to guide customers in integrating the XCP calibration protocol stack, covering SWC configuration, BSW configuration, test code integration, state machine troubleshooting, and debugging of common problems. Since the requirements of different projects vary, the integration examples do not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Protocol Stack Module Introduction)
--------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能。

This section introduces the functions of each protocol stack module.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - Xcp
      - XCP 协议核心层，实现命令处理、标定页管理、DAQ/STIM列表管理、Seed&Key校验及BUILD_CHECKSUM等。(The XCP protocol core layer, implementing command processing, calibration page management, DAQ/STIM list management, Seed & Key verification, BUILD_CHECKSUM, and so on.)

2.3 集成介绍 (Introduction to Integration)
--------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc000.png
    :align: center

集成XCP协议栈有 3 个关键步骤：

There are 3 key steps to integrate the XCP protocol stack:


1.在 SWC 工具中导入应用组件、连接端口、导出萃取文件；

1.Import application components, connect ports, and export the extraction file in the SWC tool;

2.在 BSW 工具中导入萃取文件、配置协议栈模块、同步 RTE 与 OS，生成配置代码、A2L 文件；

2.Import the extraction file in the BSW tool, configure the protocol stack modules, synchronize RTE and OS, and generate the configuration code and A2L file;

3.编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

3.Compile the BSW basic software, SWC application software, and the configuration code to generate an executable file.


3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

XCP 协议栈的集成由 SWC 工具与 BSW 工具配合完成：SWC 工具用于定义应用层测量/标定变量并导出萃取文件；BSW 工具用于导入萃取文件、配置协议栈模块、同步 RTE 与 OS，最终生成 RTE 代码及 A2L 文件。具体流程参见 4.2 ～ 4.4 章节。

The integration of the XCP protocol stack is completed jointly by the SWC tool and the BSW tool: the SWC tool is used to define application-layer measurement/calibration variables and export the extraction file; the BSW tool is used to import the extraction file, configure the protocol stack modules, synchronize RTE and OS, and finally generate the RTE code and A2L file. For the specific flow, refer to sections 4.2 to 4.4.


3.2 协议栈SWC配置 (Protocol Stack SWC Configuration)
--------------------------------------------------------------------------------------------------------

3.2.1 应用组件导入 (Application Component Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS SWC Builder 主界面上方，左键单击 Import arxml 按钮，导入应用组件.arxml。

In the upper part of the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the application component .arxml.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc001.png
    :align: center

3.2.2 连接端口 (Connect Ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition 组件中实例化 SWC 原型，并连接标定端口；也可点击 Auto Connect 按钮自动连接。

Instantiate the SWC prototype in the Composition component and connect the calibration ports; alternatively, you can click the Auto Connect button to connect automatically.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc002.png
    :align: center

3.2.3 萃取文件导出 (Extraction File Export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

将组件拖至 EcuInstance 栏后，右键点击 ECU，并选择 Create EcuExtract 选项。

After dragging the component to the EcuInstance column, right-click the ECU and select the Create EcuExtract option.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc003.png
    :align: center

3.3 协议栈BSW配置 (Protocol Stack BSW Configuration)
--------------------------------------------------------------------------------------------------------

3.3.1 RTE配置 (RTE Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.3.1.1 萃取文件导入 (Extraction File Import)
******************************************************************************************

右键 ECU，点击 Import EcuExtract File。

Right-click the ECU and click Import EcuExtract File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc004.png
    :align: center

右键点击 RTE 模块，选择 Open With Rte Editor，将 Unmapped Runnable 拖拽至对应的 Runnable 中。

Right-click the RTE module, select Open With Rte Editor, and drag the Unmapped Runnable to the corresponding Runnable.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc005.png
    :align: center

3.3.1.2 RTE-OS同步 (RTE-OS Synchronization)
**************************************************************************************

在 ORIENTAIS Studio 主界面左方，选择 MCU 芯片，单击右键弹出菜单，选择 Configure 选项中的 Synchronized Rte/IRte-Os 选项。

In the left part of the main interface of ORIENTAIS Studio, select the MCU chip, right-click to open the context menu, and select the Synchronized Rte/IRte-Os option under Configure.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc006.png
    :align: center

选择 OS 模块，在 OsTask 中根据实际需求修改堆栈大小和任务优先级。

Select the OS module and modify the stack size and task priority in OsTask according to actual requirements.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc007.png
    :align: center

3.3.1.3 A2L文件生成配置 (A2L File Generation Configuration)
**********************************************************************************************************************

RTE 配置项目 RteGeneration-RteMeasurementSupport 需要勾选，RteCalibrationSupport 选择 INITIALIZED_RAM 选项以生成携带测量变量和标定变量的 A2L 文件。

The RTE configuration item RteGeneration-RteMeasurementSupport needs to be checked, and RteCalibrationSupport should be set to the INITIALIZED_RAM option, so as to generate an A2L file containing measurement variables and calibration variables.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc016.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc017.png
    :align: center

3.3.1.4 APP文件生成 (APP File Generation)
**********************************************************************************

用户代码可编写在生成的 APP 文件中。

User code can be written in the generated APP file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc011.png
    :align: center

生成 RTE 模块的文件，同时会生成 A2L 文件。

When the files of the RTE module are generated, the A2L file is generated at the same time.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc027.png
    :align: center

A2L 文件生成在 Config 文件夹的 A2L 文件夹下。

The A2L file is generated in the A2L folder under the Config folder.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc015.png
    :align: center

3.4 配置代码生成 (Configuration Code Generation)
------------------------------------------------------------------------------------------------

3.4.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Studio 主界面左方，选择对应的 XCP 协议栈，单击右键弹出 Validate All 和 Generate All 菜单。

In the left part of the main interface of ORIENTAIS Studio, select the corresponding XCP protocol stack, and right-click to open the Validate All and Generate All menus.

左键单击 Validate All 对本协议栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

Left-click Validate All to validate the configuration options of this protocol stack. If no error message appears, the validation passes. If there are error messages, modify the configuration according to the error prompts.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc012.png
    :align: center

左键单击 Generate All 生成配置文件。Console 窗口输出生成的配置文件信息。

Left-click Generate All to generate the configuration files. The Console window outputs the information of the generated configuration files.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc013.png
    :align: center

将 ORIENTAIS Studio 切换到 Resource 模式，即可查看生成的配置文件。

Switch ORIENTAIS Studio to Resource mode to view the generated configuration files.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc014.png
    :align: center

4 协议栈代码集成注意事项 (Protocol Stack Code Integration Precautions)
============================================================================================================================================

针对集成过程中 XCP 协议栈的特殊要求和用户经常出现的问题，归类总结形成XCP协议栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

For the special requirements of the XCP protocol stack and the problems frequently encountered by users during integration, classify and summarize them to form an XCP protocol stack integration constraint checklist. Users need to troubleshoot the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 以 XCP 为例，XCP 协议栈的初始化顺序为：Can_Init/Eth_Init，CanIf_Init/EthIf_Init，Xcp_Init。(Taking XCP as an example, the initialization sequence of the XCP protocol stack is: Can_Init/Eth_Init, CanIf_Init/EthIf_Init, Xcp_Init.)
    * - 2
      - 周期函数(Periodic function)
      - Xcp_MainFunction 需要被周期性调度。DAQ/STIM列表在 Xcp_MainFunction 或中断中处理。(Xcp_MainFunction needs to be scheduled periodically. DAQ/STIM lists are processed in Xcp_MainFunction or in an interrupt.)
    * - 3
      - 栈(Stack)
      - 根据 XCP 模块所在 OS 任务，需分配足够栈空间。(According to the OS task where the XCP module resides, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加 XCP 协议栈代码之后，用户需更新集成开发工具中的头文件路径。调用 XCP 协议栈 API 的源文件，需包含 XCP 协议栈的头文件。(After adding the XCP protocol stack code, users need to update the header file path in the integrated development tool. Source files that call the XCP protocol stack API must include the header file of the XCP protocol stack.)
    * - 5
      - A2L
      - A2L 文件中测量/标定变量的地址需与编译生成的 elf/map 文件一致。标定变量若配置为 INITIALIZED_RAM，A2L 地址指向 RAM；若使用标定页机制，A2L 地址指向 Flash 标定页或 RAM 镜像页，并确保链接脚本正确分配标定段。(The addresses of measurement/calibration variables in the A2L file must be consistent with the compiled elf/map file. If a calibration variable is configured as INITIALIZED_RAM, the A2L address points to RAM; if the calibration page mechanism is used, the A2L address points to the Flash calibration page or the RAM mirror page, and the linker script must correctly allocate the calibration section.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

本节分别介绍IRte工程与Rte工程下测试代码的集成方式：6.1.1 节为 IRte 工程，由用户手动声明测量/标定变量并限定段属性；6.1.2 节为 Rte 工程，由 RTE 生成器自动生成变量与接口，应用层通过 RTE 接口访问。两工程的ComApp_Step函数以同一套测量/标定逻辑（Mea_A自增，超Calib_A阈值后复位为Calib_B）演示XCP标定/观测功能的验证方式。

This section introduces the integration methods of test code in IRte projects and Rte projects respectively: Section 6.1.1 is for the IRte project, where users manually declare measurement/calibration variables and define section attributes; Section 6.1.2 is for the Rte project, where variables and interfaces are automatically generated by the RTE generator and the application layer accesses them through RTE interfaces. The ComApp_Step function in both projects uses the same measurement/calibration logic (Mea_A increments and resets to Calib_B when it exceeds the Calib_A threshold) to demonstrate the verification method of XCP calibration/observation functions.

XCP标定协议栈调度集成步骤如下：

The steps for scheduling and integrating the XCP calibration protocol stack are as follows:


1.遵循集成约束清单逐一核查并落实相关要求，确保集成过程无差错。

1.Follow the integration constraint checklist to verify and implement the relevant requirements one by one, so as to ensure error-free integration.

2.编译链接代码，将生成的 ELF 文件烧写进芯片。

2.Compile and link the code, and flash the generated ELF file into the chip.


5.1.1 IRte工程测试代码 (IRte Project Test Code)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

IRte 工程无 SWC 配置流程，测量/标定变量需由用户声明为全局变量，并通过段属性手动限定到标定/测量段；应用逻辑在用户自定义函数 ComApp_Step 中实现，由周期任务 OsTask_core0_5ms 调用，任务内同时调度 Xcp_MainFunction 处理 XCP 命令与 DAQ/STIM。

The IRte project has no SWC configuration flow. Measurement/calibration variables need to be declared as global variables by the user and manually limited to the calibration/measurement sections through section attributes; the application logic is implemented in the user-defined function ComApp_Step, called by the periodic task OsTask_core0_5ms, which also schedules Xcp_MainFunction to process XCP commands and DAQ/STIM.


.. code-block:: c

        //测量/标定变量（全局变量，供XCP访问）
        // Measurement/calibration variables (global variables, accessed by XCP)
        __attribute__((section(".bsw.caldata.32bit"))) const volatile uint8_T Calib_A = 5U;
        __attribute__((section(".bsw.caldata.32bit"))) const volatile uint8_T Calib_B = 10U;
        __attribute__((section(".bsw.meadata.32bit"))) volatile uint32_T Mea_A;

        //该函数为用户自定义，模拟应用层更新测量变量。
        // This function is user-defined and simulates the application layer updating measurement variables.
        void ComApp_Step(void)
        {
          Mea_A++;
          if (Mea_A > Calib_A)
          {
            Mea_A = Calib_B;
          }
        }

        //这是IRTE生成周期函数
        // This is the periodic function generated by IRTE.
        TASK(OsTask_core0_5ms)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
        {
            
            /** DO NOT CHANGE THIS COMMENT!
            * <USERBLOCK OsTask_core0_5ms>
            */
            (void)ComApp_Step();
            Xcp_MainFunction();
            /** DO NOT CHANGE THIS COMMENT!
            * </USERBLOCK>
            */
            if (E_OK != TerminateTask())
            {
                while(1) /* PRQA S 2740 */ /* VL_Rte_CodeUnreachable */
                {
                    /* dead loop */
                }
            }
            
        }

5.1.2 Rte工程测试代码 (Rte Project Test Code)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Rte 工程基于 SWC 配置由 RTE 生成器自动生成测量/标定变量及访问接口，变量通过 RTE_START/STOP_SEC 宏与 Rte_MemMap.h 自动限定到 CALIB/VAR 段；应用逻辑在 ComApp_Step 中通过 Rte_Write/Rte_CData 接口访问测量/标定变量，由周期任务 iSoft_Auto_OsTask_100ms 调用，任务内同时调度 Xcp_MainFunction。

The Rte project is based on the SWC configuration, with measurement/calibration variables and access interfaces automatically generated by the RTE generator. The variables are automatically limited to the CALIB/VAR sections through the RTE_START/STOP_SEC macros and Rte_MemMap.h; the application logic accesses measurement/calibration variables through Rte_Write/Rte_CData interfaces in ComApp_Step, which is called by the periodic task iSoft_Auto_OsTask_100ms, and Xcp_MainFunction is also scheduled within the task.


.. code-block:: c

        /* 标定变量Calib_A、Calib_B，自动生成于 Rte.c，落到CALIB段 */
        /* Calibration variables Calib_A and Calib_B, automatically generated in Rte.c and placed in the CALIB section */
        #define RTE_START_SEC_CALIB_8
        #include "Rte_MemMap.h"
        const volatile uint8_T Calib_A = 5U;
        const volatile uint8_T Calib_B = 10U;
        #define RTE_STOP_SEC_CALIB_8
        #include "Rte_MemMap.h"

        /* 测量变量Mea_A，自动生成于 Rte_ComApp.c，落到VAR段 */
        /* Measurement variable Mea_A, automatically generated in Rte_ComApp.c and placed in the VAR section */
        #define RTE_START_SEC_VAR_CLEARED_GLOBAL_32
        #include "Rte_MemMap.h"
        volatile uint32_T Mea_A;
        #define RTE_STOP_SEC_VAR_CLEARED_GLOBAL_32
        #include "Rte_MemMap.h"

        //RTE生成的测量变量写接口，供应用层更新Mea_A。
        // Measurement variable write interface generated by RTE, used by the application layer to update Mea_A.
        #define RTE_START_SEC_CODE_GLOBAL
        #include "Rte_MemMap.h"
        Std_ReturnType Rte_Write_Mea_A_Proxy_Mea_A_ComApp(uint32 data)
        {
            Mea_A = data;
            return RTE_E_OK;
        }
        #define RTE_STOP_SEC_CODE_GLOBAL
        #include "Rte_MemMap.h"

        //该函数是通过应用组件生成的ComApp.c内自行定义的接口。
        // This function is a self-defined interface in ComApp.c generated from the application component.
        void ComApp_Step(void)
        {
          uint8 calA = Rte_CData_Calib_A_GetValue();
          uint8 calB = Rte_CData_Calib_B_GetValue();
          uint32 meaVal = Mea_A + 1U;

          /* 更新测量变量Mea_A，XCP Master可通过DAQ周期采样 */
          /* Update the measurement variable Mea_A, which can be periodically sampled by the XCP Master through DAQ */
          (void)Rte_Write_Mea_A_Proxy_Mea_A_ComApp(meaVal);

          if (meaVal > (uint32)calA)
          {
            (void)Rte_Write_Mea_A_Proxy_Mea_A_ComApp((uint32)calB);
          }
        }

        //这是RTE生成周期函数
        // This is the periodic function generated by RTE.
        TASK(iSoft_Auto_OsTask_100ms)
        {
            
            EventMaskType eventMask;
            while (1) /* PRQA S 2740 */ /* VL_Rte_Standard */
            {
                (void)WaitEvent(iSoft_Auto_OsEvent_100ms_0);
                GetEvent(iSoft_Auto_OsTask_100ms,&eventMask);/* PRQA S 3200 */ /* VL_Rte_ReturnValNoUsed_GetEvent */
                (void)ClearEvent(eventMask);
                
                /* Position:0 */
                if ((eventMask &  iSoft_Auto_OsEvent_100ms_0) != 0U )
                {
                    /* SWC:ComApp */
                    (void)ComApp_Step();
                    Xcp_MainFunction();
                }
            }
        }

5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

本示例配置了 1 个 DAQ 列表（含 2 个 ODT，采集 Mea_A 等变量），1 个 STIM 列表（用于激励Calib_A）。

This example configures one DAQ list (containing 2 ODTs, collecting variables such as Mea_A) and one STIM list (used to stimulate Calib_A).


1.Master工具连接后通过CONNECT建立会话，BUILD_CHECKSUM校验A2L与ECU变量地址一致性。

1.After the Master tool connects, a session is established through CONNECT, and BUILD_CHECKSUM verifies the consistency between the A2L and ECU variable addresses.

2.Master通过GET_DAQ_ID/START_STOP_SEQ启动DAQ，周期采样Mea_A，可在工具界面实时观测锯齿波曲线（Mea_A自增，超过Calib_A后复位为Calib_B）。

2.The Master starts DAQ through GET_DAQ_ID/START_STOP_SEQ and periodically samples Mea_A; the sawtooth waveform can be observed in real time in the tool interface (Mea_A increments and resets to Calib_B after exceeding Calib_A).

3.Master通过SET_MTA+DOWNLOAD修改Calib_A，验证标定阈值生效（Mea_A复位阈值随之变化）；修改Calib_B，验证复位值生效（Mea_A复位后的起点值随之变化）。

3.The Master modifies Calib_A through SET_MTA+DOWNLOAD to verify that the calibration threshold takes effect (the reset threshold of Mea_A changes accordingly); modifies Calib_B to verify that the reset value takes effect (the starting value of Mea_A after reset changes accordingly).


6 常用状态机以及常见问题调试指导 (Common State Machines and FAQ Debugging Guide)
================================================================================================================================================================

6.1 通信相关的状态机 (Communication-Related State Machines)
----------------------------------------------------------------------------------------------------------------------

6.1.1 XCP收发链路状态机 (XCP Transceiver Link State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

6.1.1.1 连接状态机 (Connection State Machine)
******************************************************************************************

通过 Xcp 全局变量 Xcp_ChannelCommonData 中的 ConnectionStatus 成员（Xcp_StatusType 类型）判断，Slave 需处于 XCP_CONNECT 状态方可处理除CONNECT外的命令。

This is determined by the ConnectionStatus member (of type Xcp_StatusType) in the Xcp global variable Xcp_ChannelCommonData. The Slave must be in the XCP_CONNECT state to process commands other than CONNECT.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - XCP_DISCONNECT
      - 未连接状态，Slave仅响应CONNECT命令，其余命令返回ERR_CMD_SYNCHRONIZED。中心状态，会话由此进入和退出。(Disconnected state. The Slave only responds to the CONNECT command, and all other commands return ERR_CMD_SYNCHRONIZED. It is the central state, and sessions enter and exit from here.)
    * - XCP_PRE_CONNECT
      - 预连接状态，CONNECT命令处理过程中的中间状态。(Pre-connected state, an intermediate state during the processing of the CONNECT command.)
    * - XCP_CONNECT
      - 已连接状态，可执行命令/响应、UPLOAD/DOWNLOAD、SET_MTA、BUILD_CHECKSUM等，DAQ/STIM启动的前提。(Connected state. Commands/responses, UPLOAD/DOWNLOAD, SET_MTA, BUILD_CHECKSUM, etc. can be executed. It is the prerequisite for starting DAQ/STIM.)
    * - XCP_PRE_USERDEFINE
      - 预用户定义状态，进入USERDEFINE会话前的中间状态。(Pre-user-defined state, an intermediate state before entering the USERDEFINE session.)
    * - XCP_USERDEFINE
      - 用户自定义会话状态，用于用户自定义命令集。(User-defined session state, used for user-defined command sets.)

6.1.1.2会话状态位 (Session Status Bits)
******************************************************************************

通过 Xcp 全局变量 Xcp_ChannelCommonData 中的 SessionStatus 位掩码判断，位定义如下。

This is determined by the SessionStatus bit mask in the Xcp global variable Xcp_ChannelCommonData. The bit definitions are as follows.


.. list-table::
    :header-rows: 1

    * - 状态位(Status bit)
      - 通用说明(General description)
    * - XCP_SESSION_STATE_DAQ_RUNNING(0x40)
      - DAQ运行中，按事件通道周期上传测量变量数据。(DAQ is running, uploading measurement variable data periodically according to the event channel.)
    * - XCP_SESSION_STATE_RESUME(0x80)
      - 恢复模式，Slave在RESUME模式下恢复上次的DAQ配置与标定页。(Resume mode. In RESUME mode, the Slave restores the last DAQ configuration and calibration page.)
    * - XCP_SESSION_STATE_STORE_CAL(0x01)
      - 待存储标定页，Master通过SET_REQUEST(0xF9)置位，Slave存储完成后清除并发送EV_STORE_CAL(0x03)。(Calibration page pending storage. The Master sets this bit through SET_REQUEST(0xF9); after the Slave completes storage, the bit is cleared and EV_STORE_CAL(0x03) is sent.)
    * - XCP_SESSION_STATE_STORE_DAQ(0x04)
      - 待存储DAQ配置，Master通过SET_REQUEST(0xF9)置位，Slave存储完成后清除并发送EV_STORE_DAQ(0x02)。(DAQ configuration pending storage. The Master sets this bit through SET_REQUEST(0xF9); after the Slave completes storage, the bit is cleared and EV_STORE_DAQ(0x02) is sent.)
    * - XCP_SESSION_STATE_CLEAR_DAQ(0x08)
      - 待清除DAQ配置，Master通过SET_REQUEST(0xF9)置位，Slave清除完成后清除并发送EV_CLEAR_DAQ(0x01)。(DAQ configuration pending clearing. The Master sets this bit through SET_REQUEST(0xF9); after the Slave completes clearing, the bit is cleared and EV_CLEAR_DAQ(0x01) is sent.)

6.1.1.3 DAQ/STIM列表状态机 (DAQ/STIM List State Machine)
****************************************************************************************************************

通过 DAQ 列表运行时变量 Xcp_DaqType 中的 mode 位掩码判断，数据周期采样需置位 XCP_DAQ_MOD_RUNNING。

This is determined by the mode bit mask in the DAQ list runtime variable Xcp_DaqType. Periodic data sampling requires the XCP_DAQ_MOD_RUNNING bit to be set.


.. list-table::
    :header-rows: 1

    * - 状态位(Status bit)
      - 通用说明(General description)
    * - XCP_DAQ_MOD_RUNNING(0x40)
      - 运行状态，列表按事件通道周期上传测量数据（DAQ）或接收激励数据（STIM）。(Running state. The list periodically uploads measurement data (DAQ) or receives stimulation data (STIM) according to the event channel.)
    * - XCP_DAQ_MOD_SELE(0x01)
      - 已选择状态，DAQ列表已通过SET_DAQ_PTR/WRITE_DAQ配置ODT，待SELECT后启动。(Selected state. The DAQ list has configured ODTs through SET_DAQ_PTR/WRITE_DAQ and is ready to start after SELECT.)
    * - XCP_DAQ_MOD_DIR_DAQ(0x00)
      - DAQ方向（方向位清零），Slave按事件通道周期向Master上传测量数据。(DAQ direction (direction bit cleared). The Slave uploads measurement data to the Master periodically according to the event channel.)
    * - XCP_DAQ_MOD_DIR_STIM(0x02)
      - STIM方向（方向位置位），Slave按事件通道周期接收Master下发的激励数据。(STIM direction (direction bit set). The Slave receives stimulation data sent by the Master periodically according to the event channel.)
    * - XCP_DAQ_MOD_RESUME(0x80)
      - 恢复位，置位表示该列表属于恢复模式下的列表。(Resume bit. When set, it indicates that the list belongs to the list under resume mode.)
    * - XCP_DAQ_MOD_PIDOFF(0x20)
      - PID关闭位，置位表示上传数据时不携带PID标识字节。(PID off bit. When set, it indicates that the uploaded data does not carry the PID identification byte.)
    * - XCP_DAQ_MOD_TS(0x10)
      - 时间戳位，置位表示上传数据时携带时间戳。(Timestamp bit. When set, it indicates that the uploaded data carries a timestamp.)

6.1.2 CanIf/EthIf状态机 (CanIf/EthIf State Machines)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

6.1.2.1 CanIf控制器状态机 (CanIf Controller State Machine)
********************************************************************************************************************

通过 CanIf Runtime 变量 CanIf_ControllerInformation[ctrlIdx].CtrlMode 可以判断，CAN报文正常收发需要处于 CANIF_CS_STARTED 状态。

This can be determined by the CanIf Runtime variable CanIf_ControllerInformation[ctrlIdx].CtrlMode. Normal transmission and reception of CAN messages requires the CANIF_CS_STARTED state.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - CANIF_CS_UNINIT
      - 未初始化，控制器未启动，不能收发报文。(Uninitialized. The controller is not started and cannot send or receive messages.)
    * - CANIF_CS_STARTED
      - 控制器处于启动状态，可以进行接收和发送操作。XCP over CAN正常收发的前提。(The controller is in the started state and can perform receive and send operations. It is the prerequisite for normal XCP over CAN communication.)
    * - CANIF_CS_STOPPED
      - 控制器处于停止状态，仅可接收不能发送，报文发送被中止。(The controller is in the stopped state. It can only receive but not send, and message transmission is aborted.)
    * - CANIF_CS_SLEEP
      - 控制器处于睡眠状态，在唤醒前无法收发，唤醒后继续进入CANIF_CS_STARTED状态。(The controller is in the sleep state and cannot send or receive until wake-up. After wake-up, it continues to enter the CANIF_CS_STARTED state.)

6.1.2.2 CanIf Pdu通道状态机 (CanIf Pdu Channel State Machine)
****************************************************************************************************************************

通过 CanIf Runtime 变量 CanIf_PduRuntimeInfo[pduIdx].PduMode 可以判断，XCP PDU正常收发需要处于 CANIF_ONLINE 状态。

This can be determined by the CanIf Runtime variable CanIf_PduRuntimeInfo[pduIdx].PduMode. Normal transmission and reception of XCP PDUs requires the CANIF_ONLINE state.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - CANIF_OFFLINE
      - 关闭Pdu通道，不允许进行Pdu的接收与发送操作。(Close the Pdu channel. Pdu reception and transmission operations are not allowed.)
    * - CANIF_TX_OFFLINE
      - 关闭Pdu发送通道，开启Pdu接收通道，允许接收但不允许发送Pdu。(Close the Pdu transmission channel and open the Pdu reception channel. Reception is allowed but Pdu transmission is not allowed.)
    * - CANIF_TX_OFFLINE_ACTIVE
      - 模拟成功传输模式，不真正发送报文到总线，但会向上层反馈Txconfirmation，用于脱机调试。(Simulated successful transmission mode. Messages are not actually sent to the bus, but Txconfirmation is fed back to the upper layer, used for offline debugging.)
    * - CANIF_ONLINE
      - 开启Pdu通道，允许进行Pdu的接收与发送操作。(Open the Pdu channel. Pdu reception and transmission operations are allowed.)

6.1.2.3 Eth控制器模式状态机 (Eth Controller Mode State Machine)
******************************************************************************************************************************

通过 EthIf Runtime 变量 EthIf_ControllerInformation[ctrlIdx].CtrlMode 可以判断，以太网控制器正常收发需要处于 ETH_MODE_ACTIVE 状态。

This can be determined by the EthIf Runtime variable EthIf_ControllerInformation[ctrlIdx].CtrlMode. Normal transmission and reception of the Ethernet controller requires the ETH_MODE_ACTIVE state.


.. list-table::
    :header-rows: 1

    * - 状态(State)
      - 通用说明(General description)
    * - ETH_MODE_DOWN
      - 控制器关闭，不收发以太网帧。(The controller is off and does not send or receive Ethernet frames.)
    * - ETH_MODE_ACTIVE
      - 控制器处于激活状态，可正常收发以太网帧。XCP over Eth正常收发的前提。(The controller is in the active state and can normally send and receive Ethernet frames. It is the prerequisite for normal XCP over Eth communication.)
    * - ETH_MODE_ACTIVE_WITH_WAKEUP_REQUEST
      - 带唤醒请求的激活状态，在激活的同时发出唤醒请求，用于网络唤醒场景。(Active state with a wake-up request. A wake-up request is issued while activating, used for network wake-up scenarios.)
    * - ETH_MODE_ACTIVE_TX_OFFLINE
      - 激活但发送离线状态，允许接收以太网帧但禁止发送，XCP over Eth在此状态下无法发送响应与DAQ数据。(Active but transmission-offline state. Ethernet frames can be received but not sent. In this state, XCP over Eth cannot send responses and DAQ data.)

6.2 常见问题调试指导 (Common Problem Debugging Guide)
----------------------------------------------------------------------------------------------------------

1. XCP Master无法连接 (XCP Master cannot connect)

   在接线正确和波特率设置正常的情况下，首先排查controller的模式是否处于CANIF_CS_STARTED，其次排查Pdu通道模式是否是CANIF_ONLINE。如果正常，检查XCP初始化是否执行（Xcp_Init），CAN ID是否配置正确，Xcp_MainFunction是否周期调用。确认CONNECT命令是否正常进入Xcp_ProcessCommand。

   Under the condition of correct wiring and normal baud rate settings, first check whether the controller mode is CANIF_CS_STARTED, then check whether the Pdu channel mode is CANIF_ONLINE. If normal, check whether XCP initialization (Xcp_Init) has been executed, whether the CAN ID is configured correctly, and whether Xcp_MainFunction is called periodically. Confirm whether the CONNECT command normally enters Xcp_ProcessCommand.

2. DAQ数据不上传 (DAQ data is not uploaded)

   检查DAQ列表配置与ODT/EventChannel关联关系：抓包核对WRITE_DAQ(0xE1)的ADDR字段与A2L变量地址是否一致，确认测量变量为全局变量。确认START_STOP_SEQ是否执行，SessionStatus中XCP_SESSION_STATE_DAQ_RUNNING位是否置位。

   Check the DAQ list configuration and the association with ODT/EventChannel: capture packets to verify whether the ADDR field of WRITE_DAQ(0xE1) is consistent with the A2L variable address, and confirm that the measurement variable is a global variable. Confirm whether START_STOP_SEQ is executed and whether the XCP_SESSION_STATE_DAQ_RUNNING bit in SessionStatus is set.

3. 标定变量写入失败 (Calibration variable write fails)

   检查SET_MTA设置的地址是否正确，标定变量是否声明为const（只读）导致写入无效。检查标定页CAL_PAGE是否配置与切换是否正常，DOWNLOAD是否返回E_OK。确认变量为全局可写变量。

   Check whether the address set by SET_MTA is correct, and whether the calibration variable is declared as const (read-only), resulting in an invalid write. Check whether the calibration page CAL_PAGE is configured and switched normally, and whether DOWNLOAD returns E_OK. Confirm that the variable is a globally writable variable.

4. UPLOAD返回错误数据 (UPLOAD returns incorrect data)

   检查A2L中变量地址与ECU实际map地址是否一致，通过BUILD_CHECKSUM校验。检查变量类型与字节序(Endianness)配置是否与A2L一致。

   Check whether the variable address in the A2L is consistent with the actual map address of the ECU, and verify it through BUILD_CHECKSUM. Check whether the variable type and byte order (Endianness) configuration are consistent with the A2L.

5. A2L解析异常 (A2L parsing exception)

   检查变量名是否超过32字符，是否使用了C关键字。检查变量地址是否有效（非局部变量），A2L中变量地址与编译后实际地址是否匹配。

   Check whether the variable name exceeds 32 characters and whether a C keyword is used. Check whether the variable address is valid (not a local variable) and whether the variable address in the A2L matches the actual address after compilation.

通用排查办法：

General troubleshooting methods:


1.先排除硬件问题，检查硬件接线如CAN高CAN低是否正确接线，排查有无短路情况。确认收发两方的波特率是否一致包括采样点等参数。

1.First, eliminate hardware problems. Check whether the hardware wiring, such as CAN high and CAN low, is correctly connected, and check for short circuits. Confirm whether the baud rates of both the transmitter and receiver are consistent, including parameters such as the sampling point.

2.排查控制器和通道状态。依次排查控制器的模式是否为CANIF_CS_STARTED，Pdu模式是否为CANIF_ONLINE，Eth控制器模式是否为ETH_MODE_ACTIVE等。

2.Check the controller and channel status. Check in sequence whether the controller mode is CANIF_CS_STARTED, whether the Pdu mode is CANIF_ONLINE, and whether the Eth controller mode is ETH_MODE_ACTIVE, and so on.

3.排查中断和调度问题，首先可以通过Debug断点的方式查看收发中断是否能正常进入以及Xcp_MainFunction是否正常调度。

3.Check interrupt and scheduling issues. First, you can use Debug breakpoints to check whether the transmit/receive interrupts can be entered normally and whether Xcp_MainFunction is scheduled normally.

4.XCP链路排查：

4.XCP link troubleshooting:

   命令方向：CONNECT命令是否能依次进入到CanIf_RxIndication、Xcp_RxIndication、Xcp_ProcessCommand函数，响应是否能经由Xcp_Transmit、CanIf_Transmit返回。

   Command direction: Whether the CONNECT command can sequentially enter the CanIf_RxIndication, Xcp_RxIndication, and Xcp_ProcessCommand functions, and whether the response can be returned via Xcp_Transmit and CanIf_Transmit.

   数据方向：DAQ上传时是否能进入Xcp_MainFunction的DAQ处理路径，ODT打包的变量地址是否与A2L一致，EventChannel触发周期是否配置；标定DOWNLOAD写入后变量地址是否被正确修改。

   Data direction: Whether DAQ upload can enter the DAQ processing path of Xcp_MainFunction, whether the variable addresses packed by ODT are consistent with the A2L, whether the EventChannel trigger period is configured; and whether the variable address is correctly modified after the calibration DOWNLOAD write.


附录 A - 变体 (Appendix A - Variants)
==========================================================================

1 为什么要使用变体 (Why Use Variants)
----------------------------------------------------------------------------

以 XcpRxPdu 配置为例，同一 ECU 软件逻辑在不同变体下仅 XCP 接收 PDU 的配置参数不同，差异在于：

Taking the XcpRxPdu configuration as an example, the same ECU software logic differs only in the configuration parameters of the XCP receive PDU under different variants. The differences are as follows:


1.不同 CAN 通道接入时，XcpRxPdu 引用的 CanIfRxPduCfg 不同（变体 A 走 CAN0，变体 B 走 CAN1）；

1.When different CAN channels are connected, the CanIfRxPduCfg referenced by XcpRxPdu is different (Variant A uses CAN0, Variant B uses CAN1);

2.不同 Master 工具对接时，XcpRxPdu 的 CAN ID 不同（变体 A 用 0x7E0，变体 B 用 0x7E5）；

2.When interfacing with different Master tools, the CAN ID of XcpRxPdu is different (Variant A uses 0x7E0, Variant B uses 0x7E5);

3.个别配置项存在/不存在（变体 A 启用 XCP over CAN 需配置 XcpRxPdu，变体 B 改用 XCP over Eth 时无 XcpRxPdu）。

3.Some configuration items exist or do not exist (Variant A needs to configure XcpRxPdu when enabling XCP over CAN, while Variant B has no XcpRxPdu when switching to XCP over Eth).


不使用变体时需维护多套独立工程；使用变体时只需一套工程配合多组变体配置，编译时根据变体选择对应配置。

Without variants, multiple independent projects need to be maintained; with variants, only one project is needed together with multiple sets of variant configurations, and the corresponding configuration is selected according to the variant at compile time.


2 默认情况如下图所示，Variants 选择框为灰色，表示未开启变体 (Default: the Variants box is grayed out, indicating variants are disabled)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc018.png
    :align: center

3 开启变体 (Enable Variants)
----------------------------------------------------------

步骤 1：右键芯片选择 Configure Variants

Step 1: Right-click the chip and select Configure Variants.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc019.png
    :align: center

步骤 2：在新弹出的窗口中点击 Add 按钮添加变体，并勾选需要支持变体的模块。

Step 2: In the newly popped-up window, click the Add button to add variants, and check the modules that need to support variants.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc021.png
    :align: center

以添加两个变体为例：Value_0、Value_1。

Take adding two variants as an example: Value_0 and Value_1.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc022.png
    :align: center

这里用 XCP 示范。

XCP is used here as an example.

此时，可通过变体选择框，选择要配置的变体，如下图所示。

At this point, you can select the variant to be configured through the variant selection box, as shown in the figure below.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc023.png
    :align: center

步骤 3：可按如下步骤配置变体。

Step 3: Configure the variants according to the following steps.

右键具体配置项(这里以 XcpRxPdu 配置举例)，如果 Edit Variants 选项为亮色，则表示支持变体，否则不支持变体。

Right-click a specific configuration item (here, the XcpRxPdu configuration is taken as an example). If the Edit Variants option is highlighted, it means variants are supported; otherwise, variants are not supported.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc024.png
    :align: center

在弹窗中选择 Detailed configuration of variance，然后点击 Finish。

Select Detailed configuration of variance in the pop-up window, and then click Finish.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc025.png
    :align: center

此时可看到 XcpRxPdu 多了一个红色 V，表示已启用变体，此时是配置 Value_0 变体。若需要配置其他变体，可以更换工具界面左上角的变体信息。

At this point, you can see that a red V has been added to XcpRxPdu, indicating that the variant is enabled, and the Value_0 variant is being configured. To configure other variants, you can change the variant information in the upper left corner of the tool interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/XCP/swc026.png
    :align: center
