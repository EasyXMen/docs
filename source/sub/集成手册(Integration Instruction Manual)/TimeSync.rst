======================
TimeSync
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
    * - CanTSyn
      - Time Syncronization Over Can
      - CAN时间同步(CAN time synchronization)
    * - EthTSyn
      - Time Syncronization Over Ethernet
      - 以太网时间同步(Ethernet time synchronization)
    * - StbM
      - Synchronization Timebase Managemer
      - 同步时间基管理器(Synchronization timebase manager)
    * - TSP
      - Time Synchronization Provider
      - 时间同步协议提供方如CanTSyn、EthTSyn(Time synchronization protocol providers such as CanTSyn and EthTSyn)
    * - TSP
      - Time Synchronization Provider
      - 时间同步协议提供方如CanTSyn、EthTSyn(Time synchronization protocol providers such as CanTSyn and EthTSyn)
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

本集成手册用于指导客户进行时间同步栈集成,由于Can时间同步集成方式和以太网时间同步大同小异，本次集成实例以以太网时间同步(EthTSyn、StbM)为例,分别介绍基于SWC和基于BSW两种不同的集成方式。

This integration manual is intended to guide customers in integrating the time synchronization stack. Since the integration method for CAN time synchronization is largely similar to that for Ethernet time synchronization, this integration example uses Ethernet time synchronization (EthTSyn, StbM) as an example to introduce two different integration approaches: one based on SWC and the other based on BSW.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

时间同步协议栈各配置模块的功能介绍，参见集成需求章节。

For an introduction to the functions of each configuration module in the time synchronization protocol stack, see the integration requirements section.


使用时间同步协议栈源码和配置工具，进行时间同步协议栈的集成的步骤。

Use the time synchronization protocol stack source code and configuration tools to carry out the steps for integrating the time synchronization protocol stack.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - EthTSyn
      - 以太网时间同步，以太网时间同步的协议实现包括同步、Pdelay报文的发送和接受、ICV、CRC、sequence等检测。(Ethernet time synchronization. The protocol implementation of Ethernet time synchronization includes synchronization, sending and receiving of Pdelay messages, and detection of ICV, CRC, sequence, etc.)
    * - CanTSyn
      - Can时间同步，Can时间同步的协议实现包括同步、报文的发送和接受、ICV、CRC、sequence等检测。(Can time synchronization, the protocol implementation of Can time synchronization includes synchronization, message sending and receiving, ICV, CRC, sequence, and other checks.)
    * - StbM
      - 同步时间基管理器，维护时间基的时间信息包括本地和全局时间戳、状态、userdata等。(Synchronize the time base manager, maintaining time base information including local and global timestamps, status, userdata, etc.)

.. list-table::
    :header-rows: 1

    * - 步骤(Step)
      - 操作(Operation)
      - 说明(Description)
    * - 1
      - ORIENTAIS Stuido配置工具工程搭建和时间同步协议栈模块加载(ORIENTAIS Studio configuration tool project setup and time synchronization protocol stack module loading)
      - 若配置工具已经搭建，则仅需进行时间同步协议栈模块的加载操作。(If the configuration tool has already been set up, only the loading operation of the time synchronization protocol stack module is required.)
    * - 2
      - 模块配置及配置文件生成(Module configuration and configuration file generation)
      - NA
    * - 3
      - 代码集成(Code integration)
      - 现有工程、时间同步协议栈源代码和配置生成文件的集成。(Integration of existing engineering, time synchronization protocol stack source code, and configuration generation files.)
    * - 4
      - 验证测试(Verification testing)
      - NA

3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/developFlow.png
    :align: center

时间同步协议栈的集成步骤：1.BSW配置时间同步协议栈各模块EthTSyn/CanTSyn和StbM（配置方法参考时间同步协议栈实操教程）。2.若具备 SWC 工具的使用权限，可参照4.2章节进行相应操作；反之，则请参照4.3章节完成。

Integration steps for the time synchronization protocol stack: 1. Configure the modules EthTSyn/CanTSyn and StbM of the time synchronization protocol stack in the BSW (refer to the practical tutorial on the time synchronization protocol stack for configuration methods). 2. If you have access to the SWC tool, perform the corresponding operations as described in Section 4.2; otherwise, complete them as described in Section 4.3.


需要注意：仅StbM能提供服务组件，EthTSyn和CanTSyn不提供服务，因此正向开发仅需要导入StbM的服务封装。

Note: Only StbM can provide service components; EthTSyn and CanTSyn do not provide services. Therefore, forward development only requires importing StbM's service encapsulation.


StbM的提供了多种服务比如设置获取/设置时间基当前的全局时间、获取/设置时间基的当前本地时间、获取/设置时间基的状态等等。如果需要在应用层使用这些服务，需要通过SWC获取这些服务的接口，
比如作为主时钟，需要将自己的本地时间基信息发送到总线上，在这之前需要设置主时钟关联的时间基。因此需要通过SWC获取设置时间基的接口。

StbM provides various services such as getting/setting the current global time of the time base, getting/setting the current local time of the time base, getting/setting the status of the time base, etc. If these services need to be used at the application layer, the interfaces for these services must be obtained through the SWC. For example, as a master clock, it is necessary to send its own local time base information to the bus. Before this, the time base associated with the master clock needs to be set. Therefore, the interface for setting the time base needs to be obtained through the SWC.


3.2 基于SWC集成 (Integration Based on SWC)
------------------------------------------------------------------------------------

下面演示如何通过SWC工具导入由BSW工具生成的StbM服务封装文件、链接组件端口以及如何通过SWC工具导出萃取文件以在BSW工具生成StbM的配置等。

The following demonstrates how to import the StbM service encapsulation file generated by the BSW tool through the SWC tool, link component ports, and how to export the extraction file through the SWC tool to generate the StbM configuration in the BSW tool, etc.


3.2.1 服务封装arxml生成 (Service encapsulation ARXML generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

服务封装的arxml需要通过BSW工具生成，用户可以基于生成的arxml在matlab的simulink进行编辑修改。

The arxml encapsulated by the service needs to be generated through the BSW tool. Users can edit and modify based on the generated arxml in MATLAB's Simulink.

下面展示如何通过orientais工具生成服务封装的arxml。

The following demonstrates how to generate the arxml encapsulated by the service using the orientais tool.


在Bsw工具右键点击芯片在configure处点击Update SeriviceComponents All：

Right-click the chip in the Bsw tool and click Update SeriviceComponents All under configure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc001.png
    :align: center

完成后会在ServiceComponents文件夹下面生成serviceComponent.arxml文件：

After completion, a serviceComponent.arxml file will be generated in the ServiceComponents folder:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc002.png
    :align: center

3.2.2 服务封装导入 (Service Encapsulation Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

打开SWC工具界面,导入服务封装arxml，如下图所示:

Open the SWC tool interface and import the service encapsulation arxml, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc003.png
    :align: center

3.2.3 创建应用组件 (Creating Application Components)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

这里以Master为例，由于Master使能时间同步报文发送之前需要设置主时间基时间，因此创建一个应用组件来设置主时间基。

Here, Master is taken as an example. Since the Master needs to set the master time base before enabling the time synchronization message sending, an application component is created to set the master time base.


在Application Component处右键新增一个应用组件。，如下图所示：

Right-click at Application Component to add a new application component, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc004.png
    :align: center

对该APP组件进行命名：

Name the components of this APP:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc005.png
    :align: center

右键新增一个客户端Port：

Right-click to add a new client Port:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc006.png
    :align: center

选中CanTSyn关联的时间基：

Select the time base associated with CanTSyn:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc007.png
    :align: center

点击上图所示Runnable Entity List：

Click the Runnable Entity List shown in the image above:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc008.png
    :align: center

New一个Init Runnable：

New an Init Runnable:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc009.png
    :align: center

选择Access Points中的SetGlobalTime：

Select SetGlobalTime in Access Points:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc010.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc011.png
    :align: center

3.2.4 连接应用组件、服务组件端口 (Connecting Application Components and Service Component Ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

可以开启图形界面来连接应用组件和服务组件：

You can enable the graphical interface to connect application components and service components:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc012.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc013.png
    :align: center

在ECU Composition中实例化TSyn_APP:

Instantiate TSyn_APP in ECU Composition:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc014.png
    :align: center

右键点击ECU Composition打开图形化界面：

Right-click on ECU Composition to open the graphical interface:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc015.png
    :align: center

在空白处右键选择连接模式，将StbM组件和TSynApp组件连接起来：

Right-click on the blank area and select connection mode to connect the StbM component and the TSynApp component:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc016.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc017.png
    :align: center

3.2.5 萃取文件导出 (Extraction File Export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

双击创建的System,将左边的Ecu左键点击拖到右边的Ecu下,完成映射。

Double-click the created System, left-click and drag the Ecu on the left under the Ecu on the right to complete the mapping.

最后右键点击Ecu,创建萃取文件。

Finally, right-click the Ecu to create an extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc018.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/swc019.png
    :align: center

3.2.6 Os-Rte同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.6.1 萃取文件导入 (Extraction file import)
******************************************************************************************

打开新建的BSW工程，右键ECU,点击Import EcuExtract File。

Open the newly created BSW project, right-click ECU, and click Import EcuExtract File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw001.png
    :align: center

3.2.6.2 萃取文件更新 (Extraction file update)
******************************************************************************************

同步RTE-OS之前首先需要同步一下萃取文件。右键点击Rte选择Open With Rte Editor。然后在界面上点击Synchronize ECU Extract。

Before synchronizing RTE-OS, you first need to synchronize the extraction file. Right-click on Rte and select Open With Rte Editor. Then click Synchronize ECU Extract on the interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw002.png
    :align: center

3.2.6.3 Rte-Os同步 (Rte-Os synchronization)
****************************************************************************************

为了让TimeEvent关联到OS的Alarm以生成对应的周期TASK调用和Runnable,需要同步RTE-OS。

To enable TimeEvent to be associated with the OS's Alarm to generate the corresponding periodic TASK calls and Runnable, the RTE-OS needs to be synchronized.

同步RTE-OS之前需要更新一下所有模块的模块描述文件。右键点击ECU选择Update Bswmd All。

Before synchronizing the RTE-OS, you need to update the module description files of all modules. Right-click on the ECU and select Update Bswmd All.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw003.png
    :align: center

下一步同样右键点击ECU选择Synchronized Rte/IRte-OS,进行RTE-OS同步。

Next, similarly right-click the ECU and select Synchronized Rte/IRte-OS to perform RTE-OS synchronization.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw004.png
    :align: center

3.2.6.4 APP文件生成 (APP file generation)
**********************************************************************************

用户代码可以定义在生成的APP文件中。本示例通过SWC导入了TSynAPP应用组件,可使用Rte生成对应的TSynAPP.c。用户可以在APP文件中自行设计接口内部逻辑。

User code can be defined in the generated APP file. This example imports the TSynAPP application component via SWC, and the corresponding TSynAPP.c can be generated using Rte. Users can design the internal logic of the interface themselves in the APP file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw005.png
    :align: center

3.2.7 协议栈模块配置 (Protocol Stack Module Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - CanTSyn
      - CanTSyn_参考手册(CanTSyn_Reference_Manual)
    * - EthTSyn
      - EthTSyn_参考手册(EthTSyn_Reference_Manual)
    * - StbM
      - StbM_参考手册(StbM_Reference_Manual)

3.3 基于BSW集成 (Integration Based on BSW)
------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Importing Requirement Documents)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

手动完成EthTSyn、StbM模块的配置之后，选择Validate All对本通信栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After manually completing the configuration of the EthTSyn and StbM modules, select Validate All to validate the configuration options of this communication stack. If there are no error messages, the validation is passed. If there are error messages, modify the configuration according to the error prompts.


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

在ORIENTAIS Stuido主界面左方，依次选择对应的时间同步模块，单击右键弹出Validate 和Generate 菜单。

In the main interface of ORIENTAIS Studio, on the left side, sequentially select the corresponding time synchronization module, right-click to pop up the Validate and Generate menus.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw006.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
==================================================================================================================================================

对于集成过程中，时间同步协议栈特殊要求和用户经常出现的问题，归类总结形成时间同步协议栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for the time synchronization protocol stack and common user issues are categorized and summarized to form a checklist of integration constraints for the time synchronization protocol stack. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 时间同步栈的初始化顺序为：Gpt_Init()，Can_Init， CanIf_Init，StbM_Init()， CanTSyn_Init 。以太网时间同步协议栈初始化顺序为：Gpt_Init()，Eth_Init， EthIf_Init， StbM_Init()，EthTSyn_Init。(时间同步栈的初始化顺序为：Gpt_Init()，Can_Init， CanIf_Init，StbM_Init()， CanTSyn_Init 。以太网时间同步协议栈初始化顺序为：Gpt_Init()，Eth_Init， EthIf_Init， StbM_Init()，EthTSyn_Init。 (- The initialization sequence of the time synchronization stack is: Gpt_Init(), Can_Init, CanIf_Init, StbM_Init(), CanTSyn_Init. The initialization sequence of the Ethernet time synchronization protocol stack is: Gpt_Init(), Eth_Init, EthIf_Init, StbM_Init(), EthTSyn_Init.))
    * - 2
      - 周期函数(Periodic function)
      - 各个模块的主函数需要被周期调用执行。(The main functions of each module need to be called and executed periodically.)
    * - 3
      - 堆栈(Stack)
      - 用户需确保为任务堆栈和中断堆栈分配足够的堆栈空间。(Users must ensure that sufficient stack space is allocated for the task stack and interrupt stack.)
    * - 4
      - 头文件(Header file)
      - 添加时间同步协议栈代码之后，用户需更新集成开发工具中的头文件路径。 调用通信栈API的源文件，需要包含通信栈的头文件。(After adding the time synchronization protocol stack code, users need to update the header file paths in the integrated development tool. Source files that call the communication stack API need to include the header files of the communication stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
==============================================================================================================================================================

下面以CAN通道为例讲解如何集成时间同步功能以及功能集成后的现象。

The following uses the CAN channel as an example to explain how to integrate the time synchronization function and the phenomena after the function integration.


5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

时间同步协议栈调度集成步骤如下：

The steps for integrating the time synchronization protocol stack scheduling are as follows:


1.时间同步协议栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Integration of time synchronization protocol stack scheduling requires investigating and implementing the issues listed in the integration constraint checklist one by one to avoid errors during integration.

2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


初始化顺序可参考下图：

The initialization order can refer to the following figure:



.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw007.png
    :align: center

注意：若StbM使用的是Gpt时钟源，则需要初始化Gpt。

Note: If StbM uses the Gpt clock source, the Gpt needs to be initialized.



.. code-block:: c


        //周期TASK周期调用时间同步模块的主函数（The periodic task periodically calls the main function of the time synchronization module）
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
                    EthTSyn_MainFunction_EthTSynGlobalTimeDomain();
                }
                /* Position:1 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    StbM_MainFunction();
                }
                /* Position:2 */
                if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
                {
                    CanSyn_MainFunction_EthTSynGlobalTimeDomain();
                }
            }
        }

        //master节点创建的初始化runnable，slave节点不需要调用。其中以太网时间同步需要自行使能报文发送模式，若是CAN时间同步则可以忽略（The initialization runnable created by the master node does not need to be called by slave nodes. For Ethernet time synchronization, the message transmission mode must be enabled manually; for CAN time synchronization, this can be ignored）
        void TSynApp_Init()
        {
            StbM_TimeStampType timeStamp;
            StbM_UserDataType userData;

            timeStamp.secondsHi = 0;
            timeStamp.seconds = 5;
            timeStamp.nanoseconds = 0;
            userData.userDataLength = 3;
            userData.userByte0 = 1;
            userData.userByte1 = 1;
            userData.userByte2 = 1;
            EthTSyn_SetTransmissionMode(EthIfConf_EthIfController_EthIfController_EthernetPhysicalChannel_Eth1_Vlan_10_EthernetCommunicationController_Eth1, ETHTSYN_TX_ON);
            RTE_RUNNABLE_SetGlobalTime(StbMTimeBase0_Master, &timeStamp, &userData);
        }



5.2 验证结果 (Verification Results)
----------------------------------------------------------------------


1.系统启动后将周期发送时间同步报文。

1.After the system starts, it will periodically send time synchronization messages.



.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw009.png
    :align: center

2.从节点周期发送pdelay的链路延迟计算请求报文。

2.The slave node periodically sends a link delay calculation request message for pdelay.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/bsw008.png
    :align: center

具体现象细节可以查看时间同步实操部分。

For specific details of the phenomenon, please refer to the practical operation section on time synchronization.




6 常见问题调试指导 (Common Troubleshooting Guide)
==================================================================================================

6.1 常见问题调试指导 (Common Problem Debugging Guide)
----------------------------------------------------------------------------------------------------------


6.1.2 Master时间同步协议栈程序流 (Master Time Synchronization Protocol Stack Program Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/codeflow1.png
    :align: center

6.1.3 Slave时间同步协议栈程序流 (Slave Time Synchronization Protocol Stack Program Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/TimeSync/codeflow2.png
    :align: center

1.Master没有发送时间同步报文（The Master did not send a time synchronization message）


----



首先排查是否是通信问题，通信的排查办法参考通信相关和网络管理的培训文档。以太网部分需要注意frameOwner和transceiverLink回调需要配置。如果通道的通信正常，再排查时间同步配置的问题，

排查时间同步的配置可以先查看Master配置的GlobalTimeTxPeriod是否为0，如果为0则不会使能时间同步报文的发送。其次可以排查代码是否在APP层调用了StbM_SetGlobalTime设置同步时间基的时间。

First, check whether it is a communication issue. For communication troubleshooting methods, refer to the training documents related to communication and Network Management (NM). 

For the Ethernet part, note that the frameOwner and transceiverLink callbacks need to be configured. If the channel communication is normal, then troubleshoot the time synchronization configuration issues.

如果没有设置时间基的时间也不会发送时间同步报文。最后调查BusTSyn的transmissionMode是否为TX_ON，如果为TX_OFF可以在APP调用BusTSyn_SetTransmissionMode设置模式为TX_ON。

To troubleshoot the time synchronization configuration, you can first check whether the Master's configured GlobalTimeTxPeriod is 0. If it is 0, the transmission of time synchronization messages will not be enabled. Secondly,

check whether the code calls StbM_SetGlobalTime in the APP layer to set the synchronized time base. If the time base time is not set, time synchronization messages will not be sent either. Finally, investigate whether the transmissionMode of BusTSyn is TX_ON. If it is TX_OFF, you can call BusTSyn_SetTransmissionMode in the APP to set the mode to TX_ON.


2.以太网时间同步没有Pdelay报文（There is no Pdelay message for Ethernet time synchronization）


----



首先排查是否是通信问题，通信的排查办法参考通信相关和网络管理的培训文档。

First, check whether it is a communication issue. For communication troubleshooting methods, refer to the training documents related to communication and Network Management (NM).

如果通道的通信正常，再排查时间同步配置的问题。检查EthTSynGlobalTimeTxPdelayReqPeriod是否为0，如果为0则不会发送Pdelay报文。

If the channel communication is normal, then troubleshoot the time synchronization configuration issues. Check whether EthTSynGlobalTimeTxPdelayReqPeriod is 0; if it is 0, Pdelay messages will not be sent.





3.Slave无法被授时（Slave cannot be granted time synchronization）


----



首先排查是否是通信问题，通信的排查办法参考通信相关和网络管理的培训文档。如果通道的通信正常，再排查时间同步配置的问题。排查时间同步的配置可以先看Slave的配置的DomainId是否和master配置的一致。

First, check whether it is a communication issue. For communication troubleshooting methods, refer to the relevant communication and Network Management (NM) training documents. If the channel communication is normal, 

then troubleshoot the time synchronization configuration issues. To troubleshoot the time synchronization configuration, you can first check whether the DomainId configured for the Slave is consistent with the Master's configuration.

其次查看是否开启CRC校验，对比主从节点的CRC配置是否匹配。除了CRC校验之外，还需要检查是否开启安全事件同步，如果开启需要检查主从节点ICV校验配置是否匹配。

Secondly, check whether CRC verification is enabled, and compare whether the CRC configurations of the Master and Slave nodes match. In addition to CRC verification, you also need to check whether security event synchronization is enabled. 

If it is enabled, you need to check whether the ICV verification configurations of the Master and Slave nodes match.
