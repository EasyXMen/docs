==================================
CanCom
==================================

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
    * - CANIF
      - CAN Interface module CAN
      - 接口模块(Interface module)
    * - CanSm
      - CAN State Manager module
      - 状态管理器模块(State Manager Module)
    * - ComM
      - Communication Manager module
      - 通信管理器模块(Communication Manager Module)
    * - EcuM
      - ECU State Manager module ECU
      - 状态管理器模块(State Manager Module)
    * - SchM
      - Scheduler Module
      - 调度程序模块(Scheduler module)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)

2 简介 (Introduction)
==========================================

2.1 文档介绍 (Document Introduction)
--------------------------------------------------------------------------

本集成手册用于指导客户进行CAN通信栈集成，包括CAN，CanIf，Com，PduR模块。分别介绍基于SWC和基于BSW两种不同的集成方式。

This integration manual is used to guide customers in integrating the CAN communication stack, including CAN, CanIf, Com, and PduR modules. It introduces two different integration methods: SWC-based and BSW-based.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

通信栈各配置模块的功能介绍，参见集成需求章节。

For an introduction to the functions of each configuration module in the communication stack, see the integration requirements chapter.


使用通信栈源码和配置工具，进行通信栈的集成的步骤。

Steps for integrating the communication stack using the communication stack source code and configuration tools.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - Can
      - CAN驱动配置。(CAN驱动配置。(由mcal配置工具导入，详见章节5.2.1) (- CAN driver configuration. (Imported from the MCAL configuration tool, see Section 5.2.1 for details)))
    * - CanIf
      - CanIf模块主要处理上层模块与底层驱动的之间PDU的传递，为上层模块提供统一的接口来管理不同的CAN硬件模块(The CanIf module mainly handles the transmission of PDUs between upper-layer modules and lower-layer drivers, providing a unified interface for upper-layer modules to manage different CAN hardware modules.)
    * - EcuC
      - 用于辅助配置工具完成配置的模块。主要提供Pdu的定义，其它模块通过关联EcuC中Pdu，相互关联起来。(A module used to assist the configuration tool in completing configuration. It mainly provides the definition of Pdu, and other modules are interconnected by associating Pdu in EcuC.)
    * - PduR
      - PDU Router主要为通讯接口模块（CANIF）、传输协议模块、诊断通讯管理模块以及通讯模块提供基于I-PDU的路由服务。(PDU Router主要为通讯接口模块（CANIF）、传输协议模块、诊断通讯管理模块以及通讯模块提供基于I-PDU的路由服务。 (- The PDU Router primarily provides I-PDU-based routing services for the communication interface module (CANIF), transport protocol module, diagnostic communication management module, and communication module.))
    * - Com
      - COM模块主要提供I-PDU和信号相关管理功能(The COM module mainly provides I-PDU and signal-related management functions.)

.. list-table::
    :header-rows: 1

    * - 步骤(Step)
      - 操作(Operation)
      - 说明(Description)
    * - 1
      - ORIENTAIS Stuido配置工具工程搭建和通信栈模块加载(ORIENTAIS Studio configuration tool project setup and communication stack module loading)
      - 若配置工具已经搭建，则仅需进行通信栈模块的加载操作。(If the configuration tool has already been set up, only the loading operation of the communication stack module is required.)
    * - 2
      - 模块配置及配置文件生成(Module configuration and configuration file generation)
      - NA
    * - 3
      - 代码集成(Code integration)
      - 现有工程、通信栈源代码和配置生成文件的集成。(Integration of existing engineering, communication stack source code, and configuration generation files.)
    * - 4
      - 验证测试(Verification testing)
      - NA

3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/developFlow.png
    :align: center

通讯栈的集成分为两种方式：1.自上而下基于SWC集成。2.基于BSW集成。若具备 SWC 工具的使用权限，可参照4.2章节进行相应操作；反之，则请参照4.3章节完成。

The integration of the communication stack is divided into two methods: 1. Top-down integration based on SWC. 2. Integration based on BSW. If you have the usage permission for the SWC tool, you can refer to Chapter 4.2 for corresponding operations; otherwise, please refer to Chapter 4.3 to complete.


3.2 基于SWC集成 (Integration Based on SWC)
--------------------------------------------------------------------------------------

下面演示以DBC的某个信号为例，展示如何通过SWC工具配置相应的应用层接口，用于发送该信号，以及如何通过SWC工具导出萃取文件以在BSW工具生成相关的CAN通信模块配置等。

The following demonstration takes a certain signal of DBC as an example to show how to configure the corresponding application layer interface through the SWC tool for sending this signal, and how to export the extraction file through the SWC tool to generate the relevant CAN communication module configuration in the BSW tool, etc.



3.2.1 术语概念、信号和端口命名规则 (Terminology Concepts, Signals, and Port Naming Rules)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.1.1 信号、端口和代理端口的概念和关系 (Concepts and Relationships of Signals, Ports, and Proxy Ports)
**************************************************************************************************************************************************************************************************************

信号是指系统信号或数据元素，代表实际传输的数据值；

A signal refers to a system signal or data element, representing the actual transmitted data value;


Port端口是SWC 的通信接口点，分为 PPort（提供方）和 RPort（需求方）； 

The Port is the communication interface point of the SWC, divided into PPort (provider) and RPort (requirer);


Proxy Port（代理端口）是Composition（组合组件）对外暴露的端口，代理内部子组件的端口。

Proxy Port is the port exposed externally by the Composition, proxying the ports of its internal sub-components.


信号通过端口进行逻辑传输。

Signals are transmitted logically through ports.

在Sender-Receiver Interface中，接口定义了若干 Data Element，这些元素在系统配置阶段映射为 System Signal。

In the Sender-Receiver Interface, the interface defines several Data Elements, which are mapped to System Signals during the system configuration phase.

SWC 的Port是实现这一传输的载体：

The SWC's Port is the carrier for realizing this transmission:


