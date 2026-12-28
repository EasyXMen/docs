======================
ModeManagement
======================

1 术语与简写 (Terms and Abbreviations)
============================================================================

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explain)
    * - BSW
      - Basic Software
      - 基础软件层(Basic software layer)
    * - BswM
      - Basic Software Mode Manage
      - 基础软件模式管理器(Basic software mode manager)
    * - MCAL
      - Microcontroller Abstraction Layer
      - 微控制器抽象层(Microcontroller Abstraction Layer)
    * - ComM
      - Communication Manager module
      - 通信管理器模块(Communication Manager Module)
    * - EcuM
      - ECU State Manager module ECU
      - ECU状态管理器模块(ECU State Manager Module)
    * - SchM
      - Scheduler Module
      - 调度程序模块(Scheduler module)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)

2 简介 (Introduction)
============================================

2.1 文档介绍 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行模式管理栈集成,包括EcuM和BswM等模块。

This integration manual is used to guide customers in integrating the mode management stack, including modules such as EcuM and BswM.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

模式管理协议栈各配置模块的功能介绍，参见集成需求章节。

For an introduction to the functions of each configuration module of the mode management protocol stack, see the integration requirements chapter.

使用模式管理协议栈源码和配置工具，进行模式管理协议栈的集成的步骤。

The steps for integrating the mode management protocol stack using the mode management protocol stack source code and configuration tool.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - EcuM
      - ECU状态管理模块，管理ECU状态的转换(ECU state management module, managing the transition of ECU states)
    * - BswM
      - 基础软件模式管理模块，管理基础软件组件的模式(Basic software mode management module, manages the modes of basic software components)
    * - ComM
      - 模式管理和通信控制的决策者，处于整个模式管理协议栈的顶端(The decision-maker for mode management and communication control, situated at the top of the entire mode management protocol stack.)

.. list-table::
    :header-rows: 1

    * - 步骤(Step)
      - 操作(Operation)
      - 说明(Description)
    * - 1
      - ORIENTAIS Studio配置工具工程搭建和模式管理协议栈模块加载(ORIENTAIS Studio configuration tool project setup and mode management protocol stack module loading)
      - 若配置工具已经搭建，则仅需进行模式管理协议栈模块的加载操作。(If the configuration tool has already been set up, only the loading operation of the mode management protocol stack module is required.)
    * - 2
      - 模块配置及配置文件生成(Module configuration and configuration file generation)
      - NA
    * - 3
      - 代码集成(Code integration)
      - 现有工程、模式管理协议栈源代码和配置生成文件的集成。(Integration of source code and configuration generation files for the existing engineering and mode management protocol stack.)
    * - 4
      - 验证测试(Verification testing)
      - NA

3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/developFlow.png
    :align: center

通讯栈的集成分为两种方式：1.自上而下基于SWC集成。2.基于BSW集成。若具备 SWC 工具的使用权限，可参照4.2章节进行相应操作；反之，则请参照4.3章节完成。

The integration of the communication stack is divided into two methods: 1. Top-down integration based on SWC. 2. Integration based on BSW. If you have the usage permission for the SWC tool, you can refer to Chapter 4.2 for corresponding operations; otherwise, please refer to Chapter 4.3 to complete.


3.2 基于SWC集成 (Integration Based on SWC)
--------------------------------------------------------------------------------------

下面演示如何通过SWC工具导入服务组件、链接组件端口以及如何通过SWC工具导出萃取文件以在BSW工具生成模式管理模块的配置等。

The following demonstrates how to import service components through the SWC tool, link component ports, and export extraction files through the SWC tool to generate configurations for the mode management module in the BSW tool, etc.


