==============
CanDiag
==============

1 术语与简写 (Terms and Abbreviations)
============================================================================

1.1 术语 (Terms)
--------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - 冻结帧(Freeze frame)
      - Freeze Frame, 故障发生瞬间 ECU 捕获的关键环境数据(Freeze Frame, key environmental data captured by the ECU at the moment of failure)
    * - 扩展数据(Extended data)
      - Extend Data， 故障历史统计信息和状态上下文(Extend Data, fault history statistics and state context)
    * - 诊断事件(Diagnostic events)
      - 用于观测和记录故障的信号(Signal used for observing and recording faults)

1.2 简写 (Abbreviations)
------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - CAN
      - Controller Area Network
      - 一种通信总线(A communication bus)
    * - CanTp
      - CAN Transport Layer
      - CAN传输层(CAN transport layer)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)
    * - BSW
      - Basic Software
      - 基础软件层(Basic software layer)
    * - DTC
      - Diagnostic Trouble Code
      - 诊断故障码(Diagnostic trouble code)
    * - ODX
      - Open Diagnostic Data Exchange
      - 开放式诊断数据交换(Open diagnostic data exchange)
    * - Dcm
      - Diagnostic Communication Manager
      - 诊断通信管理器(Diagnostic Communication Manager)
    * - Dem
      - Diagnostic Event Manager
      - 诊断事件管理器(Diagnostic Event Manager)
    * - FIM
      - Function Inhibition Manager
      -  功能抑制管理器(Function inhibition manager)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行诊断栈集成，文档主要包括：SWC 配置、BSW 配置、测试代码集成及常见问题调试。由于各项目的需求不同，集成示例不会针对于特定的商业项目做详细讲解。

This integration manual is intended to guide customers in diagnostic stack integration. The document mainly includes: SWC configuration, BSW configuration, test code integration, and common issue debugging. Due to the different requirements of each project, the integration examples will not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能

Introduce the functions of each module in the protocol stack.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - CanTp
      - 依据ISO15765-2标准描述，实现 CAN 总线数据在传输层的数据接收发送功能。(According to the description of the ISO15765-2 standard, implement the data receiving and sending functions of CAN bus data at the transport layer.)
    * - Dcm
      - 依据ISO15765-3和ISO14229-1标准描述，实现诊断请求报文的解析、响应(正响应和负响应)与执行。(依据ISO15765-3和ISO14229-1标准描述，实现诊断请求报文的解析、响应(正响应和负响应)与执行。 (- Based on the descriptions of the ISO15765-3 and ISO14229-1 standards, implement the parsing, response (positive and negative responses), and execution of diagnostic request messages.))
    * - Dem
      - 依据ISO15765-3和ISO14229-1标准描述，实现诊断故障的存储与管理功能，提供API接口供其它模块读取DTC和对应的冻结帧数据和扩展数据。(Based on the descriptions in ISO 15765-3 and ISO 14229-1 standards, implement the storage and management functions for diagnostic faults, and provide API interfaces for other modules to read DTCs and their corresponding freeze frame data and extended data.)
    * - Fim
      - 根据诊断事件状态，集中管理并决策是否允许特定功能执行。(Centrally manage and decide whether to allow specific functions to execute based on diagnostic event status.)

2.3 集成介绍 (Introduction to Integration)
------------------------------------------------------------------------------------

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_201.png
    :align: center

集成诊断栈有 3 个关键步骤：

The integrated diagnostic stack has 3 key steps:


1.在 SWC 工具连接端口。涉及导入应用组件，导入服务组件，导出萃取文件；

1.Connect the ports in the SWC tool. This involves importing application components, importing service components, and exporting extraction files;

2.在 BSW 工具配置诊断栈。涉及导入萃取文件、导入ODX文件，导出服务封装文件，生成配置代码；

2.Configure the diagnostic stack in the BSW tool. This involves importing extraction files, importing ODX files, exporting service encapsulation files, and generating configuration code;

3.编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

3.Compile the BSW basic software, SWC application software, and configuration code to generate an executable file.



3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

诊断栈的集成分为两种方式：若具备 SWC 工具的使用权限，可参照协议栈 SWC 配置章节进行相应操作；反之，则请参照协议栈 BSW 配置章节完成。

