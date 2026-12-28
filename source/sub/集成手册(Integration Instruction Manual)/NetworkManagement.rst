============================================
NetworkManagement
============================================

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
    * - CanSm
      - CAN State Manager module
      - Can状态管理器模块(Can state manager module)
    * - CanNm
      - CAN Network Manager module
      - Can网络管理模块(Can network management module)
    * - EthSm
      - ETH State Manager module
      - 以太网状态管理器模块(Ethernet Status Manager Module)
    * - UdpNm
      - Udp Network Manager module
      - Udp网络管理模块(UDP network management module)
    * - LinSm
      - Lin State Manager module
      - Lin状态管理器模块(Lin State Manager Module)
    * - Nm
      - Network Manager interface module
      - 通信管理接口层模块(Communication management interface layer module)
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
==========================================

2.1 文档介绍 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行网络管理栈集成,包括CanNm,CanSM,UdpNm,EthSM,Nm,ComM等模块。分别介绍基于SWC和基于BSW两种不同的集成方式。

This integration manual is used to guide customers in network management stack integration, including modules such as CanNm, CanSM, UdpNm, EthSM, Nm, ComM, etc. It introduces two different integration approaches: SWC-based and BSW-based.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

网络管理协议栈各配置模块的功能介绍，参见集成需求章节。

For an introduction to the functions of each configuration module in the network management protocol stack, see the integration requirements chapter.


使用网络管理协议栈源码和配置工具，进行网络管理协议栈的集成的步骤。

Steps for integrating the network management protocol stack using the source code of the network management protocol stack and configuration tools.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - CanNm
      - Can总线网络管理模块，管理CAN网络管理报文的分发(CAN bus network management module, manages the distribution of CAN network management messages)
    * - UdpNm
      - Udp网络管理模块，管理以太网网络管理报文的分发(UDP network management module, managing the distribution of Ethernet network management messages)
    * - CanSM
      - CAN总线状态管理器，控制CAN通道的模式(CAN bus state manager, controls the mode of the CAN channel)
    * - EthSM
      - 以太网状态管理器，控制以太网通道的模式(Ethernet state manager, controls the mode of the Ethernet channel)
    * - LinSM
      - Lin总线状态管理器，控制Lin通道的模式(Lin bus state manager, controls the mode of the Lin channel)
    * - Nm
      - 网络管理接口层，为所有总线类型的特定网络管理模块提供统一API(Network management interface layer, providing a unified API for specific network management modules of all bus types.)
    * - ComM
      - 网络管理和通信控制的决策者，处于整个网络管理协议栈的顶端(Decision-makers for network management and communication control, positioned at the top of the entire network management protocol stack)

.. list-table::
    :header-rows: 1

    * - 步骤(Step)
      - 操作(Operation)
      - 说明(Description)
    * - 1
      - ORIENTAIS Stuido配置工具工程搭建和网络管理协议栈模块加载(ORIENTAIS Studio configuration tool project setup and network management protocol stack module loading)
      - 若配置工具已经搭建，则仅需进行网络管理协议栈模块的加载操作。(If the configuration tool has already been set up, only the loading operation of the network management protocol stack module is required.)
    * - 2
      - 模块配置及配置文件生成(Module configuration and configuration file generation)
      - NA
    * - 3
      - 代码集成(Code integration)
      - 现有工程、网络管理协议栈源代码和配置生成文件的集成。(Integration of existing engineering, network management protocol stack source code, and configuration generation files.)
    * - 4
      - 验证测试(Verification testing)
      - NA

3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/developFlow.png
    :align: center

通讯栈的集成分为两种方式：1.自上而下基于SWC集成。2.基于BSW集成。若具备 SWC 工具的使用权限，可参照4.2章节进行相应操作；反之，则请参照4.3章节完成。

The integration of the communication stack is divided into two methods: 1. Top-down integration based on SWC. 2. Integration based on BSW. If you have the usage permission for the SWC tool, you can refer to Chapter 4.2 for corresponding operations; otherwise, please refer to Chapter 4.3 to complete.


3.2 基于SWC集成 (Integration Based on SWC)
------------------------------------------------------------------------------------

下面演示如何通过SWC工具导入服务组件、链接组件端口以及如何通过SWC工具导出萃取文件以在BSW工具生成网络管理模块的配置等。

The following demonstrates how to import service components through the SWC tool, link component ports, and export extraction files via the SWC tool to generate the configuration of the network management module in the BSW tool, etc.


3.2.1 服务封装arxml生成 (Service encapsulation ARXML generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

服务封装的arxml需要通过BSW工具生成，用户可以基于生成的arxml在matlab的simulink进行编辑修改。

The arxml encapsulated by the service needs to be generated through the BSW tool. Users can edit and modify based on the generated arxml in MATLAB's Simulink.

下面展示如何通过orientais工具生成服务封装的arxml。

The following demonstrates how to generate the arxml encapsulated by the service using the orientais tool.


在Bsw工具右键点击芯片在configure处点击Update SeriviceComponents All：

Right-click the chip in the Bsw tool and click Update SeriviceComponents All under configure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc009.png
    :align: center

完成后会在ServiceComponents文件夹下面生成serviceComponent.arxml文件：

After completion, a serviceComponent.arxml file will be generated in the ServiceComponents folder:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc010.png
    :align: center

3.2.2 需求文件和服务封装导入 (Import of Requirement Documents and Service Encapsulation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dbc文件导入方式参考通信栈集成手册。

Refer to the communication stack integration manual for the Dbc file import method.

打开SWC工具界面,新建一个工程,导入服务封装arxml，如下图所示:

Open the SWC tool interface, create a new project, and import the service encapsulation arxml, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc001.png
    :align: center

3.2.3 应用组件导入 (Application Component Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

点击工具界面左上角箭头出图标导入应用组件的arxml文件，如下图所示：

Click the arrow icon in the upper left corner of the tool interface to import the ARXML file of the application component, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc002.png
    :align: center

3.2.4 连接应用组件、服务组件端口 (Connecting Application Components and Service Component Ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition component 连接应用组件端口与服务组件端口。如下图，将 ComM 服务组件的 ComM_UR_ComMUser_ECU_ComM_CurrentComMode_APP_UR_ComMUser_ECU 端口与ComMApp 应用组件的 UR_ComMUser_ECU 端口连接。

Connect the application component ports and service component ports in the Composition component. As shown in the figure below, connect the ComM_UR_ComMUser_ECU_ComM_CurrentComMode_APP_UR_ComMUser_ECU port of the ComM service component to the UR_ComMUser_ECU port of the ComMApp application component.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc003.png
    :align: center

可点击 Auto Connect 按钮，自动批量连接应用组件与服务组件端口。关于自动连接的规则，可参考 SWC Builder 用户手册。

Click the Auto Connect button to automatically connect application component and service component ports in batches. For rules on automatic connection, refer to the SWC Builder User Manual.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc004.png
    :align: center

3.2.5 萃取文件导出 (Extraction File Export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


双击创建的System,将左边的Ecu左键点击拖到右边的Ecu下,完成映射。

Double-click the created System, left-click and drag the Ecu on the left under the Ecu on the right to complete the mapping.

最后右键点击Ecu,创建萃取文件。

Finally, right-click the Ecu to create an extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc005.png
    :align: center

3.2.6 Os-Rte同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


3.2.6.1 萃取文件导入 (Extraction file import)
******************************************************************************************

打开新建的BSW工程，右键ECU,点击Import EcuExtract File。

Open the newly created BSW project, right-click ECU, and click Import EcuExtract File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw001.png
    :align: center

3.2.6.2 萃取文件更新 (Extraction file update)
********************************************************************************************

同步RTE-OS之前首先需要同步一下萃取文件。右键点击Rte选择Open With Rte Editor。然后在界面上点击Synchronize ECU Extract。

Before synchronizing RTE-OS, you first need to synchronize the extraction file. Right-click on Rte and select Open With Rte Editor. Then click Synchronize ECU Extract on the interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw002.png
    :align: center

3.2.6.3 Rte-Os同步 (Rte-Os synchronization)
****************************************************************************************

为了让TimeEvent关联到OS的Alarm以生成对应的周期TASK调用和Runnable,需要同步RTE-OS。

To enable TimeEvent to be associated with the OS's Alarm to generate the corresponding periodic TASK calls and Runnable, the RTE-OS needs to be synchronized.

同步RTE-OS之前需要更新一下所有模块的模块描述文件。右键点击ECU选择Update Bswmd All。

Before synchronizing the RTE-OS, you need to update the module description files of all modules. Right-click on the ECU and select Update Bswmd All.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw003.png
    :align: center

下一步同样右键点击ECU选择Synchronized Rte/IRte-OS,进行RTE-OS同步。

Next, similarly right-click the ECU and select Synchronized Rte/IRte-OS to perform RTE-OS synchronization.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw004.png
    :align: center

3.2.6.4 APP文件生成 (APP file generation)
**********************************************************************************

用户代码可以定义在生成的APP文件中。本示例通过SWC导入了ComMAPP应用组件,可使用Rte生成对应的ComMAPP.c。用户可以在APP文件中自行设计接口内部逻辑。

User code can be defined in the generated APP file. This example imports the ComMAPP application component via SWC, and the corresponding ComMAPP.c can be generated using Rte. Users can design the internal logic of the interface themselves in the APP file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw005.png
    :align: center

3.2.7 协议栈模块配置 (Protocol Stack Module Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - CanNm
      - 参考手册_CanNm(CanNm_Reference_Manual)
    * - CanSM
      - 参考手册_CanSm(CanSm_Reference_Manual)
    * - UdpNm
      - 参考手册_UdpNm(UdpNm_Reference_Manual)
    * - Nm
      - 参考手册_Nm(Nm_Reference_Manual)
    * - ComM
      - 参考手册_ComM(ComM_Reference_Manual)

3.3 基于BSW集成 (Integration Based on BSW)
--------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Importing Requirement Documents)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在通信协议栈集成过程导入DBC后会自动添加网络管理协议栈相关模块，选择Validate All对本通信栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After importing the DBC during the integration of the communication protocol stack, the related modules of the network management protocol stack will be automatically added. Select Validate All to validate the configuration options of this communication stack. If there is no error prompt information, the validation is passed. If there is any error information, please modify it according to the error prompt.



模块的具体配置详细介绍，参见4.2.7表格内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in Table 4.2.7.



3.3.2 IRte-Os同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Irte-OS同步步骤可以参考4.2.6.3。

The Irte-OS synchronization steps can be referred to in section 4.2.6.3.



3.4 配置代码生成 (Configuration Code Generation)
------------------------------------------------------------------------------------------------

3.4.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在ORIENTAIS Stuido主界面左方，依次选择对应的网络管理栈，单击右键弹出Validate 和Generate 菜单。

In the main interface of ORIENTAIS Studio, on the left side, select the corresponding network management stack in sequence, right-click to pop up the Validate and Generate menus.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/bsw006.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
==================================================================================================================================================

对于集成过程中，网络管理协议栈特殊要求和用户经常出现的问题，归类总结形成网络管理协议栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for the network management protocol stack and common user issues are categorized and summarized to form a checklist of integration constraints for the network management protocol stack. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - CAN网络管理栈的初始化顺序为：Can_Init， CanIf_Init， CanSM_Init ，CanNm_Init Nm_Init，ComM_Init。以太网网络管理协议栈初始化顺序为：Eth_Init ， EthIf_Init ， SoAd_Init ， EthSM_Init ，UdpNm_Init , Nm_Init ， ComM_Init。(The initialization sequence of the CAN network management stack is: Can_Init, CanIf_Init, CanSM_Init, CanNm_Init, Nm_Init, ComM_Init. The initialization sequence of the Ethernet network management protocol stack is: Eth_Init, EthIf_Init, SoAd_Init, EthSM_Init, UdpNm_Init, Nm_Init, ComM_Init.)
    * - 2
      - 周期函数(Periodic function)
      - 各个模块的主函数需要被周期调用执行。如果没有开启PNC或者协同睡眠不需要周期调用NmIf的周期函数。(The main functions of each module need to be called and executed periodically. If PNC is not enabled or cooperative sleep is not required, there is no need to periodically call the periodic functions of NmIf.)
    * - 3
      - 堆栈(Stack)
      - 用户需确保为任务堆栈和中断堆栈分配足够的堆栈空间。(Users must ensure that sufficient stack space is allocated for the task stack and interrupt stack.)
    * - 4
      - 头文件(Header file)
      - 添加网络管理协议栈代码之后，用户需更新集成开发工具中的头文件路径。 调用通信栈API的源文件，需要包含通信栈的头文件。(After adding the network management protocol stack code, users need to update the header file paths in the integrated development tool. Source files that call the communication stack API need to include the header files of the communication stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
==============================================================================================================================================================

下面以CAN通道为例讲解如何集成网络管理功能以及功能集成后的现象。

The following uses the CAN channel as an example to explain how to integrate the network management function and the phenomena after the function is integrated.


5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

网络管理协议栈调度集成步骤如下：

The steps for integrating scheduling in the network management protocol stack are as follows:


1.网络管理协议栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Network management protocol stack scheduling integration requires troubleshooting one by one and implementing the issues listed in the integration constraint checklist to avoid integration errors.

2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


初始化顺序可参考下图：

The initialization order can refer to the following figure:



.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc008.png
    :align: center

.. code-block:: c


        //周期TASK周期调用网络管理模块的主函数以实现网络管理状态机运转以及网络管理报文的传输（The periodic task periodically calls the main function of the Network Management module to run the network management state machine and transmit network management messages）
        TASK(iSoft_Auto_OsTask_5ms_BSW)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
        {
            
            EventMaskType eventMask;/* PRQA S 1532 */ /* VL_QAC_OneFunRef */
            while (1) /* PRQA S 2740 */ /* VL_Rte_Standard */
            {
                (void)WaitEvent(iSoft_Auto_OsEvent_5ms_BSW_0);
                GetEvent(iSoft_Auto_OsTask_5ms_BSW, &eventMask);/* PRQA S 3200 */ /* VL_Rte_ReturnValNoUsed_GetEvent */

                (void)ClearEvent(eventMask);
                /* Position:0 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    CanNm_MainFunction_CanCluster_0();
                }
                /* Position:1 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    ComM_MainFunction_CanCluster_0();
                }
                /* Position:2 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    Nm_MainFunction_CanCluster_0();
                }
                /* Position:3 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    CanSM_MainFunction_CONTROLLER_0_CONTROLLER_0_ECU_conn();
                }
            }
        }
        //下面周期调用ComM的APP函数（The following periodically calls the ComM APP function）
        TASK(iSoft_Auto_OsTask_100ms)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
        {
            EventMaskType eventMask;/* PRQA S 1532 */ /* VL_QAC_OneFunRef */
            while (1) /* PRQA S 2740 */ /* VL_Rte_Standard */
            {
                (void)WaitEvent(iSoft_Auto_OsEvent_100ms_0);
                GetEvent(iSoft_Auto_OsTask_100ms, &eventMask);/* PRQA S 3200 */ /* VL_Rte_ReturnValNoUsed_GetEvent */

                (void)ClearEvent(eventMask);
                /* Position:0 */
                if ((eventMask &  iSoft_Auto_OsEvent_100ms_0) != 0U )
                {
                    /* SWC:ComM_CurrentComMode_APP */
                    (void)App_Current_ComMode();
                }

            }
        }



5.2 验证结果 (Verification Results)
----------------------------------------------------------------------


1.系统启动后将周期发送Id为0x501的CAN网络管理报文。

1.After the system starts, it will periodically send CAN network management messages with ID 0x501.



.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc006.png
    :align: center

2.使用上位机给ECU周期发送ID为0x500 - 0X5ff的Nm报文（周期时间小于NmTimeout超时时间）。

2.Use the host computer to periodically send Nm messages with IDs from 0x500 to 0x5FF to the ECU (the cycle time is less than the NmTimeout timeout period).


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/swc007.png
    :align: center

3.在APP层调用ComM_RequestComMMode(ComMConf_ComMUser_ComMUser_ECU,COMM_NO_COMMUNICATION)，可以观察上位机显示Nm停止外发。

3.Calling ComM_RequestComMMode(ComMConf_ComMUser_ComMUser_ECU, COMM_NO_COMMUNICATION) at the APP layer allows observation of the host computer showing that Nm has stopped sending.



4.暂停上位机周期发送Nm报文，等待一段时间，可以观察ECU暂停发送所有报文。

4.Pause the host computer from periodically sending NM messages, wait for a period of time, and you can observe that the ECU stops sending all messages.


具体现象细节可以查看网络管理实操部分。

For specific details of the phenomena, please refer to the practical operation section of network management.




6 常用状态机以及常见问题调试指导 (Common State Machines and Troubleshooting Guide for Common Issues)
====================================================================================================================================================================================================

6.1 网络管理相关的状态机 (State Machines Related to Network Management)
----------------------------------------------------------------------------------------------------------------------------------------------

6.1.1 ComM网络管理状态机 (ComM Network Management State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

COMM状态机: 若没有被动唤醒源，通过全局变量ComM_ChannelLocalVarPtrs->State判断,当前通道是否处于ComM_FULL_COMMUNICATION状态通道。

COMM state machine: If there is no passive wake-up source, determine through the global variable ComM_ChannelLocalVarPtrs->State whether the current channel is in the ComM_FULL_COMMUNICATION state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - COMM_NO_COM_NO_PENDING
      - 完全关闭，无请求。无法正常进行报文的通信，无网络管理报文收发。(Completely shut down, no requests. Unable to carry out message communication normally, no network management messages sent or received.)
    * - COMM_NO_COM_REQUEST_PENDING
      - 关闭，请求挂起，等待通信许可。无法正常进行报文的通信，无网络管理报文收发。(Off, request pending, waiting for communication permission. Unable to carry out message communication normally, no network management messages sent or received.)
    * - COMM_FULL_COM_NETWORK_REQUESTED
      - 全通信模式，所有允许的通信通道均可正常收发报文。车辆正常运行时的通信状态。同时也会发送Nm报文。(Full communication mode: all permitted communication channels can send and receive messages normally. This is the communication state during normal vehicle operation. Nm messages are also sent.)
    * - COMM_FULL_COM_READY_SLEEP
      - 全功能，等待释放。此时无网络管理报文发送，可以正常收发应用报文。(Full function, waiting for release. At this time, no network management messages are sent, and application messages can be sent and received normally.)
    * - COMM_SILENT_COM
      - 网络关闭前的临界状态，此时不可发送应用报文，只能接收应用报文，且无网络管理报文发送。(Critical state before network shutdown, at which application messages cannot be sent but can only be received, and no network management messages are sent.)

6.1.2 主动唤醒网络管理协议栈程序流 (Active Wake-up Network Management Protocol Stack Program Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/nmCodeFlow1.png
    :align: center

6.1.3 被动唤醒网络管理协议栈程序流 (Passive Wake-up Network Management Protocol Stack Program Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/NetworkManagement/nmCodeFlow2.png
    :align: center

6.2 常见问题调试指导 (Common Problem Debugging Guide)
----------------------------------------------------------------------------------------------------------

1.网络管理报文发送失败（Network management message sending failed）


--------



首先排查是否是通信问题，通信的排查办法参考通信相关的培训文档。如果通信正常，再排查网络管理模块。可先查看通道的NmPassiveModeEnable是否开启，如果开启则无法发送Nm报文。

如果正常，可以排查通道的网络管理状态机是否处于RepeatMessageState或NormalOperaion，仅这两个状态可以发送Nm报文。其他状态机信息可以参考理论部分文档。

First, check if it is a communication issue. For communication troubleshooting methods, refer to the relevant communication training documents. If communication is normal, 

then check the Network Management (NM) module. You can first check whether the channel's NmPassiveModeEnable is enabled; if it is enabled, NM messages cannot be sent. If this is normal, 

check whether the channel's NM state machine is in RepeatMessageState or NormalOperation (Note: typo corrected from "Operaion"), as only these two states can send NM messages. 

For information on other state machine details, refer to the theoretical section of the documentation.



2.网络管理报文无法唤醒通道（Network management messages cannot wake up the channel）


--------



首先排查通信是否正常，如果正常再排查网络管理的配置。排查网络管理可查看网络管理的Pdu和接收回调是否注册到CanIf模块。其次可以查看是否开启了NoCom抑制，若开启则无法被唤醒。

如果Mcu睡眠了,还需要排查系统服务是否正常设置唤醒源，相关唤醒源排查办法可参考系统服务相关的培训文档。

First, check whether the communication is normal. If it is normal, then check the configuration of the Network Management (NM). To troubleshoot NM, you can check whether 

the NM PDU and the reception (Rx) callback are registered to the CanIf module. Secondly, check whether NoCom inhibition is enabled; if it is enabled, the system cannot be woken up. 

If the MCU is asleep, you also need to check whether the System Services have correctly set the wake-up source. For troubleshooting methods regarding wake-up sources, please refer to the relevant System Services training documents.



3.主动唤醒没有快发（Active wake-up without quick activation）


--------



首先排查通信是否正常，如果正常再排查网络管理的配置。排查网络管理先检查User是否正确映射到预期的通道。检查是否调用了ComM_ChannelCommunicationAllowed。

接下来可以查看是否开启了NoCom抑制，若开启则无法被唤醒。检查BusNmImmediateNmTransmission和BusNmImmediateNmCycleTime是否配置为0，若为0则不进行发快发，

同时注意BusNmImmediateNmCycleTime如果和BusNmMsgCycleTime一致则会误认为没有快发。最后可以检查BusNmPassiveModeEnbale是否为真，若该通道配置的是被动模式则只会接收网络管理报文不会发送网络管理报文。

First, check whether the communication is normal. If it is normal, then troubleshoot the Network Management (NM) configuration. To troubleshoot NM, first check whether the User is correctly mapped to the intended channel.

Check whether ComM_ChannelCommunicationAllowed is called. Next, check whether NoCom inhibition is enabled; if enabled, the system cannot be woken up. Check whether BusNmImmediateNmTransmission and BusNmImmediateNmCycleTime are configured to 0;

if they are 0, immediate NM transmission (fast transmission) will not be performed. Also, note that if BusNmImmediateNmCycleTime is identical to BusNmMsgCycleTime, it may be mistakenly considered that there is no immediate NM transmission. Finally, 

check whether BusNmPassiveModeEnable is true (Note: typo corrected from "Enbale"). If the channel is configured in passive mode, it will only receive NM messages and will not send NM messages.