3.2.1 服务封装arxml生成 (Service encapsulation ARXML generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

服务封装的arxml需要通过BSW工具生成，用户可以基于生成的arxml在matlab的simulink进行编辑修改。

The arxml encapsulated by the service needs to be generated through the BSW tool. Users can edit and modify based on the generated arxml in MATLAB's Simulink.

下面展示如何通过orientais工具生成服务封装的arxml。

The following demonstrates how to generate the arxml encapsulated by the service using the orientais tool.


在Bsw工具右键点击芯片在configure处点击Update SeriviceComponents All：

Right-click the chip in the Bsw tool and click Update SeriviceComponents All under configure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc009.png
    :align: center

完成后会在ServiceComponents文件夹下面生成serviceComponent.arxml文件：

After completion, a serviceComponent.arxml file will be generated in the ServiceComponents folder:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc010.png
    :align: center

3.2.2 服务封装导入 (Service Encapsulation Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

打开SWC工具界面,新建一个工程,导入服务封装arxml，如下图所示:

Open the SWC tool interface, create a new project, and import the service encapsulation ARXML, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc001.png
    :align: center

3.2.3 应用组件导入 (Application Component Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

点击工具界面左上角箭头出图标导入应用组件的arxml文件，如下图所示：

Click the arrow icon in the upper left corner of the tool interface to import the ARXML file of the application component, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc002.png
    :align: center

3.2.4 连接应用组件、服务组件端口 (Connecting Application Components and Service Component Ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition component 连接应用组件端口与服务组件端口。如下图，将 ComM 服务组件的 ComM_UR_ComMUser_ECU_ComM_CurrentComMode_APP_UR_ComMUser_ECU 端口与DemApp 应用组件的 UR_ComMUser_ECU 端口连接。

Connect the application component ports and service component ports in the Composition component. As shown in the figure below, connect the ComM_UR_ComMUser_ECU_ComM_CurrentComMode_APP_UR_ComMUser_ECU port of the ComM service component to the UR_ComMUser_ECU port of the DemApp application component.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc003.png
    :align: center

可点击 Auto Connect 按钮，自动批量连接应用组件与服务组件端口。关于自动连接的规则，可参考 SWC Builder 用户手册。

Click the Auto Connect button to automatically connect application component and service component ports in batches. For rules on automatic connection, refer to the SWC Builder User Manual.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc004.png
    :align: center

3.2.5 萃取文件导出 (Extraction File Export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


双击创建的System,将左边的Ecu左键点击拖到右边的Ecu下,完成映射。

Double-click the created System, left-click and drag the Ecu on the left under the Ecu on the right to complete the mapping.

最后右键点击Ecu,创建萃取文件。

Finally, right-click the Ecu to create an extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/swc005.png
    :align: center

3.2.6 Os-Rte同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


3.2.6.1 萃取文件导入 (Extraction file import)
********************************************************************************************

打开新建的BSW工程，右键ECU,点击Import EcuExtract File。

Open the newly created BSW project, right-click ECU, and click Import EcuExtract File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw001.png
    :align: center

3.2.6.2 萃取文件更新 (Extraction file update)
********************************************************************************************

同步RTE-OS之前首先需要同步一下萃取文件。右键点击Rte选择Open With Rte Editor。然后在界面上点击Synchronize ECU Extract。

Before synchronizing RTE-OS, you first need to synchronize the extraction file. Right-click on Rte and select Open With Rte Editor. Then click Synchronize ECU Extract on the interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw002.png
    :align: center

3.2.6.3 Rte-Os同步 (Rte-Os synchronization)
****************************************************************************************

为了让TimeEvent关联到OS的Alarm以生成对应的周期TASK调用和Runnable,需要同步RTE-OS。

To enable TimeEvent to be associated with the OS's Alarm to generate the corresponding periodic TASK calls and Runnable, the RTE-OS needs to be synchronized.

同步RTE-OS之前需要更新一下所有模块的模块描述文件。右键点击ECU选择Update Bswmd All。

Before synchronizing the RTE-OS, you need to update the module description files of all modules. Right-click on the ECU and select Update Bswmd All.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw003.png
    :align: center

下一步同样右键点击ECU选择Synchronized Rte/IRte-OS,进行RTE-OS同步。

Next, similarly right-click the ECU and select Synchronized Rte/IRte-OS to perform RTE-OS synchronization.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw004.png
    :align: center

3.2.6.4 APP文件生成 (APP file generation)
************************************************************************************

用户代码可以定义在生成的APP文件中。本示例通过SWC导入了EcuMApp/BswMApp应用组件,可使用Rte生成对应的APP.c。用户可以在APP文件中自行设计接口内部逻辑。

User code can be defined in the generated APP file. This example imports the EcuMApp/BswMApp application components via SWC, and the corresponding APP.c can be generated using Rte. Users can design the internal logic of the interface themselves within the APP file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw005.png
    :align: center

3.2.7 协议栈模块配置 (Protocol Stack Module Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - EcuM
      - EcuM_参考手册(EcuM_Reference_Manual)
    * - BswM
      - BswM_参考手册(BswM_Reference_Manual)
    * - ComM
      - ComM_参考手册(ComM_Reference_Manual)

3.3 基于BSW集成 (Integration Based on BSW)
------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Importing Requirement Documents)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



在通信协议栈集成过程导入DBC后会自动添加模式管理协议栈相关模块，选择Validate All对本通信栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After importing the DBC during the integration of the communication protocol stack, the related modules of the mode management protocol stack will be automatically added. Select Validate All to validate the configuration options of this communication stack. If no error message is displayed, the validation is passed. If there is an error message, modify it according to the error prompt.



模块的具体配置详细介绍，参见4.2.5表格内各模块配置参考文档。

For detailed information on the specific configuration of the modules, refer to the configuration reference documents for each module in Table 4.2.5.



3.3.2 IRte-Os同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Irte-OS同步步骤可以参考4.2.4.3。

The Irte-OS synchronization steps can be referred to in 4.2.4.3.



3.4 配置代码生成 (Configuration Code Generation)
------------------------------------------------------------------------------------------------

3.4.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在ORIENTAIS Stuido主界面左方，依次选择对应的模式管理协议栈，单击右键弹出Validate 和Generate 菜单。

In the main interface of ORIENTAIS Studio, on the left side, select the corresponding mode management protocol stack in sequence, right-click to pop up the Validate and Generate menus.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/bsw006.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
====================================================================================================================================================

对于集成过程中，模式管理协议栈特殊要求和用户经常出现的问题，归类总结形成模式管理协议栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for the mode management protocol stack and common user issues are categorized and summarized to form a checklist of integration constraints for the mode management protocol stack. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 模式管理栈的初始化顺序为：EcuM_Init， BswM_Init，ComM_Init。一般EcuM_Init在工程的main函数中调用，BswM由EcuM的EcuM_StartupTwo完成初始化，其他模块由BswM的action初始化。(The initialization sequence of the mode management stack is: EcuM_Init, BswM_Init, ComM_Init. Generally, EcuM_Init is called in the main function of the project, BswM is initialized by EcuM_StartupTwo of EcuM, and other modules are initialized by the action of BswM.)
    * - 2
      - 周期函数(Periodic function)
      - 各个模块的主函数需要背周期调用执行。(The main functions of each module need to be called and executed periodically.)
    * - 3
      - 堆栈(Stack)
      - 用户需确保为任务堆栈和中断堆栈分配足够的堆栈空间。(Users must ensure that sufficient stack space is allocated for the task stack and interrupt stack.)
    * - 4
      - 头文件(Header file)
      - 添加模式管理协议栈代码之后，用户需更新集成开发工具中的头文件路径。(After adding the mode management protocol stack code, users need to update the header file paths in the integrated development tool.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
==============================================================================================================================================================

下面以CAN通道为例讲解如何集成模式管理功能以及功能集成后的现象。

The following uses the CAN channel as an example to explain how to integrate the mode management function and the phenomena after the function is integrated.


5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

模式管理协议栈调度集成步骤如下：

The steps for integrating mode management protocol stack scheduling are as follows:


1.模式管理协议栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Mode management protocol stack scheduling integration requires troubleshooting one by one and implementing the issues listed in the integration constraint checklist to avoid integration errors.

2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


注意： Demo的被动唤醒要求网络管理报文携带PNC17或PNC29,且PncBit为1。

Note: The passive wake-up of the Demo requires the network management message to carry PNC17 or PNC29, and the PncBit is 1.


.. code-block:: c

        // 工程的main函数中调用EcuM_Init初始化EcuM，完成上电的Startup_I阶段（In the project's main function, EcuM_Init is called to initialize EcuM, completing the Startup_I phase during power-up）
        void core0_main(void)
        {
            EcuM_Init();
            while (1)
            {
            }
        }
        // 在EcuM_StartupTwo进行BswM模块的初始化，启动OS等，完成上电的Startup_II阶段（In EcuM_StartupTwo, the BswM module is initialized, the OS is started, etc., completing the Startup_II phase during power-up）
        TASK(iSoft_Auto_DEFAULT_OsTask_Init)
        {
            
            EcuM_StartupTwo();
            
            if (E_OK != TerminateTask())
            {
                while(1) /* PRQA S 2740 */ /* VL_Rte_CodeUnreachable */
                {
                    /* dead loop */
                }
            }
        }

        //周期TASK周期调用模式管理模块的主函数以实现模式管理状态机运转以及模式仲裁和控制（The periodic task periodically calls the main function of the mode management module to run the mode management state machine and to perform mode arbitration and control）
       TASK(iSoft_Auto_OsTask_10ms_BSW)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
        {
            
            EventMaskType eventMask;/* PRQA S 1532 */ /* VL_QAC_OneFunRef */
            while (1) /* PRQA S 2740 */ /* VL_Rte_Standard */
            {
                (void)WaitEvent(iSoft_Auto_OsEvent_10ms_BSW_0 | iSoft_Auto_OsEvent_10ms_BSW_1);
                (void)GetEvent(iSoft_Auto_OsTask_10ms_BSW, &eventMask);

                (void)ClearEvent(eventMask);
                /* Position:0 */
                if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
                {
                    BswM_MainFunction();
                }

                /* Position:1 */
                if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_1) != 0U )
                {
                    ComM_MainFunction_ComMCh_ECU();
                }
                /* Position:2 */
                if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
                {
                    EcuM_MainFunction();
                }
            }
        }
        //下面周期调用BswM的APP函数（The following periodically calls the BswM APP function）
        TASK(iSoft_Auto_OsTask_100ms)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
        {
            
            EventMaskType eventMask;/* PRQA S 1532 */ /* VL_QAC_OneFunRef */
            while (1) /* PRQA S 2740 */ /* VL_Rte_Standard */
            {
                (void)WaitEvent(iSoft_Auto_OsEvent_100ms_0);
                (void)GetEvent(iSoft_Auto_OsTask_100ms, &eventMask);

                (void)ClearEvent(eventMask);
                /* Position:0 */
                if ((eventMask &  iSoft_Auto_OsEvent_100ms_0) != 0U )
                {
                    /* SWC:BswM_ECUNetworkManager_APP */
                    (void)BswM_Mode_Mainfunction();
                }

                /* Position:1 */
                if ((eventMask &  iSoft_Auto_OsEvent_100ms_0) != 0U )
                {
                    /* SWC:BswM_ECUNetworkManager_APP */
                    (void)BswM_NetControl_Mainfunction();
                    Rte_Post_SR_BswM_NetControl_Mainfunction_BswM_ECUNetworkManager_APP();
                }
            }
        }

        /**
        * Icu wake-up edge notification for the CAN wake channel
        * (IcuConf_IcuChannel_IcuChannel_Can).
        */
        void Icu_WukEdgeDetNotification_Can(void)
        {
            EcuM_DisableWakeupSources(EcuMWakeupSource_CAN);
            EcuM_SetWakeupEvent(EcuMWakeupSource_CAN);
            CanNm_ConfirmPnAvailability(0u); //若不支持cantrcv或cantrcv不支持唤醒，则需要调用该函数，否则由cantrcv调用（If CAN transceiver (CanTrcv) is not supported, or CanTrcv does not support wake-up, this function must be called; otherwise, it is called by CanTrcv）
        }




5.2 验证结果 (Verification Results)
----------------------------------------------------------------------


1.系统启动后，由于没有合法唤醒源，BswM仲裁后，ECU将进入休眠状态。此时无CAN报文发送。

1.After the system starts, since there is no valid wake-up source, the ECU will enter sleep mode after BswM arbitration. At this time, no CAN messages are sent.



.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/funtionpresentation1.png
    :align: center

2.使用上位机给ECU周期发送ID为0x500 - 0X5ff的Nm报文，其中Nm报文携带PNC17,且PncBit为1。（PNC29也可以唤醒）

2.Use the host computer to periodically send Nm messages with IDs from 0x500 to 0x5FF to the ECU, where the Nm messages carry PNC17 and the PncBit is 1. (PNC29 can also wake up.)


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/funtionpresentation2.png
    :align: center

3.暂停上位机周期发送Nm报文，等待一段时间，可以观察ECU暂停发送所有报文，此时由于网络管理通道进入NO_COMM状态，BswM仲裁后，ECU又进入休眠状态。

3.Pause the host computer from periodically sending NM messages, wait for a period of time, and you can observe that the ECU stops sending all messages. At this time, because the network management channel enters the NO_COMM state, after BswM arbitration, the ECU enters the sleep state again.


具体现象细节可以查看模式管理实操部分.

For specific details of the phenomenon, please refer to the practical operation section of pattern management.



6 常用状态机以及常见问题调试指导 (Common State Machines and Troubleshooting Guide for Common Issues)
======================================================================================================================================================================================================

6.1 模式管理相关的状态机 (State Machines Related to Mode Management)
--------------------------------------------------------------------------------------------------------------------------------------

6.1.1 EcuM状态机 (EcuM State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/statemachine.png
    :align: center

.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - STARTUP
      - 完成上电操作，包括初始化Driver、Bsw模块，启动OS等。此时EcuM处于上电阶段，EcuM的状态机处于StartUp状态。(Complete the power-on operation, including initializing the Driver and Bsw modules, starting the OS, etc. At this time, EcuM is in the power-on phase, and the state machine of EcuM is in the StartUp state.)
    * - SLEEP
      - 由BswM仲裁来控制ECU进入休眠流程。需要设置ShutdownTarget为SLEEP。休眠流程完成后，将设置mcu为休眠状态，此时EcuM的状态机处于Sleep状态。(The ECU sleep process is controlled by BswM arbitration. The ShutdownTarget needs to be set to SLEEP. After the sleep process is completed, the MCU will be set to sleep state, and at this time the state machine of EcuM is in Sleep state.)
    * - RUN
      - 上电之后，由BswM设置EcuM的状态为RUN。此时mcu处于运行状态。(After power-on, BswM sets the EcuM state to RUN. At this time, the MCU is in the running state.)
    * - SHUTDOWN
      - 由BswM仲裁来控制ECU进入下电流程。需要设置ShutdownTarget为OFF，下电之后，mcu将处于下电状态，此时EcuM的状态机处于Shutdown状态。(The BswM arbitration controls the ECU to enter the power-down process. The ShutdownTarget needs to be set to OFF. After power-down, the MCU will be in a powered-off state, and at this time the EcuM state machine is in the Shutdown state.)

6.1.2 模式管理协议栈程序流 (Mode Management Protocol Stack Program Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/ModeManagement/codeFlow.png
    :align: center

6.2 常见问题调试指导 (Common Problem Debugging Guide)
----------------------------------------------------------------------------------------------------------


1.上电失败（Power-on failure）
    如果是OS无法启动，可以排查是否正确初始化mcu以及mcu的时钟、锁相环等。如果是启动后立刻下电，则需要排查BswM是否配置了下电的Rule，排查Rule的Expressio，例如当没有合法唤醒源的时候进行下电流程等。

    If the OS fails to start, check whether the MCU is correctly initialized and whether the MCU clock, phase-locked loop, etc. are correct. If it powers off immediately after startup, check whether BswM has configured a power-off rule and check the rule's Expression, for example, performing the power-off process when there is no valid wake-up source.

----



2.无法通过报文唤醒ECU（Unable to wake up the ECU via message）
    首先排查EcuM是否配置了唤醒源，再检查是否调用了EcuM_SetWakeupEvent并且传入配置的唤醒源Id。（一般可以使用ICU触发中断方式，在中断服务函数中调用EcuM_SetWakeupEvent）。然后：

    First, check whether EcuM is configured with a wake-up source, then check whether EcuM_SetWakeupEvent is called and the configured wake-up source ID is passed in. (Generally, the ICU interrupt trigger method can be used, and EcuM_SetWakeupEvent is called in the interrupt service function). Then:


1.先确认唤醒源是否关联了网络管理通道EcuMComMChannelRef和校验超时EcuMValidationTimeout，若均有配置，则检查EcuM_CheckValidation是否验证该唤醒源并且设置唤醒源合法。

1.First confirm whether the wake-up source is associated with the network management channel EcuMComMChannelRef and the validation timeout EcuMValidationTimeout. If both are configured, then check whether EcuM_CheckValidation verifies the wake-up source and sets the wake-up source as valid.


2.若没有配置EcuMComMChannelRef，则检查EcuM_StartWakeupSource函数中有没有正确调用CanSM_StartWakeupSource。
检查报文是否是网络管理报文，如果是网络管理报文，则检查CanNm有没有正确处理该报文并且上报ComM被动唤醒。最后可以检查ComM_CommunicationAllowed是否调用。

2.If EcuMComMChannelRef is not configured, check whether CanSM_StartWakeupSource is correctly called in the EcuM_StartWakeupSource function.
Check whether the message is a network management message. If it is a network management message, check whether CanNm correctly handles the message and reports passive wake-up to ComM. Finally, check whether ComM_CommunicationAllowed is called.