The integration of the diagnostic stack is divided into two approaches: if you have permission to use the SWC tool, you can refer to the SWC configuration chapter of the protocol stack for corresponding operations; otherwise, please refer to the BSW configuration chapter of the protocol stack to complete it.


3.2 协议栈SWC配置 (Protocol Stack SWC Configuration)
--------------------------------------------------------------------------------------------------------

3.2.1 需求文件导入或服务组件导入 (Import of requirement documents or service components)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

可在 BSW 工具通过右键具体模块单独更新服务组件文件，也可为所有模块一起更新。

In the BSW tool, you can update service component files individually by right-clicking on a specific module, or update them all together for all modules.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_202.jpg
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_203.jpg
    :align: center

在ORIENTAIS SWC Builder主界面上方，左键单击 Import arxml 按钮，导入服务组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the service component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_101.png
    :align: center

3.2.2 应用组件导入与生成 (Application Component Import and Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在ORIENTAIS SWC Builder主界面上方，左键单击 Import arxml 按钮，导入应用组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the application component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_102.png
    :align: center

3.2.3 连接应用组件、服务组件端口 (Connect application components and service component ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition component 连接应用组件端口与服务组件端口。如下图，将 Dem 服务组件的Event_EventParameter_0xC10002 端口与DemApp 应用组件的 rEvent_DemEventParameter_0xC10002 端口连接。

Connect the application component ports and service component ports in the Composition component. As shown in the figure below, connect the Event_EventParameter_0xC10002 port of the Dem service component to the rEvent_DemEventParameter_0xC10002 port of the DemApp application component.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_103.png
    :align: center

可点击 Auto Connect 按钮，自动批量连接应用组件与服务组件端口。关于自动连接的规则，可参考 SWC Builder 用户手册。

Click the Auto Connect button to automatically connect application component and service component ports in batches. For rules on automatic connection, refer to the SWC Builder User Manual.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_200.png
    :align: center

3.2.4 Arxml文件导出 (Export of Arxml Files)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

将组件拖至EcuInstance栏后，右键点击ECU，并选择Create EcuExtract选项。

After dragging the component to the EcuInstance column, right-click the ECU and select the Create EcuExtract option.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_104.jpg
    :align: center

3.2.5 Os-Rte同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.5.1 Arxml文件导入 (Importing Arxml Files)
******************************************************************************************

在ORIENTAIS Stuido主界面左方，选择MCU芯片，单击右键弹出菜单，选择Import选项中的Import EcuExtract File选项。

In the main interface of ORIENTAIS Studio, on the left side, select the MCU chip, right-click to bring up the menu, and choose the Import EcuExtract File option under the Import menu.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_105.jpg
    :align: center

右键点击Rte模块，选择Open With Rte Editor，并选择Synchronize Ecu Extract将萃取文件内容同步至BSW工程内。

Right-click the Rte module, select Open With Rte Editor, and choose Synchronize Ecu Extract to synchronize the contents of the extract file into the BSW project.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_106.jpg
    :align: center

3.2.5.2 Rte-Os同步 (Rte-Os synchronization)
**************************************************************************************

在ORIENTAIS Stuido主界面左方，选择MCU芯片，单击右键弹出菜单，选择Configure选项中的Synchronized Rte/IRte-Os选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Synchronized Rte/IRte-Os option under Configure.



.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_107.jpg
    :align: center

选择OS模块，在OsIsr和OsTask中根据实际需求修改堆栈大小和任务优先级。

Select the OS module, and modify the stack size and task priority in OsIsr and OsTask according to actual requirements.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_108.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_109.png
    :align: center

3.3 协议栈BSW配置 (Protocol Stack BSW Configuration)
--------------------------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Requirement Document Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在ORIENTAIS Stuido主界面左方，选择MCU芯片，单击右键弹出菜单，选择Import选项中的Import ODX File选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Import ODX File option under Import.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_110.jpg
    :align: center

导入ODX后会自动添加协议栈相关模块，选择Validate All对诊断栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After importing ODX, protocol stack related modules will be automatically added. Select Validate All to validate the configuration options of the diagnostic stack. If there are no error messages, the validation is successful. If there are error messages, please modify according to the error prompts.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_111.jpg
    :align: center

3.3.2 IRte-Os同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

参考本文档 3.2.5 节

Refer to Section 3.2.5 of this document.


3.4 驱动配置 (Drive Configuration)
--------------------------------------------------------------------

无。

None.



3.5 配置代码生成 (Configure code generation)
----------------------------------------------------------------------------------------

3.5.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在ORIENTAIS Stuido主界面左方，选择诊断栈，右键单击弹出Validate All和Generate All菜单。

In the main interface of ORIENTAIS Studio, on the left side, select the diagnostic stack, right-click to pop up the Validate All and Generate All menus.

左键单击Validate All对本诊断栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

Left-click Validate All to validate each configuration option of this diagnostic stack. If there is no error prompt information, the validation is passed. If there is error information, please modify it according to the error prompt.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_112.jpg
    :align: center

左键单击Generate All生成配置文件。Console窗口输出生成的配置文件信息。

Left-click Generate All to generate the configuration files. The Console window outputs information about the generated configuration files.

注：编译时如果出现相关符号未定义，则还需重新生成RTE。

Note: If undefined symbols appear during compilation, the RTE needs to be regenerated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_113.jpg
    :align: center

将ORIENTAIS Studio切换到Resource模式，即可查看生成的配置文件。

Switch ORIENTAIS Studio to Resource mode to view the generated configuration file.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_114.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
====================================================================================================================================================

对于集成过程中，诊断栈特殊要求和用户经常出现的问题，归类总结形成诊断栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for the diagnostic stack and common user issues are categorized and summarized to form a checklist of diagnostic stack integration constraints. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 以CAN诊断为例，诊断栈的初始化顺序为：Dem_PreInit，CanTp_Init，Dcm_Init，Dem_Init，Fim_Init。(Taking CAN diagnostics as an example, the initialization sequence of the diagnostic stack is: Dem_PreInit, CanTp_Init, Dcm_Init, Dem_Init, Fim_Init.)
    * - 2
      - 周期函数(Periodic function)
      - CanTp_MainFunction，Dcm_MainFunction，Dem_MainFunction，FiM_MainFunction 需要被周期性调度。(CanTp_MainFunction, Dcm_MainFunction, Dem_MainFunction, FiM_MainFunction need to be scheduled periodically.)
    * - 3
      - 栈(Stack)
      - 根据诊断模块所在OS任务，需分配足够栈空间。(According to the OS task where the diagnostic module resides, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加诊断栈代码之后，用户需更新集成开发工具中的头文件路径。调用诊断栈API的源文件，需包含诊断栈的头文件。(After adding the diagnostic stack code, users need to update the header file paths in the integrated development tool. Source files that call the diagnostic stack API need to include the header files of the diagnostic stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

诊断栈调度集成步骤如下：

The steps for integrating diagnostic stack scheduling are as follows:


1.诊断栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Integrate diagnostic stack scheduling, requiring item-by-item investigation and resolution of the issues listed in the integration constraint checklist to avoid integration errors.

2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


.. code-block:: c

    /* 位于 EcuM_Callout_Stubs.c, 预初始化 Dem  (Located in EcuM_Callout_Stubs.c, pre-initialize Dem) * /
      void EcuM_AL_DriverInitZero(void)
      {
          Dem_PreInit(&Dem_Config);
      }

      /* 位于 EcuM_Callout_Stubs.c, 初始化 CanTp、Dcm、Dem ( Located in EcuM_Callout_Stubs.c, initialize CanTp, Dcm, Dem) * /
      void EcuM_AL_DriverInitBswM(uint8 drvInitIdx)
      {
          const EcuM_GenBSWPbCfgType * pbCfg = EcuM_ConfigPtr->modulePBCfg;
          if (EcuMDriverInitListBswM_0 == drvInitIdx)
          { 
              ...
          
              CanTp_Init(pbCfg->canTpBsw0Item5PbCfg);
              Dcm_Init(pbCfg->dcmBsw1Item0PbCfg); // 需在存储栈之后初始化 (Must be initialized after the storage stack)
          
              ...
          }
          else if(EcuMDriverInitListBswM_DIAG == drvInitIdx)
          {
              Dem_Init(pbCfg->demBsw1Item1PbCfg);
          
              /* 重启操作循环 (Restart operation cycle)*/
              Dem_RestartOperationCycle(0);
          }
      }

      /* 位于 BswM_Ext.c, 执行启动流程时执行 (Located in BswM_Ext.c, executed during the startup process) * /
      void UserCallout_NvM_ReadAll(void)
      {
          uint16 ReadAllCircle = 0;
          uint16 Init_ReadALL_Timeout = READ_ALL_INIT_TIME;
          NvM_RequestResultType InitNvMReadAllStatus = NVM_REQ_NOT_OK;

          NvM_ReadAll();
          do
          {
              ReadAllCircle++;
              
              NvM_MainFunction();
              Fee_MainFunction();
              Fls_17_Dmu_MainFunction();
              
              NvM_GetErrorStatus(0,&InitNvMReadAllStatus);
              if(Init_ReadALL_Timeout < ReadAllCircle)
                  break;
          }while(InitNvMReadAllStatus == NVM_REQ_PENDING);
      }

      /* 位于 BswM_Ext.c, 执行休眠流程时执行 ( Located in BswM_Ext.c, executed during the sleep process) * /
      void UserCallout_NvM_WriteAll(void)
      {
          uint16 WriteAllCircle = 0u;
          uint16 Init_WriteALL_Timeout = WRITE_ALL_INIT_TIME;
          NvM_RequestResultType InitNvMWriteAllStatus = NVM_REQ_NOT_OK;

          Dem_Shutdown();
          NvM_WriteAll();
          do
          {
              WriteAllCircle++;
              
              NvM_MainFunction();
              Fee_MainFunction();
              Fls_17_Dmu_MainFunction();
              
              NvM_GetErrorStatus(0,&InitNvMWriteAllStatus);
              if(Init_WriteALL_Timeout < WriteAllCircle)
                  break;
          }while(NVM_REQ_PENDING == InitNvMWriteAllStatus);
      }

      /* 位于 Rte.c, 周期调度 CanTp_MainFunction (Located in Rte.c, periodic scheduling CanTp_MainFunction) * /
      TASK(iSoft_Auto_OsTask_5ms_BSW)
      {
          EventMaskType eventMask;
          while (1)
          {
              (void)WaitEvent(iSoft_Auto_OsEvent_5ms_BSW_0);
              GetEvent(iSoft_Auto_OsTask_5ms_BSW, &eventMask);

              (void)ClearEvent(eventMask);
        
              if ((eventMask &  iSoft_Auto_OsEvent_5ms_BSW_0) != 0U )
              {
                  CanTp_MainFunction();
              }
          }
      }

      /* 位于 Rte.c, 周期调度 Dcm_MainFunction (Located in Rte.c, periodic scheduling Dcm_MainFunction) * /
      TASK(iSoft_Auto_OsTask_5ms)
      {
          EventMaskType eventMask;
          while (1)
          {
              (void)WaitEvent(iSoft_Auto_OsEvent_5ms_0);
              GetEvent(iSoft_Auto_OsTask_5ms, &eventMask);

              (void)ClearEvent(eventMask);
        
              if ((eventMask &  iSoft_Auto_OsEvent_5ms_0) != 0U )
              {
                  (void)Dcm_MainFunction();
              }
          }
      }

      /* 位于 Rte.c, 周期调度 Dem_MainFunction ( Located in Rte.c, periodic scheduling Dem_MainFunction) * /
      TASK(iSoft_Auto_OsTask_10ms)
      {
          EventMaskType eventMask;
          while (1)
          {
              (void)WaitEvent(iSoft_Auto_OsEvent_10ms_0);
              GetEvent(iSoft_Auto_OsTask_10ms, &eventMask);

              (void)ClearEvent(eventMask); 
          
              if ((eventMask &  iSoft_Auto_OsEvent_10ms_0) != 0U )
              {
                  (void)Dem_MainFunction();
              }
          }
      }

      /* 位于 DcmApp.c，读取 0x0111 DID, 被 Rte_Call_DataServices_Data_0x0111_DID_0x0111_ReadData_Dcm 调度 (Located in DcmApp.c, reads 0x0111 DID, scheduled by Rte_Call_DataServices_Data_0x0111_DID_0x0111_ReadData_Dcm)*/
      Std_ReturnType DataServices_Data_0x0111_DID_0x0111_ReadData(Dcm_OpStatusType OpStatus, Dcm_DataElement_Data_0x0111_DID_0x0111_ArrayType Data)
      {  
          for(uint8 index = 0;index < DataLength_Data_0x0111_DID_0x0111;index++)
          {
              Data[index] = Buffer_Data_0x0111_DID_0x0111[index];
          }
      
          return RTE_E_OK;
      }

      /* 位于 DcmApp.c，读取 0x0120 DID, 被 Rte_Call_DataServices_Data_0x0120_DID_0x0120_ReadData_Dcm 调度 (Located in DcmApp.c, reads 0x0120 DID, scheduled by Rte_Call_DataServices_Data_0x0120_DID_0x0120_ReadData_Dcm)*/
      Std_ReturnType DataServices_Data_0x0120_DID_0x0120_ReadData(Dcm_OpStatusType OpStatus, Dcm_DataElement_Data_0x0120_DID_0x0120_ArrayType Data)
      {
          for(uint8 index = 0;index < DataLength_Data_0x0120_DID_0x0120;index++)
          {
              Data[index] = Buffer_Data_0x0120_DID_0x0120[index];
          }
    
          return RTE_E_OK;
      }



5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

根据集成，0x0111 DID 默认值是0x200000 3 个字节，0x0120 DID 默认值是 0x20 1 个字节。集成后，使用诊断工具读取 DID 值，验证结果如下：

According to the integration, the default value of DID 0x0111 is 0x200000 (3 bytes), and the default value of DID 0x0120 is 0x20 (1 byte). After integration, use diagnostic tools to read the DID values, and the verification results are as follows:


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_115.png
    :align: center


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_116.png
    :align: center

6 问题调试指导 (Problem Debugging Guide)
================================================================================

6.1 数据流 (Data Flow)
--------------------------------------------

关键函数

Key functions


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_117.png
    :align: center

如果诊断栈收不到任何诊断请求，可通过下方时序图判断是在哪个模块出现了问题。

If the diagnostic stack does not receive any diagnostic requests, you can use the sequence diagram below to determine which module is experiencing the issue.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_118.png
    :align: center

如果总线上看不到诊断栈发出的响应消息，可通过下方时序图判断是在哪个模块出现了问题。

If the response message sent by the diagnostic stack cannot be seen on the bus, the timing diagram below can be used to determine which module has a problem.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_119.png
    :align: center

6.2 CanTp (CanTp)
----------------------------------

如果 CanTp 收发数据异常，可查看 CanTp_RxConnectionStatus[xxx].ChannelState、CanTp_TxConnectionStatus[xxx].ChannelState 确认对应链路收发状态，
从而确认是己方未收到期望的消息，还是己方未发出消息。下图是发送、接收可能存在的状态：

If CanTp data transmission and reception are abnormal, you can check CanTp_RxConnectionStatus[xxx].ChannelState and CanTp_TxConnectionStatus[xxx].ChannelState to confirm the transmission and reception status of the corresponding link,
thereby determining whether your side did not receive the expected message or your side did not send the message. The following figure shows the possible states of transmission and reception:


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_120.png
    :align: center

6.3 Dcm (Dcm)
--------------------------

6.3.1 接收请求消息 (Receiving Request Messages)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

如果怀疑 Dcm 接收出现了异常，可按照以下 3 个步骤在关键地方打断点进行调试。

If you suspect an abnormality in Dcm reception, you can follow these 3 steps to set breakpoints at key locations for debugging.


Dcm 接收处理诊断请求有 3 个核心步骤：

There are 3 core steps for Dcm to receive and process diagnostic requests:


1.步骤 1: 进行是否允许通信等基础检查。该检查在 DslInternal_RxProcessRequest 函数中执行。

1.Step 1: Perform basic checks such as whether communication is allowed. This check is executed in the DslInternal_RxProcessRequest function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_121.png
    :align: center

\

\


  如果检查一切正常，则会对 protocolCtrlPtr->State 赋值 DCM_MSG_RECEIVED。

  If all checks are normal, then DCM_MSG_RECEIVED will be assigned to protocolCtrlPtr->State.

  该检查，由 PduR 调用 Dcm_TpRxIndication 触发。

  This check is triggered by PduR calling Dcm_TpRxIndication.

2.步骤 2: 进行是否支持服务 ID、安全等级等检查。该检查在 DsdInternal_RxIndication 函数中执行。

2.Step 2: Perform checks on whether the service ID, security level, etc. are supported. This check is executed in the DsdInternal_RxIndication function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_122.png
    :align: center

\

\


  如果检查一切正常，则会对 protocolCtrlPtr->State 赋值 DCM_MSG_PROCESSING。

  If all checks are normal, DCM_MSG_PROCESSING will be assigned to protocolCtrlPtr->State.

  该检查，由 Dcm_MainFunction 调用 DcmInternal_ProcessRxIndication 触发。

  This check is triggered by Dcm_MainFunction calling DcmInternal_ProcessRxIndication.

3.步骤 3: 执行服务。在 DcmInternal_DispatchService 函数中执行。

3.Step 3: Execute the service. Executed in the DcmInternal_DispatchService function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_123.png
    :align: center

\

\


  通过调用 func 执行 Dcm_UDS0x10 这样的具体服务处理函数，从而可以进入具体服务处理函数进行调试。

  By calling func to execute specific service handling functions such as Dcm_UDS0x10, it is possible to enter the specific service handling function for debugging.

  该调用，由 Dcm_MainFunction 调用 DcmInternal_ProcessRequest 触发。

  This call is triggered by Dcm_MainFunction calling DcmInternal_ProcessRequest.

6.3.2 发送响应消息 (Sending a Response Message)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

如果总线上看不到诊断响应消息，怀疑 Dcm 没有发送响应消息，可在调用 PduR_DcmTransmit 函数的地方打断点，确定是否开启了发送流程。

If no diagnostic response message is seen on the bus and it is suspected that Dcm did not send the response message, a breakpoint can be set where the PduR_DcmTransmit function is called to determine whether the sending process has been initiated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_124.png
    :align: center

PduR_DcmTransmit 函数的典型调用流程：DsdInternal_SendResponse 函数 -> DsdInternal_HandleTransmit 函数 -> DslInternal_ProcessTransmit 函数。

Typical call flow of the PduR_DcmTransmit function: DsdInternal_SendResponse function -> DsdInternal_HandleTransmit function -> DslInternal_ProcessTransmit function.



附录 A - 变体 (Appendix A - Variants)
==========================================================================

1 概述 (Overview)
==================================

诊断栈支持变体，可按照以下方式进行配置：

The diagnostic stack supports variants and can be configured in the following ways:


1.1 默认情况如下图所示，Variants 选择框为灰色，表示没开启变体 (By default, as shown in the figure below, the Variants checkbox is grayed out, indicating that variants are not enabled)
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_125.png
    :align: center

1.2 开启变体 (Enable Variants)
------------------------------------------------------------

1.步骤 1：右键芯片选择 Configure Variants

1.Step 1: Right-click the chip and select Configure Variants.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_126.jpg
    :align: center

2.步骤 2：在新弹出的窗口中点击 Add 按钮添加变体，并勾选需要支持变体的模块。这里添加了两个变体：Value_0、Value_1。

2.Step 2: In the newly popped-up window, click the Add button to add variants, and check the modules that need to support variants. Here, two variants are added: Value_0 and Value_1.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_127.png
    :align: center

\

\


  这里用 Dcm 示范，所以只勾选了 Dcm。

  Here, Dcm is used as a demonstration, so only Dcm is checked.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_128.png
    :align: center

\

\


  此时，可通过变体选择框，选择要配置的变体，如下图所示。

  At this point, you can select the variant to configure through the variant selection box, as shown in the following figure.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_129.jpg
    :align: center

3.步骤 3：可按如下步骤配置变体。

3.Step 3: Configure the variant as follows.


  右键具体配置项(这里以 DcmDspDid 配置举例)，如果 Edit Variants 选项为亮色，则表示支持变体，否则不支持变体.

  Right-click the specific configuration item (here, take DcmDspDid configuration as an example). If the Edit Variants option is highlighted, it indicates that variants are supported; otherwise, variants are not supported.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_130.jpg
    :align: center

\

\


  在弹窗中选择 Detailed configuration of variance。

  Select Detailed configuration of variance in the pop-up window.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_131.png
    :align: center

\

\


  点击 Finish。

  Click Finish.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_132.png
    :align: center

\

\


  此时可看到 Did_0xF190 配置多了一个红色 V，表示已启用变体，此时是配置 Value_0 变体。

  At this point, you can see that the Did_0xF190 configuration has an additional red V, indicating that the variant is enabled, and it is currently configured with the Value_0 variant.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_133.png
    :align: center

\

\


  可通过变体选择框选择别的变体( 这里选择 Value_1 )，取消勾选 DcmDspDidUsed 配置。

  Other variants can be selected through the variant selection box (here, Value_1 is selected), and uncheck the DcmDspDidUsed configuration.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_134.png
    :align: center

2 举例 (Examples)
====================================

需求：有一个特殊的例程( Routine, 0x31服务 )，用于产线上的车灯校准。低端车的校准很简单，不需要安全访问( Security Access )。但高端车的自适应大灯校准很复杂，必须通过安全访问( 0x27服务解锁 )后才能执行这个例程。

Requirement: There is a special routine (Routine, 0x31 service) used for vehicle light calibration on the production line. Calibration for cheap car is simple and does not require Security Access. However, the adaptive headlight calibration for luxury car is complex and must be performed after unlocking via Security Access (0x27 service).


我们通过变体来实现例程 DcmDspStartRoutineCommonAuthorizationRef 的配置项引用不同的 DcmDspCommonAuthorization，来区分低端车、高端车

We implement, through variants, that the configuration item of the routine DcmDspStartRoutineCommonAuthorizationRef references different DcmDspCommonAuthorization to distinguish between cheap car and luxury car vehicles.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_204.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_205.png
    :align: center

2.1 低端车 (Cheap car)
--------------------------------------------


Value_0 变体，引用 CommonAuthorization_0 不需要安全访问。

Value_0 variant, referencing CommonAuthorization_0 does not require secure access.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_206.png
    :align: center

2.2 高端车 (Luxury car)
------------------------------------------------

Value_1 变体，引用 CommonAuthorization_2 需要解锁安全等级 3。

Value_1 variant, referencing CommonAuthorization_2 requires unlocking security level 3.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/CanDiag/image_207.png
    :align: center

附录 B - IRTE 常见服务集成 (Appendix B - Common Service Integrations of IRTE)
==========================================================================================================================================================

在集成 IRTE 的情况下，应用组件与服务组件端口未连接，所以需要我们手动在 IRTE 生成的函数中调用应用组件的 runnable，或实现具体功能。

When integrating IRTE, the ports of the application component and the service component are not connected, so we need to manually call the runnable of the application component in the function generated by IRTE, or implement the specific functionality.


注：实际生成函数的名字与具体配置、容器名有关。

Note: The name of the actual generated function is related to the specific configuration and container name.


1 冻结帧 (Freeze frame)
==============================================

.. code-block:: c

    // xxx 冻结帧包含 0x0110 DID（The freeze frame contains DID 0x0110）
    Std_ReturnType Rte_Call_DataServices_DemDataElementClass_0x0110_ReadData_Dem(Dem_DataArrayType_DemDataElementClass_0x0110 Data)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_DataServices_DemDataElementClass_0x0110_ReadData_Dem(Dem_DataArrayType_DemDataElementClass_0x0110 Data)>
        */
     
        DID_0x0110_Data_ReadData(Data);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    // xxx 冻结帧包含 0x0111 DID（The freeze frame contains 0x0110 DID）
    Std_ReturnType Rte_Call_DataServices_DemDataElementClass_0x0111_ReadData_Dem(Dem_DataArrayType_DemDataElementClass_0x0111 Data)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_DataServices_DemDataElementClass_0x0111_ReadData_Dem(Dem_DataArrayType_DemDataElementClass_0x0111 Data)>
        */

        DID_0x0111_Data_ReadData(Data);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }



2 DID
============

.. code-block:: c

    // 检查条件是否满足（Check if the condition is met）
    Std_ReturnType Rte_Call_DataServices_Data_0xF186_DID_0xF186_ConditionCheckRead_Dcm(Dcm_OpStatusType OpStatus, Dcm_NegativeResponseCodeType* ErrorCode)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_DataServices_Data_0xF186_DID_0xF186_ConditionCheckRead_Dcm(Dcm_OpStatusType OpStatus,Dcm_NegativeResponseCodeType* ErrorCode)>
        */
            
        (void)(OpStatus);

        ConditionCheckRead_0xF186(ErrorCode);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    // 读取 DID（Read DID）
    Std_ReturnType Rte_Call_DataServices_Data_0xF186_DID_0xF186_ReadData_Dcm(Dcm_OpStatusType OpStatus, Dcm_DataElement_Data_0xF186_DID_0xF186_ArrayType Data)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_DataServices_Data_0xF186_DID_0xF186_ReadData_Dcm(Dcm_OpStatusType OpStatus,Dcm_DataElement_Data_0xF186_DID_0xF186_ArrayType Data)>
        */
            
        (void)(OpStatus);

        ReadData_0xF186(Data);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }



3 例程控制 (Routine control)
========================================================

.. code-block:: c

    // 开始执行例程（Start Routine Execution）
    Std_ReturnType Rte_Call_RoutineServices_Routine_0x0203_Start_Dcm(Dcm_OpStatusType OpStatus, Dcm_StartDataOut_Routine_0x0203_StartRoutineOutSignal_0x0203_RID_0x0203_DataArrayType DataOut_StartRoutineOutSignal_0x0203_RID_0x0203_Data, Dcm_NegativeResponseCodeType* ErrorCode)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_RoutineServices_Routine_0x0203_Start_Dcm(Dcm_OpStatusType OpStatus,Dcm_StartDataOut_Routine_0x0203_StartRoutineOutSignal_0x0203_RID_0x0203_DataArrayType DataOut_StartRoutineOutSignal_0x0203_RID_0x0203_Data,Dcm_NegativeResponseCodeType* ErrorCode)>
        */

        Routine_0x0203_Start(OpStatus, DataOut_StartRoutineOutSignal_0x0203_RID_0x0203_Data, ErrorCode);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }


4 安全访问 (Secure Access)
======================================================

.. code-block:: c

    // 比较 key（Compare Key）
    Std_ReturnType Rte_Call_SecurityAccess_Level_2_CompareKey_Dcm(const Dcm_KeyArray_Level_2Type Key, Dcm_OpStatusType OpStatus, Dcm_NegativeResponseCodeType* ErrorCode)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_SecurityAccess_Level_2_CompareKey_Dcm(const Dcm_KeyArray_Level_2Type Key,Dcm_OpStatusType OpStatus,Dcm_NegativeResponseCodeType* ErrorCode)>
        */
        
        return SecurityAccess_Level_2_CompareKey(Key, OpStatus, ErrorCode);
       
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    // 获取尝试解锁计数器（Get Unlock Attempt Counter）
    Std_ReturnType Rte_Call_SecurityAccess_Level_2_GetSecurityAttemptCounter_Dcm(Dcm_OpStatusType OpStatus, uint8* AttemptCounter)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_SecurityAccess_Level_2_GetSecurityAttemptCounter_Dcm(Dcm_OpStatusType OpStatus,uint8* AttemptCounter)>
        */

        SecurityAccess_Level_2_GetSecurityAttemptCounter(OpStatus, AttemptCounter);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    // 设置尝试解锁计数器（Set Unlock Attempt Counter）
    Std_ReturnType Rte_Call_SecurityAccess_Level_2_SetSecurityAttemptCounter_Dcm(Dcm_OpStatusType OpStatus, uint8 AttemptCounter)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_SecurityAccess_Level_2_SetSecurityAttemptCounter_Dcm(Dcm_OpStatusType OpStatus,uint8 AttemptCounter)>
        */

        SecurityAccess_Level_2_SetSecurityAttemptCounter(OpStatus, AttemptCounter);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    // 返回种子（Return Seed）
    Std_ReturnType Rte_Call_SecurityAccess_Level_2_GetSeed_Dcm(Dcm_OpStatusType OpStatus, Dcm_SeedArray_Level_2Type Seed, Dcm_NegativeResponseCodeType* ErrorCode)/* PRQA S 6040, 6070, 6030 */ /* VL_MTR_Rte_STPAR, VL_MTR_Rte_STCAL, VL_MTR_Rte_STMIF*/
    {
        
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_SecurityAccess_Level_2_GetSeed_Dcm(Dcm_OpStatusType OpStatus,Dcm_SeedArray_Level_2Type Seed,Dcm_NegativeResponseCodeType* ErrorCode)>
        */

        SecurityAccess_Level_2_GetSeed(OpStatus, Seed, ErrorCode);

        return RTE_E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }


