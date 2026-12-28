==============
LinDiag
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
      - Extend Data，故障历史统计信息和状态上下文(Extend Data, fault history statistics, and status context)
    * - 诊断事件(Diagnostic events)
      - 用于观测和记录故障的信号(Signal used for observing and recording faults)

1.2 简写 (Abbreviations)
------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - LIN
      - Local Interconnect Network
      - 一种通信总线(A communication bus)
    * - LinTp
      - LIN Transport Layer
      - LIN 传输层(LIN transport layer)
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
    * - Fim
      - Function Inhibition Manager
      -  功能抑制管理器(Function Inhibition manager)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行诊断栈集成，文档主要包括：BSW 配置、测试代码集成及常见问题调试。由于各项目的需求不同，集成示例不会针对于特定的商业项目做详细讲解。

This integration manual is intended to guide customers in diagnostic stack integration. The document mainly includes: BSW configuration, test code integration, and common issue debugging. Due to varying requirements across projects, the integration examples will not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能

Introduce the functions of each module in the protocol stack.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - LinTp
      - 依据 ISO 17987-2 标准描述，实现 LIN 总线数据在传输层的数据接收发送功能。(According to the description of the ISO 17987-2 standard, implement the data reception and transmission functions of LIN bus data at the transport layer.)
    * - Dcm
      - 依据 ISO 15765-3 和 ISO 14229-1 标准描述，实现诊断请求报文的解析、响应(正响应和负响应)与执行。(依据 ISO 15765-3 和 ISO 14229-1 标准描述，实现诊断请求报文的解析、响应(正响应和负响应)与执行。 (- Based on the descriptions of ISO 15765-3 and ISO 14229-1 standards, implement the parsing, response (positive and negative responses), and execution of diagnostic request messages.))
    * - Dem
      - 依据 ISO 15765-3 和 ISO 14229-1 标准描述，实现诊断故障的存储与管理功能，提供 API 接口供其它模块读取 DTC 和对应的冻结帧数据和扩展数据。(Based on the descriptions in ISO 15765-3 and ISO 14229-1 standards, implement the storage and management functions for diagnostic faults, and provide API interfaces for other modules to read DTCs and the corresponding freeze frame data and extended data.)
    * - Fim
      - 根据诊断事件状态，集中管理并决策是否允许特定功能执行。(Centrally manage and decide whether to allow specific functions to execute based on diagnostic event status.)

2.3 集成介绍 (Introduction to Integration)
------------------------------------------------------------------------------------

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_201.png
    :align: center

LIN 诊断栈有 2 个关键步骤：

The LIN diagnostic stack has 2 key steps:

1.在 BSW 工具配置诊断栈。涉及导入 ODX 文件、生成配置代码；

1.Configure the diagnostic stack in the BSW tool. This involves importing ODX files and generating configuration code;

2.编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

2.Compile the BSW basic software, SWC application software, and configuration code to generate an executable file.



3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

LIN 诊断栈往往使用 iRte 集成，因此集成请参照协议栈 BSW 配置章节完成。

LIN diagnostic stack often uses iRte integration, so please complete the integration according to the BSW configuration chapter of the protocol stack.


3.2 协议栈 SWC 配置 (Protocol Stack SWC Configuration)
------------------------------------------------------------------------------------------------------------

3.2.1 需求文件导入或服务组件导入 (Import of requirement documents or service components)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

无。

None.


3.2.2 应用组件导入与生成 (Application Component Import and Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

无。

None.


3.2.3 连接应用组件、服务组件端口 (Connect application components and service component ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

无。

None.



3.2.4 Arxml 文件导出 (Arxml file export)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

无。

None.


3.2.5 Os-Rte 同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.5.1 Arxml 文件导入 (Arxml File Import)
************************************************************************************

无。

None.


3.2.5.2 Rte-Os 同步 (Rte-Os synchronization)
****************************************************************************************

无。

None.


3.3 协议栈 BSW 配置 (Protocol Stack BSW Configuration)
------------------------------------------------------------------------------------------------------------

3.3.1 需求文件导入 (Requirement Document Import)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，单击右键弹出菜单，选择 Import 选项中的 Import ODX File 选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Import ODX File option under Import.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_110.png
    :align: center

导入 ODX 后会自动添加协议栈相关模块，选择 Validate All 对诊断栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

After importing ODX, protocol stack related modules will be automatically added. Select Validate All to validate the configuration options of the diagnostic stack. If there are no error messages, the validation is successful. If there are error messages, please modify according to the error prompts.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_111.png
    :align: center

3.3.2 iRte-Os 同步 (iRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，单击右键弹出菜单，选择 Configure 选项中的 Synchronized Rte/iRte-Os 选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Synchronized Rte/iRte-Os option under Configure.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_107.png
    :align: center

选择 OS 模块，在 OsIsr 和 OsTask 中根据实际需求修改堆栈大小和任务优先级。

Select the OS module, and modify the stack size and task priority in OsIsr and OsTask according to actual requirements.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_108.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_109.png
    :align: center

3.4 驱动配置 (Drive Configuration)
--------------------------------------------------------------------

无。

None.



3.5 配置代码生成 (Configure code generation)
----------------------------------------------------------------------------------------

3.5.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Stuido 主界面左方，选择诊断栈，右键单击弹出 Validate All 和 Generate All 菜单。

On the left side of the ORIENTAIS Studio main interface, select the diagnostic stack, right-click to bring up the Validate All and Generate All menus.

左键单击 Validate All 对本诊断栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

Left-click Validate All to validate the configuration options of this diagnostic stack. If there are no error messages, the validation is passed. If there are error messages, please modify according to the error prompts.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_112.png
    :align: center

左键单击 Generate All 生成配置文件。Console 窗口输出生成的配置文件信息。

Left-click Generate All to generate the configuration file. The Console window outputs information about the generated configuration file.

注：编译时如果出现相关符号未定义，则需重新生成 iRte。

Note: If undefined symbols occur during compilation, iRte needs to be regenerated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_113.png
    :align: center

注：需单独校验、生成 LinTp 模块。

Note: The LinTp module needs to be verified and generated separately.


将 ORIENTAIS Studio 切换到 Resource 模式，即可查看生成的配置文件。

Switch ORIENTAIS Studio to Resource mode to view the generated configuration file.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_114.png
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
      - 以 LIN 诊断为例，诊断栈的初始化顺序为：Dem_PreInit，LinIf_Init，LinTp_Init，Dcm_Init，Dem_Init，Fim_Init。(Taking LIN diagnostics as an example, the initialization sequence of the diagnostic stack is: Dem_PreInit, LinIf_Init, LinTp_Init, Dcm_Init, Dem_Init, Fim_Init.)
    * - 2
      - 周期函数(Periodic function)
      - LinIf_ChannelMainFunction，Dcm_MainFunction，Dem_MainFunction，FiM_MainFunction 需要被周期性调度。(LinIf_ChannelMainFunction, Dcm_MainFunction, Dem_MainFunction, FiM_MainFunction need to be scheduled periodically.)
    * - 3
      - 栈(Stack)
      - 根据诊断模块所在 OS 任务，需分配足够栈空间。(According to the OS task where the diagnostic module is located, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加诊断栈代码之后，用户需更新集成开发工具中的头文件路径。调用诊断栈 API 的源文件，需包含诊断栈的头文件。(After adding the diagnostic stack code, users need to update the header file paths in the integrated development tool. Source files that call the diagnostic stack API need to include the header files of the diagnostic stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

在集成 iRte 的情况下，应用组件与服务组件端口未连接，所以需要手动在 iRte 生成的函数中调用应用组件的 runnable，或实现具体功能。

When integrating iRte, the ports of the application component and the service component are not connected, so it is necessary to manually call the runnable of the application component in the function generated by iRte, or implement the specific functionality.


注：实际生成函数的名字与具体配置、容器名有关。

Note: The name of the actual generated function is related to the specific configuration and container name.


5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

诊断栈调度集成步骤如下：

The steps for integrating diagnostic stack scheduling are as follows:


1.诊断栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.Integrate diagnostic stack scheduling, requiring item-by-item investigation and implementation of the issues listed in the integration constraint checklist to avoid integration errors.

2.编译链接代码，将生成的 elf 文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


.. code-block:: c

    /* 位于 EcuM_Callout_Stubs.c, 预初始化 Dem(Located in EcuM_Callout_Stubs.c, pre-initialize Dem) * /
    void EcuM_AL_DriverInitZero(void)
    {
        Dem_PreInit(&Dem_Config);
    }

    /* 位于 EcuM_Callout_Stubs.c, 初始化 LinIf、LinTp、Dcm、Dem (Located in EcuM_Callout_Stubs.c, initialize LinIf, LinTp, Dcm, Dem) * /
    void EcuM_AL_DriverInitBswM(uint8 drvInitIdx)
    {
        const EcuM_GenBSWPbCfgType * pbCfg = EcuM_ConfigPtr->modulePBCfg;
        if (EcuMDriverInitListBswM_0 == drvInitIdx)
        {
            ...
          
            LinIf_Init(pbCfg->linIfBsw0Item0PbCfg);
            LinTp_Init(pbCfg->linTpBsw0Item8PbCfg);
          
            ...
        } 
        else if(EcuMDriverInitListBswM_DIAG == drvInitIdx)
        {
            Dcm_Init(pbCfg->dcmBsw1Item0PbCfg);   // 需在存储栈之后初始化(Must be initialized after the storage stack)
            Dem_Init(pbCfg->demBsw1Item1PbCfg);
          
            /* 重启操作循环(Restart operation cycle) */
            Dem_RestartOperationCycle(0);
        }
    }

    /* 位于 BswM_Ext.c, 执行启动流程时执行 (Located in BswM_Ext.c, executed during the startup process)  * /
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

    /* 位于 BswM_Ext.c, 执行休眠流程时执行 (Located in BswM_Ext.c, executed during the sleep process) * /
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

    /* 位于 Rte.c, 周期调度 LinIf_MainFunction_Slave_Node0 (Located in Rte.c, periodic scheduling LinIf_MainFunction_Slave_Node0)  * /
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
                LinIf_MainFunction_Slave_Node0(); // 该函数会调用 LinIf_ChannelMainFunction 函数(This function will call the LinIf_ChannelMainFunction function)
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

    /* 位于 Rte.c, 周期调度 Dem_MainFunction (Located in Rte.c, periodic scheduling Dem_MainFunction) * /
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

    /* 位于 DcmApp.c，读取 0xF181 DID, 被 Rte_Call_DataServices_Data_0xF181_applicationSoftwareIdentificationDataIdentifier_ReadData_Dcm 调度 (Located in DcmApp.c, reads 0xF181 DID, scheduled by Rte_Call_DataServices_Data_0xF181_applicationSoftwareIdentificationDataIdentifier_ReadData_Dcm) */
    Std_ReturnType ReadData_0xF181(Dcm_DataElement_Data_0xF181_applicationSoftwareIdentificationDataIdentifier_ArrayType Data)
    {
        for(uint8 index = 0;index < DataLength_Data_0xF181_DID_0xF181;index++)
        {
            Data[index] = Buffer_Data_0xF181_DID_0xF181[index];
        }

        return RTE_E_OK;
    }

    /* 位于 DcmApp.c，读取 0xf186 DID, 被 Rte_Call_DataServices_Data_0xF186_Active_Diag_Session_ReadData_Dcm 调度 (Located in DcmApp.c, reads 0xf186 DID, scheduled by Rte_Call_DataServices_Data_0xF186_Active_Diag_Session_ReadData_Dcm) */
    Std_ReturnType ReadData_0xF186(Dcm_DataElement_Data_0xF186_Active_Diag_Session_ArrayType Data)
    {
        return Dcm_GetSesCtrlType(Data);
    }



5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

根据集成，0xF181 DID 默认值是 0x20000000 4 个字节； 0xF186 DID 1 个字节，用于读取当前的诊断会话。集成后，使用诊断工具读取 DID 值，验证结果如下：

According to the integration, the default value of 0xF181 DID is 0x20000000, which is 4 bytes; 0xF186 DID is 1 byte, used to read the current diagnostic session. After integration, use diagnostic tools to read the DID values, and the verification results are as follows:


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_115.png
    :align: center

6 问题调试指导 (Problem Debugging Guide)
================================================================================

6.1 数据流 (Data Flow)
--------------------------------------------

如果诊断栈收不到任何诊断请求，可通过下方时序图判断是在哪个模块出现了问题。

If the diagnostic stack does not receive any diagnostic requests, you can use the sequence diagram below to determine which module is experiencing the issue.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_118.png
    :align: center

如果总线上看不到诊断栈发出的响应消息，可通过下方时序图判断是在哪个模块出现了问题。

If the response message sent by the diagnostic stack cannot be seen on the bus, the timing diagram below can be used to determine which module has a problem.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_119.png
    :align: center

\

\


  对于从节点，只有收到了 0x3D 消息头才会从 PduR、Dcm 获取消息发送到总线。

  For slave nodes, messages are obtained from PduR and Dcm and sent to the bus only after receiving the 0x3D message header.

6.2 Dcm (Dcm)
--------------------------

6.2.1 接收请求消息 (Receiving request messages)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

如果怀疑 Dcm 接收出现了异常，可按照以下 3 个步骤在关键地方打断点进行调试。

If you suspect an abnormality in Dcm reception, you can follow these 3 steps to set breakpoints at key locations for debugging.


Dcm 接收处理诊断请求有 3 个核心步骤：

There are 3 core steps for Dcm to receive and process diagnostic requests:


1.步骤 1: 进行是否允许通信等基础检查。该检查在 DslInternal_RxProcessRequest 函数中执行。

1.Step 1: Perform basic checks such as whether communication is allowed. This check is executed in the DslInternal_RxProcessRequest function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_121.png
    :align: center

\

\


  如果检查一切正常，则会对 protocolCtrlPtr->State 赋值 DCM_MSG_RECEIVED。

  If all checks are normal, then DCM_MSG_RECEIVED will be assigned to protocolCtrlPtr->State.

  该检查，由 PduR 调用 Dcm_TpRxIndication 触发。

  This check is triggered by PduR calling Dcm_TpRxIndication.


2.步骤 2: 进行是否支持服务 ID、安全等级等检查。该检查在 DsdInternal_RxIndication 函数中执行。

2.Step 2: Perform checks on whether the service ID, security level, etc. are supported. This check is executed in the DsdInternal_RxIndication function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_122.png
    :align: center

\

\


  如果检查一切正常，则会对 protocolCtrlPtr->State 赋值 DCM_MSG_PROCESSING。

  If all checks are normal, DCM_MSG_PROCESSING will be assigned to protocolCtrlPtr->State.

  该检查，由 Dcm_MainFunction 调用 DcmInternal_ProcessRxIndication 触发。

  This check is triggered by Dcm_MainFunction calling DcmInternal_ProcessRxIndication.


3.步骤 3: 执行服务。在 DcmInternal_DispatchService 函数中执行。

3.Step 3: Execute the service. Executed in the DcmInternal_DispatchService function.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_123.png
    :align: center

\

\


  通过调用 func 执行 Dcm_UDS0x10 这样的具体服务处理函数，从而可以进入具体服务处理函数进行调试。

  By calling func to execute specific service handling functions such as Dcm_UDS0x10, it is possible to enter the specific service handling function for debugging.

  该调用，由 Dcm_MainFunction 调用 DcmInternal_ProcessRequest 触发。

  This call is triggered by Dcm_MainFunction calling DcmInternal_ProcessRequest.


6.2.2 发送响应消息 (Sending a response message)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

如果总线上看不到诊断响应消息，怀疑 Dcm 没有发送响应消息，可在调用 PduR_DcmTransmit 函数的地方打断点，确定是否开启了发送流程。

If no diagnostic response message is seen on the bus and it is suspected that Dcm did not send the response message, a breakpoint can be set where the PduR_DcmTransmit function is called to determine whether the sending process has been initiated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/LinDiag/image_124.png
    :align: center

PduR_DcmTransmit 函数的典型调用流程：DsdInternal_SendResponse 函数 -> DsdInternal_HandleTransmit 函数 -> DslInternal_ProcessTransmit 函数。

Typical call flow of the PduR_DcmTransmit function: DsdInternal_SendResponse function -> DsdInternal_HandleTransmit function -> DslInternal_ProcessTransmit function.