PPort 负责将内部 Runnable 产生的数据（信号值）发送出去。RPort 负责接收外部传入的数据（信号值）并供内部 Runnable 读取。

PPort is responsible for sending out the data (signal values) generated by internal Runnables. RPort is responsible for receiving external incoming data (signal values) and making them available for internal Runnables to read.


因此Port 是 Signal 的"传输管道"，Signal 是 Port 上传输的"内容"。一个 Port 可以传输多个 Signal（通过接口中的多个数据元素）。

Therefore, a Port is the "transmission pipeline" of a Signal, and a Signal is the "content" transmitted on a Port. A single Port can transmit multiple Signals (through multiple data elements in the interface).

Proxy Port 是 Port 的外部代理封装。

A Proxy Port is an external proxy encapsulation of a Port.

Composition 是由多个 Atomic SWC 组成的复合组件，外部系统不应直接看到其内部结构。

A Composition is a composite component made up of multiple Atomic SWCs, and external systems should not directly see its internal structure.

Proxy Port 位于 Composition 的边界上，它代理了内部某个 Atomic SWC 的 Port：

A Proxy Port is located at the boundary of a Composition and acts as a proxy for a Port of an internal Atomic SWC:

外部组件连接到 Composition 的 Proxy Port。

External components connect to the Proxy Port of the Composition.

在 Composition 内部，Proxy Port 通过 Delegate Connector 映射到具体的内部 SWC Port。

Inside the Composition, the Proxy Port is mapped to a specific internal SWC Port through a Delegate Connector.


3.2.1.2 信号和端口命名规范 (Signal and Port Naming Conventions)
******************************************************************************************************************************

使用信号的AutoMapping前可以参考iSOFT Infrastructure Software_参考手册_ORIENTAIS SWC Builder_V3_Feature使用指南.pdf的2.3.2章节查阅匹配规则。

Before using AutoMapping for signals, you can refer to Section 2.3.2 of the iSOFT Infrastructure Software_Reference Manual_ORIENTAIS SWC Builder_V3_Feature User Guide.pdf to check the matching rules.


用户手册打开方式如下图所示：

The way to open the user manual is shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc032.png
    :align: center

3.2.2 需求文件导入 (Importing Requirement Documents)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

打开SWC工具界面，新建一个工程，导入DBC文件，如下图所示:

Open the SWC tool interface, create a new project, and import the DBC file, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc001.png
    :align: center

点击左边的CONTROLLER_0和右边的ECU之后，再点击ADD键进行映射。

After clicking CONTROLLER_0 on the left and ECU on the right, click the ADD button to map them.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc002.png
    :align: center

完成映射之后点击Next进行下一步操作。

After completing the mapping, click Next to proceed to the next step.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc003.png
    :align: center

点击Finish完成导入。

Click Finish to complete the import.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc004.png
    :align: center

3.2.3 信号mapping (Signal mapping)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

信号mapping的前提是工程本地有组件。组件可以通过导入Arxml的方式也可以通过手动方式进行创建生成。导入的方式不进行赘述，以下讲解如何手动创建组件。

The prerequisite for signal mapping is that the project has local components. Components can be created and generated either by importing Arxml or manually. The import method will not be elaborated here; the following explains how to manually create components.

右键点击Composition Component Types新建一个Ecu Composition Component Types。

Right-click on Composition Component Types to create a new Ecu Composition Component Types.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc005.png
    :align: center

用户自行对其命名。

Users name them on their own.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc006.png
    :align: center

完成Ecu Composition Component创建之后需要在Root Component里实例化关联新建的Ecu Composition Component:双击RootComposition后
点击New，选取刚才新建的Ecu Composition Component。

After completing the creation of the Ecu Composition Component, it is necessary to instantiate and associate the newly created Ecu Composition Component in the Root Component: after double-clicking RootComposition
click New and select the newly created Ecu Composition Component.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc007.png
    :align: center

右键Application Component Types新建一个应用组件，用户自行对其命名。这里以ComAPP为例，新建一个信号收发的服务组件。

Right-click Application Component Types to create a new application component, and name it as you wish. Here, take ComAPP as an example to create a new service component for signal sending and receiving.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc008.png
    :align: center

3.2.3.1 手动映射信号到组件 (Manually Mapping Signals to Components)
************************************************************************************************************************************

为了收发信号，需要右键点击Application Port Interface新建一个S/R接口。本章节讲解如何手动单个创建代理端口并且关联到服务组件。

To send and receive signals, you need to right-click on the Application Port Interface to create a new S/R interface. This chapter explains how to manually create a single proxy port and associate it with a service component.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc009.png
    :align: center

这里以DBC导入的CAN0_Tx_0X3A0_Sig_1_U1信号为例，根据信号的类型等信息填写相关配置内容，如该信号是Bool类型则Data Type选择boolean。

Here, take the CAN0_Tx_0X3A0_Sig_1_U1 signal imported via DBC as an example. Fill in the relevant configuration content according to the signal's type and other information. For instance, if the signal is of Bool type, select boolean for Data Type.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc010.png
    :align: center

完成Application Port Interface创建之后，回到新建的应用组件，先点击蓝色箭头的Port Prototype List。然后点击New，选中刚才创建的SR接口，
因为是信号是Tx，因此选择PPort。（如果是接收，则选择RPort，双向则选择PRPort）

After completing the creation of the Application Port Interface, return to the newly created application component and first click the Port Prototype List with the blue arrow. Then click New and select the SR interface you just created.
Because the signal is Tx, select PPort. (If it is receiving, select RPort; if bidirectional, select PRPort.)


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc011.png
    :align: center

双击之前创建的Ecu Component。和上一步一样，点击蓝色箭头的Port Prototype List。然后点击New，选中刚才创建的SR接口。

Double-click the Ecu Component created earlier. As in the previous step, click the Port Prototype List with the blue arrow. Then click New and select the SR interface you just created.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc012.png
    :align: center

再点击蓝色箭头的PPort View，可以看到CAN0_Tx_0X3A0_Sig_U1接口左边的Prototype为空，即为一个代理端口。此时右键这个Port点击New Connector Prototype

Then click the PPort View with the blue arrow, and you can see that the Prototype to the left of the CAN0_Tx_0X3A0_Sig_U1 interface is empty, which means it is a proxy port. At this time, right-click this Port and click New Connector Prototype.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc013.png
    :align: center

选中创建的服务组件，点击OK。

Select the created service component and click OK.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc014.png
    :align: center

3.2.3.2 批量映射信号到组件 (Batch mapping signals to components)
********************************************************************************************************************************

除了手动创建代理端口进行mapping，swc工具还提供了批量automap的功能。

In addition to manually creating proxy ports for mapping, the swc tool also provides a batch automap function.

需要注意的是Rx和Tx需要分开批量映射。本章以Rx为例，演示如何批量对Rx信号进行automap。

It should be noted that Rx and Tx need to be batch mapped separately. This chapter takes Rx as an example to demonstrate how to batch automap Rx signals.

首先打开data mapping界面，批量选中需要映射的信号。右键点击AutoMap进行自动映射界面。

First, open the data mapping interface and batch select the signals that need to be mapped. Right-click AutoMap to enter the automatic mapping interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc019.png
    :align: center

勾选 ECU delegration ports and software component ports。在composition prototype处选中创建的Ecu组件，同时在 component prototype处选中创建的应用组件ComApp。最后点击Next进入下一步。

Check the ECU delegation ports and software component ports. In the composition prototype, select the created Ecu component, and in the component prototype, select the created application component ComApp. Finally, click Next to proceed to the next step.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc020.png
    :align: center

点击finish完成automap.

Click Finish to complete automap.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc021.png
    :align: center

此时我们可以看到信号的DEP/Operation/Trigger会出现如下图所示的关联项，此时完成批量映射。

At this point, we can see that the DEP/Operation/Trigger of the signal will show the associated items as shown in the figure below, and the batch mapping is completed at this point.



3.2.4 萃取文件导出 (Extraction File Export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

完成以上步骤之后，需要在System下新建一个System，以导出萃取文件。

After completing the above steps, you need to create a new System under System to export the extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc015.png
    :align: center

双击创建的System，将左边的Ecu左键点击拖到右边的Ecu下，完成映射。

Double-click the created System, left-click the Ecu on the left and drag it under the Ecu on the right to complete the mapping.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc016.png
    :align: center

最后右键点击Ecu，创建萃取文件。

Finally, right-click on Ecu to create an extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc017.png
    :align: center

3.2.5 Os-Rte同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

新建一个BSW工程，如下图所示：

Create a new BSW project, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw001.png
    :align: center

点击 BSW Project后点击Next。

Click BSW Project and then click Next.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw002.png
    :align: center

右键点击BSW_Builder点击New ECU Configuration

Right-click BSW_Builder and click New ECU Configuration.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw004.png
    :align: center

给Ecu命名，选择对应的芯片型号

Name the ECU and select the corresponding chip model.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw003.png
    :align: center

3.2.5.1 Mcal的Arxml文件导入 (Importing Mcal's Arxml File)
******************************************************************************************************************

CanIf和CanDrv的硬件对象句柄HOH需要通过导入MCAL的Arxml文件来映射。

The hardware object handle HOH of CanIf and CanDrv needs to be mapped by importing the MCAL Arxml file.

右键点击ECU，选择Import Module From other Arxml，以导入MCAL的Arxml文件。

Right-click the ECU, select Import Module From other Arxml to import the MCAL Arxml file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw011.png
    :align: center

3.2.5.2 萃取文件导入 (Extraction file import)
******************************************************************************************

右键新增的ECU，点击Import EcuExtract File。

Right-click the newly added ECU and click Import EcuExtract File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw005.png
    :align: center

选中System后点击Next。

Select System and click Next.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw006.png
    :align: center

勾选CAN通信协议栈的涉及模块。

Check the modules involved in the CAN communication protocol stack.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw007.png
    :align: center

导入后可以打开对应模块查看配置内容是否生成，如下图所示：

After importing, you can open the corresponding module to check whether the configuration content has been generated, as shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw008.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw009.png
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw010.png
    :align: center

3.2.5.3 萃取文件更新 (Extraction file update)
******************************************************************************************

同步RTE-OS之前首先需要同步一下萃取文件。右键点击Rte选择Open With Rte Editor。然后在界面上点击Synchronize ECU Extract。

Before synchronizing RTE-OS, you first need to synchronize the extraction file. Right-click on Rte and select Open With Rte Editor. Then click Synchronize ECU Extract on the interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw012.png
    :align: center

3.2.5.4 Rte-Os同步 (Rte-Os synchronization)
****************************************************************************************

为了让TimeEvent关联到OS的Alarm以生成对应的周期TASK调用和Runnable，需要同步RTE-OS。

To enable TimeEvent to be associated with the OS Alarm to generate the corresponding periodic TASK calls and Runnable, the RTE-OS needs to be synchronized.

同步RTE-OS之前需要更新一下所有模块的模块描述文件。右键点击ECU选择Update Bswmd All。

Before synchronizing the RTE-OS, you need to update the module description files of all modules. Right-click on the ECU and select Update Bswmd All.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw013.png
    :align: center

下一步同样右键点击ECU选择Synchronized Rte/IRte-OS，进行RTE-OS同步。

Next, similarly right-click on the ECU and select Synchronized Rte/IRte-OS to perform RTE-OS synchronization.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw014.png
    :align: center

点击Next。

Click Next.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw015.png
    :align: center

选择NO。

Select NO.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw016.png
    :align: center

点击Skip。

Click Skip.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw017.png
    :align: center

3.2.5.5 APP文件生成 (APP file generation)
**********************************************************************************

用户代码可以定义在生成的APP文件中。本示例通过SWC创建了ComAPP应用组件，可使用Rte生成对应的ComAPP.c。用户可以在APP文件中自行设计接口内部逻辑。

User code can be defined in the generated APP file. This example creates the ComAPP application component via SWC, and the corresponding ComAPP.c can be generated using Rte. Users can design the internal interface logic themselves in the APP file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw026.png
    :align: center

3.2.6 协议栈模块配置 (Protocol Stack Module Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - Can
      - MCAL对应的Can配置手册(Can configuration manual corresponding to MCAL)
    * - CanIf
      - CanIf_参考手册(CanIf_Reference_Manual)
    * - PduR
      - PduR_参考手册(PduR_Reference_Manual)
    * - Com
      - Com_参考手册(Com_Reference_Manual)
    * - CanSM
      - CanSM_参考手册(CanSM_Reference_Manual)
    * - EcuC
      - EcuC_参考手册(EcuC_Reference_Manual)
    * - ComM
      - ComM_参考手册(ComM_Reference_Manual)

3.3 基于BSW集成 (Integration Based on BSW)
--------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Importing Requirement Documents)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

导入DBC后会自动添加协议栈相关模块，选择Validate All对本通信栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After importing the DBC, protocol stack-related modules will be automatically added. Select Validate All to validate the configuration options of this communication stack. If no error messages appear, the validation is successful. If there are error messages, please modify according to the error prompts.

模块的具体配置详细介绍，参见4.2.5各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documentation for each module in 4.2.5.

3.3.3 IRte-Os同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Irte-OS同步步骤可以参考4.2.5.4。

The Irte-OS synchronization steps can refer to 4.2.5.4.


3.4 驱动配置 (Driver Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

有多种工具可以用于配置mcal，本章介绍如何使用EB工具配置Can模块，但是只涉及到与通信栈中报文收发有关系的部分（主要是CanController、HardwareObeject），其余配置选项请参考EB工具的帮助手册进行配置。

There are various tools available for configuring MCAL. This chapter introduces how to use the EB tool to configure the Can module, but only covers the parts related to message transmission and reception in the communication stack (mainly CanController and HardwareObject). For other configuration options, please refer to the help manual of the EB tool for configuration.


打开 EB工具，新建CAN模块后，找到CanController。

Open the EB tool, create a new CAN module, and then find CanController.

本示例配置的处理方式为中断方式。如下图所示

The processing method configured in this example is interrupt mode, as shown in the figure below.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw022.png
    :align: center

点击CanController下的CanControllerBaudrateConfig配置项以设置波特率。本示例设置的为500K。其他参数主要用于设置采样点。

Click the CanControllerBaudrateConfig configuration item under CanController to set the baud rate. In this example, it is set to 500K. The other parameters are mainly used to set the sampling point.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw023.png
    :align: center

找到HardwareObject，创建了三个HardwareObject，分别用于标准帧、拓展帧的接收和CAN报文发送。如下图所示:

Found HardwareObject, created three HardwareObjects, respectively used for the reception of standard frames, extended frames, and the sending of CAN messages. As shown in the following figure:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw018.png
    :align: center

双击进入HardwareObject实例，设置相关参数。主要注意CanHandleType参数。如果配置为BASIC，则该硬件对象可接收多个CANID的帧。若配置为FULL，则只能接收一个特定CANID的帧。

Double-click to enter the HardwareObject instance and set the relevant parameters. Pay main attention to the CanHandleType parameter. If configured as BASIC, the hardware object can receive frames from multiple CANIDs. If configured as FULL, it can only receive frames from one specific CANID.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw024.png
    :align: center

找到HardwareObject的子容器CanHwFilter，设置接收过滤参数。

Locate the sub-container CanHwFilter of HardwareObject and set the receive filter parameters.

如下图所示，CanHwFilterCode配置为0则是不过滤，CanHwFilterMask设置为0x7fff，是因为该Fifo是标准帧使用，若是拓展帧，则可以配置为0x1fffffff。

As shown in the figure below, if CanHwFilterCode is configured as 0, no filtering is applied. CanHwFilterMask is set to 0x7fff because this Fifo is used for standard frames; if it is for extended frames, it can be configured as 0x1fffffff.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw025.png
    :align: center

注意：HardwareObject定义的时候，必须将接收的硬件对象放在发送的前面。

Note: When defining HardwareObject, the received hardware object must be placed before the sent one.


1.完成EB配置后，生成Can模块的配置文件，替换工程中原有的Can模块的配置文件。

1.After completing the EB configuration, generate the configuration file for the Can module and replace the original Can module configuration file in the project.

2.导出EB的Arxml文件。

2.Export the Arxml file from EB.

3.将导出的Arxml文件，导入到ORIENTAIS Studio中。

3.Import the exported Arxml file into ORIENTAIS Studio.



3.5 配置代码生成 (Configuration Code Generation)
------------------------------------------------------------------------------------------------

3.5.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1.在ORIENTAIS Stuido主界面左方，选择对应的通信栈，单击右键弹出Validate All和Generate All菜单。

1.In the main interface of ORIENTAIS Studio, on the left side, select the corresponding communication stack, right-click to pop up the Validate All and Generate All menus.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw019.png
    :align: center

2.选择Generate All，生成配置文件。右下角的Console窗口输出生成的配置文件信息。

2.Select Generate All to generate the configuration file. The Console window in the lower right corner outputs information about the generated configuration file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw020.png
    :align: center

3.将ORIENTAIS Studio切换到Resource模式，即可查看生成的配置文件。

3.Switch ORIENTAIS Studio to Resource mode to view the generated configuration file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/bsw021.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
==================================================================================================================================================

对于集成过程中，通信栈特殊要求和用户经常出现的问题，归类总结形成通信栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for the communication stack and common user issues are categorized and summarized to form a communication stack integration constraint checklist. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 中断(Interruption)
      - 通信栈有中断、轮询或混合三种工作模式。若选取中断或混合模式，用户需在通信栈配置对应的中断并填充中断服务API。(The communication stack has three working modes: interrupt, polling, or hybrid. If interrupt or hybrid mode is selected, users need to configure the corresponding interrupts in the communication stack and fill in the interrupt service API.)
    * - 2
      - 初始化(Initialization)
      - 以CAN通信为例，通信栈的初始化顺序为：Can_Init， CanIf_Init， PduR_Init， Com_Init，CanSM_Init。(Taking CAN communication as an example, the initialization sequence of the communication stack is: Can_Init, CanIf_Init, PduR_Init, Com_Init, CanSM_Init.)
    * - 3
      - 周期函数(Periodic function)
      - Com_MainFunctionRx，Com_MainFunctionRouteSignals和Com_MainFunctionTx需要被周期性任务函数调用。(Com_MainFunctionRx, Com_MainFunctionRouteSignals, and Com_MainFunctionTx need to be called by periodic task functions.)
    * - 4
      - 堆栈(Stack)
      - 用户需确保为任务堆栈和中断堆栈分配足够的堆栈空间。(Users must ensure that sufficient stack space is allocated for the task stack and interrupt stack.)
    * - 5
      - 头文件(Header file)
      - 添加通信栈代码之后，用户需更新集成开发工具中的头文件路径。 调用通信栈API的源文件，需要包含通信栈的头文件。(After adding the communication stack code, users need to update the header file paths in the integrated development tool. Source files that call the communication stack API need to include the header files of the communication stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
============================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

通信栈调度集成步骤如下：

The steps for integrating communication stack scheduling are as follows:


1.通信栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Communication stack scheduling integration requires investigating and implementing the issues listed in the integration constraint checklist one by one to avoid integration errors.


2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


5.1.1 IRte工程测试代码 (IRte Engineering Test Code)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Irte工程没有Rte，因此需要用户调用Com_SendSignal、Com_ReceiverSignal接口发送和接收信号。

The Irte project does not have Rte, so users need to call the Com_SendSignal and Com_ReceiverSignal interfaces to send and receive signals.


.. code-block:: c

            // 该函数为用户自定义。 (This function is user-defined.)

            void ComApp_Step(void)
            {
              uint32 rxtestdata = 0u;
              Com_ReceiveSignal(CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC_CONTROLLER_0_ECU_Rx, &rxtestdata);
              Com_SendSignal(CAN1_Tx_0x3E0_Sig_1_U48_CAN1_Tx_0x3E0_SecOC_CONTROLLER_0_ECU_Tx, &rxtestdata);
            }

            // 这是IRTE生成周期函数 (This is the IRTE generation cycle function.)
            TASK(OsTask_core0_5ms)/* PRQA S 6010, 6080, 6070 */ /* VL_MTR_Rte_STCYC, VL_MTR_Rte_STPTH, VL_MTR_Rte_STCAL */
            {
            
    /* * DO NOT CHANGE THIS COMMENT! (* DO NOT CHANGE THIS COMMENT!)
                *  <USERBLOCK OsTask_core0_5ms> (<USERBLOCK OsTask_core0_5ms>)
                */
                (void)ComApp_Step();
    /* * DO NOT CHANGE THIS COMMENT! (* DO NOT CHANGE THIS COMMENT!)
                *  </USERBLOCK> (</USERBLOCK>)
                */
                if (E_OK != TerminateTask())
                {
                    while(1) /* PRQA S 2740 */ /* VL_Rte_CodeUnreachable */
                    {
                        /* dead loop */
                    }
                }
            
            }



5.1.2 Rte工程测试代码 (RTE Engineering Test Code)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: c

            // 下面的接口是通过SWC创建的应用组件生成的RTE接口,用于应用层调用发送301信号,本示例通过周期TASK周期调用以实现该事件触发报文的周期发送 (The following interface is an RTE interface generated by the application component created through SWC, used for the application layer to call and send the 301 signal. This example uses periodic TASK calls to achieve periodic sending of the event-triggered message.)
            # define Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3 Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3_ComApp (define Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3 Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3_ComApp)

            # define RTE_STOP_SEC_CODE_GLOBAL (define RTE_STOP_SEC_CODE_GLOBAL)
            # include "Rte_MemMap.h" (include "Rte_MemMap.h")
            # define RTE_START_SEC_CODE_GLOBAL (define RTE_START_SEC_CODE_GLOBAL)
            # include "Rte_MemMap.h" (include "Rte_MemMap.h")
            Std_ReturnType Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3_ComApp(uint8 data)
            {
                Rte_SRMea_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3_ComApp = data;
                Std_ReturnType Rte_Status = RTE_E_OK;
                {
                    uint8 snValue;
                    Rte_CAN0_Tx_0x301_Sig_1_U3_CAN0_Tx_0x301_Event_CONTROLLER_0_ECU_Tx_DataConversionPyhToInter(data,&snValue);
                    if(E_OK != Rte_Com_SendSignal_ComApp_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3_ComSignal_CAN0_Tx_0x301_Sig_1_U3_CAN0_Tx_0x301_Event_CONTROLLER_0_ECU_Tx(
                        ComConf_ComSignal_ComSignal_CAN0_Tx_0x301_Sig_1_U3_CAN0_Tx_0x301_Event_CONTROLLER_0_ECU_Tx,
                        &snValue))
                    {
                        Rte_Status = RTE_E_COM_STOPPED;
                    }
                }
                return Rte_Status;
            }
            # define RTE_STOP_SEC_CODE_GLOBAL (define RTE_STOP_SEC_CODE_GLOBAL)
            # include "Rte_MemMap.h" (include "Rte_MemMap.h")
            # define RTE_START_SEC_CODE_GLOBAL (define RTE_START_SEC_CODE_GLOBAL)
            # include "Rte_MemMap.h" (include "Rte_MemMap.h")

            // 该函数是通过应用组件生成的ComApp.c内自行定义的接口。 (This function is a self-defined interface within ComApp.c generated by the application component.)
            void ComApp_Step(void)
            {
    /* Outport: '<Root>/CAN0_Tx_0x301_Sig_1_U3' incorporates: (Outport: '<Root>/CAN0_Tx_0x301_Sig_1_U3' incorporates:)
              *   Chart: '<S6>/Can_Com_Receiver' (Chart: '<S6>/Can_Com_Receiver')
              */
              (void)Rte_Write_CAN0_Tx_0x301_Sig_1_U3_Proxy_CAN0_Tx_0x301_Sig_1_U3(tmpRead_3);
            }

            // 这是RTE生成周期函数 (This is the RTE generation cycle function.)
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
                    }
                }
            }



5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

本示例共配置了5个周期发送的报文(0x300、0x303、0x350、0x351、0x360)，1个触发发送报文(0x301)，1个混合触发报文(0x302)。

This example configures a total of 5 periodically sent messages (0x300, 0x303, 0x350, 0x351, 0x360), 1 event-triggered message (0x301), and 1 mixed-trigger message (0x302).


1.系统启动后周期报文0x300、0x302、0x303、0x360、0x350、0x351会周期发送。

1.After the system starts, periodic messages 0x300, 0x302, 0x303, 0x360, 0x350, and 0x351 will be sent periodically.




2.周期TASK主动调用ComApp封装的Rte_Com_SendSignal发送事件触发报文，系统启动后会周期发送0x301。

2.The periodic TASK actively calls the Rte_Com_SendSignal encapsulated by ComApp to send event-triggered messages. After the system starts, 0x301 is sent periodically.




3.周期TASK主动调用ComApp封装的Rte_Com_SendSignal发送混合触发报文，系统启动后0x302报文会在周期之间穿插事件触发报文。

3.The periodic TASK actively calls the Rte_Com_SendSignal encapsulated by ComApp to send mixed trigger messages. After the system starts, the 0x302 message will intersperse event-triggered messages between periods.




6 常用状态机以及常见问题调试指导 (Common State Machines and Troubleshooting Guide for Common Issues)
====================================================================================================================================================================================================

6.1 通信相关的状态机 (Communication-related state machines)
----------------------------------------------------------------------------------------------------------------------

6.1.1 Com收发链路状态机 (Com Transmit/Receive Link State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Com发送链路状态机:通过全局变量Com_TxIpduRunTimeState中TxIpduRTStFlag的bit位进行判断，报文所属IPdu的状态需处于COM_TX_ACTIVE_EN状态。

Com send link state machine: Determine by the bit of TxIpduRTStFlag in the global variable Com_TxIpduRunTimeState. The state of the IPdu to which the message belongs must be in the COM_TX_ACTIVE_EN state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - COM_TX_ACTIVE_EN
      - 发送激活状态，报文可正常发送， 中心状态，大部分状态由此进入和返回(Send activation status, messages can be sent normally, center status, most statuses enter and return from here.)
    * - COM_TX_CONFIRM_EN
      - 发送确认状态，确认报文已发出。用于确认型通信的握手或确认流程(Send confirmation status, confirming that the message has been sent. Used for handshake or confirmation processes in acknowledgment-based communication.)
    * - COM_TX_TMS_EN
      - 发送时间监控状态，监控发送超时， 用于周期报文的超时监控(Send time monitoring status, monitoring send timeout, used for timeout monitoring of periodic messages)
    * - COM_TX_TRANSMITTING_EN
      - 发送中状态，报文正在发送， 用于流控或发送等待场景(Sending status, the message is being sent, used for flow control or sending wait scenarios)
    * - COM_TX_DELAY_EN
      - 发送延时状态，等待发送时机，用于 TP 分帧接收/发送的等待过程(Send delay status, waiting for the sending opportunity, used for the waiting process of TP frame-based reception/transmission)

Com接收链路状态机:通过全局变量Com_RxIpduRunTimeState中TxIpduRTStFlag的bit位判断，报文所属IPdu的状态需处于COM_RX_ACTIVE_EN状态。

Com receive link state machine: Determine through the bit of TxIpduRTStFlag in the global variable Com_RxIpduRunTimeState that the state of the IPdu to which the message belongs must be in the COM_RX_ACTIVE_EN state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - COM_RX_ACTIVE_EN
      - 激活状态，I-PDU 可正常接收和处理，信号数据可被上层读取。中心状态，大部分状态由此进入和返回。(Active state, the I-PDU can receive and process normally, and signal data can be read by the upper layer. Center state, most states enter and return from here.)
    * - COM_RX_DM_EN
      - 监控状态，用于相关的接收处理，如请求报文的接收监控。(Monitoring status, used for related reception processing, such as reception monitoring of request messages.)
    * - COM_RX_RECEIVING_EN
      - 接收中状态，表示 I-PDU 正在接收过程中，常用于多帧诊断报文(TP)的接收等待。 (Receiving state, indicating that the I-PDU is in the process of being received, commonly used for waiting to receive multi-frame diagnostic messages (TP).)
    * - COM_RX_INDICATION_EN
      - 指示状态，表示接收指示已触发，等待上层确认或进一步处理，用于通知上层有数据到达。(Indication status, indicating that the reception indication has been triggered and is awaiting upper-layer confirmation or further processing, used to notify the upper layer that data has arrived.)

6.1.2 网络管理状态机 (Network Management State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

COMM状态机:通过全局变量ComM_UserVars判断，报文所属User需处于ComM_FULL_COMMUNICATION状态。

COMM state machine: Determined through the global variable ComM_UserVars, the User to which the message belongs must be in the ComM_FULL_COMMUNICATION state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - COMM_NO_COMMUNICATION
      - 无通信模式，所有通信通道关闭，总线进入休眠状态，不能收发任何报文。(No communication mode: all communication channels are closed, the bus enters a sleep state, and no messages can be sent or received.)
    * - COMM_SILENT_COMMUNICATION
      - 静默通信模式，只能接收报文，不能发送报文。常用于诊断或监听场景。(Silent communication mode, can only receive messages, cannot send messages. Commonly used in diagnostic or monitoring scenarios.)
    * - COMM_FULL_COMMUNICATION
      - 全通信模式，所有允许的通信通道均可正常收发报文。车辆正常运行时的通信状态。(Full communication mode: all permitted communication channels can send and receive messages normally. The communication status during normal vehicle operation.)
    * - COMM_FULL_COMMUNICATION_WITH_WAKE_UP_REQUEST
      - 带唤醒请求的全通信模式，在进入全通信的同时发出唤醒请求，用于网络唤醒场景。(Full communication mode with wake-up request, which sends a wake-up request upon entering full communication, used for network wake-up scenarios.)

6.1.3 Pdu通道状态机 (PDU Channel State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pdu通道状态机:通过CanIf的Runtime变量结构体成员PduMode可以判断，报文正常收发需要处于CANIF_ONLINE状态。

Pdu channel state machine: Through the Runtime variable structure member PduMode of CanIf, it can be determined that normal message transmission and reception require being in the CANIF_ONLINE state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - CANIF_OFFLINE
      - 关闭Pdu通道，不允许进行Pdu的接收与发送操作。(Close the PDU channel, and do not allow PDU reception or transmission operations.)
    * - CANIF_ONLINE
      - 开启Pdu通道，允许进行Pdu的接收与发送操作。(Open the Pdu channel to allow Pdu receiving and sending operations.)
    * - CANIF_TX_OFFLINE
      - 关闭发送Pdu通开启Pdu接收通道，允许进行Pdu的接收但不允许发送Pdu。(Close the send PDU channel and open the receive PDU channel, allowing PDU reception but not PDU transmission.)
    * - CANIF_TX_OFFLINE_ACTIVE
      - 当前状态下可以模拟成功传输，即不会有报文真正发送到总线上，但是会有发送成功的Txconfirmation通知到上层。(In the current state, successful transmission can be simulated, meaning no messages are actually sent to the bus, but a Txconfirmation indicating successful transmission will be notified to the upper layer.)

6.1.4 CAN控制器状态机 (CAN Controller State Machine)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Can控制器状态机: 通过CanIf的Runtime变量结构体成员ControllerMode可以判断，报文正常收发需要处于CAN_CS_STARTED状态。

CAN controller state machine: It can be determined through the Runtime variable structure member ControllerMode of CanIf that normal message transmission and reception require being in the CAN_CS_STARTED state.


.. list-table::
    :header-rows: 1

    * - 状态(Status)
      - 通用说明(General Instructions)
    * - CANIF_CS_UNINIT
      - 未初始化，无法进行通信。(Not initialized, unable to communicate.)
    * - CANIF_CS_STARTED
      - 控制器处于启动状态，可以进行接收和发送操作。(The controller is in the started state and can perform receive and send operations.)
    * - CANIF_CS_STOPPED
      - 控制器处于停止状态，接收和发送操作无法进行。(The controller is in a stopped state, and receive and send operations cannot be performed.)
    * - CANIF_CS_SLEEP
      - 控制器处于睡眠状态，在唤醒前无法接收和发送操作，唤醒后可以继续进行接收和发送操作。(The controller is in sleep state and cannot receive or send operations until it is woken up. After waking up, it can continue to receive and send operations.)

6.1.5 CAN通信栈发送方向程序和数据流 (CAN Communication Stack Transmission Direction Program and Data Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/CanComcodeflow1.png
    :align: center

6.1.6 CAN通信栈接收方向程序和数据流 (CAN Communication Stack Receive Direction Program and Data Flow)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/CanComcodeflow2.png
    :align: center

6.2 常见问题调试指导 (Common Problem Debugging Guide)
----------------------------------------------------------------------------------------------------------

1.报文发送失败
1.Message transmission failure

    在接线正确和波特率设置正常的情况下，首先排查Controller的模式是否处于STARTED，其次排查Pdu通道模式是否是ONLINE。如果正常，可以在CAN发送中断服务函数设置断点，确认中断是否正常触发。如果这里也正常触发，可以排查一下是否进入了BUS-OFF状态。如果进入BUS-OFF需要检查CanSM的恢复机制是否正常。
    Under the condition of correct wiring and normal baud rate settings, first check whether the Controller mode is in STARTED, and then check whether the Pdu channel mode is ONLINE. If normal, you can set a breakpoint in the CAN transmission interrupt service function to confirm whether the interrupt is triggered normally. If it is also triggered normally here, you can check whether it has entered the BUS-OFF state. If it has entered BUS-OFF, you need to check whether the CanSM recovery mechanism is normal.

2.报文接收失败
2.Message reception failure

    在接线正确和波特率设置正常的情况下，首先排查Controller的模式是否处于STARTED。如果正常，检查接收中断是否能正常触发。无误的话可以检查filter是否对报文进行了过滤。
    Under the condition of correct wiring and normal baud rate settings, first check whether the Controller mode is in STARTED. If normal, check whether the reception interrupt can be triggered normally. If there is no problem, you can check whether the filter has filtered the message.

3.Com无法触发发送
3.Com cannot trigger transmission

    检查待发送的信号配置的ComTransferProperty，如果是PENDING则不会触发发送。检查ComTxModeMode是否为NONE。如果为NONE则不会由Com主动发送。检查Com的TxMainfunction是否周期调用。
    Check the ComTransferProperty configured for the signal to be transmitted. If it is PENDING, transmission will not be triggered. Check whether ComTxModeMode is NONE. If it is NONE, Com will not actively transmit. Check whether the TxMainfunction of Com is called periodically.

4.接收回调未到达上层
4.Reception callback does not reach the upper layer

    检查CanIfRxPduUserRxIndicationName是否配置正确。
    Check whether CanIfRxPduUserRxIndicationName is configured correctly.

5.Com信号未更新
5.Com signal is not updated

    检查该信号是否配置ComUpdateBitPosition，如果配置了，则检查一下原始I-PDU的UpdateBit是否置1。如果无误则检查一下Com的RxMainfunction是否周期调用。
    Check whether the signal is configured with ComUpdateBitPosition. If configured, check whether the UpdateBit of the original I-PDU is set to 1. If there is no problem, check whether the RxMainfunction of Com is called periodically.


通用排查办法：

General troubleshooting methods:

1.先排除硬件问题，检查硬件接线如CAN高CAN低是否正确接线，排查有无短路情况。确认收发两方的波特率是否一致包括采样点等参数。

1.First eliminate hardware issues, check hardware wiring such as whether CAN high and CAN low are correctly connected, and troubleshoot for short circuits. Confirm whether the baud rates of both sending and receiving parties are consistent, including parameters such as sampling points.


2.排查控制器和通道状态。依次排查控制器的模式是否为STARTED，Pdu模式是否为ONLINE，CanSM的状态是否为FULL_COM以及网络管理的状态是否为NetworkMode等。

2.Troubleshoot controller and channel status. Sequentially check whether the controller mode is STARTED, whether the Pdu mode is ONLINE, whether the CanSM state is FULL_COM, and whether the network management state is NetworkMode, etc.


3.排查中断和调度问题，首先可以通过Debug断点的方式查看收发中断是否能正常进入以及各个通信模块的mainfunction是否正常调度。

3.Troubleshoot interrupt and scheduling issues. First, you can use Debug breakpoints to check whether the send and receive interrupts can be entered normally and whether the mainfunction of each communication module is scheduled normally.

4.通信链路排查：

4.Communication link troubleshooting:


发送方向：

Sending direction:

调用Com_SendSignal接口之后排查信号是否更新(检查ComSignalBuffer)，是否配置了UpdateBit，ComTxModeMode是否配置为正常可以进行发送的模式，PduR_CanIfTransmit、CanIf_Transmit是否返回E_OK。

After calling the Com_SendSignal interface, check whether the signal is updated (check ComSignalBuffer), whether UpdateBit is configured, whether ComTxModeMode is configured to a mode that can send normally, and whether PduR_CanIfTransmit and CanIf_Transmit return E_OK.

接收方向：

Receiving direction:

是否能依次进入到CanIf_RxIndication、PduR_CanIfRxIndication、Com_RxIndication、Com_MainFunctionRx函数，信号解析如StartBit、Length、Endianness、Factor/Offset是否正确。

Check whether CanIf_RxIndication, PduR_CanIfRxIndication, Com_RxIndication, and Com_MainFunctionRx can be entered sequentially, and whether signal parsing such as StartBit, Length, Endianness, and Factor/Offset is correct.



附录 - 变体 (Appendix - Variants)
==================================================================

1.为什么要使用变体 (Why use variants)
--------------------------------------------------------------------------


以车灯为例：

Take car headlights as an example:


左灯和右灯的软件逻辑95%相同

The software logic for the left light and the right light is 95% identical.


差异仅在于：

The only difference lies in:


1.部分 IO 口定义不同（左灯用 OUT1，右灯用 OUT2）

1.Some IO port definitions are different (OUT1 for the left light, OUT2 for the right light).

2.少数标定参数不同（光型角度、安装位置补偿）

2.A few calibration parameters are different (light pattern angle, installation position compensation).

3.个别功能存在/不存在（左灯有 DRL，右灯没有）

3.Certain functions are present/absent (the left light has DRL, the right light does not).


没有变体时：需要维护两套独立工程。

When there are no variants: two independent projects need to be maintained.


使用变体时：一套工程 + 多组变体配置， 编译时根据变体选择对应配置。

When using variants: one set of engineering + multiple sets of variant configurations, and the corresponding configuration is selected based on the variant during compilation.


1.默认情况如下图所示，Variants 选择框为灰色，表示没开启变体 (By default, as shown in the figure below, the Variants selection box is grayed out, indicating that variants are not enabled)
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc023.png
    :align: center

2.开启变体 (Enable variants)
--------------------------------------------------------

步骤 1：右键芯片选择 Configure Variants

Step 1: Right-click the chip and select Configure Variants.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc024.png
    :align: center

步骤 2：在新弹出的窗口中点击 Add 按钮添加变体，并勾选需要支持变体的模块。

Step 2: In the newly popped-up window, click the Add button to add variants, and check the modules that need to support variants.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc025.png
    :align: center

以添加两个变体为例：Value_0、Value_1。

Take adding two variants as an example: Value_0, Value_1.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc026.png
    :align: center

这里用 CanIf 示范。

Here, CanIf is used as an example.

此时，可通过变体选择框，选择要配置的变体，如下图所示。

At this point, you can select the variant to be configured through the variant selection box, as shown in the following figure.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc031.png
    :align: center

步骤 3：可按如下步骤配置变体。

Step 3: Configure the variant as follows.


右键具体配置项(这里以 CanIfBufferCfg 配置举例)，如果 Edit Variants 选项为亮色，则表示支持变体，否则不支持变体.

Right-click the specific configuration item (here, take the CanIfBufferCfg configuration as an example). If the Edit Variants option is highlighted, it indicates that variants are supported; otherwise, variants are not supported.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc027.png
    :align: center

在弹窗中选择 Detailed configuration of variance，然后点击Finish。

In the pop-up window, select Detailed configuration of variance, and then click Finish.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc028.png
    :align: center

此时可看到 CanIfBufferCfg的实例 多了一个红色 V，表示已启用变体，此时是配置 Value_0 变体。若需要配置其他变体，可以更换工具界面左上角的变体信息。

At this point, you can see that the instance of CanIfBufferCfg has an additional red V, indicating that a variant is enabled, and it is currently configured with the Value_0 variant. If you need to configure other variants, you can change the variant information in the upper left corner of the tool interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/CanCom/swc030.png
    :align: center
